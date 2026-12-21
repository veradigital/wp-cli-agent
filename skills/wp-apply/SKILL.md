---
name: wp-apply
description: >-
  Apply WordPress core, plugin, and theme updates on one named site with a
  backup, a health check, a browser load, and a revert on failure. Use when
  someone says update, apply, or deploy the pending updates after status.
---

# wp-apply

One named site. The public page is the check: catch a fatal or a broken homepage, not a design review.

Run `wp-status` first if you do not already have the pending list.

Search-replace, database import, and cron stay in the WordPress skill `wp-wpcli-and-ops`. This skill is the live update.

## What to include

Include available core (minor and major), plugins with an update available, and themes with an update available, unless they named something to hold or a private inventory says to skip it.

Skip unregistered or unlicensed rows. WP-CLI cannot install those.

If `wp-status` reported that PHP cURL is failing and updates were discovered via server `curl`, use the PHP cURL fallback below instead of the normal `wp plugin update` and `wp theme update` commands.

Pantheon core is an upstream apply on Dev, done before plugins. SSH hosts run `wp core update` and `wp core update-db` first when core is behind, then health, then plugins and themes.

## Health

After every core, plugin, or theme change, and after each Pantheon deploy:

1. WP-CLI boots, `wp option get siteurl` works, and the site URL returns HTTP 200, 301, or 302 without a critical-error body.
2. Open that URL in a browser. Fail on a WordPress critical-error screen, a PHP fatal, a blank page, or a 5xx document.
3. Fail on an uncaught exception in the console. Ignore third-party tracker noise.
4. The homepage is enough. This is an error check.

Pantheon Dev and Test use the `pantheonsite.io` URL. Live and SSH hosts use the public URL.

CLI or browser failure: revert that change and check the URL again. Do not continue.

## Backup

Take a backup before the first write. Stop if it fails.

- **Pantheon.** Environment backup of code, database, and files on Live before a Live deploy. Do not also export the database with a plugin.
- **Anywhere else.** If WP Migrate DB is active, export a gzipped SQL file outside the web root. That is the database only. Code undo is still reinstalling the previous plugin or theme version.
- **No backup command and no export plugin.** Say so, then continue. Revert is reinstalling the old version.

## Pantheon

One plugin per Dev commit. One Test deploy. One Live deploy.

1. Backup Live.
2. Upstream on Dev if core is in the set. Health and browser.
3. On Dev, each plugin: record the old version, update, health and browser. Commit, or reinstall the old version on failure. Then themes.
4. Deploy Test. Health and browser. On failure, stop. Do not deploy Live.
5. Deploy Live. Health and browser. On failure, restore the Live backup or deactivate the plugin that just went out.
6. Deploy note: only what changed, for example `updated wp to 7.1, plugins and theme`. Do not name a plugin. Do not say the note is a copy from Dev.

## SSH, including WP Engine

Production, unless they asked for staging. Staging is a second apply of the same slugs. Do not copy staging onto production.

1. Backup, as above.
2. Core first if it is behind: `wp core update`, `wp core update-db`, health, browser. WP Engine core is the User Portal, not `wp core update`.
3. Each plugin or theme: record the old version, update, health and browser. On failure, `wp plugin install <slug> --version=<old> --force` (or the theme equivalent), activate if it was active, health and browser again, then skip that slug.
4. There is no Dev or Test hop. The files are already on the environment you updated.

## PHP cURL fallback

Use this when `wp-status` found that PHP cURL is broken (DNS threading errors, `getaddrinfo() thread failed to start`, or other cURL transport failures) but the server's native `curl` works. `wp plugin update` and `wp theme update` will fail or silently do nothing because they depend on PHP cURL to download packages. Download the packages with server `curl` and install them with `wp plugin install` or `wp theme install` instead.

1. Confirm server `curl` can reach the download endpoint:

   ```bash
   curl -sI https://downloads.wordpress.org/plugin/SLUG.VERSION.zip
   ```

2. For each plugin with a pending update, download the zip and install it:

   ```bash
   curl -sL -o /tmp/SLUG.zip https://downloads.wordpress.org/plugin/SLUG.VERSION.zip
   wp plugin install /tmp/SLUG.zip --force
   rm /tmp/SLUG.zip
   ```

   For themes, use the theme download URL and `wp theme install`:

   ```bash
   curl -sL -o /tmp/THEME.zip https://downloads.wordpress.org/theme/THEME.VERSION.zip
   wp theme install /tmp/THEME.zip --force
   rm /tmp/THEME.zip
   ```

3. For premium plugins and themes whose updates come from a vendor URL, pass the required auth header. Use whatever license key or token the site's private inventory provides:

   ```bash
   curl -sL -H "Authorization: Bearer TOKEN" -o /tmp/SLUG.zip "VENDOR_DOWNLOAD_URL"
   wp plugin install /tmp/SLUG.zip --force
   rm /tmp/SLUG.zip
   ```

   If the download URL or token is unknown, skip that plugin and report it as requiring a manual download.

4. After each install, run the same Health check as the normal flow: WP-CLI boots, the site URL returns HTTP 200/301/302 without a critical-error body, and the browser shows no fatal or blank page. Revert on failure the same way: `wp plugin install <slug> --version=<old> --force`.

5. After all installs, verify the installed versions match the expected update versions:

   ```bash
   wp plugin list --fields=name,version,status
   wp theme list --fields=name,version,status
   ```

6. Clean up any remaining zip files in `/tmp`.

The rest of the flow — backup before writing, one item at a time, health after each change, revert on failure, Broken Link Checker after success — still applies. The only difference is how the package reaches the server.

## After the site is healthy

If Broken Link Checker is installed, list undismissed broken URLs.

- A redirect: update the link in the post to the destination, then dismiss the row.
- The same URL opens: dismiss the row.
- A 404 or 410: search the site. One clear match gets retargeted. Otherwise unlink the anchor and keep the text, then dismiss the row and report what was unlinked.
- A row you could not verify: report it. Do not guess an edit.

If Broken Link Checker is not installed, skip it.

Report each plugin or theme as passed or reverted, whether the browser check passed, and where the backup went. Do not mention Terminus on an SSH host.
