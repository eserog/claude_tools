# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

This repo holds Claude skills and tools. Each skill lives in `skills/<name>/SKILL.md`. Skills are made available by symlinking the skill directory into `~/.claude/skills/`.

## Rules

- **No secrets, ever.** This repo is published to a public GitHub repository. Never add API keys, tokens, passwords, private keys, `.env` files, credentials, or any other secret to any file here, including examples, tests, comments, and docs. Use obvious placeholders such as `<YOUR_API_KEY>` instead. If a skill or tool needs a secret, have it read the secret from the environment at runtime.
- Before any commit, check the staged diff for secrets. If you find one, stop and tell the user. Do not commit it.
- Every commit needs explicit approval from the user, given after the staged files and message have been shown. Use the `/commit` skill.
