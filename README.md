<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="Briefly-Logo-Kit/Briefly-Logo-Kit/07-redes-sociais/briefly-readme-escuro-1280x320.png">
    <img alt="Briefly" src="Briefly-Logo-Kit/Briefly-Logo-Kit/07-redes-sociais/briefly-readme-claro-1280x320.png" width="640">
  </picture>
</p>

<p align="center"><strong>Craft documentation. Deliver clarity.</strong></p>

<p align="center"><a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-4E22FD"></a></p>

# Briefly

Briefly is a skill for AI agents that designs, writes, audits, and maintains product and developer documentation: documentation sites, help centers, API references, quickstarts, tutorials, and READMEs.

Inspired by the best practices of the Laravel documentation experience, the skill is technology-agnostic and built on one simple rule: never invent features, commands, or behavior. Everything is verified against the source of truth (code, schemas, tests, UI) or marked as unknown.

## Structure

| Path | Contents |
| --- | --- |
| [`briefly-skill/briefly/SKILL.md`](briefly-skill/briefly/SKILL.md) | The skill: mission, rules, workflow, and definition of done. |
| [`briefly-skill/briefly/references/page-templates.md`](briefly-skill/briefly/references/page-templates.md) | Page templates: guide, tutorial, concept, reference, and troubleshooting. |
| [`briefly-skill/briefly/references/quality-checklist.md`](briefly-skill/briefly/references/quality-checklist.md) | Final review checklist. |

## Installation

Copy the `briefly-skill/briefly` folder into your agent's skills directory (the skill is the `SKILL.md` file plus the `references/` folder). For Claude Code:

```powershell
Copy-Item -Recurse briefly-skill\briefly "$HOME\.claude\skills\briefly"
```

## License

MIT. See [LICENSE](LICENSE).

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) and the [Code of Conduct](CODE_OF_CONDUCT.md) first. Report security issues as described in [SECURITY.md](SECURITY.md).

## Visual identity

Brand colors and typography. Free fonts on Google Fonts: Instrument Sans and JetBrains Mono.

| Color | Hex |
| --- | --- |
| Ink | `#0A0C14` |
| Night | `#1B0773` |
| Indigo | `#4E22FD` |
| Violet | `#9455FD` |
| Orchid | `#D188FD` |
| Mist | `#ECE8FB` |
| Paper | `#F9F9F9` |
| Gray | `#5B5D6B` |
