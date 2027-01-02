# KEV Exposure Pipeline

A SOAR-style workflow built in n8n that checks CISA's Known Exploited Vulnerabilities (KEV) catalog, matches new entries against a software inventory, checks whether installed versions are actually vulnerable, uses Claude to review the results, asks a human to approve in Slack, and files approved items as GitHub Issues. Every human decision is recorded, every run is reported, and failures are surfaced instead of hidden.

**Status:** v1.0 complete. Scheduled daily at 3:00 PM ET on my homelab (n8n 3.7.6 in Docker).

## How it works

![n8n workflow](docs/images/workflow.png)

1. **Ingest:** Fetch the CISA KEV catalog and keep entries added in the last 30 days.
2. **Match:** Compare each KEV to the inventory using an alias file that maps inventory software names to CISA's vendor/product naming.
3. **Version check and scoring:** Look up each match in NVD (affected version ranges, CVSS) and FIRST EPSS (exploit probability). Code decides whether each host's version is in a vulnerable range and assigns a rule-based priority. Matches confirmed patched are dropped; uncertain ones continue.
4. **Decision memory:** Check GitHub for past decisions. Items with an open ticket or a recent rejection are skipped before any AI cost is spent.
5. **AI review:** Claude reviews each remaining item and returns a structured, advisory verdict, exploit preconditions, a summary and remediation steps. Code validates the output, retries once if it's invalid, and can override it.
6. **Human approval:** Each item is posted to Slack with Approve/Reject buttons.
7. **Record the decision:** Approved items become GitHub Issues in a private repo, labeled by priority, overdue status and ransomware use. Rejections are recorded as closed "not planned" issues for audit. Unanswered items are asked again next run.
8. **Report:** A run report is posted to Slack after every run. Crashes trigger a separate alert.

Example from testing: 6 KEV matches → 2 needing attention after version checks → 1 approved and filed (Apache HTTP Server 2.4.58, CVE-2024-38474, fixed in 2.4.60), 1 rejected and recorded (an Apple CVE affecting only iOS, iPadOS, watchOS and tvOS). On the next run, both were skipped with no AI calls or Slack messages.

![Example GitHub Issue filed by the pipeline](docs/images/github-issue.png)

## Decision memory

GitHub is the source of truth for what's been decided:

| Past decision | Stored as | Next run |
|---|---|---|
| Approved | Open issue | Skipped |
| Rejected | Closed issue (`decision:rejected`, not planned) | Skipped for 90 days, then reviewed again |
| Fixed | Closed issue | Re-raised if the version is still vulnerable |
| No answer | Nothing | Asked again |

Rejections work like risk acceptance: documented, dated, and reviewed again periodically instead of suppressed forever. A closed ticket whose vulnerability still matches gets re-raised, which catches fixes that didn't happen.

## Reliability and monitoring

- **Non-fatal problems** (a failed lookup, invalid AI output, a ticket that failed to file) don't stop the run. They're listed at the top of the run report.
- **Fatal errors** (e.g. the CISA feed is unreachable) stop the run and trigger a separate error workflow that posts a crash alert to Slack. Tested live on a scheduled run with a deliberately broken feed URL.
- **Retries:** network calls that are safe to repeat retry up to 3 times. Calls that create records don't auto-retry, because a retry after a lost response could file a duplicate. Invalid AI output gets one retry before falling back to human review.
- **Daily run report:** the funnel from catalog to tickets, items skipped and why, decisions, links to filed tickets, AI usage and guardrail activity, and inventory coverage (software with no alias, which can never match). It posts every run, so a missing report is itself a warning sign.

![Daily run report in Slack](docs/images/run-report.png)

## Design principles

- **Code decides, the LLM advises, a human approves.** Matching, version status and priority are deterministic and repeatable. Claude can't drop an item or change its priority.
- **Fail safe.** Only items with NVD evidence of being patched are dropped automatically. Lookup failures, invalid AI output and unclear cases go to a human. If the decision check can't reach GitHub, items go to Slack anyway with a warning.
- **Nothing is filed without an explicit yes.** Only explicit answers count; timeouts are asked again.
- **Remember decisions, not sightings.** Items are only suppressed after a human decided, so failed runs and inventory changes never hide a vulnerability.
- **No silent failures.** Every run ends with a report, and crashes send an alert.

## Security design

- **Prompt-injection defenses:** untrusted feed text is wrapped in data tags with look-alike tags removed; Claude must answer through a forced tool call with a fixed schema; output is validated; code overrides any "not affected" verdict that contradicts the version check; non-allowlisted links and @mentions are stripped. Tested by injecting malicious instructions into feed text and by simulating a compromised model response.
- **Secrets:** API keys and tokens are encrypted n8n credentials, never in workflow files or this repo. Exports are checked for secrets before each commit. Each credential is restricted to its service's domain. The Anthropic key is dedicated to this project, expires, and has a spend limit.
- **Least privilege:** n8n listens only on localhost with read-only access to `data/`. The Slack bot has one scope (`chat:write`). The GitHub token is fine-grained: one repo, Issues permission only, with an expiration date.
- **Sensitive output stays private:** tickets go to a private repo, since with real inventory they describe real vulnerabilities on real devices. Run reports contain no hostnames.
- **Data minimization and retention:** hostnames are never sent to the LLM. Execution history is deleted after 14 days.
- **Data:** public feeds and my own devices only. The inventory is sample data, except one Windows version taken from my own PC.

## Operations

- **Schedule:** daily at 3:00 PM ET. Runs only while the host PC is on and Docker is running; missed runs aren't caught up. A missing run report is the signal.
- **Pinned version:** n8n `X.Y.Z` (see `docker-compose.yml`). Upgrades are deliberate: read the release notes, back up the data volume, upgrade, re-run the tests, then update the pin.
- **Retention:** execution history is pruned after 14 days.
- **Backups:** the n8n data volume (workflows, execution history, encrypted credentials and their key) is backed up locally and never committed.
- **Alert links** point to `localhost`, so they open only on the host machine.

## Setup

Requirements: Docker Desktop, a free Slack workspace, a GitHub account, an Anthropic API key, and a free NVD API key (optional but recommended).

1. **Clone and start n8n**
   ```bash
   git clone https://github.com/husainrz/kev-exposure-pipeline.git
   cd kev-exposure-pipeline
   docker compose up -d
   ```
   Open http://localhost:5678 and create the owner account.
2. **Create a private tickets repo** and add labels: `kev-pipeline`, `priority:critical`, `priority:high`, `priority:medium`, `overdue`, `ransomware-known`, `decision:rejected`.
3. **Create the credentials in n8n**, each restricted to its service's domain:

   | Credential | Type | Header / field |
   |---|---|---|
   | NVD API Key | Header Auth | `apiKey` |
   | Anthropic API Key | Header Auth | `x-api-key` |
   | GitHub Tickets Token | Header Auth | `Authorization: Bearer <fine-grained token>` (one repo, Issues read/write) |
   | Slack Bot (KEV Pipeline) | Slack API | bot token (`chat:write` only) + signing secret |

4. **Import the workflows** from `workflows/` (the error workflow first). Re-select the credentials on each node that uses them; credential references don't carry over between n8n instances.
5. **Update the hard-coded values:** the Slack channel ID (Request Approval, Post Run Report, and the error workflow) and the GitHub owner/repo (Check Existing Tickets, Create GitHub Issue, Create Rejection Record, Close Rejection Record).
6. **Set the error workflow** in the main workflow's settings, publish the error workflow, run the main workflow once manually, then publish it.

To use your own inventory, replace `data/inventory.sample.csv` with a file that follows `docs/inventory-schema.md`, and add aliases for your software to `data/product_aliases.json`.

## Known limitations

- Version comparison handles common dotted version formats, not every vendor's scheme.
- NVD configurations that combine conditions (e.g. app X only on OS Y) are simplified.
- The alias file applies to all hosts; per-host OS release data will come from project 2's collector.
- Slack approval links work only on the host machine and don't record who approved.
- Rejections are tracked per CVE, not per host.
- The decision lookup reads the 100 most recently updated pipeline issues.
- Alerts and reports depend on Slack being available.
- The schedule depends on the host PC being on.

## What I'd change for production

- **GitHub App instead of a personal token:** short-lived installation tokens, not tied to one person.
- **Slack interactive messages instead of link buttons:** signed requests that record the approver's identity, and approval from any device.
- **Secrets manager** (e.g. Vault or a cloud secrets service) instead of n8n's built-in credential store.
- **Real asset inventory** from an endpoint management or vulnerability scanning tool instead of a CSV (project 2 is a step toward this).
- **Per-host rejections and pagination** for larger environments.
- **Automated tests in CI** for the Code node logic (version comparison, validation, sanitizing).
- **Host it somewhere always on** (a small server or cloud VM) so runs don't depend on a desktop being awake.

## Repository layout

- `docker-compose.yml`: n8n (pinned version), bound to localhost, with read-only access to `data/`, 14-day execution retention
- `data/inventory.sample.csv`: sample inventory (to be replaced by real collector output from project 2)
- `data/product_aliases.json`: maps inventory software names to CISA KEV naming and NVD CPE prefixes
- `docs/inventory-schema.md`: the inventory data contract
- `docs/build-log.md`: phase-by-phase build notes, bugs found, and test results
- `docs/images/`: screenshots
- `workflows/kev-exposure-pipeline.json`: the main workflow
- `workflows/kev-error-alerts.json`: the error workflow (crash alerts)