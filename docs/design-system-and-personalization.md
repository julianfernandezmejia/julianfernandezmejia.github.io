# Design system and personalization blueprint

Implemented in `_sass/_academic.scss` and imported by `assets/css/main.scss`.

## Visual direction
Editorial, restrained and academic: Gita Gopinath-inspired clarity, large serif display headline, modern readable body, generous whitespace, thin rules, navy and muted-blue accents, soft white/blue surfaces. The aim is professional identity and research visibility—not a dashboard, startup landing page, or heavily animated portfolio.

## Palette
- Deep navy: `#142b4a`
- Muted academic blue: `#315d8a`
- Light blue accent/surface: `#eaf1f8`
- Ink: `#1d2b3c`
- Muted text: `#64748b`
- Rule/border: `#dce4ec`
- White paper: `#ffffff`

## Components
- Homepage hero with research proposition and clear CV/research/Scholar actions.
- Research spotlight with bibliographic details and DOI.
- Three-column portfolio cards that collapse at tablet/mobile widths.
- Four-node research agenda map with anchors and hover/focusable links.
- Accessible native `<details>` project accordions for abstracts, papers and explanatory status.
- Course archive cards with date/status labeling.
- Conference status chips to visually separate “selected/accepted” from “documented/presented”.
- Curated Media & Public Engagement empty state until sourced entries are confirmed.
- Reduced-motion media query; no motion required for content comprehension.

## Personalization features planned and delivered
1. Thematic research agenda/map (FX parity, global balance sheets, reserves/intervention, food inflation).
2. Research-project summaries and expandable abstracts; existing paper DOI and working-paper PDF assets linked.
3. Research laboratory-like architecture: each thematic card links to a deeper anchor/project summary, while no fake datasets, charts, or numeric outcomes are inserted.
4. Separate conference chronology and media/public engagement taxonomy.
5. Teaching microsite/card index with course archives and an explicit private Campus Virtual note.
6. Scholarly profile icon/link row and direct CV/Scholar calls to action.

## Data-integrity guardrails
- Do not add a Plotly/D3 figure until there is an attributable published figure or user-approved dataset and source; no illustrative chart should masquerade as empirical result.
- Add a project’s replication data, code, slides, abstract, and results only when the file/link is actually available and approved for public use.
- Label conference selection/acceptance as such until actual presentation confirmed.
- Do not restore erroneous health-related media attribution.
- Keep course year metadata aligned with the actual materials and semester.

## Responsive/accessibility notes
- 3-column card grids become 2-column at 900px and 1-column at 600px.
- Hover treatment has no information-only state; links remain visible and keyboard accessible.
- Native disclosure accordions support keyboard interaction.
- Reduced motion preference suppresses transitions and scrolling animation.

## News feed and filters (December 2026)

- `_data/news.yml` is the single source for the **News** page (`/news/`) and the homepage "Latest news" block. Each item has `category: academic | conference | talks`; the News page filter buttons (All / Academic / Conferences / Media & Talks) use that field, and `/news/#conference` (etc.) links straight to a filtered view.
- `status: selected` renders an amber chip and is reserved for selections, acceptances, or scheduled slots whose delivery is not confirmed.
- `date` is a sort key only; the visible label is `when`, written at the precision the source supports.
- The homepage hero uses `images/portrait-julian-fernandez-mejia.jpg` (portrait from the Google Sites page) and the JMP spotlight uses `images/jmp-impulse-responses.jpg` (figure from the paper).
- Fonts: Source Serif 4 (headings) and Inter (text), loaded in `_includes/head/custom.html`. Keep `_sass/_academic.scss` ASCII-only; the GitHub Pages Sass compiler rejects non-ASCII characters there.
