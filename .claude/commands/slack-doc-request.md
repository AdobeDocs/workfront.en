---
name: slack-doc-request
description: Handle a documentation request that comes in as any Slack thread or message - summarize the thread, then (if the user wants) update the relevant help articles on a writer-named branch, and create an issue in the documentation requests Workfront project assigned to the writer who ran this. Use when the user shares a Slack link or pasted thread and says something like "make an issue for this" or "update the docs and create an issue".
---

# Slack Documentation Request

This is a command (`.claude/commands/slack-doc-request.md`), not a skill. When the user points to it, read this file and follow it directly.

Handles a documentation request from any Slack thread or message (not just a fixed request template). Summarize the request, optionally update the docs, then create a tracking issue in Workfront.

This command does not create release notes, and it does not create a task on a custom form. It creates a plain issue with a summary and the Slack link in the description.

## Step 1: Identify the writer

The writers are **Courtney**, **Alina**, **Lisa**, and **Becky**. Work out who is running this command; don't assume.

1. Call `insights_get_current_user` and match the returned name to one of the four writers. Use the writer's first name from here on.
2. If that is ambiguous or fails, check the Slack user (the logged-in Slack user's profile) as a cross-check.
3. If the user still can't be matched to one of the four, ask who is running this. Don't guess.

Keep the writer's first name (`{Writer}`) and Workfront user ID. They are used for:

* the branch name (Step 4)
* the `CHECK ME` flag text (Step 5)
* the issue assignee (Step 6)

## Step 2: Get the request details

If given a Slack link, parse the `channel_id` and `message_ts` out of the URL and fetch the thread (`slack_read_thread`, or `slack_get_thread_replies` if that is the connected tool - try both if one fails). Keep the thread's permalink - it goes in the issue description.

Slack connections in this environment are flaky. If a fetch fails:

* Retry once.
* If it still fails, tell the user plainly that the fetch failed and ask them to paste the thread content directly. Don't guess at the content, and don't silently give up.

Because the thread has no fixed template, read the whole thread (including replies) and write a short summary:

* **What is being requested** - the feature, change, or problem, in one or two sentences.
* **Key details** - exact UI labels, field names, steps, behavior, and any specific points the requester wants covered. Include only what the thread actually says.
* **Timing** - any release or due date mentioned. If none, say none was given.
* **Open questions** - anything unclear or conflicting in the thread.

If the thread links to a Confluence wiki spec, fetch it (`get_wiki_content`) before writing anything, and prefer it over the Slack text for technical details. If the wiki connector is unavailable (401), say so and continue from the Slack content. Don't invent details to fill the gap.

Show the user the summary before continuing, in a few lines, so they can correct it.

## Step 3: Ask what the user wants

Ask the user which they want. Use the question tool if it is available:

* **Documentation changes plus an issue** - update the help articles on a new branch, then create the issue.
* **Just the issue** - don't touch the repo. Skip to Step 6.

Don't assume. Ask every time, even when the thread sounds like it needs doc updates.

If they choose documentation changes, ask a second question about how they want to review the edits:

* **Approve each change** - show the proposed old and new text for each file and wait for approval before editing.
* **Make the changes and add CHECK ME comments** - make the edits directly, and add a `CHECK ME` comment (see Step 5) wherever something needs the writer's review or confirmation.

Remember the answer and use it in Step 5.

## Step 4: Create a branch (documentation changes only)

Before touching any files, create a new git branch and check it out. Branch off the current default branch (`main`), not whatever branch happens to be checked out.

If the user has already created and named a branch, use it instead.

Name the branch `{writer}-{short-kebab-case-description}`, where `{writer}` is the lowercase first name from Step 1 and the description is derived from the request (for example `courtney-share-automations`, `alina-webhook-update`). Keep it short - a few words.

If the working tree isn't clean with uncommitted changes from unrelated work, stop and tell the user rather than branching over it. On Windows, line-ending differences can make nearly every file look modified, so check with `git diff --ignore-cr-at-eol --stat` before deciding the tree is unclean.

This command never commits, pushes, or opens a pull request. The user reviews and does all of that.

## Step 5: Update the documentation (documentation changes only)

Follow this repo's standing rules (`CLAUDE.md` / `AGENTS.md`):

* **Find candidate articles first.** Search `help/` for existing articles the content might fit and show a short ranked list with a one-line reason each. Ask the user where it belongs before drafting. Only suggest a new article if none fit.
* **Review mode.** Use the answer from Step 3:
  * **Approve each change:** For every help `.md` file, show the old and new text and what you plan to change, then wait for explicit approval before editing.
  * **Make the changes and add CHECK ME comments:** The user has waived propose-before-edit for this run. Make the edits directly, one article at a time, and add a `CHECK ME` comment (format below) next to anything that needs the writer's review: unconfirmed details, judgment calls on wording or placement, and anything you inferred rather than read in the source. Then summarize each change in your reply so the user can review the diff.
* Apply the repo's writing-quality standards to everything you write, and match the surrounding article's structure, heading levels, and terminology.

Additional rules for this command:

* Do not invent technical details (exact field names, permission scopes, steps) that aren't in the Slack thread or linked spec. If something is unconfirmed, flag it with an HTML comment that uses the **running writer's name in capitals**: `<!-- COURTNEY CHECK ME: confirm the exact permission scope before publishing -->`, `<!-- ALINA CHECK ME: ... -->`, `<!-- LISA CHECK ME: ... -->`, `<!-- BECKY CHECK ME: ... -->`. Never use another writer's name, and never use a visible callout. It must not render on the published page.
* **Flags and tables:** HTML comments don't work inside a table. If a flag would belong in a table row or cell, put the comment on its own line immediately **after the table** and name the row or cell it refers to, for example `<!-- BECKY CHECK ME: "Scopes" row - confirm the default value -->`.
* For a brand-new article file, follow this repo's conventions: no fabricated `exl-id`/`TQID` in frontmatter, and convert the file to CRLF/no-BOM after creating it (the `Write` tool defaults to LF).
* Wire any new page into every navigation file that applies, not just one: the product area's master `TOC.md` (this drives the published nav) and any in-content index or landing page that links to articles of this kind. Confirm the entry sits at the same nesting level as its closest sibling articles in each.
* Existing articles use CRLF line endings. The `Edit` tool can fail on multi-line matches in CRLF files, so make multi-line changes with a script that reads and writes bytes and converts `\n` to `\r\n`, then confirm with `git diff --ignore-cr-at-eol --stat` that only the intended lines changed.
* If the user shares a screenshot, use it to confirm exact labels and resolve open `CHECK ME` flags. It is reference material only and doesn't go into the article unless the user says so.
* Leave all changes uncommitted. Never run `git commit` or `git add`, even if asked mid-task to "finish up".

## Step 6: Create the Workfront issue

Project: `https://experience.adobe.com/#/@adobeinternalworkfront/so:hub-Hub/workfront/project/556dcacc004cf72bceea638467cdc2e0/tasks`, ID `556dcacc004cf72bceea638467cdc2e0`. Confirm it resolves (for example with `insights_summarize_object` or `insights_find_workfront_data`) before creating the issue. If it doesn't, stop and tell the user.

Create an **issue** (objectType `issue`), not a task. Before the create call, call `read_workflow_docs` with `workfront://tools/create-any-object` and `workfront://knowledge/issue/create`.

| Field | Value |
|---|---|
| `name` | `{Writer} - {short request title}` |
| `projectID` | `556dcacc004cf72bceea638467cdc2e0` |
| `assignedToID` | the writer's user ID from Step 1 (the person who ran this command) |
| `description` | see below |

There is no Product Documentation custom form, so don't set `categoryID`, preview dates, constraints, release notes, or any `DE:` fields. Don't set a parent.

The `description` holds:

1. The summary from Step 2 (what is requested, key details, timing, open questions).
2. A link to the Slack thread.
3. Only if doc changes were made: the branch name, and the repo-relative path of every article created or changed (one per line, with `(new)` after new articles and TOC or index files included). Say plainly that the changes are uncommitted.

Keep the description under 4000 characters. If the summary is too long, shorten it and say in the description that the full request is in the Slack thread.

## Step 7: Confirm back to the user

Report plainly:

* Who you identified as the writer, and how (Workfront user, Slack cross-check, or the user told you).
* The issue name, URL, and the fields you set, including the assignee.
* If doc changes were made: the branch name, which files you changed and what you added, and that nothing is committed, pushed, or opened as a pull request.
* If only the issue was requested: that no branch or doc changes were made.
* Anything you weren't fully confident about - Slack or the wiki unreachable, ambiguous target article, unclear writer match, or any detail that was flagged instead of guessed.
