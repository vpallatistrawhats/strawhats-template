# Straw Hats Project Template

This repository is a template for V2 + Straw Hats crew projects.

## Branching (Git Flow-ish)
- `main`: production-ready
- `develop`: integration branch
- `feature/<name>`: feature work (PR → develop)
- `release/<version>`: stabilization (PR → main + back-merge to develop)
- `hotfix/<name>`: urgent fixes (PR → main + back-merge to develop)

## PR rules
- PRs required into `main` and `develop`
- Use squash merge (recommended) or merge-commit; avoid direct pushes

## Local dev
- Copy `.env.example` to `.env` (never commit `.env`)
