---
lang: en-US
title: "Dashboard and System Updates"
sourceLocale: zh-CN
translationStatus: translated
translationSourceHash: 4eef83ae7f9aa22bdd30c96a9371a8e66a69236a20b960508167d3020643027d
---

<!-- i18n-source-locale: zh-CN; locale routes and page title are maintained independently. -->

# Dashboard and System Updates

The `Dashboard` summarizes gateway traffic, security blocks, DDNS, and tunnel status. It is useful for quickly checking whether the system is receiving traffic and whether any obvious problems have occurred recently. It does not replace request logs, long-term monitoring, or health checks provided by upstream services.

## View the Dashboard

At the top of the page, you can select `15 min`, `1 hour`, `6 hours`, `24 hours`, or `7 days`. The selected range affects cumulative ingress and egress traffic, security trends, and the network traffic chart. Realtime ingress, realtime egress, and the current online count always reflect the present state.

The main areas are:

| Area | What it shows |
| --- | --- |
| Realtime and cumulative traffic | Current send and receive rates, plus total ingress and egress traffic within the selected range |
| Security blocking | Login failures, the number of scanner-blacklisted IPs, WAF detection and blocking events, and their trends |
| Entry status | DDNS provider, most recent address, update scope, latest check, and additional-domain status |
| Tunnel entry | FRP and Cloudflared runtime status, the default tunnel, and PID when running in NAT traversal mode |
| Network traffic trend | Ingress and egress time series for the selected range |

You can hide the `Entry status` card under `System settings → Features`. The tunnel area appears only in NAT traversal mode and when the current platform supports FRP or Cloudflared.

When troubleshooting, check the Dashboard in this order:

1. After adding a mapping, connect from an external network and confirm that the online count, realtime rate, or traffic chart changes.
2. If security blocks increase, open the Event Center, scanner blacklist, or WAF logs to identify the source.
3. If DDNS is not updating, open the DDNS page and compare the latest check, address source, and update logs.
4. If a tunnel is shown as stopped, select its card to open the tunnel page and inspect the process status and logs.
5. If only one domain is failing, check that Host's mapping, certificate, access policy, and upstream target.

Traffic from the local device or LAN does not prove that the public entry point works. When testing authentication, reverse proxying, or tunnels, retry through a genuine external connection such as a mobile network.

## View online user IPs

Open the online-user entry on the dashboard to see recently active signed-in identities grouped by IP, location, and last activity. You can sort by activity, browse pages, and refresh manually. One IP may represent several identities; IP counts are not user counts or a count of all visitors or devices. Failed refreshes retain the last successful snapshot with a stale-data warning.

Each IP row also groups device icons and counts by client platform, such as Windows, macOS, iPhone, or Android. Multiple entries of the same type show `×count`; hover or focus the icon for details. Types come from client information and help identify recent activity. They are not an inventory of physical devices or a count of distinct users. Unrecognized clients appear as unknown devices.

## Change the Admin Console Color

From the upper-right corner of the Dashboard, you can choose `Default`, `Hermes orange`, `Prussian blue`, or `Dynamic white`. This is saved as the system-wide theme color for the admin console. It is independent of the light/dark appearance setting and does not change the authentication page or upstream applications.

## How the Update Page Varies by Deployment

Path: `System settings → Update`. Every deployment shows the current version, latest version, check results, and release notes, plus quick links to the official website, documentation, and GitHub project. Release notes safely render Markdown headings, lists, emphasis, HTTPS links, and GitHub-style `NOTE`, `TIP`, `IMPORTANT`, `WARNING`, and `CAUTION` alert blocks. They are not arbitrary HTML pages; remote images and unsafe protocols do not become executable content. After the admin console loads, it also shows the current version in the sidebar and checks for updates periodically. When a new version is found, a banner at the top opens the update page for the release notes; only the native fnOS FPK offers in-browser installation from that banner. Synology DSM 7 SPKs are installed through Package Center, while the native Windows edition is installed by the separate `fn-knock Windows Manager`; neither is updated from the web page.

| Deployment | What the update page can do | How to upgrade |
| --- | --- | --- |
| Native fnOS FPK | Check, download, verify, and install with one click | Run `One-click update` on the page; the app restarts |
| Docker Compose | Check the version and view release notes | Pull the release image and recreate the container |
| OpenWrt | Check the version and view release notes | Install an `.ipk` or `.apk` matching the firmware format and architecture |
| Linux (systemd / OpenRC) | Check the version and view release notes | Run `sudo knock update` |
| macOS 13+ (Intel / Apple Silicon) | Check the version and view release notes | Run `sudo knock update` |
| Synology DSM 7 SPK | Check the version and view release notes | Download the SPK for the correct architecture and update it manually in Package Center |
| Windows x86_64 | Check the version and view release notes | Check for and install updates from `fn-knock Windows Manager` or its tray menu |

Do not try to install an FPK from the update page on Docker, OpenWrt, or Synology. The page marks in-app updates as unsupported on those deployments. On Windows, use the desktop manager instead of trying to install through the web update page.

## Update a Native fnOS FPK

Check for a new version under `System settings → Update`. When an update is available, the page downloads the FPK for the device architecture, verifies the file, and then installs it through fnOS App Center before restarting the app. The page shows progress during download, verification, and installation; do not close it during the installation stage.

An in-app update of the standard FPK preserves the Cloudflare origin port. Older installations that never configured it keep `17999`. If a previous update stopped after uninstalling the app and App Center shows it as uninstalled, keep the application data and manually install the latest stable standard FPK for your device architecture. Then check the ports and gateway status.

The admin console and gateway are briefly unavailable during the update. The page waits until the new backend reports that it is ready, then loads the new frontend through a cache-isolated URL. If the browser still requests an old JavaScript chunk that has been replaced, the console performs at most one guarded automatic refresh, avoiding both a blank page and a reload loop. Only if that automatic recovery fails does it ask you to reload manually. If automatic reconnection times out, the installation has not necessarily failed; reopen the app from the fnOS desktop and inspect its runtime state.

Before switching packages, the installer validates and puts the new package's lifecycle entry points in place, then asks fnOS App Center to stop the old instance. After installation, it waits for App Center state changes and retries startup when needed. Shutdown uses a bounded check for managed FN Connect WAF rules: a temporarily unreadable firewall state is recorded as a warning and shutdown continues, while a confirmed managed rule that remains and cannot be removed aborts the update. This avoids false timeouts caused by App Center state lag or firewall lock contention without ignoring a genuine process-stop failure.

Export a configuration backup before starting. After completion, verify the running application, authentication settings, and gateway entry points. If menus or styling still clearly match the previous frontend, reopen the app from the fnOS desktop first. Clear only this site's browser cache if the problem remains; do not remove the application data directory.

## Session Recovery When Accessing the Console Through the Gateway

When the admin console is exposed as a protected subdomain mapping, its gateway session can expire while the page remains open. If an API request then has no response, the console performs a no-cache authentication probe. Only a confirmed unauthenticated state redirects to the authentication page, with the current console page preserved as the return target. This does not require exposing the raw management port publicly.

A normal network outage, gateway restart, or unreachable upstream is not treated as an expired session based on one failed request. If no redirect occurs or access still fails after signing in, check network and gateway health before reviewing the authentication Host, cookie scope, and return URL. Repeated refreshes do not fix an actual connectivity failure.

### SQLite Protection During an Update

An in-app installation on the standard fnOS FPK first checkpoints the SQLite WAL, runs a quick integrity check, and creates a verified, consistent `fn-knock.sqlite3.pre-update.bak` snapshot in the data directory. After this preflight succeeds, subsequent writes temporarily use stricter synchronization. A failure at any step aborts installation before the program files are switched.

A normal service stop also waits for background work to finish and checkpoints the WAL again. Package scripts on fnOS, OpenWrt, and Synology allow SQLite to complete its graceful shutdown. If the process cannot stop, upgrade or uninstall exits with an error instead of replacing files while the old process is still writing.

The pre-update snapshot resides beside the active database and only reduces risk during the update transition. It is not an independent backup and does not replace a `.knock` export, a data-directory backup, or a system snapshot. Keep an off-device backup as described by the deployment guide.

## Update Docker Compose

Run the following commands from the deployment directory:

```bash
cd /opt/fn-knock
docker compose pull
docker compose up -d
docker compose ps
```

If `.env` pins `FN_KNOCK_IMAGE` to a version tag, change it to the target version first. A container image is not a data backup: back up the persistent volumes `fn_knock_gateway` and `fn_knock_data` before upgrading.

## Update Linux

For a standard Linux installation, run:

```bash
sudo knock update
```

The command compares the local and online versions, downloads and verifies the release package, and deploys it into the version directory. You can also confirm a reinstall when the versions match. If the new version fails its health check, the command restores the previous program, service scripts, and start/stop state. To return to the retained previous version, run `sudo knock rollback`. You should still back up `/etc/fn-knock` and `/var/lib/fn-knock` before updating.

## Update macOS

Run in Terminal:

```bash
sudo knock update
```

The command downloads and verifies the package for the current Mac architecture, switches versions, and checks the LaunchDaemon and admin service. If the new version is not ready, it restores the version links, management command, service configuration, and previous running state. Use `sudo knock rollback` to return to the retained previous version. Export an application backup first; see [Deploy on macOS](/en/quick-start/macos-deployment) for paths and uninstall behavior.

## Update OpenWrt

First choose a new package that matches both the firmware's package manager and the target architecture, then run:

```bash
# Firmware using opkg
opkg install --force-reinstall /tmp/fn-knock_*.ipk

# Firmware using apk
apk add --allow-untrusted /tmp/fn-knock_*.apk

/etc/init.d/fn-knock status
```

If `/tmp` contains multiple versions, replace the wildcard with the complete filename.

Use `--allow-untrusted` for a local `.apk` only when the package came from a trusted release channel. The upgrade preserves `/etc/config/fn-knock`, `/etc/fn-knock/gateway`, and `/etc/fn-knock/data`; back them up beforehand anyway. If an older installation still uses the default `/var/lib/fn-knock`, the installer copies it to the new directory and updates UCI. A custom data directory is not forced to migrate. Do not delete the old directory until sign-in, configuration, and existing data have been verified.

## Update a Synology DSM 7 SPK

After reviewing the version and release notes under `System settings → Update`, download the SPK matching your Synology model's architecture and perform a manual update through DSM Package Center. The web page does not install or restart the package on behalf of DSM.

Export an app backup first. Package data is stored in `/var/packages/fn-knock-synology/var`. After the upgrade, reopen the package from the DSM desktop and check that the version, authentication settings, and gateway access have recovered.

The Synology package hardens gateway readiness and configuration synchronization during cold boot. Even if an unstable instance cannot currently start, install the latest SPK for the same architecture from the current release channel directly over it in Package Center. Do not uninstall the package or remove its data directory just to restore startup.

## Update Windows x86_64

Open `fn-knock Windows Manager` and select `Check for updates`, or run the same action from the system tray menu. When the manager downloads the Windows installer, it verifies the download source, file size, and SHA-256 before launching it. The web `System settings → Update` page is for viewing version information and release notes only.

The installer temporarily stops the service and validates program and data recovery snapshots. If the new program is not ready, it attempts to restore the previous program and runtime data. Failed recovery preserves snapshots and diagnostics: resolve storage or permission errors before retrying, and do not delete recovery material. Export an app backup before updating. `%ProgramData%\FnKnock` survives uninstall or upgrade and contains sensitive configuration, SQLite, and certificates. See [Windows Deployment](/en/quick-start/windows-deployment) for diagnostics.

## Check Every Update

1. Confirm that you can sign in to the admin console and that the current version is correct.
2. Confirm that the gateway domain or port is reachable from a genuine external network.
3. Verify that the current mode, certificates, mappings, and authentication rules still match your intended configuration.
4. Check that any FRP, Cloudflared, or other upstream reverse-proxy connection in use has recovered.
5. Confirm that the Event Center, request logs, and WAF logs continue to receive new records.

Updating `fn-knock` does not replace host system updates or backups. The public gateway, certificates, DNS, and application services each have separate failure modes and should be verified independently after an update.

Continue reading:

- [Request Logs](/en/guide/request-logs)
- [Deploy with Docker Compose](/en/quick-start/docker-deployment)
- [Deploy on OpenWrt](/en/quick-start/openwrt-deployment)
- [Deploy on macOS (Intel / Apple Silicon)](/en/quick-start/macos-deployment)
- [Deploy on Synology DSM 7 (x86_64 / ARM)](/en/quick-start/synology-deployment)
- [Deploy on Windows (x86_64)](/en/quick-start/windows-deployment)
