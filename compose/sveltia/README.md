# Sveltia CMS — Idle Curiousity

A static Sveltia CMS installation served by stock Nginx. No database, backend, custom Nginx configuration or runtime CDN script is required. GitHub stores the blog content; the browser talks directly to GitHub.

## Layout

Keep this package in `~/personal-cloud/sveltia`. The deployed web root is `$HOME/personal-cloud-data/sveltia` and contains only public-facing static files: `index.html`, `config.yml`, and `assets/sveltia-cms.js`. Never put credentials, backups or private files in this web root. The `site/` directory here is the version-controlled source for the HTML and configuration.

## 1. Prepare the deployment

Requires Docker Compose v2, curl and an existing GitHub repository. Run from this package directory as the normal user (not via sudo with a different HOME).

```sh
mkdir -p "$HOME/personal-cloud-data/sveltia/assets"
```

Edit `site/config.yml` to specify the actual repository, branch and Astro content schema. In particular check date, cover, draft and tag field names/types and the content directory. The supplied schema is illustrative, not verified against your theme. Your Astro build must exclude drafts from all listings, routes, RSS and sitemap as appropriate. Direct saves commit to the configured branch even when the draft field is true.

Deploy the static files explicitly after reviewing changes:

```sh
install -m 644 site/index.html "$HOME/personal-cloud-data/sveltia/index.html"
install -m 644 site/config.yml "$HOME/personal-cloud-data/sveltia/config.yml"
```

## 2. Install a pinned Sveltia release

Choose a reviewed exact version from https://github.com/sveltia/sveltia-cms/releases . The bundle is intentionally not included in this archive. Replace `X.Y.Z` with the selected release version (without a leading v). The command downloads the classic script distribution documented by Sveltia. Inspect and verify it against trusted release or package integrity information before use; a locally computed checksum alone does not establish authenticity.

```sh
VERSION=X.Y.Z
DEST="$HOME/personal-cloud-data/sveltia/assets/sveltia-cms.js"
curl --fail --location --silent --show-error \
  "https://unpkg.com/@sveltia/cms@${VERSION}/dist/sveltia-cms.js" \
  -o "${DEST}.tmp" && mv "${DEST}.tmp" "$DEST"
```

Record the version and checksum in your infrastructure repository, outside the served directory. Repeat deliberately for upgrades. Retain the previous verified bundle outside the web root for rollback. The Nginx image tag is floating by default; pin a reviewed digest in `.env` for reproducibility. Local hosting removes the runtime CDN dependency for the main bundle, not necessarily every external resource the CMS may use.

## 3. Start and verify

```sh
docker compose config
docker compose up -d
docker compose ps
curl -fsS http://127.0.0.1:8085/
curl -fsS http://127.0.0.1:8085/config.yml
curl -fsSI http://127.0.0.1:8085/assets/sveltia-cms.js
```

Nginx serves index.html from its default document root. The browser loads the local JavaScript and Sveltia fetches config.yml from the same directory. No environment substitution occurs in either file; edit the YAML directly. `.env` configures only Compose.

For remote testing: `ssh -L 8085:127.0.0.1:8085 mgt-1`, then open http://localhost:8085 on your Mac.

## 4. Authentication

Create a fine-grained GitHub PAT scoped to the blog repository, with Contents read/write and Metadata read; grant Pull requests read/write only if needed for an editorial workflow. Use a sensible expiry. Enter it in Sveltia's access-token sign-in interface, never in the served files or Compose environment. Browser-side credentials are sensitive; use trusted devices and HTTPS. Branch protection must permit the chosen publishing workflow. See https://sveltiacms.app/docs/backends/github for current requirements.

## 5. Remote access

Recommended: Cloudflare Tunnel with hostname `write.idlecuriousity.net`, origin `http://127.0.0.1:8085` if cloudflared runs on the host. Require Cloudflare Access authentication and restrict to your identity. If cloudflared runs in a container, loopback is that container, not the host; use a shared Docker network and origin `http://sveltia:80` instead, adapting Compose to join the existing network. Alternatively use Tailscale Serve to proxy the loopback port over tailnet HTTPS. Do not expose port 8085 publicly.

## 6. Operations

- Change content fields in `site/config.yml`, commit the change, then copy it into the data directory as above. Reload the browser; no container restart is needed for static file changes.
- Back up the data directory and retain the verified bundle/version. GitHub is the canonical store for posts and images, so back up that repository separately.
- Update Nginx with `docker compose pull && docker compose up -d` after reviewing the selected image.
- Troubleshoot with `docker compose logs sveltia`, browser developer tools and the three HTTP checks above. A healthy container does not guarantee GitHub authentication or a valid content schema.
- Stop with `docker compose down`; the bind-mounted files and Git content remain intact.

## References

- https://sveltiacms.app/docs/start
- https://sveltiacms.app/docs/config-basics
- https://sveltiacms.app/docs/backends/github
- https://sveltiacms.app/docs/releases

## Validation status

YAML and package structure checked locally. Docker execution, browser initialization, GitHub authentication and Astro publishing have not been tested against your environment.
