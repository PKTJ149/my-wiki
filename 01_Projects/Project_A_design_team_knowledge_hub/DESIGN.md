# Design

## Visual Direction

Premium dark product UI with an Industrial-leaning restraint: near-black surfaces, 1px borders, high-contrast type, sharp information hierarchy, and one acid green accent for active states and copy actions.

## Scene

A design manager uses this during focused work on a laptop, often switching between Figma, AI chat, and developer handoff notes. The ambient context favors dark, dense, low-glare UI that supports scanning.

## Color Tokens

- `--background`: page background, OKLCH near-black green-neutral
- `--foreground`: primary readable text
- `--muted`: secondary body and metadata text
- `--surface`: item cards and inputs
- `--surface-hover`: hover state for selectable items
- `--surface-active`: selected item state
- `--panel`: detail panel and metric container
- `--border`: standard 1px rule
- `--border-strong`: hover and secondary emphasis rule
- `--accent`: active category, important icon, focus border, copy feedback

## Typography

Use Geist Sans for the product UI. Keep headings firm but not theatrical. Product labels, buttons, and metadata use the same type family for consistency. Body copy should stay readable at 14-16px with generous line height.

## Components

- `KnowledgeHub`: main app shell and filtering state
- `SearchBar`: controlled search input
- `CategoryTabs`: horizontal filter control with counts
- `KnowledgeCard`: selectable summary card for a knowledge item
- `DetailPanel`: sticky detail view with checklist and copy action

## Interaction Rules

- Search updates results immediately.
- Category filters are single-select.
- Selecting a card updates the detail panel.
- Copy prompt uses the Clipboard API and gives a temporary copied state.
- Empty search results explain how to recover.

## Responsive Rules

Desktop uses a two-column layout: item list plus sticky detail panel. Smaller screens stack the detail panel below the list. Horizontal category tabs scroll rather than wrapping into broken rows.
