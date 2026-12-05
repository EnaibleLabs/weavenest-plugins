---
description: Search your Weavenest projects and show the best matching pages
argument-hint: <what you are looking for> [in <project name>]
---

Search the builder's Weavenest record and show the best matches. This command
only reads. Follow the `weavenest` skill throughout.

Query: $ARGUMENTS

1. If no query was given, ask what to look for.
2. Work out the scope. If the arguments name a project, find it with
   `list_projects`. Otherwise treat the search as covering every project.
3. Search two ways and merge the results:
   - `search_pages` with the key nouns from the query, once per project in
     scope (it needs `project_id`; for all projects, search the three or four
     most recently active ones and say which you covered).
   - `vector_search` with the query as written, `scope: "project"` and the
     `projectId` for one project, or `scope: "all"` across projects.
4. Rank the pages that appear in both lists first. Drop duplicates by page id.
5. For the top five, call `get_page_summary` to get the page name, folder and
   word count. Read a page in full with `get_page` only when a result is
   ambiguous, and then read the part that matters (`offset` and `limit`).
6. Reply with a short list: page name, project and folder, one line saying why
   it matches (quote the relevant phrase), and the word count. Then offer the
   next step: open one in full, summarise it, or search again with different
   words.
7. If nothing matches, say so, say what you searched, and suggest one other
   phrasing. Do not guess an answer from memory.

Do not create, update or delete anything from this command.
