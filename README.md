<p align="center"><img src=".github/header.svg" alt="blood-update: Update checks against GitHub releases, with no I/O" width="100%"></p>

# blood-update

[![BloodPkg](https://bloodpkg.org/badge/msalexms/blood-update.svg)](https://bloodpkg.org/pkg/msalexms/blood-update/)

[![CI](https://github.com/msalexms/blood-update/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-update/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-update?color=d3202f)](https://github.com/msalexms/blood-update/releases) ![Blood 0.0.23](https://img.shields.io/badge/Blood-0.0.23-d3202f) ![Platforms: Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Update checks against GitHub releases, for Blood.**

It builds the `releases/latest` API address, reads the JSON, compares versions and picks the file to download. It does no I/O: your program fetches the JSON and opens the link. Links that are not plain `github.com` addresses are dropped. Ported from [ams-term](https://github.com/msalexms/ams-term).

## Features

- API and releases page addresses, only for valid owner and repository names
- Version comparison following semantic versioning, with up to four numbers
- Drafts and pre-releases are never offered
- Picks the asset whose address ends with your suffix
- Download and page links restricted to `https://github.com/`
- Bounded input: 4 MiB of JSON and 1000 assets

## Install

In your `package.blood`:

```blood
deps: [
    Dep { name: "update", source: .Git { url: "https://github.com/msalexms/blood-update", tag: "v0.1.1" }, caps: [] }
]
```

Then run `blood pkg lock`. Requires Blood 0.0.23. With Blood 0.0.19, use [`v0.1.0`](https://github.com/msalexms/blood-update/tree/v0.1.0). Blood is pre-alpha, so expect this library to change with it.

## Quick start

Here `OWNER` and `REPO` are the project you are checking. This caller runs `curl`, which ships with Windows 10 and later:

```blood
fn check_for_update(current: str) -> Option<update.Update> needs { std.sys.Process } {
    let .Some(api) = update.latest_release_url("OWNER", "REPO") else { return .None }
    let curl = std.sys.command("curl")
    for a in ["-fsSL", "--max-time", "15", "--max-filesize", "4194304", "-H", "User-Agent: my-app",
        "-H", "Accept: application/vnd.github+json"] {
        std.sys.arg(mut curl, a)
    }
    std.sys.arg(mut curl, api)
    try {
        let out = std.sys.Process.run(curl)?
        let release = update.parse_release(out.stdout)?
        update.check_update(release, current, "-x64.exe")
    } catch {
        _ => .None,
    }
}
```

`.None` here means "nothing to offer", including a failed check. Handle the errors of `Process.run` and `parse_release` separately if the user asked for the check and should be told it failed. Send a `User-Agent`: GitHub refuses requests without one.

## Guide

### Versions

A version is one to four numbers, with an optional `v` prefix, `-pre.release` part and `+build` part. Missing numbers count as zero. If either side cannot be read, nothing is newer. Releases that GitHub marks as draft or pre-release are never offered.

### What is and is not checked

- Links are kept only if they start with `https://github.com/` and use a narrow set of characters: no query, fragment, spaces, backslashes, `..` segments or encoded dots and slashes. A link may still point to any repository on GitHub.
- `Update.version` has parsed as a version, so it is safe to display. `Release.tag`, `Release.notes` and asset names are untrusted text: escape them before showing them in a terminal or a web view.
- Responses over 4 MiB are refused, and only the first 1000 usable assets are kept.
- Nothing verifies the downloaded file. Check a signature or checksum before running an installer.

## API

All names are in the `update` namespace.

| API | What it does |
| --- | --- |
| `latest_release_url`, `releases_page_url` | API and web addresses; `.None` for an invalid owner or repository name |
| `parse_release` | Reads the JSON into a `Release`; fails with `ParseError` |
| `check_update` | The `Update` to offer someone running `current`, if any |
| `pick_asset_url` | First asset URL ending with a suffix, ignoring ASCII case |
| `parse_version`, `compare_versions`, `is_newer`, `is_prerelease` | Version handling |
| `is_valid_owner`, `is_valid_repo`, `is_github_url` | The checks used above |

## Platforms

Windows and Linux. The library asks for no capabilities.

## Standards

Versions are ordered as in [Semantic Versioning 2.0.0](https://semver.org/), extended to accept one to four numbers and a `v` prefix.

## Limits

- Only GitHub, and only the `releases/latest` reply.
- Nothing downloads or verifies the file.

## Development

```sh
blood test
```

## Related

- [blood-settings](https://github.com/msalexms/blood-settings): reads ams-term's `check_updates` setting
- [blood-backup](https://github.com/msalexms/blood-backup): back up config files, for instance before updating

## Licence

MIT, see [LICENSE](LICENSE).
