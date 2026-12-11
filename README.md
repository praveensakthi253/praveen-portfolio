# Praveen Sakthi: Portfolio

My personal portfolio site, covering my security, web and app development projects. It's a static site with no build step.

## Run locally

```bash
python3 -m http.server 8812
```

Then open http://localhost:8812.

## Structure

- `index.html`: home page
- `web-developer/`, `app-developer/`, `ui-ux-designer/`: project pages, each driven by a `PROJECTS` list in its `index.html`
- `graphic-designer/`: design work, driven by the `WORLDS` list
- `assets/`: images

## Deploy

`render.yaml` deploys it as a static site on Render (New → Blueprint).
