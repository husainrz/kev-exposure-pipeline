# Inventory Schema (data contract)

The pipeline reads a CSV with one row per installed piece of software per host. 
Project 2's collectors (homelab-asset-toolkit) produce this exact format.

| Column | Required | Example | Notes | 
| --- | --- | --- | --- |
| hostname | yes | WIN-LAB01 | Device name |
| os | yes | Windows | Windows, macOS, Linux, iOS, Other |
| os_version | yes | 11 24H2 | As reported by the OS |
| software_name | yes | Google Chrome | Name as reported by the OS | 
| vendor | yes | Google | Publisher as reported by the OS | 
| version | yes | 131.0.6778.86 | As reported; may be blank for network-discovered devices |
| source | yes | sample | sample, windows-collector, macos-collector, network-scan |
| collected_at | yes | 2026-12-29T22:00:00Z | UTC, ISO 8601 |

Rules: 
- UTF-8, comma-separated, header row required.
- The operating system itself is listed as a row too (software_name = the OS), so OS-level KEVs can match.
- Names are kept exactly as the OS reports them. Mapping to CISA's naming happens in data/product_aliases.json.