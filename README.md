# Emersio packages

Package repositories for apps by terminalis, listed at [emersio.github.io](https://emersio.github.io/).

## Flatpak

```sh
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak remote-add --user --if-not-exists emersio https://emersio.github.io/packages/flatpak/emersio.flatpakrepo
```

Signing key `0E01 472A 68F3 E4CD 6D4A 88CC F5D5 209C FD7E BAD0`.

## Homebrew

```sh
brew install --cask emersio/tap/<app>
```

The casks are in [emersio/homebrew-tap](https://github.com/emersio/homebrew-tap), which each app's release updates.

## F-Droid

```text
https://emersio.github.io/packages/fdroid/repo?fingerprint=E172E436AAECD5F656AFEB2D40F3011C111C114AB1A60507672CEA5ACBDC17D2
```

In Obtainium, use the "F-Droid Third Party Repo" source with `https://emersio.github.io/packages/fdroid/repo` and
the app's ID.

## How it works

`.github/workflows/publish.yml` runs after each app's release and on every push to `main`. It rebuilds the
Flatpak and F-Droid repositories from each app's latest GitHub Release, signs them, and publishes them under
`https://emersio.github.io/packages/`, with the page in `site/` at the root. The apps are the repos in
`FLATPAK_APPS` and the files in `fdroid/metadata/`; adding one adds it to its repository and to the page. The page also
lists every cask in the Homebrew tap whose version isn't `0.0.0`, the placeholder before an app's first macOS release.
