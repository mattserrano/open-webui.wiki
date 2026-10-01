Open WebUI developer references are located [here](https://docs.openwebui.com/getting-started/advanced-topics/development/).

To build and run with npm/uv, instead of pip:

```bash
nvm use 22
nom ci
npm run dev
```

To build to backend:

```bash
uv sync
npm run build
```