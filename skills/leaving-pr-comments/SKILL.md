---
name: leaving-pr-comments
description: Use whenever leaving comments on GitHub.
---

# Leaving PR Comments

Prefix every agent-authored comment left on the user's behalf with this GitHub
note callout:

```md
> [!NOTE]
> 🤖 **<model> speaking on behalf of <user>**

Actual comment starts here.
```

Use the human-readable name of the model that wrote the comment, as reported by
the harness, runtime info, or model catalog, and the user's name or GitHub
login. Treat models reported by the harness as public by default; do not omit or
replace a known model name because it is newer than your training cutoff or
unfamiliar.

Use the harness name alone only when the harness does not expose a model name.
Do not guess or substitute another model's name.

Before posting, check the entire comment, including quoted text and
attachments, for secrets and private details.

Keep the attribution inside the note and the actual reply outside it. The
context line must start with the robot emoji. Do not add a horizontal rule,
Setext underline, heading, signature footer, or a second attribution.

Apply this format to top-level PR comments, inline review comments, replies to
bots or reviewers, and written explanations used before resolving or
dismissing feedback. Do not add it to PR descriptions, commit messages, bare bot
commands such as `@coderabbitai review`, or text the user explicitly asked to
post verbatim without attribution.

## On someone else's PR

Before commenting, compare the PR author with the logged-in user
(`gh pr view <pr> --json author` and `gh api user --jq .login`). If someone else
wrote the PR, open the body with one or two sentences of positive credit for the
implementation, then get into the details:

```md
> [!NOTE]
> 🤖 **<model> speaking on behalf of <user>**

Batching the thumbnail requests is a clean way to cut the load time, and the
empty-album test covers the case I'd worry about.

One thing to fix before merge: ...
```

- Read the diff first and credit something specific that the PR really does
  well. Generic praise ("great work!") doesn't count.
- Don't let the credit soften or hide a blocking problem. State it plainly right
  after.
- For a review with several inline comments, put the credit in the review body
  once. Give a standalone inline comment its own short credit. Follow-up replies
  in a thread don't need to repeat it.

Skip this on the user's own PRs.

## Style

Write the comment itself in a direct style:

- Lead with the conclusion (after the credit, on someone else's PR).
- Cite the relevant code, behavior, check, or reproduction.
- Keep it concise and avoid filler, canned thanks, or status narration.
- Distinguish verified facts from judgment.

Preview the final Markdown before posting so quoting and blank lines render as
shown. After posting, verify that GitHub returned the comment or review URL.
Resolve a review thread only after its response was posted successfully.
