# Guidelines

## External services

* When interacting with GitHub, use the `gh` CLI tool.
* When using Codex, always use GPT 5.4 with reasoning high.

## Editing Code

When editing code, make sure you have a usable validation loop for your own changes setup.
This includes making sure the project still compiles, unit tests succeed, and the appropriate integration tests and end-to-end tests are passing.

## PR Reviews

When performing PR reviews, take also all comments, reviews and inline comments already present on the PR into account.
Give feedback, whether to confirm or reject them.

## Git

When comitting changes, make sure you add Claude as a co-author in the commit message, so GitHub can attribute the commit to Claude.
Don't add me (Kevin Wittek) as an additional co-author, since I'm already the main author of the commit.

## Pull Requests

When creating pull requests, omit the "Test plan" section, unless you have specific manual instructions that a reviewer can follow (or use through an agent). Don't have a checklist here.
When making changes to a PR, make sure the PR description is up to date and reflects the current state of the PR and also changes made.
Always ask the user whether to answers to PR comments first.
Whenever messages or comments on a PR are authored and submitted by you, make sure you explicitly state it as "Authored and posted by Claude".
After making changes to a PR, always update the PR title and description to reflect the current state before moving on.

## CI Debugging

When debugging CI issues, minimize the feedback loop — create standalone lightweight workflows rather than running full build pipelines. Skip unnecessary dependencies (builds, tests) when only diagnostics are needed.
