# bot-assets

Attribution banners for Threebot's Bots. A Bot's pull request description ends with its banner, with nothing after it; comments carry no banner. The monorepo's `Bot attribution` check holds PRs to this, as AGENTS.md describes under "Bot attribution".

Each Bot has a folder named by its slug, holding `signature-light.svg` and `signature-dark.svg`. Link them with a `<picture>` so GitHub shows the one that matches the reader's theme:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CyclopsBot/bot-assets/main/{slug}/signature-dark.svg">
  <img src="https://raw.githubusercontent.com/CyclopsBot/bot-assets/main/{slug}/signature-light.svg" alt="Sent by {name} on behalf of Trashcan" width="{width}" height="44">
</picture>
```

Every banner is 44 px tall. The width differs per Bot and is the `width` attribute of each SVG.
