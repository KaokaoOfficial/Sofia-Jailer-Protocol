# Sofia — Jailer Protocol

> A personal browser-extension project focused on reducing distractions, making intentional access to selected websites harder, and optionally hiding potential videogame spoilers.

[![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)](https://developer.chrome.com/docs/extensions/develop/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Status: Experimental](https://img.shields.io/badge/status-experimental-orange.svg)](#project-status)

Sofia is a small, experimental browser extension created by **Kaokao34** as a personal project and developed for fun. It lets you choose websites you want to stay away from, configure a focus period, and place a blocking screen in front of those sites while the protocol is active. It also includes an optional, keyword-based Anti-Spoiler filter for videogame-related pages.

This is an independent hobby project. It is **not bug-free**, is not presented as a production-grade security product, and may behave unexpectedly on some websites or browser versions. Use it with that understanding.

## What it does

- **Website blocking:** choose from the built-in platform presets or add custom domains.
- **Timed or indefinite sessions:** configure a start and end time, or enable an indefinite focus period.
- **Emergency access:** optionally allow a temporary 15-minute unlock after entering the configured PIN and a justification.
- **Violation tracking:** failed or non-compliant unlock attempts are recorded. The project includes a playful Rickroll easter egg after the configured violation threshold.
- **Creator deactivation flow:** the current build includes a deliberately playful creator-terminal/penalty sequence.
- **Anti-Spoiler filter:** optionally conceal potential videogame spoilers using editable game profiles and keywords. A starter profile for **Grand Theft Auto VI (GTA 6)** is included; other games can be added manually.
- **Control centre:** manage the protocol from a dedicated options page.
- **Italian and English UI:** interface strings are centralised in `i18n.js`.
- **Manifest V3 architecture:** uses a background service worker, content scripts, local extension storage and Declarative Net Request rules.

The blocking interface is injected by the content script and isolated with Shadow DOM to reduce styling conflicts with the pages it covers. The Anti-Spoiler filter is separate from website blocking and uses page title, URL, main heading, visible text and image labels to look for configured keywords. Both features have practical limitations: website compatibility can vary, and keyword matching cannot reliably understand context or guarantee that every spoiler will be detected.

## What Sofia is not

- It is **not** an operating-system-level blocker.
- It is **not** a parental-control or enterprise security product.
- It cannot guarantee that every route, embedded page, browser, or alternative access method will be blocked.
- The Anti-Spoiler filter is not a semantic or AI-based spoiler detector and cannot guarantee complete protection from spoilers.
- It does not make a website or its content inaccessible outside the browser profile where the extension is installed.

## Installation

This repository currently provides the extension source code. To load it locally:

1. Download the repository or clone it:
   ```bash
   git clone https://github.com/KaokaoOfficial/Sofia-Jailer-Protocol.git
   ```
2. Open `chrome://extensions` in Chrome (or the equivalent extensions page in a Chromium-based browser).
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the folder containing `manifest.json`.

After installation, open Sofia from the browser toolbar to access its control centre.

## Configuration overview

1. Open the Sofia control centre.
2. Choose the website presets you want to block, and/or add custom domains.
3. Set a four-digit security PIN.
4. Choose whether emergency access is allowed.
5. Configure the focus period (scheduled or indefinite).
6. Activate the protocol.
7. To use Anti-Spoiler, enable it in the dedicated section, then review the game profiles and keywords. The **Grand Theft Auto VI** starter profile can be edited, disabled, or replaced; additional games can be added using the same format.

When emergency access is enabled, the extension asks for the PIN and a justification. A successful temporary unlock lasts 15 minutes. Exact behaviour can depend on the page and browser lifecycle.

## Anti-Spoiler profiles

Each profile uses one line in the format `Game title | keyword one, keyword two, character name`. Prefix a line with `[off]` to disable that profile. For example:

```text
Grand Theft Auto VI | GTA 6, GTA VI, Lucia, Jason, ending, final mission
[off] Another game | character name, final boss, ending
```

A profile is considered active on a page when its game title or initials are found in the page title, URL, or an `h1` heading. Only then are that profile's keywords used to conceal matching visible text and image labels. The filter is heuristic: use distinctive terms, review the profiles, and expect that false positives or missed spoilers are possible.

## Project layout

```text
Sofia/
├── background.js   # Manifest V3 service worker and shared state handling
├── content.js      # Website blocking, blocking-screen injection and Anti-Spoiler filtering
├── i18n.js         # Italian and English interface strings
├── manifest.json   # Extension metadata, permissions and entry points
├── muro.css        # Styles for the injected blocking screen
├── options.html    # Control-centre markup and styling
├── options.js      # Control-centre behaviour and configuration
├── rules.json      # Declarative Net Request rules
├── icon16.png      # Toolbar icon
├── icon32.png      # Extension icon
├── icon48.png      # Extension icon
└── icon128.png     # Store/high-resolution icon
```

## Permissions

The manifest requests:

- `storage` — save the extension's configuration and local state.
- `declarativeNetRequest` — apply the bundled network request rules.
- `<all_urls>` host access — allow the content script to run the selected website blocker and the optional page-content Anti-Spoiler filter across sites.

Review `manifest.json` and `rules.json` before installing if you want to inspect the exact permissions and network rules.

## Project status and limitations

Sofia is maintained as a personal learning/experimentation project. It has not been independently audited, and no claim is made that it is free of bugs. Some behaviours may be affected by browser updates, single-page applications, site redesigns, embedded content, permissions, or local browser settings. Anti-Spoiler results also depend on the configured game names and keywords.

Please report reproducible issues with:
- browser name and version;
- operating system;
- the affected website and steps to reproduce;
- any relevant console error messages (remove personal data before sharing).

There is no guarantee of support, maintenance frequency, or compatibility with every Chromium-based browser.

## Previous versions

The repository also preserves **Sofia 3.2.0**, the version released before the Anti-Spoiler feature was introduced. It includes the original website-blocking and focus-management features, but **does not include the videogame Anti-Spoiler filter or the GTA VI starter profile**.

You can find its source code in the [`archive/v3.2.0-no-anti-spoiler` branch](https://github.com/KaokaoOfficial/Sofia-Jailer-Protocol/tree/archive/v3.2.0-no-anti-spoiler). For the current version and its latest features, use the `main` branch.

## Contributing

Suggestions and bug reports are welcome. Keep reports focused and include enough detail to reproduce the behaviour. Before proposing a change, check that it does not weaken the extension's blocking or configuration flows.

## 📄 License and Attribution

This project is distributed under the **MIT License**. Please read the [LICENSE](LICENSE) file for the full terms.

Originally developed by **Kaokao34** ([@KaokaoOfficial](https://github.com/KaokaoOfficial)).

> **A small courtesy to anyone using this project:** if you publish or distribute your own version of this extension, I kindly ask you to include a reference to the original project, for example in the extension description or on the project page, using a credit such as:
>
> *Powered by [Kaokao34](https://github.com/KaokaoOfficial)*
