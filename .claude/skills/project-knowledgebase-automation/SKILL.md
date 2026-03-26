---
name: project-knowledgebase-automation
description: Analyze existing Java, Node.js, or Python source trees and turn them into structured project knowledge bases with Markdown documentation, Mermaid architecture/class/sequence/ER diagrams, startup and environment guidance, TODO debt markers, and optionally a VitePress preview/editor scaffold with a local Node.js save API. Use when a user wants to document, refactor, onboard to, or reverse-engineer a Spring Boot/JPA, MyBatis, Express, NestJS, FastAPI, PyTorch, evaluation, or similar codebase from source.
---

# Project Knowledgebase Automation

## Overview

Turn an existing Java, Node.js, or Python codebase into a modular knowledge base. Extract structure from source, write layered documentation, draw Mermaid diagrams, call out technical debt with explicit TODO markers, and optionally scaffold a VitePress preview plus local edit-save API.

When the repository does not match the originally expected stack, adapt the workflow to the real codebase instead of forcing Java or Node terminology onto it. For Python ML / robotics / research repositories, prefer decompositions such as:

- Config -> Data conversion / dataset layer -> Model -> Training -> Evaluation / Deployment -> Tools
- CLI / service entrypoints -> runtime contracts -> artifacts / checkpoints -> surrounding scripts

If the repository already contains design notes, README subtrees, or onboarding docs, inventory them before writing. Reuse and normalize them rather than blindly duplicating them.

## Core Workflow

### 1. Index the project first

- Read the directory tree and identify the stack before writing docs.
- Detect framework signals such as Spring Boot, JPA, MyBatis, Express, NestJS, Prisma, Sequelize, TypeORM, FastAPI, Typer, PyTorch, Hugging Face, or custom research/training pipelines.
- Identify entrypoints, config files, controllers/routes/services, training scripts, evaluation scripts, dataset converters, repositories/DAO, entities/models, and external integrations.
- Inventory existing docs, diagrams, and knowledge maps. Decide whether to:
  - keep them as the canonical source and only add navigation
  - copy them into a dedicated docs workspace
  - or synthesize new docs around them
- If you create a second docs workspace from existing docs, explicitly call out the drift risk with `TODO(debt): ...`.
- Read [references/project-analysis.md](./references/project-analysis.md) when mapping framework-specific files and layers.

### 2. Extract knowledge into modular docs

- Produce a root overview plus submodule documents.
- Prefer layer-based decomposition:
  - Java: Controller -> Service -> DAO/Repository -> Entity
  - Node.js: Route/Controller -> Service -> Repository/Model
  - Python services: Router/API -> Service -> Schema/Model -> Storage/Integration
  - Python ML / robotics: Config -> Data pipeline -> Model -> Training -> Evaluation / Deployment -> Tooling
- Include startup commands, environment variables, config files, ports, external dependencies, and deployment assumptions when they are discoverable.
- Add a runtime reference page when the repo has multiple entrypoints, services, ports, or protocol surfaces.
- Add a contracts / protocol page when APIs, payloads, dataset schemas, or config objects are central to understanding the system.
- Add explicit debt markers using `TODO(debt): ...` for unclear boundaries, duplicated logic, leaky abstractions, missing tests, or risky coupling.
- Ground every statement in source when possible. If a conclusion is inferred, say so explicitly.

### 3. Generate diagrams in Markdown

- Use Mermaid in Markdown, not image placeholders, unless the user asks for image export.
- Prefer:
  - architecture diagrams for system boundaries and module interactions
  - class diagrams for domain/service/repository relationships
  - sequence diagrams for request-to-persistence flows
  - ER diagrams when database structure is inferable from entities, migrations, or schema files
- For Python research / robotics repositories, sequence diagrams and protocol / dataflow diagrams are often higher value than CRUD-style controller diagrams.
- If the repo has no formal database schema, label ER diagrams as inferred from entities, datasets, or config contracts.
- Keep diagram labels close to code names and add Chinese annotations when the user is writing Chinese docs.

### 4. Scaffold the web preview only when requested

- Use VitePress as the static documentation layer.
- Provide both preview mode and edit mode.
- Implement a local Node.js API that writes changes back to the filesystem.
- Name the save handler file `editor-api.js` unless the user asks for a different layout.
- Before promising runnable preview commands, check the local Node.js version against the chosen VitePress line and warn if the environment is too old.
- Restrict writable paths to the docs root, keep the API local-only by default, and document the security boundary.
- Prefer a dedicated docs workspace such as `docs/knowledgebase/` when the repository already has handwritten docs in another location.
- Add the related cache / build directories to `.gitignore` when appropriate.
- When building a custom VitePress theme, prefer client-side guards inside components over depending on potentially unavailable named exports such as `ClientOnly`.
- If you render Mermaid through a custom component, preserve UTF-8 correctly end-to-end. Do not decode base64 diagram source with plain `atob()` alone for Chinese text; use UTF-8-safe decoding.
- For large diagrams, provide an intentional viewing strategy: horizontal scroll at minimum, and preferably zoom/fullscreen view for complex architecture charts.
- Read [references/web-preview-stack.md](./references/web-preview-stack.md) before generating the preview/editor scaffold.

### 5. Validate the generated knowledge base and scaffolding

- Sanity-check generated or edited files:
  - syntax-check local Node.js scripts
  - confirm the docs tree and navigation resolve to real files
  - verify Mermaid blocks are present in Markdown, not image placeholders
- If the preview starts but browser-side modules fail, inspect the browser console and theme component imports instead of assuming the build is correct.
- If Mermaid text appears garbled or clipped, treat it as an encoding or CSS isolation problem first, not a content-generation problem.
- If dependencies are missing or the runtime version is insufficient, say so explicitly instead of claiming the preview was fully verified.
- Record important environmental constraints, such as required Node version or unverified `npm install`, in the generated docs or closeout.
- If the user's runtime output disagrees with your environment, explicitly ask them to run `node -v` in the same terminal used to launch the preview. Do not assume the tool environment and user shell are identical.

### 6. Close each major section with a targeted follow-up

- After generating a meaningful chunk of documentation, ask whether a specific complex business class or module needs deeper analysis.
- Keep the follow-up narrow and concrete.
- Do not block obvious work by asking too early.

## Output Standard

- Keep documentation modular and navigable.
- Prefer repository-local paths and concrete filenames.
- Include commands, parameters, ports, env vars, and data flow where available.
- Use Markdown headings, tables, and Mermaid diagrams directly in the generated docs.
- Mark technical debt with `TODO(debt): ...`.
- Reuse existing docs when possible and explicitly state whether the generated site is authoritative or a synced working copy.
- For inferred architecture sections, label the inference and cite the code files that support it.

## Reference Files

- Read [references/project-analysis.md](./references/project-analysis.md) when classifying layers, framework signals, and recommended output shapes.
- Read [references/web-preview-stack.md](./references/web-preview-stack.md) only when the user asks for a VitePress preview/editing scaffold.
