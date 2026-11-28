---
name: Hello Agent # Human-readable workflow name shown in GitHub Actions
on: # Events that can start this workflow
  workflow_dispatch: # Lets you run the workflow manually while testing
permissions: # GitHub token access the agent needs
  contents: read # Read repository contents
  issues: write # Create or comment on issues
---
