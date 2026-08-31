# Web UI Kit Audit

A Codex skill for turning a public website into verifiable design evidence: URL architecture, clean full-page captures, component inventory, real states, tokens and—when requested—an atomic Figma UI kit and optional uSpec documentation.

It does not treat a screenshot as a source of truth. It reconciles DOM, computed CSS, real interaction and breakpoints before proposing a variant or token.

## Included

- `SKILL.md`: the end-to-end workflow, from scope definition to final validation.
- `references/`: tool selection, component detection, states, breakpoints, tokens, icons and Figma composition criteria.
- `skills/figma-ui-kit/`: UI kit construction and QA rules.
- `skills/uspec-component-docs/`: optional documentation from uSpec Extract output.

The package contains no captures, client URLs, Figma files, cookies, access tokens, form data or code from other projects.

## Install

1. Copy the `web-ui-kit-audit` folder into the Codex skills directory of the person using it.
2. Restart or reload the environment if it does not discover new skills automatically.
3. Invoke `$web-ui-kit-audit`, then provide the scope, domain and Figma destination when relevant.

## Optional dependencies

The skill discovers available tooling. It never installs or assumes a connection. Depending on the work, it can use:

| Capability | Compatible option | Purpose |
|---|---|---|
| Browser/DOM | Browser, Playwright or Computer Use | URLs, HTML, computed CSS, states and captures |
| Crawling | Firecrawl, sitemap, robots and internal links | URL discovery and reconciliation |
| Design | A read/write Figma MCP or plugin | Tokens, components, instances and visual QA |
| Editable import | Figma Generate Design or html.to.design | A starting reference; never a replacement for a design system |
| Component documentation | uSpec Extract + a compatible runner | Markdown from `_base.json` |
| Auxiliary inventory | SkillUI | Repeated-pattern candidates; always independently verified |

See `references/herramientas-y-extractores.md` for public sources, permission boundaries and limitations.

## Intentional limits

- It does not log in, submit forms or bypass access controls and rate limits.
- It does not treat errors, advertising banners or temporary blocks as valid components.
- It does not redraw icons: it uses only original site assets or a library supplied by the user.
- It does not claim complete coverage without a verifiable URL × viewport × state matrix.

## License

Released under the [MIT License](LICENSE). Review the licences and terms of optional dependencies before using them. This repository does not vendor Firecrawl, Figma, html.to.design, SkillUI, Playwright or uSpec code.
