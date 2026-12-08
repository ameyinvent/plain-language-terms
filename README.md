# Plain-Language Terms

A Google Docs sidebar, built with Apps Script and Gemini, that rewrites fine print in simple English.

It is a demo, not legal advice. A person must check every rewrite. Use synthetic text while testing.

## Quick start (about 10 minutes, free tier)
1. Create a blank Google Doc and paste any clause from `samples.md`.
2. Extensions > Apps Script. Copy in `Code.gs`, add an HTML file named `Sidebar`, and copy in `Sidebar.html`.
3. Project Settings: show the manifest, then copy in `appsscript.json`.
4. Get a key at https://aistudio.google.com/apikey from a project with no billing, and save it as the Script Property `GEMINI_API_KEY`.
5. Reload the Doc, open Plain Terms > Open sidebar, and allow the permissions.

On a narrow window the Plain Terms menu hides under the three dots after Help. See `examples.md` for real outputs.

## Features
- Rewrite selected text (one paragraph or list item, up to 3000 characters)
- "Needs human review" flag from the model and from rule checks (numbers, "may", cross-references)
- "Keep original" toggle to switch between source and rewrite
- Two backends: Gemini API (AI Studio key) or Vertex AI / Gemini platform (service account)

## Architecture
```mermaid
graph LR
  A[Selected text in Doc] --> B[Sidebar]
  B --> C[Apps Script]
  C -->|BACKEND=aistudio| D[Gemini API]
  C -->|BACKEND=vertex| E[Vertex AI Gemini]
  D --> F[Rule checks]
  E --> F
  F --> B
  B -->|Replace| A
```

## Setup
1. Create a Google Doc, then open Extensions > Apps Script.
2. Paste `Code.gs`. Add an HTML file named `Sidebar` and paste `Sidebar.html`.
3. In Project Settings, tick "Show appsscript.json manifest file" and paste `appsscript.json`.
4. In Project Settings > Script Properties, add `GEMINI_API_KEY`.
5. Reload the Doc and choose Plain Terms > Open sidebar. Approve the permissions.

### Switch to Vertex AI
1. Enable billing and the Vertex AI API in a Cloud project.
2. Create a service account with the Vertex AI User role and a JSON key.
3. Add Script Properties: `BACKEND` = `vertex`, `SA_KEY` = the full JSON.

Anyone who can edit the Doc can open its script and read these properties. Do not share the Doc with the key in it, and delete the key after the demo.

## Known limits
- One paragraph or list item at a time
- Formatting inside the selection may not be preserved
- Original text is stored in document properties; copies of the text elsewhere are not tracked
- If you edit a rewritten clause, the toggle will not overwrite your edit

## How it works
1. `readSelection_` takes the selected text from one paragraph.
2. `callGemini_` asks for JSON with `plain`, `needs_review` and `reasons`.
3. `ruleChecks_` compares numbers, "may" and cross-references without trusting the model.
4. `applyRewrite` replaces the text and stores the original in document properties.

## Test checklist
- [ ] Each clause in `samples.md` returns a rewrite
- [ ] Clauses 1 and 5 show "Needs human review"
- [ ] "Replace in document" changes only the selected text
- [ ] "Keep original" restores the source exactly, and unticking brings back the rewrite
- [ ] A manually edited rewrite is not overwritten
- [ ] Selecting two paragraphs shows a clear error

## If something fails
Open Apps Script > Executions and read the error. HTTP 503 means the model is busy (the script retries twice). HTTP 404 usually points to the model name (set the `MODEL` property), and HTTP 429 to the rate limit.
