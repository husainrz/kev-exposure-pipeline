# Build Log

## 2026-12-28 - Phase 0: Setup
- Installed Git, VS Code, WSL2, Docker Desktop
- Ran n8n in Docker, bound to localhost only so it isn't exposed to my network
- Problems hit and how I fixed them: No problems hit for this phase. 

## 2026-12-29 - Phase 1: Data and repository structure
- Created directories for data, docs, workflows, and scripts
- Created inventory format document
- Created product aliases file that maps inventory software names to CISA KEV naming
- Created sample inventory that will be replaced by real output from Project 2
- Updated docker compose file to let n8n read the data folder 
- Problems hit and how I fixed them: 
    - My PC and CISA name the same product differently
        - To address this I created an alias file to map the product names from my PC to the names CISA uses.
    - n8n runs inside a container, so it can't see files on my PC unless I share the folder with it. 
        - To fix this I updateed the docker compose file to grant it read only access to the data folder.

## 2026-12-29 - Phase 2: Fetch the KEV feed on a schedule
- Created KEV exposure pipeline framework in n8n
- Added trigger nodes (daily 8 am and a manual trigger)
- Added configuration node for 30 days look back
- Added HTTP request node to fetch KEV catalog from CISAs json feed
- Added a split node so all 1400+ KEVs aren't in one item
- Added a filter node so it only keeps the KEVs added in the last 30 days (it resulted in ~ 70 KEVs)
- Added a duplicate removal node but deactivated it for now
- Exported workflow json and added the file to the projects workflow folder
- Problems hit and how I fixed them: 
    - First time using n8n so had to learn the UI.
    - Set line-ending rules in .gitattributes so shell scripts written on Windows run on macOS.

## 2026-12-30 - Phase 3: Match KEVs against sample inventory
- Added node to read the inventory file
- Added node to turn the inventory CSV into items
- Added node to read and parse the alias file
- Added code node in JavaScript for the matching logic
- Resulted in 6 items that matched KEVs to the sample inventory
- Problems hit and how I fixed them: 
    - No problems hit, workflow ran smoothly
    - After reviewing the 6 matches, looks like majority of them were false positives (1 real exposure out of 6)
        - The 5 false positives fall into two groups (version false positives, and wrong-product false positives)
- My first matching pass produced 6 matches, and only 1 was a real exposure. Two were already-patched versions and three were vague vendor naming. That's why the design adds version data and then an LLM review step before a human approves anything.