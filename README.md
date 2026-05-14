# Cadre Desktop — Binary Releases

Public, binaries-only mirror of releases for the Cadre desktop shell. Source lives in [`zmullz/cadre`](https://github.com/zmullz/cadre) (private). This repo contains no source code — only compiled `.app` / `.dmg` archives and Ed25519-signed updater manifests.

The split exists because Cadre's source repo is private, and GitHub returns 404 on anonymous release-asset downloads from private repos. The Tauri auto-updater needs to fetch the manifest + binary without authentication, so the desktop releases live here.

## Why trust the binaries

Every release artifact is signed with an Ed25519 key whose public half is baked into the running Cadre app. The Tauri updater plugin refuses to apply any binary whose signature doesn't verify against that pubkey. The private key never leaves the build environment.

## Auto-update endpoint

The Tauri updater polls:
`https://github.com/zmullz/cadre-desktop-releases/releases/latest/download/latest.json`

That URL always redirects to the most recent (non-prerelease) release's manifest.
