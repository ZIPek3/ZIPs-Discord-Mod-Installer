<p align="center">
  <img src="build/icon_128.png" width="88" alt="ZIP logo">
</p>

<h1 align="center">ZIP's Discord Mod Installer</h1>

<p align="center">
  Install client mods, manage plugins and themes, and repair Discord after updates on Windows x64.
</p>

<p align="center">
  <a href="https://github.com/ZIPek3/ZIPs-Discord-Mod-Installer/releases/latest"><strong>Download for Windows</strong></a>
  &nbsp; · &nbsp; <a href="#getting-started">Getting started</a>
  &nbsp; · &nbsp; <a href="#repair-after-a-discord-update">Repair guide</a>
  &nbsp; · &nbsp; <a href="https://github.com/ZIPek3/ZIPs-Discord-Mod-Installer/issues">Report a problem</a>
</p>

![Marketplace showing enabled and disabled plugins across Endcord, Equicord and Vencord](docs/marketplace.png)

## Getting started

Choose a build from [GitHub Releases](https://github.com/ZIPek3/ZIPs-Discord-Mod-Installer/releases).

| Build | Best for | App updates |
| --- | --- | --- |
| **Setup** | Regular use with Start menu and shortcut options | Checks for signed releases and installs verified updates on exit |
| **Portable** | Running directly from an EXE | Download a newer EXE manually |

Both builds use local folders for settings, backups and client files. The Windows builds are self-signed, so Windows may display an unknown-publisher warning. Check the download source before running either file.

1. Install Discord desktop and open it once.
2. Launch ZIP and select **Stable**, **PTB** or **Canary**. Use one client mod per channel.
3. Open **Tools & detect** to check your installation. Source builds require Git, Node.js and pnpm.
4. Open **Install client mod**, choose your client and follow the prompts. If you already have a working mod, go straight to **Marketplace**.
5. Check **Install to** before installing a plugin. The channel determines the destination. Catalog filters only change what you browse.

> [!IMPORTANT]
> Save your work before installing or repairing a client. Some operations close Discord. Only install code you trust. Format and dependency checks cannot guarantee safety or compatibility.

## Supported clients

| Client | Plugin support |
| --- | --- |
| Endcord, Equicord, Vencord | Bundled plugins, compatible Git repositories and local folders containing `index.ts` or `index.tsx` |
| BetterDiscord | Store downloads and local `.plugin.js` files, with a shared plugins folder |
| Custom | Compatible source projects with `build` and `inject` scripts and a Vencord-style plugin layout |

Plugins made for another client may fail to build or behave differently. Custom installations require manual verification in Discord.

## Marketplace and Plugin Library

Search all four catalogs together or filter by client. A bundled index keeps search and plugin details available offline. Downloads and catalog refreshes require internet access.

Marketplace reads the selected client's Library status. **Manage** opens an existing plugin's card. A plugin listed under several catalogs can share the same status because each listing targets the same local client.

![Plugin Library showing a Git plugin with an enable switch, build status, update, repair and remove controls](docs/plugin-library.png)

- **Added** shows user plugin folders or BetterDiscord files. **Enabled**, **Disabled** and **All** include saved client settings.
- **Update** pulls changes for Git plugins. Use **Replace** for local copies. Bundled plugins update with their client.
- **Repair** rebuilds with existing plugin files. **Remove** backs up the selected plugin before removal.
- **Themes** imports CSS files and manages enabled themes. Disable a theme before removing it.

**Enabled** reflects saved settings. **Build verified** means the installer found the plugin in the checked build for that channel. Confirm runtime behavior inside Discord.

## Repair after a Discord update

Close older ZIP windows before starting a repair. Versions through 2.2.2 can keep the Discord archive locked after an update.

1. Open **Home** and review the detected client and channel.
2. Choose **Fix all** to preview detected repairs, or open **Update & repair** to target one channel.
3. For source clients, choose **Update & reinject**. ZIP preserves existing user plugins and checks the rebuilt files. If a separate installer opens, select **Install** for the same channel.
4. For BetterDiscord, choose **Repair** in its official installer.
5. Reopen Discord and check **Settings → Plugins**. Review **Diagnostics** if anything is missing.

**Cancel** stops supported downloads and builds. Protected writes must finish. Failed operations can restore managed plugin and build folders. Recovery does not reverse external installers, Git source changes, system tools or Discord updates.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Plugin missing in Discord | Verify the channel, check **Plugin Library** for build issues and confirm the plugin is enabled in Discord. |
| Build fails | Open **Tools & detect**, check Git, Node.js and pnpm, then expand the technical log for the first error. |
| Catalog looks outdated | The app uses its saved index when a provider is unavailable. Retry later with an internet connection. |
| Settings change fails | Quit Discord completely, including its system tray icon, then retry. |

Open **Work folder** to find local source files, backups and history under `%USERPROFILE%\DiscordPluginInstaller`. Client settings and themes typically live under `%APPDATA%`.

When [reporting an issue](https://github.com/ZIPek3/ZIPs-Discord-Mod-Installer/issues), include your app version, client, Discord channel, steps to reproduce and **Diagnostics → Copy diagnostics** output. Remove personal paths, tokens and private repository URLs from logs before sharing.

## Development

This public repository hosts Windows releases and documentation. The following instructions are for maintainers with access to the source project.

With Windows x64, Node.js, npm and Git installed, run these commands from the repository root.

```powershell
npm ci
npm start
```

### Tests

```powershell
node manager-test.cjs
node features-test.cjs
node plugin-test.cjs
node client-source-test.cjs
node catalog-test.cjs
```

Use `node catalog-test.cjs --live` to check real plugin downloads in temporary folders. Run `npm run catalog:build` to regenerate the bundled index from upstream sources.

### Packaging and releases

The configured signing hook requires Windows SignTool and the private key matching `build/publisher.cer`. The repository contains the public certificate only. Keep private keys and signing credentials out of Git.

```powershell
npm run dist -- --publish never
```

The build writes Windows artifacts to `dist/`. For automatic updates, publish a GitHub release tagged `vX.Y.Z` with the matching Setup EXE, `.exe.sig`, `.exe.blockmap` and `latest.yml` from the same build. Include the Portable EXE for manual downloads.

## License and affiliation

Copyright © 2026 ZIP. All rights reserved. Personal and business use is permitted under the [proprietary license](LICENSE). Third-party software remains subject to its own licenses.

This project is independent and unaffiliated with Discord or the client mod maintainers.

