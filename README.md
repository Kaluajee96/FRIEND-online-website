# FRIEND online website

This is the public landing page for the FRIEND online Minecraft Java + Fabric mod.

## Website
The page is a static Hindi/English site in `index.html`.

## GitHub Pages setup
1. Open **Settings → Pages** for this repository.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow in `.github/workflows/deploy.yml` deploys the site on pushes to `main`.
4. Once the first deployment succeeds, the public website URL will appear in the workflow run and Settings → Pages.

## Project notes
- Current CI build targets Minecraft Java 1.21.1 and 1.21.11 with Fabric.
- Fabric API is required.
- Login, online friends and world relay need a compatible FRIEND online WebSocket backend. A public hosted backend is not included yet.
- A live two-player Minecraft session still needs final in-game verification.
