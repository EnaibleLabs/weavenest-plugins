---
description: Add today's changes to a Weavenest project's changelog page
argument-hint: [project name] [optional range, for example "since yesterday"]
---

Append an entry for today's changes to the project's changelog page in
Weavenest. Follow the `weavenest` skill throughout.

Arguments: $ARGUMENTS

1. Work out what changed. In a git repository, run `git log` and `git diff
   --stat` for the range in the arguments (default: commits since the last
   changelog entry date, or the last 24 hours if there is none). Otherwise use
   this conversation. Group the changes by what matters to someone returning to
   the project: shipped, fixed, changed, removed. Skip noise such as formatting
   and merge commits.
2. Find the project with `list_projects`, matching the name in the arguments.
   Ask if it is missing or ambiguous.
3. Find the changelog page. Call `list_folder_tree` and `search_pages` for
   `Changelog`. If no page exists, propose creating a `Changelog` page (and a
   `Changelog` folder if the project has no fitting folder), and show the first
   draft.
4. Read the whole existing page with `get_page`, in chunks with `offset` and
   `limit` if it is long. Do not work from a partial read.
5. Draft the new entry in the page's own style. By default: a `## YYYY-MM-DD`
   heading for today's date, then bullets that say what changed and why it
   matters, each ending with the commit or pull request reference. The entry
   goes directly under the page's `#` heading, so the newest sits on top. If an
   entry for today already exists, add to it instead of making a second one.
6. Show the builder the entry and where it will sit. Ask for approval. Do not
   write until they say yes.
7. On approval, re-read the page once more, build the full new content with the
   entry inserted and everything else unchanged, and call `update_page` with
   that complete content. If the page changed since step 4, show what changed
   and ask again. Afterwards call `get_page_summary` and report the new word
   count.

Never call a delete tool from this command. Never drop or reorder existing
entries.
