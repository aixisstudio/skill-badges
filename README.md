**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

# Skill Badges

Show your stack in a profile README. Three techniques, from lightest to most polished, with the alignment tricks that actually work on GitHub.

## Technique 1: icon rows with skillicons.dev (verified working)

One image, many icons:

```markdown
![Skills](https://skillicons.dev/icons?i=py,js,ts,rust,go,react,fastapi,docker,linux,git&theme=dark)
```

| Parameter | Effect |
|-----------|--------|
| `i=` | comma-separated icon ids |
| `theme=dark` or `light` | icon variant |
| `perline=N` | icons per row (default 15) |

Icon ids are short names: `py`, `js`, `ts`, `rust`, `go`, `java`, `cpp`, `cs`, `kotlin`, `swift`, `php`, `ruby`, `bash`, `react`, `nextjs`, `vue`, `svelte`, `angular`, `tailwind`, `vite`, `nodejs`, `express`, `fastapi`, `django`, `flask`, `spring`, `graphql`, `postgres`, `mysql`, `sqlite`, `mongodb`, `redis`, `docker`, `kubernetes`, `terraform`, `ansible`, `aws`, `gcp`, `azure`, `cloudflare`, `nginx`, `linux`, `git`, `github`, `vscode`, `neovim`, `figma`, `electron`, `pytorch`, `tensorflow`, `apple`, `windows`.

Trade-off: one external dependency. If the service is down, the whole row disappears.

## Technique 2: shields.io tech badges (most reliable)

```markdown
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
```

See [readme-badges](https://github.com/aixisstudio/readme-badges) for 79 ready-made tech badges. Pick a style and stay consistent:

| Style | Look | Good for |
|-------|------|----------|
| `for-the-badge` | large, uppercase | profile headline stack |
| `flat-square` | small, clean | dense lists |
| `flat` | classic | project READMEs |

## Technique 3: self-hosted SVGs (bulletproof)

Download icons from simple-icons.org, commit them to `assets/`, and reference them:

```markdown
<img src="assets/python.svg" width="40" height="40" alt="Python"/>
```

No third-party dependency. This is what to use for anything you cannot afford to break.

## Layout tricks that work in GitHub markdown

```markdown
<!-- centered block -->
<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)

</div>
```

- Leave a **blank line** after `<div align="center">` or markdown inside will not render.
- Consecutive image lines flow together; add a trailing space or put them on one line to control wrapping.
- Set size with HTML: `<img src="..." height="28"/>` (markdown images cannot be resized).
- Dark/light aware images: `<picture><source media="(prefers-color-scheme: dark)" srcset="dark.svg"><img src="light.svg"></picture>`.
- Collapsible groups: `<details><summary>Backend</summary> ... </details>`.

## Design advice

1. **Group by role, not alphabet**: languages, frameworks, infrastructure.
2. **Show what you actually use today.** Visitors can tell.
3. **Under 20 icons.** A skills wall hides your real strengths.
4. **Link a project per skill when you can** - proof beats a logo.

## Related from aiXis Studio

[readme-badges](https://github.com/aixisstudio/readme-badges) | [skill-badges](https://github.com/aixisstudio/skill-badges) | [animated-readme](https://github.com/aixisstudio/animated-readme) | [github-profile-templates](https://github.com/aixisstudio/github-profile-templates) | [github-achievements](https://github.com/aixisstudio/github-achievements) | **[Wiretap](https://github.com/aixisstudio/Wiretap)**
