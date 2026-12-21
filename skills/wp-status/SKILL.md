---
name: wp-status
description: >-
  Read WordPress version, visitor PHP, and pending plugin and theme updates
  for one named site before any apply. Use when starting a site, or when
  someone asks what is on the site or which updates are pending.
---

# wp-status

Read-only. Do not update anything in this skill.

If the site name is unknown, ask. Do not invent a host.

## Run

On SSH:

```bash
wp core version
wp core check-update
wp plugin list --fields=name,status,version,update_version,update
wp theme list --fields=name,status,version,update_version,update
```

On Pantheon, prefix with `terminus wp <site>.<env> --`. Also list upstream updates. The dashboard upstream version and the WordPress.org version can differ. Report both.

## Verify outbound HTTP

WordPress checks for updates by calling `api.wordpress.org` through PHP cURL (`wp_remote_get`). If PHP cURL is broken — for example, a DNS threading error like `getaddrinfo() thread failed to start` — WordPress silently swallows the error and reports no updates. WP-CLI inherits this behavior, so the plugin and theme lists above can show `update=none` for everything even when updates exist.

After the Run commands, test that PHP can actually reach the update server:

```bash
wp eval "var_export(wp_remote_get('https://api.wordpress.org/core/version-check/1.7/'));"
```

If the result is a `WP_Error` — look for `cURL error`, `getaddrinfo`, or any HTTP transport failure — PHP outbound HTTP is broken. Cross-check with the server's native `curl`:

```bash
curl -sI https://api.wordpress.org/core/version-check/1.7/
```

If server `curl` returns HTTP 200 but the `wp eval` returned an error, the update list from the Run step is unreliable. Do not trust it. Say that PHP cURL is failing, show the error, and discover the real pending updates with server `curl`:

```bash
curl -s "https://api.wordpress.org/plugins/info/1.2/?action=plugin_information&request[slug]=SLUG&request[fields][version]=1" \
  | grep -oP '"version"\s*:\s*"\K[^"]+'
```

Run that for each installed plugin slug. Compare the API version to the installed version. Report every plugin where the API version is newer as a pending update, alongside any the WP-CLI list already showed.

If both `wp eval` and server `curl` fail, outbound HTTP is broken at the network level. Say so and stop.

## Show

1. **WordPress.** Installed version and every available bump, minor and major.
2. **PHP.** The version visitors run (Site Health, the host panel, Pantheon env info, or the WP Engine API). If the only number you have is `php -v` over SSH, label it CLI PHP and say visitor PHP is unknown. Do not present the CLI version as the visitor version.
3. **Plugins.** Rows with an update available. Rows the host marks unavailable are unregistered or unlicensed. Say that WP-CLI will not install those until they are licensed.
4. **Themes.** Same split: available versus unregistered.
5. **Outbound HTTP.** If PHP cURL failed, say so and show the error. List the updates discovered via server `curl` that WP-CLI missed. If PHP cURL passed, you may omit this line.

If a private inventory lists plugins to skip, mention them. Do not treat that list as a decision for this run unless the person already said to skip them.

## Then stop

Wait until they say what to apply. Updating is `wp-apply`: one change at a time, then the public URL, then revert on failure.
