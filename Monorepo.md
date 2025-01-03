## Nx

We use [`Nx`](https://nx.dev/) as our monorepo tool. A monorepo is a single git repository containing multiple applications and libraries, along with their associated tooling. 

### Project Configuration (project.json) & Target

This file defines metadata of a project and some configuration like targets. Targets are executable tasks defined for each project. They can be a script you want to run. For example, you can create a target `typecheck` and set the script `tsc --noEmit` under project `project-1`. And then you can run `nx typecheck project-1` under the root directory of the monorepo to run this script.

Learn more: 
- https://nx.dev/reference/project-configuration.
- https://nx.dev/features/run-tasks

### Root `tsconfig.base.json`

This is the base typescript config file and other nested typescript config will extend from this. You can define absolute import path here so you can import objects from other packages easier.

### Module Boundaries and Import Rules

Nx provides powerful tools to enforce module boundaries through the enforce-module-boundaries ESLint rule (see `.eslintrc.json`). This helps maintain clean architecture by enforcing import rules.

Learn more: https://nx.dev/features/enforce-module-boundaries