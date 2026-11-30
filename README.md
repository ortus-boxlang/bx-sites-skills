# bx-sites-skills

A collection of skills for AI coding agents following the Agent Skills format, focused on `ortus-boxlang/bx-sites` - the AI-first static site generator, hosted anywhere or on bxSites Cloud. Covers creating and authoring content, configuring/theming/publishing sites, and operating the project's own CI.

## Install

```bash
npx skills add ortus-boxlang/bx-sites-skills
```

For non-interactive installs:

```bash
npx -y skills add ortus-boxlang/bx-sites-skills -y
```

Install a single skill instead of the whole set with
`npx skills add ortus-boxlang/bx-sites-skills/skills/<skill-name>`.

With the ColdBox AI CLI, install the whole pack, or a single skill:

```bash
coldbox ai skills install ortus-boxlang/bx-sites-skills
coldbox ai skills install ortus-boxlang/bx-sites-skills/bx-sites-deployment
```

## Available Skills

Each skill is a single, self-contained `SKILL.md` (no bundled resource
files) so it installs correctly via `npx skills add` and the ColdBox/BoxLang
`skills.boxlang.io` catalog alike.

| Skill | Description |
|---|---|
| `bx-sites-getting-started` | Install bx-sites, scaffold a new project (or migrate an existing GitBook/mkdocs/Notion/Markdown-zip one in), project layout and content source, page frontmatter, linking, build/serve/clean, agent instruction files. |
| `bx-sites-content-blocks` | GitBook-style `::: name :::` blocks - cards, columns, stepper, image galleries, buttons, embeds, page-link/link-preview, prompt, updates, includes, conditional content, OpenAPI widget, contact form, data-driven loops, bxSites Cloud content blocks (`::: cloud`) and comments (`::: comments`). |
| `bx-sites-markdown` | Admonitions, footnotes, definition lists, content tabs, code-block annotations, Mermaid, math, tables, icons, responsive images, Alpine.js interactivity. |
| `bx-sites-variables-functions` | Reusable `{{ variables }}` and BoxLang magic functions (`docs/functions.bxs`), including status-badge/rating/progress-bar visualizer recipes. |
| `bx-sites-blog-versioning-i18n` | The blog (`docs/blog/posts/`), versioned docs (`docs/versions/`, `versions.default`), translated locales (`docs/i18n/`), numbered courses (`docs/data/courses.yaml`), and redirects. |
| `bx-sites-content-quality` | Pre-build content checks without a full build - `lint`, `blog:drafts`, `blog:find`, `search:query`. |
| `bx-sites-build` | `build`/`serve`/`clean`/`search-index`, plus `doctor`/`stats`/`audit` diagnostics on a built site. |
| `bx-sites-configuration` | The full `bxsites.yaml`/`.toml`/`.json` key reference - `baseURL`, `nav`, `redirects`, `markdown`, `mcp`, assets, and more. |
| `bx-sites-themes` | Choosing, customizing, overriding, installing, or writing a theme; multi-layout themes (`layout:` frontmatter, `blog.bxm`/`blog-page.bxm`, marketing `home.bxm`); the `ThemeProvider` contract. |
| `bx-sites-search` | Search providers - local (MiniSearch, enriched results with breadcrumbs/snippets, keyboard nav), Algolia DocSearch, Pagefind, and wiring up a custom provider. |
| `bx-sites-plugins` | Writing/installing a BxSites plugin (build-lifecycle hooks) or a CLI provider (new `bxSites` verbs). |
| `bx-sites-deployment` | Deploy targets (S3/Azure/GCS/Firebase/FTP/SFTP/rsync/Cloudflare Pages/GitHub Pages) configured in `deployments/*` (YAML, TOML or JSON), `package`, `publish` to bxSites Cloud, and the GitHub Actions publishing workflow. |
| `bx-sites-actions` | Operate and troubleshoot bx-sites' own GitHub Actions workflows (tests, snapshot, release, docs, pages). |
| `bx-sites-api-docs` | Generate an API reference from real source with `bxSites docbox` (BoxLang/CFML via DocBox) and `bxSites coldbox` (a ColdBox app's routes/handlers/models/modules). |
| `bx-sites-java-integration` | Add a bx-sites site to a Java/Spring Boot project via the Gradle or Maven plugin, plus their Javadoc/OpenAPI/controller-scan doc generators. |
| `bx-sites-ai-features` | The AI-facing parts of a site: `AGENTS.md`/`CLAUDE.md`/`.cursorrules` instruction files (`agents:sync`), `llms.txt` and published Markdown sources, `mcp: true` for an AI-agent-facing MCP server, and installing this skill pack itself (`npx skills add`, `coldbox ai skills install`, `bxSites skills:install`). |

## Source project

- bx-sites repository: https://github.com/ortus-boxlang/bx-sites
- bx-sites actions: https://github.com/ortus-boxlang/bx-sites/actions
