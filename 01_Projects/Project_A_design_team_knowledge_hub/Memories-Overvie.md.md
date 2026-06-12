\# 📅 2026-06-10: Start the Project

### Context Loaded

Read the prior handoff and diary from:

```text
/Users/martinfranck/Documents/Codex/design-team-knowledge-hub
```

The active project path is now:

```text
/Users/martinfranck/Documents/Design Team Knowledge Hub
```

### Product Direction

The project remains a 1-hour MVP style internal portal:

- Static knowledge portal
- Local content first
- Premium dark product UI
- Search and category filtering
- Detail panel
- Copy prompt action

### Decisions

- Use Next.js App Router, TypeScript, Tailwind, ESLint
- Treat the product as a task-focused internal tool, not a landing page
- Use modular components instead of a single large page file
- Use local TypeScript data before adding backend/database complexity
- Use Lucide React for icons

### Built In This Pass

- `PRODUCT.md`
- `DESIGN.md`
- `src/types/knowledge.ts`
- `src/data/knowledge-items.ts`
- `src/components/KnowledgeHub.tsx`
- `src/components/SearchBar.tsx`
- `src/components/CategoryTabs.tsx`
- `src/components/KnowledgeCard.tsx`
- `src/components/DetailPanel.tsx`
- `src/app/page.tsx`

### Pending

- Verify lint/build
- Start dev server
- Browser QA
- Replace starter content with Big's real team knowledge

---

# 📅 2026-06-10: follow up

Big clarified the content direction:

- UX/UI design resources
- UX/UI design skills
- Documentation
- How-to guides
- Tutoring material
- Everything related to UX/UI design and AI
- Content can be Thai and English
- The hub should support changing language to view content
- Big may upload `.md`, `.txt`, `.pdf`, `.docx`, `.csv`, `.xlsx`, `.png`, `.svg`, `.jpg`, and screenshots
- Public official/credible sources are allowed

Built in this follow-up:

- Bilingual schema with `en` and `th`
- Language toggle component
- Search across both Thai and English text
- Content type field
- Source metadata field
- Starter bilingual content seeded from internal rules plus official references:
  - W3C WCAG 2.2 Quick Reference
  - Apple Human Interface Guidelines
  - Material Design Components

Decision:

- Upload/import pipeline is not built yet. It should be a separate feature because PDF/DOCX/XLSX/image parsing requires extraction rules, source labeling, deduplication, and sensitivity handling.

---
