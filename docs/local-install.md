# Local install

Build the plugin and install only the runtime files:

```bash
npm install
npm run build
mkdir -p "<vault>/.obsidian/plugins/script-viewer"
cp main.js manifest.json styles.css "<vault>/.obsidian/plugins/script-viewer/"
```

Replace `<vault>` with the path to your vault. Then enable `script-viewer` in `.obsidian/community-plugins.json` or through the Community plugins settings screen.
