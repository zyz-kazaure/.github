# Default Responsible Coding Templates

This repository provides default GitHub community health files for my repositories.

## Purpose

The goal is to make future projects follow the Responsible Coding workflow by default.

## Included defaults

- Change Request issue form
- Blank issues disabled
- Pull request template
- Repo map guide
- Responsible Coding workflow guide

## How this works

GitHub can use a special repository named `.github` as the default source for issue templates and pull request templates.

Future repositories can inherit these defaults if they do not define their own local templates.

## Important limitation

Repository-level templates override these defaults.

If a repository contains its own `.github/ISSUE_TEMPLATE` folder or `.github/PULL_REQUEST_TEMPLATE.md`, GitHub will use those local files instead of these account-level defaults.

## Responsible Coding model

- Issue = work order
- Project board = visual workflow
- Pull request = proof and review
- Repo map = where code belongs

## Key rule

No issue goes to Done unless it says what changed and what was removed.
