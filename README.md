# CHROSys Deck

**Chrome Internal Systems Development Deck**

CHROSys Deck is a dependency-free, mobile-first catalogue and handoff interface for discovering, inspecting and organizing Chrome / Chromium internal browser targets. It presents internal endpoints such as `chrome://...` and selected `chrome-untrusted://...` URLs in a searchable Function Matrix, then provides a Target Inspector and explicit browser handoff controls.

> **Important:** CHROSys is a companion interface, not a privileged Chrome component. It does not bypass browser security boundaries, guarantee that an internal URL exists, or guarantee that a handoff opens its destination. Chrome remains authoritative over access to internal pages.

---

## Live environments

| Environment | Branch | URL | Purpose |
|---|---|---|---|
| **Production** | `main` | [https://cmdr7.github.io/CHROSys-Deck/](https://cmdr7.github.io/CHROSys-Deck/) | Stable, user-facing release |
| **Development preview** | `develop` | [https://cmdr7.github.io/CHROSys-Deck/preview/](https://cmdr7.github.io/CHROSys-Deck/preview/) | Independent preview for integration, testing and acceptance |

Both environments are deployed from the **same GitHub repository**. The Pages workflow publishes the `main` application at the site root and the `develop` application under `/preview/`. They are separate deployment paths, not separate repositories.

Use the production URL for normal use. Use the preview URL to test changes before release.

---

## What CHROSys can do

### 1. Function Matrix

The application starts with a curated registry of **52 Chrome / Chromium internal targets**. Each target is presented as a card containing its name, URL, description, sector, platform metadata and risk classification.

The Matrix supports:

- Text search across target names, URLs, descriptions and categories.
- Sector/category filtering.
- Target selection through **INSPECT**.
- A separate **DETAILS** action for the longer target description.
- Visible classification for diagnostic, experimental and restricted entries.
- A live count of displayed, registered and restricted targets.

The registry is a curated starting point, not a guarantee that every endpoint exists in every Chrome release.

### 2. Target Inspector and browser handoff

The Target Inspector presents the selected target's:

- Internal URL.
- Sector/category.
- Risk classification.
- Declared platform metadata.
- Catalogue compatibility indication for the selected profile.
- Short description and technical notes.

It provides two explicit actions:

- **HANDOFF TARGET** — asks the browser to navigate to the selected internal URL.
- **COPY TARGET** — copies the exact URL so it can be pasted into Chrome's address bar.

A handoff request is not proof that the destination opened. Chrome may block navigation from a normal web page or installed PWA to privileged `chrome://` and `chrome-untrusted://` pages. When direct launch is blocked, copy the target and paste it into Chrome manually. CHROSys deliberately does not attempt to circumvent this browser security boundary.

### 3. Favorites and Recent

- Add or remove a target using the star control on its card.
- Open **FAVORITES** to filter the Matrix to saved targets.
- Open **RECENT** to revisit recently selected targets.
- The current implementation keeps up to eight recent targets.
- Favorites, recents and other supported local state persist in browser `localStorage`.

Local state is scoped to the browser profile and deployment origin. Production and preview should be treated as separate data environments; their favorites, recents and imported entries are not automatically synchronized.

### 4. Matrix Ingestion

Use **INGEST MATRIX** to add targets from a pasted Chrome URL list.

Typical source: `chrome://chrome-urls`.

The ingestion process:

1. Accepts pasted text.
2. Extracts matching `chrome://` and `chrome-untrusted://` URL strings.
3. Removes duplicate URLs from the pasted input.
4. Compares discovered URLs with the built-in registry and existing imported entries.
5. Adds previously unknown URLs to the local catalogue.
6. Reports the number of URLs found, newly added entries and resulting local registry total.

New imports receive a generic description and a **restricted** classification until reviewed. Importing a URL does not verify that it is active, safe, supported on the current platform or available in the current Chrome build.

Imported entries are stored locally and remain available after reload. They are not written back to the repository's curated registry.

### 5. Platform profiles

The platform selector provides three profiles:

- **Desktop Chrome**
- **Android Chrome**
- **Android WebView**

CHROSys attempts to identify the environment from the browser user agent on first load. The profile can be changed manually, and the preference can be remembered locally.

Platform metadata is catalogue guidance. It is not a live compatibility test and does not guarantee that an endpoint is available on a specific device, Chrome version, channel, policy configuration or feature-flag state.

### 6. Command Deck

The command input provides a compact text interface for common catalogue actions. Enter a command and press **RUN** or Enter.

| Command | Function | Example |
|---|---|---|
| `search <term>` | Filter the Matrix | `search gpu` |
| `open <target>` | Select a target and open the Inspector | `open chrome://gpu` |
| `info <target>` | Show target details | `info chrome://gpu` |
| `category <sector>` | Filter by sector | `category graphics` |
| `platform <profile>` | Change the active profile | `platform android` |
| `favorites` or `favs` | Show favorites | `favorites` |
| `recent` | Show recently selected targets | `recent` |
| `clear` | Clear search and restore the full Matrix | `clear` |

For `open` and `info`, use a full registered URL or a matching target name.

### 7. PWA and offline application shell

CHROSys includes:

- A web app manifest with standalone display configuration.
- Application icon assets.
- A service worker that precaches the application shell and core assets.
- Browser-supported PWA installation and app-launch integration.
- Separate production and development service-worker cache namespaces.

Where supported, CHROSys can be installed and launched as a standalone application. The service worker can make the CHROSys shell available from cache after it has been loaded and cached.

**Offline boundary:** offline support applies to the CHROSys application shell and local data. It does not cache or make Chrome's privileged internal pages available offline, and it does not guarantee that a handoff can succeed without a working browser context.

After changes to the manifest, service worker, deployment paths or cache names, re-test installation, standalone launch, update behavior and offline loading on target devices.

### 8. Settings and local data

The Settings view includes:

- A remembered-platform preference.
- PWA mode information.
- **RESET LOCAL DATA**, which clears CHROSys's v1/v2 local-storage records and reloads the app.

Resetting local data removes CHROSys-stored favorites, recent targets, imported entries and preferences. It does not reset Chrome, change browser policy or delete browser data outside CHROSys.

---

## How to use CHROSys

### First-time use

1. Open the [production application](https://cmdr7.github.io/CHROSys-Deck/) or the [development preview](https://cmdr7.github.io/CHROSys-Deck/preview/) in Chrome.
2. Check the platform profile shown in the selector. Correct it if necessary.
3. Search for a target or filter the Matrix by sector.
4. Review the card description and risk classification.
5. Select **INSPECT** to open the Target Inspector, or **DETAILS** to read the longer description.

### Inspect and open an internal target

1. In the Inspector, verify the URL and review its metadata.
2. Select **COPY TARGET** to copy the URL.
3. If desired, select **HANDOFF TARGET** to request browser navigation.
4. If Chrome blocks the request, paste the copied URL into Chrome's address bar.
5. Confirm that the internal page actually loaded before treating the operation as successful.

### Maintain a working set

- Star cards to add them to Favorites.
- Use **FAVORITES** to view the saved set.
- Use **RECENT** to revisit recently selected targets.
- Remember that production and preview maintain separate origin-scoped local data.

### Import a current Chrome URL list

1. In the Chrome environment being examined, open `chrome://chrome-urls`.
2. Copy the available URL list or relevant text.
3. Return to CHROSys and select **INGEST MATRIX**.
4. Paste the text and choose **SCAN / COMPARE**.
5. Review the totals and inspect newly imported entries.
6. Verify each imported URL directly in the target Chrome build before relying on it.

### Clear local CHROSys data

Open **SETTINGS → RESET LOCAL DATA** only when you intend to remove the locally stored favorites, recents, imported entries and preferences.

---

## Risk classifications and safe use

| Classification | Meaning |
|---|---|
| **DIAGNOSTIC** | Catalogue entry presented primarily as an inspection or information surface. It may still expose sensitive browser or device information. |
| **EXPERIMENTAL** | Availability or behavior may depend on Chrome version, channel, flags or configuration. Changes may affect browser behavior or stability. |
| **RESTRICTED** | Internal, development-oriented, enterprise-specific, imported or otherwise not treated as a routine end-user target. Review before use. |

These classifications are CHROSys catalogue guidance, not a Chrome security certification. Be cautious with pages exposing policy, profile, network, device, storage or diagnostic data. Review screenshots and copied diagnostic information before sharing them.

---

## Architecture and implementation

### Runtime design

- Vanilla HTML, CSS and JavaScript.
- No application framework or package manager.
- No CDN, remote font dependency, backend API or third-party runtime dependency.
- Local persistence through browser `localStorage`.
- Hash-based view routing.
- PWA manifest and service-worker application shell.
- Responsive, mobile-first interface designed under **dFRAME.AIS WEBSTACK-X v1.0**.

### Application views

| View | Responsibility |
|---|---|
| **Function Matrix** | Search, filter and browse the target registry |
| **Target Inspector** | Review target metadata and request browser handoff |
| **Matrix Ingestion** | Parse and compare pasted Chrome internal URL lists |
| **Settings** | Configure local platform preference, PWA information and reset local state |

### Repository layout

```text
CHROSys-Deck/
├── index.html
├── manifest.webmanifest
├── sw.js
├── assets/
│   └── icons/
├── css/
│   ├── tokens.css
│   ├── shell.css
│   ├── components.css
│   └── responsive.css
├── js/
│   ├── app.js
│   ├── functions.js
│   ├── state.js
│   ├── router.js
│   ├── platform.js
│   ├── target-inspector.js
│   ├── matrix-import.js
│   └── handoff.js
├── docs/
│   └── WEBSTACK-VALIDATION.md
└── .github/
    └── workflows/
        └── pages.yml
```

The registry is maintained in `js/functions.js`. The current local state schema uses `chrosys.deck.v2` and includes migration from the earlier `chrosys.deck.v1` key.

---

## Known limitations

1. **Privileged navigation:** a hosted page or PWA cannot assume permission to open every Chrome internal URL. The browser controls the outcome.
2. **Version drift:** Chrome internal endpoints can change or disappear between versions, channels and platforms.
3. **Static platform metadata:** the profile and catalogue labels are not a live capability probe.
4. **Imported-target verification:** ingestion extracts URL strings; it does not validate target behavior, provenance or safety.
5. **Local-only data:** there is no account system, cloud database, cross-device synchronization or centralized telemetry.
6. **Offline scope:** the service worker caches CHROSys assets, not Chrome internal pages.
7. **Cross-browser scope:** CHROSys is designed around Chrome/Chromium internal targets. The application shell may render in other browsers, but the listed internal endpoints are not thereby supported.
8. **Validation status:** consult [docs/WEBSTACK-VALIDATION.md](docs/WEBSTACK-VALIDATION.md) for the recorded test matrix. Any item marked UNVERIFIED still requires runtime validation; implementation of responsive rules alone is not proof of a pass.

---

## Development and release workflow

The project uses one repository with two long-lived branches:

- **`develop` — integration and testing.** Implement changes here first. The Pages workflow publishes this branch to the development preview URL.
- **`main` — production.** Promote only reviewed and approved changes from `develop`. The Pages workflow publishes this branch to the production root URL.

### Recommended change lifecycle

1. Make the change on `develop`.
2. Review the diff and run relevant functional and regression tests.
3. Wait for the development deployment to complete successfully.
4. Test the deployed preview on the target browsers/devices and record results.
5. Fix any issues on `develop` and repeat validation.
6. Promote the approved change from `develop` to `main`.
7. Verify the production deployment and retain the development preview for the next iteration.

Do not push experimental or unvalidated work directly to `main`.

Changes to the registry, local-storage schema, manifest, service worker, cache namespace or Pages workflow should receive focused regression testing.

---

## Further development roadmap

The following are proposed improvements, not claims about features already implemented.

### Priority 1 — Registry quality and trust

- Add provenance, source links, last-reviewed dates, tested Chrome version/channel and per-platform test status to each target.
- Replace broad compatibility implications with explicit states such as `tested`, `unavailable`, `unknown` and `version-dependent`.
- Add an import review queue so new URLs can be named, categorized, described and reviewed before acceptance.
- Add a registry diff showing new, removed and unchanged endpoints without silently deleting curated entries.
- Add validated JSON export/import for user-maintained data and custom targets.

### Priority 2 — Diagnostic workflow

- Add local notes and tags to targets.
- Add collections for areas such as Graphics/GPU, Network, Storage, Device Interfaces, Privacy/Security and Chromium Development.
- Add a platform comparison view with explicit unknown states where testing has not occurred.
- Add guided diagnostic playbooks explaining safe investigation steps and evidence to collect.
- Generate user-reviewed investigation reports with opt-in fields and privacy-conscious redaction.

### Priority 3 — Engineering and PWA maturity

- Add automated tests for URL extraction, duplicate handling, state migration, favorites/recents and command parsing.
- Add browser-level smoke tests for the four views and core actions.
- Complete the WEBSTACK-X viewport, zoom, Chromium, Firefox, Android Chrome, accessibility and offline validation matrix.
- Improve PWA update notices, stale-cache recovery and service-worker diagnostics.
- Verify keyboard navigation, focus management, screen-reader labels, contrast, reduced motion and zoom/reflow.
- Keep README, architecture documentation and validation evidence aligned with the actual implementation.

### Priority 4 — Optional advanced integrations

- Investigate an optional browser extension or locally installed companion only if a concrete capability gap justifies it. Such a component would require a separate permission model, threat review and explicit user consent.
- Add a structured, searchable local knowledge base linking related internal targets and troubleshooting notes.
- Maintain release intelligence for registry changes, compatibility findings and deployment versions.

### Suggested implementation order

1. Add registry provenance and verification status.
2. Build the import review queue and registry diff.
3. Add validated local backup/export and restore.
4. Add automated tests for core state and parsing behavior.
5. Complete the cross-browser, device, viewport, accessibility and offline validation.
6. Reassess advanced extension/companion architecture only after those foundations are in place.

---

## Project ownership and license

CHROSys Deck is maintained by **Art / CMDR7**. Development is AI-assisted with LYRA for architecture, implementation, research, documentation and technical review. Changes are reviewed and accepted by the project maintainer.

Licensed under the [MIT License](LICENSE).
