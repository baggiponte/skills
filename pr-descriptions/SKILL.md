---
name: pr-descriptions
description: Write or revise pull request and merge request bodies as a review guide that shows the change before and after, ranks the files to review with show-me views, and flags actions outside the code as callouts.
---

# PR descriptions

A PR description is a **review guide, not an activity log**. It has three jobs, in this order:

1. **Show the change**, so the reviewer can tell at a glance whether the PR reached its goal.
2. **Guide the review**, so the reviewer knows which files to open first and which to skip.
3. **Surface actions outside the code**, so nothing the reviewer must do by hand gets lost.

Read the actual change and its originating request before drafting. When the PR closes a GitHub issue, list the issue's artifacts (`gh issue artifact list <issue> --json number,name,type,url`) and read the ones that explain its intent. Link the final plan or research the change implements, never intermediate drafts, rather than restating it.

## Layout

```markdown
<One or two sentences: what the PR does and why.>

## Before and after

| before | after |
| --- | --- |
| ![](./before.png) | ![](./after.png) |

> [!IMPORTANT]
> **Before merging:** <one-line action>.

## What to review, in this order

<show-me view>

1. [`path/to/core.ts`](link): <what changed and why it matters>.
2. [`path/to/wiring.ts`](link): <…>.
3. Glance at: <files>.
4. Skip: <generated files, lockfiles, moves, assets>.
```

Scale it to the change: a small PR can be one sentence and one before/after snippet. Keep fields a repository template requires; drop headings that would carry nothing.

## 1. Show the change

Open with the before/after, right under the one- or two-sentence intent. A reviewer should be able to decide from this section alone whether the PR did what it set out to do.

Pick the lightest form that makes the change obvious:

- **UI:** screenshots in a before/after table, with dark mode and mobile when the change touches them.
- **Interaction or flow:** a short video of the new behavior.
- **Non-visual behavior:** a before/after code snippet, command output, or sample input and output.
- **Refactor with no visible change:** the before/after shape as a `show-me` diff view (file tree, call tree, component tree), plus one line saying behavior is unchanged.

Keep inputs, data and framing identical on both sides, and label what each item shows. Put secondary views in a collapsed `<details>` block so the main comparison stays above the fold. Capture the real behavior, never a mock-up of it.

On GitHub, upload media with `--attach` on `gh pr create`, `gh pr edit` or `gh pr comment` (gh 2.99 or later), never by committing it to the branch. Reference each file by its local path in the body, then pass it as `--attach ./after.png` (alt text after `#` applies only to files the body does not reference): gh uploads it to GitHub's attachment storage and rewrites the path in place; attached files the body does not reference are appended at the end. Limits: 50 files per command, 10 MiB per image, video (mp4, mov, webm) renders as a player with a plan-dependent size cap. Uploads are permanent, so attach only final media. It needs write access, does not work on GitHub Enterprise Server, and fails from Claude Code cloud sessions, whose GitHub proxy rejects binary uploads; there, hand the files to the user instead. On a partial failure gh keeps the successful uploads and exits non-zero, so check the exit code and re-read the body. After publishing, confirm reviewers can view the media, including in private repositories.

When the evidence is too large for the body, such as an interactive HTML demo or a comparison page, link it right below the before/after. When the PR closes a GitHub issue, attach it to the issue as an artifact (`gh issue artifact create <issue> demo.html --name '…'`) and link its URL.

## 2. Guide the review

Rank the changed files by how much they matter to the reviewer's decision, not by path or by commit order:

1. Files where the new behavior or the key decision lives.
2. Files that wire it in (config, routing, entry points).
3. "Glance at": small supporting edits, docs, styles.
4. "Skip": generated files, lockfiles, pure moves and renames, deletions, assets.

Give each ranked file a link to it on the PR branch and one line on what changed and why it matters. Name risks, compatibility consequences and non-obvious trade-offs on the line of the file where they live, not in a separate section.

Above the list, add a view from humanlayer's `show-me` skill when the shape of the change is not obvious from the list alone. Pick the smallest one that makes the point, usually one, rarely two:

- a `diff` file tree with ★ on the files that matter, for new or moved files;
- a Mermaid flowchart or sequence diagram, for how data or control moves through the change;
- a `diff` call tree, component tree or pseudocode, for a change inside existing logic.

Use only `show-me`'s views, rendered as Markdown in the body: do not write or open HTML files because of it. A concept too dense for Markdown goes in a linked explainer page.

## 3. Surface actions outside the code

Every step someone must take outside the diff, such as changing a setting, creating an account, adding a secret, deploying or detaching a service, running a migration, or archiving a repository, gets its own GitHub callout of one line: when, then the action.

```markdown
> [!IMPORTANT]
> **Before merging:** change the Cloudflare build command to `pnpm build`.

> [!NOTE]
> **Later:** archive `owner/old-repo` once this is deployed.
```

Use `[!IMPORTANT]` for steps that block merging or deploying, `[!WARNING]` for breaking or irreversible consequences, and `[!NOTE]` for follow-ups that can wait. Put them right below the before/after, so they are seen before the review starts. Keep each to a reminder with a clear call to action, linking the settings page or docs when that saves a search; never explain the reasoning inside a callout. Without such actions, add no callouts, and never use them to highlight code.

## Earn confidence claims

Report testing only when it exercises the changed behavior or a consequential invariant: state the scenario and the observed result, with the limits of what it establishes. Distinguish executed checks from proposed ones, and state verification gaps that affect confidence.

Never list lint, format, typecheck or test-suite runs, nor another model's approval: they are not evidence the change works. For a skill or prompt, effectiveness means observing its behavior on realistic tasks, not checking its packaging. Omit a testing section rather than fill it with ceremonial checks.

Do not add a "designs considered" or alternatives section. When the reasoning behind a choice matters to the review, give it one line next to the file it concerns, or link an explainer.

## Prune before publishing

Apply this filter to every sentence:

> Does this sentence help the reviewer see the change, find what to review, or act outside the code? If not, delete it.

## Assign the PR

When opening a PR or MR, assign it to the authenticated user unless the user requests another assignee. On GitHub, use `--assignee @me`; elsewhere, resolve the current account through the platform's CLI or API. Verify the assignee on the created PR or MR. If account resolution or assignment fails, report it rather than guessing or silently leaving it unassigned.
