# Core Rulesets and Xray Compatibility Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the existing routing-rule feature load the complete v2rayN-compatible sing-box rule-set catalog and make Hysteria2 configs valid for Xray-core v26.7.28.

**Architecture:** Keep one route-rule model and one ordered rule-set manifest shared by the WebAdmin, sing-box config builder, package/release staging, and runtime repair path. Xray Hysteria2 remains on the native `hysteria` outbound and uses `hysteria` as its stream transport; sing-box references local `.srs` files through `route.rule_set` tags.

**Tech Stack:** Python 3.11+ / asyncio, pytest, aiohttp, sing-box JSON, Xray-core JSON, Bash packaging scripts, GitHub Actions.

**Spec:** Approved in-chat design: Hysteria2 schema correction, the requested local `.srs` assets from `2dust/sing-box-rules` plus its published inverse geo-location compatibility set, runtime/package fallback, and `rule_set`-based sing-box routing.

## Global Constraints

- Package manager is **pnpm 9** (mandatory), Node.js 18+.
- Python side targets Python 3.11+ asyncio.
- The pinned Xray release remains `v26.7.28` with its existing checksum.
- The sing-box rule assets are the requested 18 files (8 `geoip-*.srs` and 10 `geosite-*.srs`) plus `geosite-geolocation-!cn.srs`, which backs the existing inverse geo-location preset, for 19 total.
- Xray Hysteria2 must emit `protocol: "hysteria"`, `streamSettings.network: "hysteria"`, and `hysteriaSettings.auth`; it must never emit `network: "udp"`.
- Existing user changes are in scope and may be replaced; unrelated changes must be preserved.
- All new behavior needs a regression test before production implementation.

---

### Task 1: Lock the corrected contracts with failing tests

**Files:**
- Modify: `tests/test_xray_config.py`
- Modify: `tests/test_singbox_manager.py`
- Modify: `tests/test_route_rules.py`
- Create: `tests/test_singbox_rules.py`

**Interfaces:**
- Consumes: Existing `XrayManager`, `build_singbox_config`, and `RouteRulesStore` APIs.
- Produces: Failing assertions for the corrected Xray schema, the 19-file manifest, `@`/`!` category suffixes, and sing-box `route.rule_set` output.

- [x] **Step 1: Correct the Hysteria2 test contract before touching production code.**

  Change the basic Xray assertions to require:

  ```python
  assert outbound["protocol"] == "hysteria"
  assert outbound["settings"] == {
      "version": 2,
      "address": "h2.example.com",
      "port": 443,
  }
  assert outbound["streamSettings"]["network"] == "hysteria"
  assert outbound["streamSettings"]["hysteriaSettings"] == {
      "version": 2,
      "auth": "secret",
  }
  ```

  Require Gecko to use `packetSize == "1000-1500"`, matching Xray's `Int32Range` JSON parser.

- [x] **Step 2: Add manifest and validation tests that cannot pass with the current implementation.**

  `tests/test_singbox_rules.py` will import `RULE_SET_FILES`, `rule_set_tag`, and `ensure_rule_sets` from `backend.src.singbox_rules`, assert the exact requested filenames and source branches, and use a fake downloader to verify missing files are installed atomically. Extend route-rule tests with:

  ```python
  validate_rule(_rule("geosite:category-games@cn"))
  validate_rule(_rule("geosite:geolocation-!cn"))
  validate_rule(_rule("geoip:private"))
  ```

- [x] **Step 3: Add sing-box output assertions for local rule sets.**

  Require `build_singbox_config(..., rule_set_dir="/tmp/srss")` to emit one local binary definition per manifest file, and require a geosite/geoip user rule to emit `{"rule_set": ["geosite-cn"], "outbound": "direct"}` or the corresponding geoip tag instead of the deprecated `geosite`/`geoip` route fields.

- [x] **Step 4: Run the focused tests and record the expected RED failures.**

  Run:

  ```bash
  rtk pytest -q tests/test_xray_config.py tests/test_singbox_manager.py tests/test_route_rules.py tests/test_singbox_rules.py
  ```

  Expected: failure because the current Xray stream uses no `hysteria` transport, the current route builder has no local rule-set manifest, and `backend.src.singbox_rules` does not exist.

### Task 2: Implement the shared sing-box rule-set manifest and resource preparation

**Files:**
- Create: `py_modules/backend/src/singbox_rules.py`
- Create: `scripts/fetch-singbox-rules.sh`
- Create: `tests/test_singbox_rules.py` (completed in Task 1)
- Modify: `.gitignore` only if the staging layout needs a narrowly scoped cache ignore

**Interfaces:**
- Consumes: The exact filenames and `2dust/sing-box-rules` branch URLs from Task 1.
- Produces: `RULE_SET_FILES`, `RULE_SET_SOURCES`, `rule_set_tag(value)`, `rule_set_definitions(directory)`, `all_rule_sets_present(directory)`, and `ensure_rule_sets(directory)`.

- [x] **Step 1: Define the ordered manifest.**

  Use the requested filenames plus the published inverse geo-location compatibility set:

  ```python
  RULE_SET_FILES = (
      "geoip-cn.srs", "geoip-facebook.srs", "geoip-fastly.srs",
      "geoip-google.srs", "geoip-netflix.srs", "geoip-private.srs",
      "geoip-telegram.srs", "geoip-twitter.srs",
      "geosite-category-ads-all.srs", "geosite-category-games@cn.srs",
      "geosite-cn.srs", "geosite-geolocation-!cn.srs",
      "geosite-geolocation-cn.srs", "geosite-gfw.srs",
      "geosite-google.srs", "geosite-greatfire.srs", "geosite-private.srs",
      "geosite-steam@cn.srs", "geosite-xbox@cn.srs",
  )
  ```

  Map the first eight to `rule-set-geoip` and the remaining eleven to `rule-set-geosite`; tags are filenames without `.srs`.

- [x] **Step 2: Implement safe local definitions and atomic download.**

  `rule_set_definitions(directory)` returns:

  ```python
  {
      "type": "local",
      "tag": "geosite-cn",
      "format": "binary",
      "path": "/absolute/path/srss/geosite-cn.srs",
  }
  ```

  `ensure_rule_sets` creates the target directory, downloads only missing files with `curl -sSL -f`, writes to a sibling temporary file, rejects empty/HTML responses, then replaces the destination. It returns a `{success, path, missing, errorCode}` result and never deletes a valid existing file after a failed refresh.

- [x] **Step 3: Add the package/release fetch script.**

  `scripts/fetch-singbox-rules.sh <target-dir>` must use `set -euo pipefail`, download every manifest URL, write through temporary files, and fail if any requested asset is unavailable. It must be safe to rerun and preserve existing valid files. Do not use a shell glob to identify deletion targets.

- [x] **Step 4: Run the manifest tests.**

  Run:

  ```bash
  rtk pytest -q tests/test_singbox_rules.py
  ```

  Expected: PASS.

### Task 3: Wire rule assets into packaging, runtime, and sing-box config generation

**Files:**
- Modify: `scripts/package-local.sh`
- Modify: `.github/workflows/release.yml`
- Modify: `py_modules/backend/src/singbox_manager.py`
- Modify: `main.py`
- Modify: `tests/test_singbox_manager.py`
- Modify: `tests/test_main.py` or the nearest existing main wiring test file if needed

**Interfaces:**
- Consumes: `ensure_rule_sets`, `rule_set_definitions`, and `rule_set_tag` from Task 2.
- Produces: Every sing-box config has valid local rule-set definitions and every connected profile has a complete readable asset directory before process start.

- [x] **Step 1: Stage assets in release and local packages.**

  Invoke `scripts/fetch-singbox-rules.sh bin/srss` before `scripts/stage-plugin.sh` in the release workflow and before staging in both local packaging scripts. The existing optional `bin/` staging then carries `bin/srss/*.srs` into the plugin archive.

- [x] **Step 2: Add an explicit rule-set directory to `build_singbox_config`.**

  Add an optional `rule_set_dir` argument. Emit all manifest definitions under `config["route"]["rule_set"]`; preserve the existing built-in `ip_is_private -> direct` rule and final proxy route. For a user geosite/geoip value, map `geosite:foo` to `rule_set: ["geosite-foo"]` and `geoip:foo` to `rule_set: ["geoip-foo"]`.

- [x] **Step 3: Resolve and prepare runtime assets before generating a config.**

  Prefer a complete packaged `PLUGIN_DIR/bin/srss`; otherwise use the writable persistent runtime `DECKY_PLUGIN_RUNTIME_DIR/bin/srss` and call `ensure_rule_sets` in the executor. Pass the resulting absolute directory into `SingBoxManager.generate_config`. A failed preparation must return a normal `PROCESS_START_FAILED` response and must not launch sing-box with broken paths.

- [x] **Step 4: Run sing-box unit tests.**

  Run:

  ```bash
  rtk pytest -q tests/test_singbox_manager.py tests/test_singbox_rules.py
  ```

  Expected: PASS, including all 19 local definitions and rule-set tag mapping.

### Task 4: Correct Xray Hysteria2 and route-rule validation/mapping

**Files:**
- Modify: `py_modules/backend/src/xray_manager.py`
- Modify: `py_modules/backend/src/route_rules.py`
- Modify: `py_modules/backend/src/config_parser.py` only where the existing Hysteria2 profile contract needs correction
- Modify: `tests/test_xray_config.py`
- Modify: `tests/test_route_rules.py`

**Interfaces:**
- Consumes: Existing parsed profiles and `routeRules` store.
- Produces: Xray configs accepted by v26.7.28 and route rules that can represent the requested category suffixes.

- [x] **Step 1: Make Xray's Hysteria2 stream valid.**

  Keep `settings` limited to `version`, `address`, and `port`; put the password only in `streamSettings.hysteriaSettings.auth`; set `streamSettings.network` to `hysteria`; keep TLS settings; emit Salamander finalmask for `salamander` and Gecko, with Gecko `packetSize` as the string `1000-1500`.

- [x] **Step 2: Allow actual geosite attributes.**

  Change category suffix validation to accept letters, digits, `_`, `-`, `@`, and `!`, while continuing to reject empty suffixes and arbitrary path/control characters. Keep the `geosite:` and `geoip:` prefix distinction strict.

- [x] **Step 3: Preserve route ordering and reject behavior.**

  Keep API and private/LAN bypass rules ahead of user rules, preserve disabled-rule skipping, and keep Xray `blackhole` only when an enabled reject rule exists. Update tests to check the corrected protocol and transport rather than the old invalid shape.

- [x] **Step 4: Run focused Xray tests.**

  Run:

  ```bash
  rtk pytest -q tests/test_xray_config.py tests/test_route_rules.py tests/test_config_parser.py tests/test_importer.py
  ```

  Expected: PASS.

### Task 5: Align WebAdmin presets/API tests with the actual manifest

**Files:**
- Modify: `py_modules/backend/src/route_rules.py`
- Modify: `defaults/static/admin.js` only if labels/help text or preset handling assumes unsupported categories
- Modify: `tests/test_admin_api.py`
- Modify: `tests/frontend/admin-panel-routes.test.ts`
- Modify: `tests/frontend/i18n.test.ts` only if the manifest-aligned labels require a new key

**Interfaces:**
- Consumes: The shared manifest and corrected validation from Tasks 2 and 4.
- Produces: Presets that all validate and map to available local assets; API/UI behavior remains backward-compatible.

- [x] **Step 1: Derive geosite/geoip presets from `RULE_SET_FILES`.**

  Return only manifest-backed categories plus the existing plain domain/IP input behavior. Include all requested values, including `geosite:category-games@cn`, `geosite:steam@cn`, and `geosite:xbox@cn`; do not advertise a category without a corresponding `.srs` file.

- [x] **Step 2: Add a test that every preset validates and has an asset.**

  For each geosite/geoip preset, call `validate_rule` and assert its derived tag is in the manifest. Keep the existing CRUD and API error tests.

- [x] **Step 3: Run frontend/admin tests.**

  Run:

  ```bash
  rtk pytest -q tests/test_admin_api.py
  pnpm test tests/frontend/admin-panel-routes.test.ts tests/frontend/i18n.test.ts
  ```

  Expected: PASS.

### Task 6: Verify the complete repository and real Xray config

**Files:**
- Modify: `CHANGELOG.md` only if the current Unreleased entry needs correction
- Modify: `docs/ROADMAP.md` only if it claims the old implementation is complete

- [x] **Step 1: Run backend and frontend suites.**

  ```bash
  rtk pytest tests/
  pnpm test
  ```

- [x] **Step 2: Run static checks and build.**

  ```bash
  rtk ruff check py_modules/ tests/ main.py conftest.py
  pnpm run lint
  pnpm run lint:ts
  pnpm run build
  ```

- [x] **Step 3: Validate a generated Hysteria2 config with the bundled Xray binary.**

  Generate a temporary config from the tested builder and run:

  ```bash
  bin/xray-core run -test -config /tmp/xray-hysteria2-regression.json
  ```

  Expected: exit code 0 and no `unknown transport protocol: udp` message. If `bin/xray-core` is unavailable, report that limitation and still run all pure-Python checks.

- [x] **Step 4: Verify staging contains the rule assets.**

  Run `scripts/stage-plugin.sh <temporary-destination>` and assert all 19 `.srs` files exist below `<temporary-destination>/bin/srss`; inspect `git diff` and `git status` so unrelated user changes remain intact.
