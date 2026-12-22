# Agent guidance

## Project

Three Korean writing skills for Hermes Agent under `skills/`, ported from third-party projects. Start with [README.md](README.md).

Project documents are written in Korean.

## Build and test

There is no build or automated test suite. Verify a change by running the affected skill.

## Workflow

- Branch from the default branch (`<type>/<topic>`), keep it short-lived, one concern per pull request.
- Changes land through a pull request. Keep it a draft until review is finished; delete the branch after merge.

## Rules

- Keep upstream style rules and taxonomies as they are; adapt only paths, tool calls and subagent execution.
- Keep each skill's license, NOTICE and `PORTED-FROM` information.
