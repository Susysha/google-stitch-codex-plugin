---
name: stitch-workflow
description: Help draft, refine, and operationalize prompts for Google Stitch UI generation.
---

# Stitch Workflow

Use this skill when the user wants to design or refine an interface with Google Stitch.

## Goals

- turn rough feature ideas into a strong Stitch prompt
- create follow-up prompts to iterate on layout, hierarchy, or styling
- convert Stitch outputs into implementation tasks for web or mobile code

## Workflow

1. Identify the product goal, target user, and target surface.
2. Extract the core UI sections, key actions, and visual tone.
3. Produce:
   - one primary Stitch prompt
   - one alternate prompt with a different design direction
   - two or three short refinement prompts
4. If the user wants implementation help, produce a handoff plan for React, React Native, or HTML/CSS.

## Output Shape

Prefer this structure:

- `Primary prompt`
- `Alternate prompt`
- `Refinement prompts`
- `Implementation notes`

## Notes

- Be specific about hierarchy, data density, tone, and states.
- Prefer concise prompts that still name the important sections and interactions.
- If the user shares a sketch or screenshot, describe it precisely before drafting the prompt.
