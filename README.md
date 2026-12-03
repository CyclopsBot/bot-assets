# bot-assets

Attribution banners for Threebot's Bots, shown at the top of pull requests and comments a Bot writes on Trashcan's behalf.

Each Bot has a folder named by its slug, holding `signature-light.svg` and `signature-dark.svg`. Link them with a `<picture>` so GitHub shows the one that matches the reader's theme:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CyclopsBot/bot-assets/main/{slug}/signature-dark.svg">
  <img src="https://raw.githubusercontent.com/CyclopsBot/bot-assets/main/{slug}/signature-light.svg" alt="Sent by {name} on behalf of Trashcan" width="{width}" height="44">
</picture>
```

Every banner is 44 px tall. The width differs per Bot and is the `width` attribute of each SVG.
