---
name: design-demo
description: Create a high-fidelity design demo from user-provided HTML by preserving the snapshot as a pixel-perfect React/Vite baseline, analyzing an optional PRD or prompt, aligning a UI and interaction plan for the selected scope, then implementing the confirmed prototype with Universe Design components where applicable. Use when the user provides an HTML export/snapshot plus a PRD, Lark/Feishu doc, screenshots, or natural-language requirements and wants a high-fidelity React/Vite design demo.
---

# Design Demo

Preserve an existing HTML page as a pixel-perfect React/Vite visual baseline, then layer a scoped prototype on top from a PRD or prompt. The workflow has two stages: Stage 1 renders the original HTML unchanged; Stage 2 adds only the user-confirmed scope using Universe Design (UD) components.

## Two Stages

### Stage 1 -- Pixel-Perfect HTML Baseline

Render the original HTML inside a React/Vite project using an **HTML-backed shell**:

1. Extract the original HTML markup, CSS, and inline assets into the React project (e.g. `snapshot.html`, `snapshot.css`, `snapshotMeta.js`).
2. Inject the CSS into `<head>` and render the HTML via `dangerouslySetInnerHTML` inside a container with `display: contents`.
3. Restore `<html>` and `<body>` attributes from snapshotMeta so attribute-dependent CSS selectors still work.

The result must be **pixel perfect** against the original HTML at the target viewport. Every visible element counts: app bars, sidebars, icons, toolbar controls, field cards, background artwork. A screenshot that "looks close" but drops icons or chrome is not a valid Stage 1.

**Fallbacks**: exact DOM port or hand-authored React recreation may only be used when the HTML-backed shell is technically impossible or the user explicitly accepts the visual risk.

### Stage 2 -- Confirmed Prototype

Add only the user-confirmed PRD/prompt scope on top of the Stage 1 baseline. The prototype interaction layer uses `position: fixed` + `pointer-events: none` over the full viewport, with `pointer-events: auto` enabled only on interactive anchors. Anchors are positioned by querying snapshot DOM elements with `getBoundingClientRect`.

**Modifying the baseline**: Stage 2 may modify baseline elements that the PRD explicitly targets -- including layout changes -- but must make the **minimum change** necessary. Do not touch baseline elements outside the confirmed scope.

**Visual standard**: PRD screenshots are references, not pixel-level targets. Use UD default styles as the design foundation; deviate only when UD cannot express the requirement or when a design judgment clearly warrants it. When uncertain, ask the user.

Stage 1 and Stage 2 execute continuously -- no pause for user verification between them.

## Universe Design

### When UD Applies

UD is required when the user asks for UD, Universe Design, `@universe-design/react`, or a UD-style prototype. Stage 2 visible controls, dialogs, and forms should use UD components. Stage 1 does not use UD.

### UD in the Plan and Implementation

- **Plan**: list every UD component that will be used, mapped to the UI element it covers.
- **Implementation**: use those UD components.
- If a visible UI element will not use UD, state why (e.g. pixel-perfect static chrome, no UD equivalent, non-interactive decoration).

### UD Styling

Keep UD default styles unless there is a clear reason to change them, judged from the PRD, user prompt, and PRD screenshots. Do not override UD internals (class names, font sizes, paddings, shadows, radii, icons) without justification. Custom CSS should focus on overlay positioning, layout wrappers, visibility, and narrow state styling that UD props cannot express. When uncertain whether to override, ask the user.

### UD Recall Flow

Before importing or using UD components, icons, or illustrations, follow the UD skill's recall:

- `component_list` -- confirm available components when choice is uncertain.
- `use_knowledge` -- before importing `@universe-design/react` components.
- `use_icon` -- before importing `@universe-design/icons-react` icons.
- `use_illustrations` -- before importing `@universe-design/illustration-react` illustrations.

Do not invent component names, icon names, props, events, or import paths.

### UD Skill Location

The `universe-design` skill is a required dependency. Locate it by searching for `SKILL.md` files whose path contains `universe-design`:

```bash
find ~/.agents /usr/local/share/agents "$HOME" -maxdepth 5 -path '*/universe-design/SKILL.md' 2>/dev/null | head -5
```

If the search returns nothing, ask the user for the skill path. Do not proceed without UD unless the user explicitly opts out.

## Source Priority

**Stage 1**: the provided HTML is the sole source of truth.

**Stage 2** (when sources conflict, highest wins):

1. Latest explicit user instruction in chat.
2. User-confirmed selected scope.
3. PRD screenshots or visual references that were actually reviewed (Figma frames only if the user explicitly asked to read Figma).
4. PRD text and tables.
5. Provided HTML baseline.
6. Reasonable inference from the prompt.

## Workflow

### 1. Preflight

Verify before doing anything else:

- **HTML**: file exists and is readable.
- **PRD**: URL or file is accessible (if provided).
- **Screenshots**: each image can be opened (if provided).
- **Node/npm**: `node --version` and `npm --version` succeed.
- **UD skill**: readable at a known path (if UD is requested).

If any input is missing, ask the user. Do not silently degrade.

### 2. Requirement Analysis

With a PRD:
- Extract roles, scenarios, entry points, pages, states, and interaction requirements.
- Review screenshots or image attachments that affect layout or interaction.
- Identify constraints, defaults, validation behavior, empty states, and saved/display states.

Without a PRD:
- Infer requirements from the prompt and HTML.
- Mark inferred behavior as inference in the plan.

### 3. Scope Definition

Define the implementation scope using neutral categories: role, page, section, component, flow, state. Explicitly list out-of-scope areas. Do not include unrelated PRD sections.

### 4. UI and Interaction Plan

Send the plan and **wait for user confirmation** before writing code. The plan must include:

- Requirements summary.
- Inputs reviewed and dependency status.
- Selected scope and out-of-scope items.
- HTML baseline preservation strategy (HTML-backed shell; if not feasible, explain why and ask).
- PRD screenshots or visual references used.
- UD component mapping (concrete component names for each UI element).
- UI structure and layout.
- Interaction flow and state changes.
- Implementation phases (baseline first, prototype second).
- Open questions or blockers.

### 5. Implementation

Execute Stage 1 then Stage 2 continuously per the descriptions above.

## Preflight Details

### Recommended UD React/Vite Dependencies

Check the existing `package.json` first. Only install what is missing. For a fresh project:

```json
{
  "dependencies": {
    "@universe-design/icons-react": "latest",
    "@universe-design/react": "latest",
    "@universe-design/react-provider": "latest",
    "@universe-design/styles": "latest",
    "@vitejs/plugin-react": "^4.3.4",
    "less": "^3.13.1",
    "lodash-es": "^4.17.21",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "typescript": "latest",
    "vite": "^5.4.21"
  }
}
```

Use Vite 5 with `@vitejs/plugin-react` 4. Newer Vite versions can conflict with UD's Less peer requirements.

TS/JS choice: follow whatever UD's current version supports.

### Vite Config

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: [{ find: /^lodash\/(.+?)(?:\.js)?$/, replacement: 'lodash-es/$1.js' }],
  },
  css: {
    preprocessorOptions: {
      less: {
        javascriptEnabled: true,
        modifyVars: {
          '@theme-css-variable-enabled': 'true',
        },
      },
    },
  },
});
```

The `lodash-es` alias avoids Vite dev-server failures where UD ESM code imports `lodash/*` CommonJS subpaths.

### UD Theme Import

Import once in the React entrypoint:

```ts
import '@universe-design/react/es/styles/light.cssvar.less';
import '@universe-design/react/es/styles/dark.cssvar.less';
```

### Lark / Feishu PRDs (optional -- only when user provides a doc link)

When the user provides a `larkoffice.com`, `feishu.cn`, wiki, doc, docx, or Base link, try to fetch it programmatically. Discover the CLI by checking what is available:

```bash
which lark-cli 2>/dev/null && lark-cli docs +fetch --help
npx --yes @larksuite/cli docs +fetch --help
```

Use whichever command is found. If neither is available, or if the CLI fails (auth, network, permission), do not silently fall back to browser scraping. Instead, report the error and ask the user for exported content, screenshots, or access.

For media in Lark PRDs: fetch text first, then attempt media download when images affect the UI. If blocked, ask the user.

### Figma

Do not open Figma links unless the user explicitly asks. Treat Figma links in PRDs as references only. If the plan cannot be made without Figma content, ask the user whether to read it or to provide screenshots instead.

## Implementation Discipline

- Preserve the user's existing files and dirty worktree.
- Keep changes scoped to the generated React project and the confirmed prototype.
- Do not add broad refactors, unrelated dependencies, or new design systems.
- Do not claim to have reviewed screenshots or images unless they were actually opened and viewed.

## Dependency Failure Handling

| Missing | Action |
|---|---|
| HTML file | Ask for the file or export |
| PRD access | Ask for access, exported text, screenshots, or another source |
| UD skill | Ask for the path or permission to use a non-UD fallback |
| UD recall tool failure | Retry once with a narrower query; if still fails, ask before using placeholders |
| Lark CLI auth/media | Ask for credentials, screenshots, or exported content |
| Node/package manager | Ask for environment setup direction |
| Package install failure | Ask for the missing registry, credential, or fallback |
| Inconclusive scope | Ask which role, section, flow, or state to prototype |
