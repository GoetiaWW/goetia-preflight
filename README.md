<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference) and (max-width: 620px), (prefers-reduced-motion: no-preference) and (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetia-preflight/main/assets/knot-mobile.webp">
    <source media="(prefers-reduced-motion: no-preference)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetia-preflight/main/assets/knot.webp">
    <source media="(max-width: 620px), (min-width: 768px) and (max-width: 940px)" srcset="https://raw.githubusercontent.com/GoetiaWW/goetia-preflight/main/assets/knot-mobile-still.webp">
    <img width="100%" src="./assets/knot-still.webp" alt="Goetia Preflight by Dev.Goetia">
  </picture>
</p>

<p align="center">
  <strong>18 browser checks before you launch.</strong><br>
  Review forms, navigation and bilingual layouts before handing a site to a client.
</p>

<p align="center">
  <a href="#install"><img width="124" src="./assets/install.png" alt="Install Goetia Preflight"></a>
  <a href="./SKILL.md"><img width="124" src="./assets/read.png" alt="Read skill instructions"></a>
</p>

## A form on a narrow screen

A form looks fine on desktop. At 320px, can a visitor open the menu, reach the form, read an error in Arabic and try again without losing their place?

Goetia Preflight reports **Ready**, **Blocked** or **Incomplete**. Each failure includes the route, viewport, evidence and retest steps.

## Install

Run the Git command for your assistant once. Open a fresh session in your project and try the prompt. If the skill is already installed, skip the clone.

### Codex

```sh
git clone https://github.com/GoetiaWW/goetia-preflight.git "$HOME/.agents/skills/goetia-preflight"
```

```text
$goetia-preflight Review staging at 320px, 360px and 1440px in both languages.
Do not submit forms or publish. Flag anything you cannot verify.
```

### Claude Code

```sh
git clone https://github.com/GoetiaWW/goetia-preflight.git "$HOME/.claude/skills/goetia-preflight"
```

```text
/goetia-preflight Review staging at 320px, 360px and 1440px in both languages.
Do not submit forms or publish. Flag anything you cannot verify.
```

### Other assistants

Provide [SKILL.md](./SKILL.md) as instructions with the relevant project context. Share only sanitized examples. Browser checks require a browser. Record inaccessible pages as unverified. A release recommendation does not authorize deployment.

<p align="center"><img src="./assets/thread.png" width="460" alt=""></p>

<p align="center">
  <a href="https://github.com/GoetiaWW/goetialist">Goetia&nbsp;List</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiamode">GoetiaMode</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiasec">GoetiaSec</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiaspeed">GoetiaSpeed</a> &nbsp; &nbsp;
  <strong>Goetia&nbsp;Preflight</strong><br>
  <a href="https://github.com/GoetiaWW/goetiaui">GoetiaUI</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetia-ux">Goetia&nbsp;UX</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapixel">Goetia&nbsp;Pixel</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiapill">Goetia&nbsp;Pill</a> &nbsp; &nbsp;
  <a href="https://github.com/GoetiaWW/goetiacut">GoetiaCut</a>
</p>
