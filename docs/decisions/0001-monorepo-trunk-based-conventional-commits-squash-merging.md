# Monorepo, Trunk-Based Development, Conventional Commits, and Squash Merging

Date: 2026-12-16 - Status: Accepted

## Context

The project consists of many parts - backend, frontend and a database layer. They may live in separate repositories or be combined into a single monorepo. We're going to work in vertical slices, meaning each feature will touch all relevant layers and be developed in a cohesive manner.
There are numerous ways to structure Git workflows for such projects, including feature branching, Git Flow, and trunk-based development.
Commit messages are generally free-form, but adopting a conventional commit style can improve readability and automation.
Merging strategies can vary depending on the workflow chosen, and it's important to have a consistent approach to avoid conflicts and maintain a clean history.
It's important to remember that I am a lone developer on this project and the Git workflow should be simple and efficient, minimizing overhead while maintaining a clear history.

## Decision

- The project will be structured as a monorepo.
- Trunk-based development will be used for managing branches and integrating changes. The trunk is named `main` and feature branches follow `lesson/NN-slug`, corresponding to the lesson number and a descriptive slug. Branch protection should prevent direct pushes to `main`.
- Feature branches are integrated through squash-merged pull requests. The PR title must follow [Conventional Commits](https://www.conventionalcommits.org/) and must be used as the squash commit title on `main`. Individual branch commits do not need to follow that format because they do not survive the squash.
- The author checks the PR title and the squash commit title at merge time; automated title enforcement is not yet configured. Branch protection and squash-only merging are repository settings to configure or verify, not guarantees provided by this document.

## Consequences

+ Feature development will be organized in vertical slices, ensuring that each feature is developed cohesively across all layers.
+ The Git workflow will be simple and efficient, minimizing overhead while maintaining a clear history.
+ Squash commits on `main` will have Conventional Commit titles when the manual merge checks are followed.
- A shared CI pipeline may need to run both Java and Node.js toolchains for changes to either layer, increasing CI time and maintenance; path-based checks could reduce that cost.
- Squash merging may obscure the individual commits within a feature branch, making it harder to trace the development history of specific changes.
- Trunk-based development requires frequent integration, which may be challenging if features are large or complex.

## Alternatives

- Using separate repositories for each layer was considered, but it would increase the overhead of managing multiple repositories and coordinating changes across them. Reconsider a split if the backend and frontend develop independent release cycles or ownership and cross-layer changes become uncommon enough that shared CI and access management cost more than coordination between repositories.
- Git Flow was considered as an alternative branching strategy, but it introduces more complexity and overhead compared to trunk-based development, which is more suitable for a lone developer working on vertical slices.
- Not using conventional commits was considered, but it would reduce the readability and automation benefits for the commit history.
- Merge commits were considered as an alternative to squash merging, but they can clutter the commit history and make it harder to follow the development of individual features.
- Rebase was considered as an alternative to squash merging, but it only pays off if every commit is clean, which may not always be the case
