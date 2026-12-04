# Julián Fernández Mejía — Academic Website

Personal academic website powered by Jekyll and AcademicPages, with a custom editorial academic design system.

## Pages

- **Home** — research-led academic profile, latest publication, key links.
- **Vitae** — education, positions, teaching, awards, affiliation, selected advising and service.
- **Research** — article abstracts, working papers, current projects and DOI links.
- **Research Agenda** — linked thematic map and project-level summaries.
- **Publications** — ten journal articles, with citation/year metadata and DOI links.
- **Talks** — conference selections/acceptances distinguished from documented presentations.
- **Teaching** — course archive cards, previous teaching and executive-education topics.
- **Media** — curated finance/economics public engagement; intentionally no unverified entries.
- **Useful Links** — research data, programming, and literature resources.

## Design

The custom SCSS in `_sass/_academic.scss` provides a restrained navy/white/muted-blue palette, editorial serif headings, responsive cards, native expandable project details, research agenda nodes, and reduced-motion handling. See [design system and personalization](docs/design-system-and-personalization.md).

## Content provenance and audit

See [website content audit and update](docs/website-content-audit-and-update.md) for the sourced profile facts, publication list, conference chronology, title/status caveats, corrections, and owner confirmation queue.

## Local development

1. Install Ruby, Bundler, and Node.js.
2. Run `bundle install`.
3. Run `bundle exec jekyll serve -l -H localhost`.
4. Visit `http://localhost:4000`.

The live GitHub Pages build is managed by the repository's Pages workflow.
