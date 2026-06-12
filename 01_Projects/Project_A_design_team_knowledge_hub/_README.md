# Design Team Knowledge Hub

A local-first internal portal for design skills, prompts, UX checklists, design-system guidance, and developer handoff rules.

## Current MVP

Built:

- Static Next.js App Router project
- Local TypeScript content data
- Thai / English content toggle
- Source metadata per knowledge item
- Search
- Category filters
- Knowledge card list
- Sticky detail panel
- Copy prompt button
- Product/design context docs for future AI work

Not built yet:

- Login
- Database
- Admin panel
- Notion sync
- Team permissions
- CMS
- File upload/import pipeline

This is intentional. Adding those now would slow the MVP down before the core workflow is proven.

## How To Run

Run this inside:

```text
/Users/martinfranck/Documents/Design Team Knowledge Hub
```

Start the local development server:

```bash
npm run dev
```

What this does:

- Starts the Next.js app on your machine
- Usually opens at `http://localhost:3000`
- Watches your files and refreshes the app when code changes

Check production build:

```bash
npm run build
```

What this does:

- Compiles the app like a real deployment
- Runs TypeScript checks
- Catches many broken imports and build-time errors

Run lint:

```bash
npm run lint
```

What this does:

- Checks code quality rules
- Catches common mistakes before deployment

## Where Things Live

```text
src/app/page.tsx
```

The route entry. It only renders the main `KnowledgeHub` component.

```text
src/components/KnowledgeHub.tsx
```

The main app shell. It owns search state, category filter state, selected item state, and layout.

```text
src/data/knowledge-items.ts
```

The local knowledge library. Add or edit content here first.

Each item now supports:

- English and Thai title
- English and Thai summary
- English and Thai description
- English and Thai checklist
- English and Thai copy prompt
- Content type
- Skill level
- Source links or internal source notes

```text
src/types/knowledge.ts
```

The TypeScript shape of a knowledge item. Think of this as the contract that every content item must follow.

```text
src/app/globals.css
```

Global design tokens and base styles.

```text
PRODUCT.md
DESIGN.md
PROJECT_HANDOFF.md
PROJECT_DIARY.md
```

Project context for future AI sessions.

## Architecture Flow

User -> UI -> API -> Server -> Database -> Response -> UI

Current MVP:

- User: chooses language, searches, filters, selects a knowledge item, copies a prompt
- UI: React components handle language, search, filtering, selection, and copy behavior in the browser
- API: none yet
- Server: Next.js serves the static app
- Database: none yet; content is local TypeScript data
- Response: filtered local data appears instantly
- UI: list and detail panel update without page reload

This is demo-safe and MVP-appropriate. It is not yet a multi-user production knowledge system because there is no authentication, permission model, or database.

## Security Notes

Do not put sensitive HR data, user data, gray-market business details, API keys, database URLs, or private credentials into `src/data/knowledge-items.ts`.

For future production:

- Use environment variables for secrets
- Add authentication before storing private team content
- Add authorization rules before supporting multiple users
- Validate all data before saving it to a database
- Treat uploaded PDFs, DOCX files, spreadsheets, and screenshots as potentially sensitive until classified

## Content Source Rule

Use three content levels:

- Internal content: Big's files, team rules, prompts, checklists, Figma notes, screenshots
- Official sources: W3C, Apple HIG, Material Design, Figma docs, OpenAI docs, Vercel docs
- AI synthesis: summaries, checklists, tutorials, and prompts derived from internal or cited sources

Do not copy full public articles into the hub. Use summaries, practical takeaways, and source links.

## Known Dependency Note

`npm audit` currently reports 2 moderate issues through Next.js' nested PostCSS dependency. `npm audit` says `fixAvailable: false`, so forcing a fix is not recommended right now. Re-check after Next.js releases an updated dependency tree.
