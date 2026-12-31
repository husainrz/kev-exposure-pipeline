# KEV Exposure Pipeline

A SOAR-style workflow built in n8n that checks CISA's Known Exploited Vulnerabilities (KEV) catalog, matches new entries against a software inventory, checks whether installed versions are actually vulnerable, uses Claude to review the results, and asks a human to approve before a ticket is filed.

**Status:** in progress. Built: ingestion, matching, version checks, AI review, Slack approval. Next: GitHub Issue filing, run reporting, error handling.

## How it works

1. **Ingest:** Fetch the CISA KEV catalog and keep entries added in the last 30 days.
2. **Match:** Compare each KEV to the inventory using an alias file that maps inventory software names to CISA's vendor/product naming.
3. **Version check and scoring:** Look up each match in NVD (affected version ranges, CVSS) and FIRST EPSS (exploit probability). Code decides whether each host's version is in a vulnerable range and assigns a rule-based priority. Matches that are confirmed patched are dropped; uncertain ones continue.
4. **AI review:** Claude reviews each remaining item and returns a structured, advisory verdict, exploit preconditions, a summary and remediation steps. Code validates the output and can override it.
5. **Human approval:** Each item is posted to Slack with Approve/Reject buttons. Only an explicit approval moves an item forward.
6. **Ticket filing** *(in progress):* Approved items become GitHub Issues.

Example from testing: 6 KEV matches → 2 needing attention after version checks → 1 approved (Apache HTTP Server 2.4.58, CVE-2024-38474, fixed in 2.4.60).

## Design principles

- **Code decides, the LLM advises, a human approves.** Matching, version status and priority are deterministic and repeatable. Claude can't drop an item or change its priority.
- **Fail safe.** Only items with NVD evidence of being patched are dropped automatically. Lookup failures, invalid AI output and unclear cases all go to a human.
- **Nothing is filed without an explicit yes.** Rejections and timeouts aren't filed.

## Security design

- **Prompt-injection defenses:** untrusted feed text is wrapped in data tags with look-alike tags removed; Claude must answer through a forced tool call with a fixed schema; output is validated; code overrides any "not affected" verdict that contradicts the version check; non-allowlisted links and @mentions are stripped. Tested by injecting malicious instructions into feed text and by simulating a compromised model response.
- **Secrets:** API keys and tokens are stored as encrypted n8n credentials, never in workflow files or this repo. Exports are checked for secrets before each commit. The Slack credential can only be sent to `slack.com`. The Anthropic key is dedicated to this project, expires, and has a spend limit.
- **Least privilege:** n8n listens only on localhost and has read-only access to `data/`. The Slack bot has a single scope (`chat:write`).
- **Data minimization:** hostnames are never sent to the LLM.
- **Data:** public feeds and my own devices only. The inventory is sample data, except one Windows version taken from my own PC.

## Known limitations

- Version comparison handles common dotted version formats, not every vendor's scheme.
- NVD configurations that combine conditions (e.g. app X only on OS Y) are simplified.
- The alias file applies to all hosts; per-host OS release data will come from project 2's collector.
- Slack approval links work only on the host machine and don't record who approved.

## Repository layout

- `docker-compose.yml`: n8n, bound to localhost, with read-only access to `data/`
- `data/inventory.sample.csv`: sample inventory (to be replaced by real collector output from project 2)
- `data/product_aliases.json`: maps inventory software names to CISA KEV naming and NVD CPE prefixes
- `docs/inventory-schema.md`: the inventory data contract
- `docs/build-log.md`: phase-by-phase build notes, bugs found, and test results
- `workflows/`: exported n8n workflows