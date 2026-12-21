# dsh-real-browser · real browser takeover

[中文](README.zh.md)

> Unofficial community project. Independently developed and maintained; not affiliated with DeepSeek.

Standalone real-browser takeover plugin for the DSH Web GUI. It attaches over CDP to a Chrome / Edge instance started with a remote-debugging port, reusing that profile's sign-in state and every open tab. Agent tools use the `realbrowser_*` prefix so they can coexist with `@anweat/dsh-browser` (`browser_index` / `browser_call`) in the same host.

Current version: `0.1.0`. Requirement: DSH `>=0.3.0-rc.4`.

## Provenance

Forked from `packages/dsh-browser-view` in [`zhu1090093659/dsh-web`](https://github.com/zhu1090093659/dsh-web), baseline `@linxin666/dsh-client-ui-browser-view@0.4.33`. The upstream package manifest declares BSD-3-Clause; the upstream repository root [LICENSE](LICENSE) file is Apache-2.0, which this fork retains.

## Changes from upstream

- Package `@jsh-bitsae/dsh-real-browser`; plugin row id, internal plugin name and right-sidebar tab kind are `real-browser`; config namespace is `@jsh-bitsae/dsh-real-browser#real-browser`.
- All 16 agent tools renamed from `browser_*` to `realbrowser_*`: `realbrowser_navigate`, `realbrowser_click`, `realbrowser_hover`, `realbrowser_type`, `realbrowser_press`, `realbrowser_scroll`, `realbrowser_snapshot`, `realbrowser_find`, `realbrowser_wait`, `realbrowser_evaluate`, `realbrowser_screenshot`, `realbrowser_console`, `realbrowser_network`, `realbrowser_network_request`, `realbrowser_tabs`, `realbrowser_close`.
- Routes, WebSocket path, screenshot tag, temporary profile prefix and the default config row follow the new namespace. The bundled row enables `realBrowserEnabled: true`, `cdpEndpoint: http://127.0.0.1:9222`, `idleCloseDays: 3`.
- Fixed `realbrowser_evaluate`: the CDP client already unwraps the `Runtime.evaluate` response envelope, so the old `response.result.result` lookup always produced `undefined`; it now reads `response.result`, and the unit-test fixtures were corrected to the real wire shape.
- Standalone repository layout (`shared/` lives at the repo root) plus the two missing root build devDependencies, `lightningcss` and `@typescript/native-preview`.

## Prerequisites

Start the browser yourself with a debugging port and a non-default user-data-dir; the plugin never launches the real browser:

```bat
"C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --user-data-dir="%USERPROFILE%\chrome-cdp-profile"
```

Sign in to the sites you need inside that profile once. Chrome / Edge 136+ ignore remote debugging on the default data directory, so `--user-data-dir` is mandatory. Only loopback endpoints are accepted; a failed connection is reported as an error and never falls back to the isolated browser.

## Install into the web profile

### Install from GitHub

```sh
dsh plugin --profile web add "github:JSH-BITSAE/dsh-real-browser"
```

Enable it as a **bundle** (`@jsh-bitsae/dsh-real-browser` belongs in `dsh.profile.bundles`). Do not hand-insert an `insert` row into the profile's `cordis.patch.yml`: the official plugins page would show the switch as off while the plugin still runs. The `real-browser` row comes from this package's own `cordis.patch.yml`. Restart DSH after installation.

If the family plugin `web-ui-browser-view` (`@linxin666/dsh-client-ui-browser-view`) is enabled in the same profile, disable it first; do not run both. `@anweat/dsh-browser` and `dsh-web-search-pro` need no changes and can stay enabled.

### Local development install

```sh
dsh plugin --profile web add "link:<path-to-this-repo>"
```

Alternatively add `"@jsh-bitsae/dsh-real-browser": "link:<path-to-this-repo>"` to the profile's `dependencies`, add it to `dsh.profile.bundles`, run `pnpm install`, and restart DSH. Build outputs are not committed; run `pnpm install && pnpm build` in this repository first to generate `lib/index.js` and `lib/client.js`.

## Security and lifecycle

- Panel socket and state route require loopback; the CDP endpoint is loopback-only too.
- Every DSH session can enumerate and drive every tab of the attached browser. Sign-in state stays in that dedicated profile; no cookies are imported.
- `realbrowser_close` without a tab id closes only tabs opened by this session. Adopted tabs close only when explicitly named, and the idle sweep never closes them.
- Frames, DOM text, console and network captures live only in memory or the host attachment service. Closing or reloading the plugin detaches from the external browser without closing it or its tabs; an isolated Chromium launched by the plugin is terminated.

## Development

```sh
pnpm install
pnpm typecheck
pnpm test
pnpm build
```

Outputs: `lib/index.js`, `lib/client.js`, `lib/types/`.

To sync upstream, fetch the new `packages/dsh-browser-view` and `shared/` from `zhu1090093659/dsh-web` into a scratch directory and merge against the change list above; preserve the `realbrowser_*` tool prefix, the `real-browser` row id / tab kind, and the `evaluate.ts` result-shape fix.
