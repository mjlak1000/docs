# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## What this repo is

A [Mintlify](https://mintlify.com) documentation starter kit. All content is written in MDX (Markdown + JSX) and rendered by the Mintlify platform. There is no build system, test suite, or application code — only documentation source files.

## Repository structure

```
/
├── docs.json              # Site configuration (navigation, theme, branding)
├── index.mdx              # Homepage / introduction
├── quickstart.mdx         # Getting started guide
├── development.mdx        # Local development instructions
├── favicon.svg
├── logo/
│   ├── light.svg
│   └── dark.svg
├── images/                # Static image assets
├── essentials/            # Core feature documentation
│   ├── settings.mdx
│   ├── navigation.mdx
│   ├── markdown.mdx
│   ├── code.mdx
│   ├── images.mdx
│   └── reusable-snippets.mdx
├── ai-tools/              # AI coding assistant setup guides
│   ├── claude-code.mdx
│   ├── cursor.mdx
│   └── windsurf.mdx
├── api-reference/         # API documentation section
│   ├── introduction.mdx
│   ├── openapi.json       # OpenAPI spec for auto-generated API docs
│   └── endpoint/
│       ├── get.mdx
│       ├── create.mdx
│       ├── delete.mdx
│       └── webhook.mdx
├── snippets/              # Reusable MDX snippets (not rendered as pages)
│   └── snippet-intro.mdx
├── AGENTS.md              # Project-specific AI assistant instructions
├── CONTRIBUTING.md        # Contribution guidelines
└── .mintignore            # Files to exclude from Mintlify builds
```

## Key files

**`docs.json`** — The single source of truth for site configuration. Controls:
- Navigation structure (tabs → groups → pages)
- Theme colors (`primary`, `light`, `dark`)
- Logo and favicon paths
- Navbar links and CTA button
- Footer socials
- Contextual AI tool integrations

Every new page must be added to `docs.json` navigation or it will not appear in the sidebar (though it will still be accessible via search and direct links).

**`snippets/`** — Files here are reusable components, not standalone pages. Import them in MDX files using:
```mdx
import MySnippet from '/snippets/my-snippet.mdx';
```

## MDX page format

Every page is an `.mdx` file with YAML frontmatter:

```mdx
---
title: 'Page title'
description: 'Short description shown in meta and previews'
icon: 'font-awesome-icon-name'   # optional
---

Page content here...
```

Pages use Mintlify's JSX component library (e.g. `<Card>`, `<Steps>`, `<Accordion>`, `<Note>`, `<Warning>`, `<Tip>`, `<CodeGroup>`, `<ResponseField>`, `<Frame>`, `<Columns>`, `<Latex>`). Do not invent component names — only use components documented by Mintlify.

## Development workflow

**Prerequisites:** Node.js 19+

```bash
# Install Mintlify CLI
npm i -g mint

# Start local preview (from repo root where docs.json lives)
mint dev
# → http://localhost:3000

# Use a custom port
mint dev --port 3333

# Check for broken links
mint broken-links

# Update CLI to latest version
npm mint update
```

Changes deploy automatically to production when pushed to the default branch (requires the Mintlify GitHub app to be installed from the dashboard).

## Adding a new page

1. Create the `.mdx` file in the appropriate folder.
2. Add the page path (without `.mdx` extension) to the `navigation` in `docs.json` under the correct tab and group.
3. Verify locally with `mint dev`.

## Navigation structure in docs.json

Navigation is structured as tabs → groups → pages:

```json
"navigation": {
  "tabs": [
    {
      "tab": "Tab label",
      "groups": [
        {
          "group": "Group name",
          "pages": ["page-path", "folder/nested-page"]
        }
      ]
    }
  ]
}
```

Nesting groups is supported by replacing a string page entry with a group object.

**Constraint:** Do not use `api` as a top-level folder name — Mintlify's Next.js internals reserve it. Use `api-reference` or another name instead.

## Writing conventions

These conventions apply to all content in this repo:

- **Voice:** Active voice, second person ("you")
- **Sentence length:** One idea per sentence; keep sentences concise
- **Headings:** Sentence case (not Title Case)
- **UI elements:** Bold — Click **Settings**
- **Code/filenames/paths/commands:** Inline code formatting
- **Links:** Use root-relative paths for internal links (e.g. `/essentials/markdown`), not relative paths like `../markdown`

## AI tool skill

For Mintlify-specific component knowledge, writing standards, and workflow guidance, install the Mintlify skill:

```bash
npx skills add https://mintlify.com/docs
```

This is referenced in `AGENTS.md` and the `ai-tools/claude-code.mdx` page.

## What not to do

- Do not add pages without registering them in `docs.json` navigation (unless intentionally hidden).
- Do not use `api` as a top-level folder name.
- Do not put standalone pages inside `snippets/` — everything there is treated as a reusable component.
- Do not use MDX JSX syntax inside the body of an arrow function in snippets (use HTML or a default export instead).
- Do not modify `logo/` SVGs or `favicon.svg` unless explicitly asked to update branding.
