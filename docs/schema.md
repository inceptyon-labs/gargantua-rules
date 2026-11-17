# Rule Schema

This is a practical schema guide for contributors. The Gargantua app imports these YAML files into its bundled runtime resources after review.

## Cleanup Rule Shape

Cleanup files live under `rules/cleanup/` and use this top-level key:

```yaml
rules:
```

Common fields:

- `id`: stable unique identifier.
- `name`: human-readable name.
- `paths`: one or more absolute or `~`-relative glob paths.
  A path to a SQLite database file (`.db`, `.sqlite`, `.sqlite3`, `.vscdb`) is sized, aged and removed together with its `-wal`, `-shm` and `-journal` files, sidecars first. Such a rule must name the database's owner in `skip_if_process_running`, and no rule may target a sidecar on its own.
- `pattern`: optional filename filter inside a matched directory.
- `exclude`: optional glob exclusions.
- `skip_if_process_running`: optional bundle IDs, app names, or command-line executable names. While one is running the rule's items are shown locked, and they are checked again before removal. An identifier without a dot also matches any running process by executable name, so a CLI such as `codex` can be named.
- `presence_guards`: optional candidate-relative or absolute paths that skip a match when present.
- `content_guards`: optional candidate-relative or absolute files whose contents can skip a match.
- `match_filters`: optional conditions that must match before an item is surfaced, such as `mtime age > 30d`.
- `safety`: `safe`, `review`, or `protected`.
- `confidence`: integer from `0` to `100`.
- `explanation`: one-line rationale shown in the app.
- `source.name`: app or subsystem name.
- `source.bundle_id`: optional bundle identifier.
- `source.verify_signature`: optional boolean.
- `regenerates`: boolean.
- `regenerate_command`: optional command hint.
- `category`: scan category used by profiles and grouping.
- `tags`: optional tags.
- `safety_overrides`: optional profile-aware reclassification rules.
- `provenance`: optional authorship/review metadata (see below).

Example:

```yaml
rules:
  - id: example_cache
    name: Example Cache
    paths:
      - "~/Library/Caches/com.example.app"
    safety: safe
    confidence: 98
    explanation: "Disposable cache files regenerated automatically."
    source:
      name: Example App
      bundle_id: com.example.app
      verify_signature: true
    regenerates: true
    category: app_cache
    tags: [app, example, cache]
```

Guard examples:

```yaml
skip_if_process_running:
  - com.example.app
presence_guards:
  - path: "Offline Media"
    scope: candidate
content_guards:
  - path: "metadata.json"
    contains: "do-not-clean"
match_filters:
  - "mtime age > 30d"
```

Guard `scope` may be `candidate` (default, relative to the matched item) or `absolute`.
Safety override conditions currently support age expressions such as `age > 30d`; match filters also support `mtime` and `atime` prefixes.

### Provenance

An optional `provenance` block records who authored and reviewed a rule. The app
surfaces it in the Rule Viewer's "Provenance & Trust" panel, where a non-empty
`reviewed_by` is shown as a "Reviewed" trust signal. Every field is optional, so
rules may declare any subset (or omit the block entirely).

- `provenance.author`: handle or name of the rule author.
- `provenance.reviewed_by`: maintainer(s) who reviewed/signed off — a single string or a list.
- `provenance.added_in`: release or commit the rule first shipped in (e.g. `v1.4.0`).

```yaml
provenance:
  author: octocat
  reviewed_by:
    - maintainer-a
    - maintainer-b
  added_in: v1.4.0
```

## Command-Action Rule Shape

Command-action files live under `rules/command/` and use this top-level key:

```yaml
rules:
```

Common fields:

- `id`: stable unique identifier.
- `name`: human-readable name.
- `tool`: resolver key for the executable, such as `xcrun`, `pnpm`, `go`, `brew`, `docker`, or `tmutil`. The app pins `xcrun` to `simctl` and `tmutil` to `listlocalsnapshots` and `deletelocalsnapshots`.
- `arguments`: exact argument list passed to the tool; no shell interpolation.
- `dry_run_arguments`: optional preview arguments.
- `safety`: `safe` or `review`; `protected` is rejected for command rules.
- `confidence`: integer from `0` to `100`.
- `explanation`: rationale shown before cleanup.
- `consequence`: required for `advanced_command_action`; recommended for any review command.
- `category`: `developer_tool_command` or `advanced_command_action`.
- `regenerates`: boolean.
- `regenerate_command`: restore hint; required for `advanced_command_action`.
- `affected_roots`: every filesystem root the command may touch.
- `preconditions.timeout_seconds`: positive integer wall-clock cap.
- `source.name`: app or subsystem name.
- `source.bundle_id`: optional bundle identifier.
- `tags`: optional tags.

Example:

```yaml
rules:
  - id: go_clean_modcache
    name: Go module download cache
    tool: go
    arguments:
      - clean
      - -modcache
    safety: review
    confidence: 72
    explanation: |
      Removes the Go module download cache.
    consequence: |
      Future Go builds may need network access to re-download modules.
    category: advanced_command_action
    regenerates: true
    regenerate_command: "go mod download"
    affected_roots:
      - "~/go/pkg/mod"
    preconditions:
      timeout_seconds: 180
    source:
      name: Go
      bundle_id: org.golang.go
    tags: [go, module-cache, advanced-command]
```

## Remnant Rule Shape

Uninstall remnant files live under `rules/uninstall/` and use this top-level key:

```yaml
remnant_rules:
```

Common fields:

- `id`: stable unique identifier.
- `name`: human-readable name.
- `category`: remnant category used by the Smart Uninstaller.
- `path_templates`: one or more templates using `{bundleID}`, `{appName}`, or `{teamID}`.
- `pattern`: optional filename filter inside a matched directory.
- `exclude`: optional glob exclusions.
- `safety`: optional explicit `safe`, `review`, or `protected`; otherwise the app uses the category default.
- `confidence`: integer from `0` to `100`.
- `explanation`: one-line rationale shown in the app.
- `source.name`: app or subsystem name.
- `source.bundle_id`: optional bundle identifier.
- `source.verify_signature`: optional boolean.
- `applies_to.bundle_ids`: optional allow-list.
- `applies_to.exclude_bundle_ids`: optional deny-list.
- `regenerates`: boolean.
- `tags`: optional tags.

Example:

```yaml
remnant_rules:
  - id: example_support
    name: Example Support Files
    category: support_files
    path_templates:
      - "~/Library/Application Support/{appName}"
    confidence: 90
    explanation: App-written support data left behind after uninstall.
    source:
      name: "{appName}"
    regenerates: false
    tags: [generic, support]
```

## Update Sources

Files in `rules/updates/` tell Gargantua's App Updater where to find releases for apps its automatic sources miss. Automatic sources are the `SUFeedURL` in an app's Info.plist, Homebrew cask metadata and the Mac App Store. Add an entry only when those don't cover the app, for example when it sets its Sparkle feed in code or ships through GitHub Releases. The app never fetches this file at runtime; it bundles a reviewed snapshot like the other rule lanes.

Top-level key: `update_sources`.

Required fields:

- `id`: stable unique identifier.
- `name`: app name.
- `bundle_id`: the installed app's `CFBundleIdentifier`. One entry per bundle ID.
- `team_id`: the 10-character Apple Developer Team ID the app is signed with (`codesign -dv /Applications/X.app 2>&1 | grep TeamIdentifier`). Gargantua refuses an update signed by any other team.
- `source.type`: `sparkle` or `github`.
- `install`: `auto` (Gargantua may download, verify and install it) or `link_only` (show the update and link to `homepage`).
- `explanation`: why the automatic sources miss this app.

Source fields:

- `sparkle`: `feed_url`, an https appcast URL.
- `github`: `repo` (`owner/name`) and `asset`, a regex matched against the latest release's asset names. Optional `asset_x86_64` overrides `asset` on Intel Macs when the project ships separate builds. Optional `tag_prefix` is stripped from the release tag to get the version (`v` for `v1.2.3`). GitHub's `releases/latest` endpoint skips drafts and prereleases.

Optional fields: `homepage` (https), `tags`.

Example:

```yaml
update_sources:
  - id: example_app
    name: Example
    bundle_id: com.example.Example
    team_id: ABCDE12345
    source:
      type: github
      repo: example/example-mac
      asset: '^Example-[0-9.]+\.dmg$'
      tag_prefix: v
    install: auto
    homepage: https://example.com
    explanation: Released on GitHub; the app has no update feed.
```

### Team Successions

Gargantua refuses an update signed by a different Developer ID team than the installed copy. When a project really did change signer, list the change under the optional top-level key `team_successions` in the same files. An update signed by `to_team_id` may then replace a copy signed by `from_team_id`, whichever source offers it. Every other check still applies: the new copy must be validly signed with an Apple-issued Developer ID for `to_team_id` and notarized.

Add one only after checking both signatures yourself (`codesign -dvv` on the installed copy and on the vendor's new download) and confirming the new team is the project's own.

Required fields: `bundle_id`, `name`, `from_team_id`, `to_team_id`, `explanation` (which release changed, and the signer names). One entry per `bundle_id` and `from_team_id` pair.

```yaml
team_successions:
  - bundle_id: com.example.Example
    name: Example
    from_team_id: ABCDE12345
    to_team_id: FGHIJ67890
    explanation: Example 4.0 is signed with Example Inc's Developer ID; 3.x was signed with the founder's.
```

## Safety Heuristics

- `safe`: disposable caches, logs, derived artifacts, rebuildable state.
- `review`: local storage, sync state, preferences, offline media, containers.
- `protected`: launch daemons, privileged helpers, boot/system paths, or similarly sensitive system-impacting items.

Command rules are stricter: they must not target protected roots, and advanced command rules must be review-only with explicit consequence and restore guidance.

## Naming Guidelines

- Keep `id` stable and machine-friendly.
- Prefix app-specific IDs with the app name, such as `slack_cache`.
- Prefer one rule per meaningful storage family instead of one giant catch-all rule.
- Avoid introducing new categories unless the app needs different profile behavior or UI grouping.
