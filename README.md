# wordpress-test-cc

A **real, deployable** WordPress + WooCommerce site used to exercise
the `cloudways-mcp-server` deploy toolset end-to-end from Cursor.

Previous versions of this repo contained detection-only stub files
(~5 KB total). Those stubs passed the server-side detection rules but
produced a white screen when Cloudways cloned them into the app's web
root, because they replaced the real WordPress install with empty
shells. This revision fixes that by shipping the full official
WordPress core plus the full official WooCommerce plugin.

## What's in the tree

- **WordPress core** (`7.0.2`) from `wordpress.org/latest.tar.gz`:
  the 15 root PHP files (`index.php`, `wp-load.php`, `wp-settings.php`,
  `wp-login.php`, `wp-config-sample.php`, etc.), the full `wp-admin/`
  (~900 files) and `wp-includes/` (~1500 files) directories, the
  `akismet/` and `hello.php` plugins, and the default themes
  (`twentytwentythree/`, `twentytwentyfour/`, `twentytwentyfive/`).
- **WooCommerce** (`10.9.4`) from
  `downloads.wordpress.org/plugin/woocommerce.latest-stable.zip`:
  the full plugin under `wp-content/plugins/woocommerce/`, including
  `includes/`, `assets/`, `packages/`, `templates/`, `i18n/`, `src/`,
  and — critically — the Composer `vendor/` directory that WooCommerce
  needs at runtime.
- **Custom pieces** kept from the previous fixture:
  - `.php-version` (`8.2`) — feeds the server's `VersionExtractRule`.
  - `wp-content/themes/twentytest/` — five-file minimal theme
    exercising the `wp_themes_dir_nonempty` rule alongside the shipped
    default themes.
  - `.gitignore` — anchors `/vendor/` to the repo root so Woo's own
    `wp-content/plugins/woocommerce/vendor/` stays tracked; ignores
    `wp-config.php`, `wp-content/uploads/*`, `wp-content/languages/`,
    `wp-content/mu-plugins/`, cache/backup dirs, `.env*`.

**Size.** ~163 MB on disk, ~10,100 files, ~30 MB compressed after
git-pack. No individual file exceeds ~10 MB, so no LFS is required.
The first push takes ~30–60s on a normal connection; subsequent
`git pull` deltas are small.

## What triggers this from the MCP deploy toolset

`deploy_detect` should classify the workspace as
`framework=wordpress, app_type=woocommerce, php_version=8.2` with
strong evidence:

- `wp_core_file:wp-config-sample.php` (+3)
- `wp_core_file:wp-load.php` (+3)
- `wp_core_file:wp-settings.php` (+3)
- `wp_core_file:wp-login.php` (+3)
- `wp_core_dir:wp-admin` (+2)
- `wp_core_dir:wp-includes` (+2)
- `wp_core_dir:wp-content` (+2)
- `wp_themes_dir_nonempty` (+2) — four themes now
- `woocommerce:plugin_file` (flag)
- `woocommerce:plugins_dir` (flag)
- `php_version:.php-version` → `"8.2"`

Total framework score: 20 (`min_score_to_match=3`).

## Redeploy contract

The Cloudways app already exists (server `1617976`, app linked to
`origin/main`), so the deploy state machine drives `git_pull`, not
`git_clone`. In `deploy_start(dry_run=true)` the returned `plan`
should list `git_pull` as the next Cloudways step.

Reasons a redeploy after this commit fixes the white screen:

1. The `git_pull` overlays the real WordPress core over the stubs.
2. Everything PHP needs to bootstrap (`wp-load.php`, `wp-settings.php`,
   `wp-includes/*`) is now the real thing.
3. WooCommerce is available for activation from `Plugins → WooCommerce`
   in wp-admin.

## Post-deploy: one manual step for wp-config.php

`wp-config.php` is intentionally not tracked in git (it holds the
database password). After the redeploy finishes:

**Option A — WordPress installer (fastest).** Visit
`https://<app-url>/wp-admin/install.php`. WordPress detects that
`wp-config.php` is missing and walks you through the four-field setup
form. Get the DB credentials from the Cloudways dashboard (Application
→ Access Details) or via the MCP `app_credentials_list` tool. The
installer writes `wp-config.php` for you.

**Option B — SSH copy.** SSH into the Cloudways app, then:

```bash
cd applications/<app-name>/public_html
cp wp-config-sample.php wp-config.php
# edit DB_NAME / DB_USER / DB_PASSWORD / DB_HOST with the Cloudways-
# provided values, then save.
```

Either option leaves `wp-config.php` on the server only (not in git),
which is the correct security posture.

## Activating WooCommerce

Once WordPress is running:

1. Log into `/wp-admin`.
2. `Plugins → Installed Plugins → WooCommerce → Activate`.
3. WooCommerce runs its five-page setup wizard (store address,
   currency, industry, product types, business details). None of
   this is captured in git — it lives in the database.
4. WooCommerce's own default WordPress theme (`twentytwentyfive`) is
   fully compatible; the `twentytest` theme in this repo is not
   Woo-aware and is only kept as a detection-rule fixture.

## Rolling back

The stub commit `06d4660` is still in git history. If the
real-WordPress deploy misbehaves for a reason unrelated to
`wp-config.php`, `git revert HEAD && git push` restores the earlier
tree and the redeploy will pull the stubs back. (You almost certainly
want the real WP, though.)

## Non-goals

- This repo does **not** automate `wp-config.php` generation from
  Cloudways-provided DB credentials. That would be a nice addition to
  the deploy state machine and is called out in
  `cloudways-mcp-server/docs/deploy/README.md` as future work.
- This repo does **not** track WooCommerce Storefront or any premium
  Woo extensions.
- The `twentytest` theme is not a real theme — do not activate it in
  production.
