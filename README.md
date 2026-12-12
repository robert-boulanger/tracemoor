# Tracemoor

Downloads of [Tracemoor](https://tracemoor.com), a desktop app for exploring, understanding, specifying and changing codebases.

This repository holds the release files only. The source code is not published here.

## Download

All versions are under [Releases](https://github.com/robert-boulanger/tracemoor/releases).

| File | For |
|---|---|
| `Tracemoor-macOS-AppleSilicon.dmg` | Mac with Apple Silicon, signed and notarized by Apple |
| `Tracemoor-Audit-Vault.zip` | The audit vault of Tracemoor Regulated for Linux, Windows and macOS, with its service files and its own `SHA256SUMS` |

Builds for Windows and Linux follow.

Tracemoor runs as Tracemoor Pro for 30 days. After that it keeps running as Tracemoor Free, and the Pro functions ask for a license key. Licenses: [tracemoor.com/pricing](https://tracemoor.com/pricing/). Terms: [tracemoor.com/terms](https://tracemoor.com/terms/).

## Updates

An installed Tracemoor finds newer versions here: **Help › Check for Updates…** reads `latest.json` of the newest release that is not a pre-release. `latest.json`, `Tracemoor-macOS-AppleSilicon.app.tar.gz` and the `.sig` files of a release serve that check. Tracemoor installs an update only when its signature comes from the key built into Tracemoor and names the announced version.

## Check a download

Each release has a `SHA256SUMS.txt`. In the folder with the downloaded files:

```
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
```

## Questions and problems

The manual is at [tracemoor.com/manual](https://tracemoor.com/manual/).

Something does not work: **Help › Report Issue…** in Tracemoor opens a [new issue](https://github.com/robert-boulanger/tracemoor/issues/new?template=bug_report.yml) here with version, platform and edition filled in. Issues are public.

With a license or during the trial, **Help › Contact Support…** writes to support@tracemoor.com, also for anything you do not want to post in public.

Security problems: see [SECURITY.md](SECURITY.md).
