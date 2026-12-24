<div align="center">
  <img src=".github/icon.svg" width="90" alt="">
  <h1>Quick New Page</h1>
  <p>Add several Figma pages at once by typing their names.</p>
  <p><a href="https://www.figma.com/community/plugin/841200074370852792/Quick-New-Page">Get it on Figma</a></p>
</div>

## Install

Open [Quick New Page on Figma Community](https://www.figma.com/community/plugin/841200074370852792/Quick-New-Page) and save it to your plugins.

## Use

Run the plugin, type the page names with commas between them, and press Add:

```text
Cover, Research, Wireframes, Final
```

Figma's Starter plan allows three pages per file, so the plugin stops there and tells you.

## Develop

```bash
npm install
npm run watch
npm run build
```

Then import `manifest.json`, which the build creates, in Figma under Plugins → Development.

## License

[MIT](LICENSE) © [Afnizar Nur Ghifari](https://afnizarnur.com)
