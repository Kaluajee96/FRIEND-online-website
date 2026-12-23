# FRIEND online — Add Friend Minecraft Mod Website

The public, English-only landing page for the FRIEND online Minecraft Java + Fabric mod.

## Website
- Live URL: https://kaluajee96.github.io/FRIEND-online-website/
- Main page: `index.html`
- Artwork: `assets/voxel-adventure.svg`, `assets/players-preview.svg`
- Search engine files: `robots.txt`, `sitemap.xml`
- SEO: canonical URL, SoftwareApplication structured data, English title/description and Open Graph metadata.

## Publish
The `.github/workflows/deploy.yml` workflow deploys this repository to GitHub Pages whenever a commit is pushed to `main`.

## Important product facts
- Current builds target Minecraft Java 1.21.1 and 1.21.11 with Fabric.
- Fabric API is required.
- The Players directory lists registered accounts on the same FRIEND online backend. It does not track JAR downloads or automatically identify downloaders.
- Players need to register and connect to the same compatible WebSocket backend to appear in the directory.
- A public hosted backend is not included yet. Real two-player world joining still needs final in-game verification.
