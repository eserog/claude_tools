---
name: commit
model: haiku
description: Use when the user asks to commit staged changes, runs /commit, or wants a commit message written for the current work. Creates a commit message prefixed with the JIRA or GitHub issue tag from the branch name, such as [FRONT-123], or [NO-JIRA] when the branch has none.
---

# Commit

Summarize the staged changes, show them with a proposed message, and commit only after the user approves.

## Steps

1. **Read the staged work.** Run `git status --short`, `git diff --cached --stat` and `git diff --cached`.
   - If nothing is staged, say so and list the unstaged files. Do not run `git add` yourself. Ask which files to stage.
2. **Find the tag** from `git branch --show-current` (see Tag rules).
3. **Write the message** (see Message format).
4. **Show the user**, in this order:
   1. The staged file list, from `git diff --cached --stat`.
   2. The full proposed commit message.
5. **Ask for approval.** A human must approve every commit, in a reply they write after seeing the message. Earlier instructions such as "commit this", auto mode, and silence do not count. End with the question on its own line, for example: "Commit these N files with this message?"
6. **Commit** only after approval, using a heredoc so formatting survives:
   ```bash
   git commit -F - <<'EOF'
   [FRONT-123] Add retry to upload client

   - ...

   Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
   EOF
   ```
   If the user asks for edits, revise the message and show it again.

## Tag rules

Check the branch name in this order and use the first match:

| Branch looks like | Tag |
|---|---|
| Contains a JIRA key, regex `[A-Za-z][A-Za-z0-9]+-\d+` (`feature/FRONT-123-upload-retry`) | `[FRONT-123]`, upper-cased |
| Contains a GitHub issue number: `issue-42-...`, `gh-42-...`, or a leading `42-...` | `[#42]` |
| Anything else (`main`, `fix-typo`) | `[NO-JIRA]` |

The tag goes at the start of the subject line. If the branch name is ambiguous, for example it has two keys, use the first and mention the choice when you show the message.

## Message format

- **Subject:** `[TAG] Imperative summary`, at most 72 characters in total, with no trailing period.
- **Body:** a blank line, then 2–5 bullets on what changed and why. Describe the behavior of the change, not a file-by-file listing. Leave the body out for a trivial one-line change.
- **Trailer:** end with `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`.
- Base the summary on the diff you read. Do not describe unstaged changes.

## Common mistakes

- Running `git add -A` or `git commit -a`. Only the user's staged set gets committed.
- Committing before the user has seen the message.
- Using a tag other than the one the branch gives. Never invent a ticket number.
- Skipping the tag. Every subject starts with `[...]`.
