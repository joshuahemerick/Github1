# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Repository Overview

- **Repository**: Github1
- **Owner**: joshuahemerick
- **Status**: New project — recently initialized with no existing source code or configuration

## Project Structure

This repository is currently empty and awaiting initial development. As the project evolves, this section should be updated to reflect the directory layout and architecture.

## Development Workflow

### Git Conventions

- **Default branch**: `main` (to be established with the first commit)
- Write clear, descriptive commit messages that explain *why* a change was made
- Use feature branches for development (e.g., `claude/feature-name-<id>`)
- Keep commits focused — one logical change per commit

### Getting Started

Since this is a new repository, the first steps are:

1. Establish the project structure and tooling
2. Add a README.md describing the project's purpose
3. Configure build tools, linters, and formatters as appropriate
4. Set up a test framework

## Conventions for AI Assistants

### General Guidelines

- Read existing code before proposing changes — understand context first
- Keep changes minimal and focused on what was requested
- Do not add unnecessary abstractions, comments, or features beyond what is asked
- Avoid introducing security vulnerabilities (XSS, injection, etc.)
- Prefer editing existing files over creating new ones

### Code Quality

- Follow whatever linting and formatting configuration is added to the project
- Write tests for new functionality when a test framework is in place
- Do not leave dead code, commented-out blocks, or TODO comments unless explicitly requested

### When Unsure

- Ask clarifying questions rather than making assumptions
- If requirements are ambiguous, state your interpretation before proceeding
- Check for existing patterns in the codebase before inventing new ones

## Updating This File

This CLAUDE.md should be kept in sync with the project as it evolves. Update it when:

- The tech stack or tooling changes
- New development workflows are established
- Important architectural decisions are made
- Build, test, or deployment processes are added
