# Turito Unified Prototype

A clickable prototype that brings **Test Prep & College Readiness** and **Virtual AI Tutor** together under one home page. Each module keeps its own inner pages and sidebar. Students can switch modules at any time from the label beside the logo.

All data in the prototype is sample data. Buttons that would open an existing flow show a short message naming that flow.

## How to review

1. Open the deployed link, or open `deploy/index.html` in a browser.
2. Use **Explore versions** (bottom-right) to compare:

| Version | Idea |
|---|---|
| 1 (current) | Module cards on the home page, the approved design |
| 2 | Split-screen home; the panel you point at widens |
| 3 | Search-first home; type what you need and it opens the right module (⌘K on any page) |
| 4 | Module colours in the header and sidebar, plus links between modules on inner pages |

The same panel also switches the **card style** (Classic, Soft gradient, Mesh, Gradient top, Illustrated) and the **module switch style** (a "Switch to …" button, a toggle showing both modules, or a slim module rail on the far left).

Every version keeps the module switch in the header on every page, returns you to the last page you used in each module, and shows a one-time help bubble on first entry to a module.

## Folders

- `deploy/`: the files to host. `vercel.json` points Vercel at this folder whether the project root is the repo or `deploy/`
- `prototype/`: working copy; `baseline-v1.html` is a snapshot of Version 1 before the other versions were added
- `public/`: Turito logo files
