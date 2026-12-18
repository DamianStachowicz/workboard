# Workboard

## What is Workboard?

Workboard is a sample project for learning how to create a full-stack application using Spring Boot and Angular.
The project's goal is to provide a simple planning board that lets users plan their work by adding tasks and moving them between columns.

## Stack

The project plans to use the following stack:

- Java
- Spring Boot
- Angular
- PostgreSQL

The versioning decision is recorded in the [Tooling Versions ADR](docs/decisions/0002-tooling-versions.md).

## Workflow

Workboard is developed as a monorepo using trunk-based development. Feature branches follow the `lesson/NN-slug` convention and are squash merged into `main`; PR titles and squash commit titles use the Conventional Commits format.

The Git workflow is recorded in [ADR-0001: Monorepo, Trunk-Based Development, Conventional Commits, and Squash Merging](docs/decisions/0001-monorepo-trunk-based-conventional-commits-squash-merging.md).

## Planned layout

The backend and frontend workspaces have not been created yet.

```text
workboard/
├─ backend/    (Maven Wrapper; db/migration)
├─ frontend/   (Angular 22 workspace)
├─ docs/       (PROGRESS.md, decisions/ADRs)
└─ README.md, .gitignore, .editorconfig
```
