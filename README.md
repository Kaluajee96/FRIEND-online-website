# FRIEND online — Add Friend Minecraft Mod Website

The public, English-only landing page for the FRIEND online Minecraft Java + Fabric mod.

## Website
- Live URL: https://kaluajee96.github.io/FRIEND-online-website/
- Main page: `index.html`
- Original artwork: `assets/voxel-adventure.svg`, `assets/players-preview.svg`
- Direct downloads: `downloads/`
- Search engine files: `robots.txt`, `sitemap.xml`
- SEO: canonical URL, SoftwareApplication structured data, English title/description and Open Graph metadata.

## Direct download behaviour
The website deploy workflow downloads the latest successful JAR assets from the mod project's `latest` release and publishes them into this site's `downloads/` folder. The two version buttons point to same-origin URLs under this website, so visitors download the JAR without opening GitHub.

The workflow runs on website changes, manual dispatch and daily scheduled refresh. The mod build workflow must have uploaded both release assets before the site refresh can succeed.

## Publish with GitHub Pages
The `.github/workflows/deploy.yml` workflow publishes the static website and its JAR files to the `gh-pages` branch.

1. Open **Settings → Pages**.
2. Under **Build and deployment → Source**, choose **Deploy from a branch**.
3. Select **gh-pages** and **/(root)**.
4. Save. GitHub Pages serves the site at the URL above.

## Important product facts
- Current builds target Minecraft Java 1.21.1 and 1.21.11 with Fabric.
- Fabric API is required.
- The Players directory lists registered accounts on the same FRIEND online backend. It does not track JAR downloads or automatically identify downloaders.
- Players need to register and connect to the same compatible WebSocket backend to appear in the directory.
- A public hosted backend is not included yet. Real two-player world joining still needs final in-game verification.
