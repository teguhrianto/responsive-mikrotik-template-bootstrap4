<div align="center">

# ⚠️ OBSOLETE

### This Bootstrap 4 template is no longer maintained.

**It has been replaced by [Aurora](https://github.com/teguhrianto/Responsive-Mikrotik-Template) — a professional, modern, dependency-free MikroTik Hotspot theme.**

<p>
  <a href="https://github.com/teguhrianto/Responsive-Mikrotik-Template">
    <img src="https://img.shields.io/badge/status-OBSOLETE-b91c1c?style=for-the-badge" alt="Obsolete">
  </a>
  <a href="https://github.com/teguhrianto/Responsive-Mikrotik-Template">
    <img src="https://img.shields.io/badge/GET%20THE%20LATEST%20AURORA%20THEME-4059e8?style=for-the-badge&logo=github&logoColor=white" alt="Get the latest Aurora theme">
  </a>
  <a href="https://github.com/teguhrianto/Responsive-Mikrotik-Template/releases/latest">
    <img src="https://img.shields.io/badge/LATEST%20RELEASE-v3.0.0-0e7490?style=for-the-badge" alt="Latest Aurora release">
  </a>
</p>

<sub>Kept for historical reference only. No further updates.</sub>

</div>

> [!WARNING]
> **Do not use this template for new deployments.** It depends on Bootstrap 4 and jQuery,
> is no longer maintained, and has been superseded by **Aurora**.
>
> **→ [Get the latest Aurora theme](https://github.com/teguhrianto/Responsive-Mikrotik-Template)**
>
> Aurora is ~44 KB, has no external dependencies, light/dark mode, a session dashboard,
> HTTP-CHAP, WISPA support, and English + Indonesian pages.

## Why migrate to Aurora?

| | This repo (legacy) | Aurora |
| --- | --- | --- |
| Stack | Bootstrap 4 + jQuery + Popper + Tether | No frameworks, no dependencies |
| First load | ≈1.2 MB | ≈44 KB |
| Theme | Light only | Light + dark |
| Languages | English | English + Indonesian |
| Status | Obsolete | Actively maintained |

![Aurora v3 on desktop and mobile](https://raw.githubusercontent.com/teguhrianto/Responsive-Mikrotik-Template/master/screenshot/showcase.webp)

### Get Aurora

- **Repository:** [teguhrianto/Responsive-Mikrotik-Template](https://github.com/teguhrianto/Responsive-Mikrotik-Template)
- **Latest release:** [Aurora v3.0.0](https://github.com/teguhrianto/Responsive-Mikrotik-Template/releases/latest)
- **Ready-to-upload ZIP:** [aurora-v3.0.0-routeros.zip](https://github.com/teguhrianto/Responsive-Mikrotik-Template/releases/download/v3.0.0/aurora-v3.0.0-routeros.zip)
- **Screenshots & documentation:** [Aurora README](https://github.com/teguhrianto/Responsive-Mikrotik-Template#readme)

### Migration

Upload Aurora to a new folder (for example `aurora`), then point the hotspot profile at it:

```routeros
/ip hotspot profile set [find] html-directory-override=aurora
```

Review your logo, colors and wording after migrating — Aurora has its own CSS variables and
English + Indonesian page sets.

---

<details>
<summary><strong>Archived Bootstrap 4 README (historical)</strong></summary>

# Circle Creative Responsive MikroTik Template / Themes

Free Responsive Mikrotik Template / Themes Based on Bootstrap 4, you can customize the logo, text and etc.
Just plug and play on your MikroTik router.

## Installation

- Open Winbox and log in to your MikroTik router.
- Open the filesystem and upload this theme.
- Check your hotspot page.

## Screenshots

### Mobile Friendly

![Mobile friendly login](https://github.com/teguhrianto/responsive-mikrotik-template-bootstrap4/raw/master/screenshot/circlecreative-mikrotik-template.png)

### Login

![Login](https://github.com/teguhrianto/responsive-mikrotik-template-bootstrap4/raw/master/screenshot/desktop.png)

### Status

![Status](https://github.com/teguhrianto/responsive-mikrotik-template-bootstrap4/raw/master/screenshot/status.png)

## Ideas and Suggestions

Please kindly mail me at [teguh@circle-creative.com](mailto:teguh@circle-creative.com).

</details>
