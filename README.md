<h1 align="center">homebrew-tap</h1>

<p align="center">
  <strong>A Homebrew tap for my command-line tools: feedscan, inspect-certificate and parse-dmarc.</strong>
</p>

The files here are written by the release automation of each tool, so this is only where
`brew` looks them up; the tools live in their own repositories. Add the tap once:

```sh
brew tap meysam81/tap
```

## What it installs

All three are casks, so each command needs `--cask`:

| Tool                                                                   | What it does                                              | Install                                                |
| ---------------------------------------------------------------------- | --------------------------------------------------------- | ------------------------------------------------------ |
| [feedscan](https://github.com/meysam81/feedscan)                       | Finds active RSS and Atom feeds linked from any web page. | `brew install --cask meysam81/tap/feedscan`            |
| [inspect-certificate](https://github.com/meysam81/inspect-certificate) | Shows detailed information about SSL/TLS certificates.    | `brew install --cask meysam81/tap/inspect-certificate` |
| [parse-dmarc](https://github.com/dmarcguardhq/parse-dmarc)             | A single-binary DMARC report parser with a web dashboard. | `brew install --cask meysam81/tap/parse-dmarc`         |

Each cask downloads the release archive for your OS and CPU (macOS or Linux, Intel or ARM) from
the tool's GitHub releases.

## Watch out for `feedscan`

The tap also holds an old `feedscan` formula, at version 0.0.1. Without `--cask`, `brew install
meysam81/tap/feedscan` picks that formula, not the current cask. If you installed it that way (or
installed both), remove the formula and reinstall the cask, so that the cask's binary is linked:

```sh
brew uninstall feedscan
brew reinstall --cask meysam81/tap/feedscan
```

Check what you got with `feedscan -version`.

## Requirements

A current Homebrew. The casks use `zap :not_required`, which an old Homebrew (4.6.20 was tried)
refuses to load with an "invalid 'zap' stanza" error; `brew update` fixes that.

---

If one of these tools saved you some time, a [star](https://github.com/meysam81/homebrew-tap) helps
other people find it.
