---
description: Save a summary of the current work, or a decision made in it, as a page in a Weavenest project
argument-hint: [project name] [optional topic]
---

Save what this session produced as a page in the builder's Weavenest project.
Follow the `weavenest` skill throughout.

Arguments: $ARGUMENTS

1. Work out what to record. Read back through this conversation and pick the
   decisions, the reasons for them, the changes made and anything left open. If
   the builder named a topic in the arguments, record that topic only. If you
   cannot tell what matters, ask one question rather than guessing.
2. Find the project. Call `list_projects` and match the name in the arguments.
   If there is no name, or two projects fit, ask which one.
3. Find the folder. Call `list_folder_tree` for the project. Use an existing
   `Decisions` folder if there is one, otherwise the folder that fits best. If
   none fits, propose a new folder name and parent.
4. Check for an existing page on the same topic with `search_pages`. If one
   exists, say so and offer to link to it or to update it instead.
5. Draft the page in markdown: a `#` heading matching the page name, the ISO
   date, then `## Context`, `## Decision` (or `## Summary` for work that was not
   a decision), `## Consequences` and `## Open questions`. Link to files, pull
   requests or commits by path or reference. Leave out secrets, tokens and
   anything the builder would not want synced to a git provider.
6. Show the builder the destination (project, folder, page name) and the full
   draft, and ask for approval. Do not write anything until they say yes. Apply
   any edits they ask for and show the result again.
7. On approval, call `create_folder` first if a new folder was agreed, then
   `create_page`. Confirm with the page name and its folder, and what the page
   links to.

Never call a delete tool from this command. Never overwrite an existing page
here; if the builder wants an existing page changed, show the full before and
after and get approval for that specific change first.
