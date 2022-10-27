# Frontend
## Changes to staging branch
All changes on its **staging** branch are handled by its `build-staging.yaml` workflow.
Pushes to the branch, excluding tags, result in a build that eventually ends in
running the `Trigger stack` step. This results in triggering the **fragalysis-stack**
`build main` workflow (in the fragalysis-stack repository).

# Backend