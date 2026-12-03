# Durable Home Assistant Forensics & Verification Patterns

Only architectural and long-lived HA behaviors belong here; omit version-specific
bugs that upstream releases are likely to fix.

## Dry-run templates with real script-variable semantics

`hass-cli template` evaluates raw Jinja, not Home Assistant's YAML/script
variable coercion. To test trigger-template or script-variable logic with zero
side effects, run `ws execute_script` with a `variables` step followed by `stop`
and `response_variable`:

```bash
hass-cli -o json raw ws execute_script --json \
  '{"sequence":[{"variables":{"out":"{{ ... }}"}},{"stop":"done","response_variable":"out"}]}'
```

Watch out for scientific notation: Jinja rendering a small float like `8e-06`
stays a string in script variables unless formatted fixed-point and cast.

## History API contract (`/api/history/period`)

- The first row returned for each entity is the state already in force at
  `start_time`, stamped with `start_time` itself. Drop it when computing real
  state transitions or durations.
- By default the endpoint returns significant changes only, dropping
  attribute-only updates. Pass `&significant_changes_only=0` when attribute
  timestamps or metadata matter.

## Home Assistant OS SSH environment

- Core logs live in journald (`ha core logs -n N`), not `/config/home-assistant.log*`.
- The SSH add-on runs BusyBox with `jq`, without `python3` or `docker`, and its
  `grep` rejects `--include`. Never suppress stderr when running remote grep.
- To inspect HA's Python source for an exact behavior, fetch it from GitHub at
  the exact `.HA_VERSION` tag.
- Filter `/config/.storage/*` on the host with `jq`, printing only the needed
  non-secret keys or equality checks — never whole config entries.

## Recorder stuck after a failed automatic backup

If live entity states keep updating while history graphs freeze, check
`recorder/info` for a growing backlog after a failed HA automatic backup. The
recovery path is starting a fresh manual backup (which releases the recorder
lock and flushes queued history), **not** restarting HA, which risks losing the
queued states.

## In-memory Lovelace dashboard preview (Playwright)

To visually verify a YAML or storage Lovelace candidate without mutating HA:

1. Create a `0600` Playwright storage-state JSON containing `localStorage`
   `hassTokens` (with the long-lived token as `access_token` and a far-future
   `expires`) so the token never appears on a command line, load it via
   `state-load`, and delete the file immediately.
2. Locate `ha-panel-lovelace` through `home-assistant` → `home-assistant-main`
   → `partial-panel-resolver` shadow roots and call
   `panel._setLovelaceConfig(cfg, cfg, panel.lovelace.mode)`. Reloading discards
   the preview cleanly.
3. Preview at real target viewports (including dark mode and mobile width) and
   test the actual entity state that reveals conditional cards rather than only
   forcing visibility on.
