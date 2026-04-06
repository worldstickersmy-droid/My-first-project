# AGENTS.md

## Repository overview

This repository is currently a minimal scaffold.

- `README.md` is the only project document.
- There is no application code, dependency manifest, test suite, CI configuration, or deployment configuration in the repo yet.
- No language, framework, or package manager has been established.

## Guidance for coding agents

### 1. Treat the current stack as undefined

Do not assume this is a JavaScript, Python, Go, Rust, or other language-specific project unless the user explicitly asks for that stack or introduces the relevant project files.

### 2. Keep initial changes small and deliberate

When adding the first real implementation to this repository:

- introduce only the files needed for the requested task
- prefer a simple, conventional project layout
- avoid adding multiple tools, frameworks, or services unless the task clearly requires them

### 3. Document any new conventions immediately

If you introduce a stack or workflow, also update the repository documentation in the same change. At minimum, document:

- what language/framework was chosen
- how to run the project
- how to test it
- any linting or formatting commands

Update `README.md` with those instructions so the repo does not remain ambiguous after the first implementation lands.

### 4. Add supporting project files when appropriate

If a new stack is introduced, add the standard supporting files for that ecosystem as needed, such as:

- a dependency manifest
- a suitable `.gitignore`
- formatter or linter config only if it will actually be used
- tests when they provide meaningful regression coverage

Do not add boilerplate files that are unused.

### 5. Validation expectations

Before finishing a change:

- run the most relevant validation for the files you changed
- prefer targeted checks over broad, noisy commands when the project is still small
- if no automated validation exists yet, mention that clearly in your summary

## Current known files

- `README.md` - placeholder project description
- `AGENTS.md` - agent instructions for this repository

## Practical default for future work

Until the repository has a defined stack, optimize for clarity:

- make the smallest change that satisfies the request
- keep structure easy to evolve
- document every new workflow when it is introduced
