# KEV Exposure Pipeline

A SOAR-style workflow that checks CISA's Known Exploited Vulnerabilities catalog daily, matches new entries against a software inventory, uses Claude to assess real exposure, and opens tickets after human approval.

Status: in progress.

## Repository layout

- 'docker-compose.yml': n8n, bound to localhost, with read-only access to 'data/'
- 'data/inventory.sample.csv': sample inventory (replaced by real collector output in project 2) 
- 'data/product_aliases.json': maps inventory software names to CISA KEV naming
- 'docs/inventory-schema.md': the inventory data contract
- 'workflows/': exported n8n workflows