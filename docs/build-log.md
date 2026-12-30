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