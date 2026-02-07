# Branching Strategy

We use a Git Flow-inspired model.

## Branches
- main: stable, deployable
- develop: integration branch

## Workflow
1. Create `feature/<topic>` from `develop`
2. Open PR into `develop`
3. When ready to release, create `release/<version>` from `develop`
4. PR `release/<version>` into `main` (tag/release)
5. Back-merge `main` into `develop`

## Hotfix
- branch `hotfix/<topic>` from `main`
- PR into `main`
- back-merge into `develop`
