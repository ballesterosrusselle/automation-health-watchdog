# Automation Health Watchdog + Ops Agent

**Two n8n workflows that watch my own automations every morning, and fix the safe problems on their own.**

Most automations fail quietly: a schedule stops firing, an edit never gets published, a run "succeeds" with nothing in it. These two workflows exist so I hear about it before anyone else does.

![Watchdog in n8n](watchdog-canvas.jpg)

## How it works

```
08:05  Watchdog (read-only)
       n8n API + Make API ──► 9 checks ──► digest grouped by project ──► notes repo (LATEST-DIGEST.md)
                                                         │
                                                         └─► Telegram only if the checker itself failed
08:25  Ops Agent
       reads the digest ──► sorts every item R0–R3 ──► fixes R1 items inside hard limits
                        ──► verifies each fix ──► rolls back if it didn't work
                        ──► one Morning check message on Telegram + an append-only ledger in the repo
```

## Watchdog: what it checks

| Check | Source |
|---|---|
| Built but switched off, edited in the last 45 days (a forgotten publish) | n8n API |
| Active, but the draft differs from the published version | n8n API |
| A schedule that didn't fire (gap over 1.5× the expected interval + 1 h) | n8n executions |
| The last scheduled run failed | n8n executions |
| Errors in the last 24 hours, grouped per workflow | n8n executions |
| Possible hardcoded secrets (Slack, OpenAI/Anthropic, GitHub, JWT, Bearer, Telegram bot tokens, keys in URLs). Values are never printed. | node parameters |
| Active with no error workflow | workflow settings |
| Timezone override | workflow settings |
| Make: invalid, stuck incomplete runs, active but paused, off but recently edited | Make API |
| Stale data feeds (newest row older than 3 days) | n8n data tables |

Design choices:

- **"All clear" has to be earned.** If an API call fails, returns the wrong shape or is missing a field a check needs, the digest says *could not read* or *check could not run*. It never reports green by default.
- **No false alarms from missing history.** If a workflow doesn't save successful runs, or its schedule is longer than the run history n8n keeps, "no run on record" proves nothing. Those go to an info list instead of the alarm list.
- **Routed to an owner.** Each item lands under the project that owns it, with a line to paste into that project's chat to fix it.
- **Quiet by design.** The Watchdog only sends a Telegram message when it can't do its own job. The Ops Agent sends the single morning message.

## Ops Agent: what it may fix

| Playbook | What it does | Limit |
|---|---|---|
| P1 | Adds a missing error alert to a workflow | 2 tries per 7 days |
| P2 | Retries a temporary glitch | No-send workflows only, 2 tries per 7 days |
| P3 | Re-runs input that was held back by a money or login failure | Allowlisted workflow only, 3 tries at least 20 h apart |

Hard limits, written in code:

- A kill switch (`AUTOFIX_ENABLED`) and a cap of 5 actions per run.
- **Circuit breaker:** 2 failed fixes in one run stop all fixing for 72 hours.
- **Never touches** client work, itself or the Watchdog, workflows with unpublished edits, money, logins or credentials, deletes, node edits, or Make.
- A workflow tied to a live event can be locked until a date, so nothing changes during the event.
- Every change is verified, rolled back if it failed, and written to a ledger file. A dedicated API key means the agent can be cut off without touching the Watchdog.

It ran in **shadow mode** first (triage only, no changes) so I could check its judgment against mine before letting it act.

**Live record, Nov 24 – Dec 1, 2026:** 11 missing error alerts added, 2 lost inputs recovered by re-running, all verified. 0 rollbacks, 0 circuit-breaker trips.

## What's in this repo

| Path | What it is |
|---|---|
| [`n8n/automation-health-watchdog.workflow.json`](n8n/automation-health-watchdog.workflow.json) | The Watchdog, 16 nodes |
| [`n8n/ops-agent-triage-autofix.workflow.json`](n8n/ops-agent-triage-autofix.workflow.json) | The Ops Agent, 18 nodes |

Both are exports of the live workflows. Credential IDs, the n8n host, Telegram chat ID, data table IDs and other workflow IDs were replaced with `YOUR_...` placeholders. My real project names were generalized.

## Running your own copy

1. Import both workflows into n8n.
2. Create an n8n API key for each (separate keys, so you can cut off the agent alone) and a Make API token with `scenarios:read`.
3. Connect a GitHub credential for the repo where the digest and ledgers go, and a Telegram bot.
4. Replace the `YOUR_...` placeholders and edit `routesJson` in the Watchdog's **Config** node to match your own projects.
5. Run the Watchdog once by hand, then the Ops Agent with `AUTOFIX_ENABLED = false` to watch its triage before you let it fix anything.

## Stack

n8n (self-hosted on a Hostinger VPS) · n8n API · Make API · GitHub API · Telegram.

---

Built and run by **Sel Ballesteros**, automation and backend engineer. [selballesteros.com](https://selballesteros.com)
