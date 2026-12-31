---
name: commit
model: haiku
description: Use when the user asks to commit their work, runs /commit, or wants a commit message written for the current work. Gathers staged, unstaged and untracked changes, then stages and commits them after approval with a message prefixed by the JIRA or GitHub issue tag from the branch name, such as [FRONT-123], or [NO-JIRA] when the branch has none.
---

# Commit

Gather all work done so far, show what would be staged plus a proposed message, and stage and commit only after the user approves.

## Steps

1. **Read all changes.** Run:
   - `git status --short`
   - `git diff --cached` for what is already staged
   - `git diff` for unstaged changes to tracked files
   - For each untracked file, read its contents. Skip binary and very large files and list them by name only.

   Ignored files are never included.
2. **Pick the files to commit:** everything already staged, plus all unstaged and untracked changes, except the following. List any exceptions to the user under "Left out".
   - Files that look like secrets (`.env`, keys, credentials) or contain a secret. Stop and tell the user if you find one.
   - Generated or scratch files such as build output, logs and temp files.
3. **Find the tag** from `git branch --show-current` (see Tag rules).
4. **Write the message** (see Message format), covering every file you picked.
5. **Show the user**, in this order:
   1. The files to be committed, each marked staged, modified or new, with `git diff --stat` style line counts.
   2. "Left out", if any, with the reason for each.
   3. The full proposed commit message.
6. **Ask for approval.** A human must approve every commit, in a reply they write after seeing the files and the message. Earlier instructions such as "commit this", auto mode, and silence do not count. End with the question on its own line, for example: "Stage and commit these N files with this message?"
7. **Stage and commit** only after approval. Stage the approved files by name, then commit with a heredoc so formatting survives:
   ```bash
   git add -- path/one path/two
   git commit -F - <<'EOF'
   [FRONT-123] Add retry to upload client

   - ...

   Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>
   EOF
   ```
   If the user changes the file list or asks for message edits, revise and show it again. Do not stage anything before approval.

If there are no staged, unstaged or untracked changes, say so and stop.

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
- Base the summary on the diffs and file contents you read.

## Common mistakes

- Running `git add -A`, `git add .` or `git commit -a`. Stage the approved files by name.
- Staging or committing before the user has seen the file list and message.
- Including a file that holds a secret. This repo may be public.
- Using a tag other than the one the branch gives. Never invent a ticket number.
- Skipping the tag. Every subject starts with `[...]`.
