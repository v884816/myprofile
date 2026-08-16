# my-blog — Requirements & Status

Personal portfolio/knowledge site for Mohan Kumar Venugopal — data & solutions
architect (21+ years). Purpose: professional branding (linked from LinkedIn/resume)
+ genuinely useful technical content (project write-ups with real debugging
included, plus a glossary of terms) that helps others searching similar problems.

Built with **Astro** (static site generator), content in Markdown via Content
Collections. Deploy target: Vercel or Netlify (free tier), custom domain later.

---

## Current structure

```
src/
  content.config.ts        # defines `blog` and `glossary` collections
  content/
    blog/                  # project write-ups, .md files
      stock-trading-pipeline.md
    glossary/               # term definitions, .md files
      python-list.md
      airflow.md
      dag.md
  layouts/
    SidebarLayout.astro     # shared shell: sidebar nav + content pane
  pages/
    index.astro             # About / profile page (site homepage)
    blog/[...id].astro       # renders any blog post from the collection
    glossary/index.astro     # card grid of all glossary terms
    glossary/[...id].astro   # renders any glossary term detail
```

**Content model:**
- `blog` collection schema: `title`, `description`, `pubDate`, `tags[]`
- `glossary` collection schema: `term`, `shortDefinition`, `category`

**Adding content requires no code changes** — just drop a new `.md` file with the
right frontmatter into `src/content/blog/` or `src/content/glossary/`.

---

## Current design (v2 — in place, but under revision per feedback below)

- Two-column layout: fixed dark sidebar (`#12162A` ink navy) + light content pane
- Fonts: Space Grotesk (headings), Inter (body), JetBrains Mono (dates/tags/meta)
- Signature element: past-company badges on the About page rendered as a DAG
  chain (`x-BNP Paribas ▸ x-Capgemini ▸ ...`), echoing the Airflow DAG concept
  covered in the glossary
- Accent colors: amber (`#C9852E`) + teal (`#2F9C97`)

## Pending changes (requested, not yet built)

1. **Palette: dark navy → green.** Current dark sidebar reads too heavy. Move to
   a muted/sage or deep forest green rather than a bright/saturated green (avoid
   "eco-brand" or "fintech app" associations) — should still read as "engineer's
   site," not marketing-heavy.

2. **Burger menu + sliding sidebar.** Replace (or supplement) the static sidebar
   with a collapsible/toggleable one via a hamburger icon — improves mobile
   layout and optionally lets the sidebar collapse on desktop too.

3. **Photo placeholder.** Add a profile photo placeholder to the About page —
   adds a personal/human element to the branding.

4. **New post categories/topics:** ETL Pipelines, RDBMS (Teradata,
   PostgreSQL/RDS), NoSQL (MongoDB, DynamoDB).
   **Open question to resolve before building:** are these meant as actual blog
   posts to be written, or as category groupings in the sidebar nav that future
   posts get filed under (i.e., topic sections with posts nested inside)? This
   changes the sidebar nav structure and possibly the content schema (would need
   a `category` field added to the `blog` collection, similar to `glossary`).

5. **Flashcard-style glossary (Quizlet-inspired).** Reference:
   https://quizlet.com/73532120/flashcards
   Glossary cards become click/tap-to-flip: front shows the term, back shows the
   definition. Requested terms to seed initially: Airflow, Lambda, Python, RDS
   Postgres, Data Governance, Data Quality (in addition to existing: List
   (Python), Airflow, DAG).
   V1 scope: simple flip interaction only. Explicitly deferred: full "study
   mode" (shuffle, progress tracking, spaced repetition) — can be layered in
   later if wanted, not part of this pass.

---

## Design principles to maintain

- No template-default aesthetics (avoid generic cream+serif or plain
  dark+neon-accent looks) — visual choices should tie back to the site's actual
  subject matter (data pipelines, DAGs, systems) where possible, as the
  DAG-chain company badges do.
- Keep the site fast and simple to maintain — static generation, Markdown
  content, no CMS, no backend.
- Mobile-responsive; respect `prefers-reduced-motion`; visible keyboard focus
  states.

## Deployment (not yet done)

- Push to a GitHub repo
- Connect repo to Vercel or Netlify (auto-deploy on push)
- Point custom domain at it once purchased (~₹800–1,500/year for a `.com` or
  `.in`, per prior research)
