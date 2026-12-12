<h1 align="center">homebrew-tap</h1>

<p align="center">
  <strong>A Homebrew tap for my command-line tools: feedscan, inspect-certificate and serversnag.</strong>
</p>

The files here are written by the release automation of each tool, so this is only where
`brew` looks them up; the tools live in their own repositories. Add the tap once:

```sh
brew tap meysam81/tap
```

## What it installs

All are casks, so each command needs `--cask`:

| Tool                                                                   | What it does                                                             | Install                                                |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------ |
| [feedscan](https://github.com/meysam81/feedscan)                       | Finds active RSS and Atom feeds linked from any web page.                | `brew install --cask meysam81/tap/feedscan`            |
| [inspect-certificate](https://github.com/meysam81/inspect-certificate) | Shows detailed information about SSL/TLS certificates.                   | `brew install --cask meysam81/tap/inspect-certificate` |
| [serversnag](https://github.com/developer-friendly/serversnag)         | Alerts you when a sold-out Hetzner Cloud server type is orderable again. | `brew install --cask meysam81/tap/serversnag`          |

Each cask downloads the release archive for your OS and CPU (macOS or Linux, Intel or ARM) from
the tool's GitHub releases.

## parse-dmarc has its own tap

parse-dmarc now lives in the [DMARCguard tap](https://github.com/dmarcguardhq/homebrew-tap):

```sh
brew install --cask dmarcguardhq/tap/parse-dmarc
```

The cask here still gets every release, so an existing `meysam81/tap/parse-dmarc` install keeps
upgrading. New installs should use the DMARCguard tap.

## If you installed `feedscan` before it was a cask

This tap used to hold a `feedscan` formula, stuck at version 0.0.1. It is gone. If you installed
it, switch to the cask:

```sh
brew uninstall feedscan
brew install --cask meysam81/tap/feedscan
```

Check what you got with `feedscan -version`.

## Requirements

A current Homebrew. The casks use `zap :not_required`, which an old Homebrew (4.6.20 was tried)
refuses to load with an "invalid 'zap' stanza" error; `brew update` fixes that.

---

If one of these tools saved you some time, a [star](https://github.com/meysam81/homebrew-tap) helps
other people find it.
