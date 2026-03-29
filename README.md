# Google Stitch Plugin

This is a reusable local Codex plugin for working with [Google Stitch](https://stitch.withgoogle.com/).

Current scope:

- drafts stronger Stitch prompts from real screens and flows
- generates alternate design directions and refinement prompts
- turns Stitch outputs into implementation-ready handoff notes

This version is also tuned for the MediRelay project in:

- `C:\Users\sushm\OneDrive\Documents\Colohacks-AI-Took-My-Job`

## Included skills

- `./skills/stitch-workflow/`
- `./skills/medirelay-stitch-project/`

## How to use it

Ask Codex for Stitch help tied to a real screen, file, or flow. Example prompts:

- `Create a Stitch prompt for apps/web/src/pages/ReceiverPage.jsx`
- `Create 3 Stitch prompt directions for apps/web/src/pages/HomePage.jsx`
- `Redesign apps/mobile/src/screens/SenderWorkspace.js in Stitch while keeping offline queue and QR sharing`
- `Turn this React Native doctor receiver flow into a premium Stitch brief`

## What still needs to be finished

- replace the remaining `[TODO: ...]` metadata in `.codex-plugin/plugin.json`
- add real assets under `./assets/`
- add browser automation or an MCP integration only if you want a deeper Stitch workflow later
