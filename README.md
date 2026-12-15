# DevOps Git Workflow

A version-controlled project that documents my DevOps internship tasks and shows a clean Git workflow: branches, pull requests, tags and a `.gitignore`.

## Branching strategy

    main                  stable, released versions (tagged)
     +- dev               where finished work is collected
         +- feature/...   one branch per new piece of work

Work always moves **feature -> dev -> main** through a pull request. Nobody commits straight to `main`.

## Workflow I followed

1. Created the repo, added `README.md` and `.gitignore`, and pushed to `main`.
2. Created the `dev` branch from `main`.
3. Created `feature/task-docs` from `dev` and added one document per commit.
4. Opened pull request #1 (`feature/task-docs` -> `dev`) and merged it.
5. Opened pull request #2 (`dev` -> `main`) and merged it.
6. Tagged the release as `v1.0.0`.
7. Repeated the cycle with `feature/readme-and-screenshots` for this README.

## Commit messages

Short messages with a type prefix:

- `docs:` documentation changes
- `feat:` a new feature
- `fix:` a bug fix
- `chore:` maintenance

## Tags

Annotated tags mark release versions:

    git tag -a v1.0.0 -m "First release: documentation for Tasks 1 to 3"
    git push origin v1.0.0

## .gitignore

Keeps files out of Git that should not be shared: dependencies (`node_modules/`), Terraform state and plugins, secrets (`.env`, `*.pem`) and editor files.

## Task documentation

- [Task 1: GitHub Actions CI/CD](docs/task-1-github-actions.md)
- [Task 2: Jenkins pipeline](docs/task-2-jenkins.md)
- [Task 3: Terraform with Docker](docs/task-3-terraform.md)

## Screenshots

Branches and commit history before merging

![Git graph](screenshots/01-git-graph.png)

Pull request 1: feature to dev

![PR 1](screenshots/02-pr-feature-to-dev.png)

Pull request 2: dev to main

![PR 2](screenshots/03-pr-dev-to-main.png)

Branches

![Branches](screenshots/04-branches.png)

Tags

![Tags](screenshots/05-tags.png)

History after the merges

![Merged graph](screenshots/06-git-graph-merged.png)
