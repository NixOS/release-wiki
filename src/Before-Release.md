# Before Release

Some release related tasks can be done a few days prior to release.

## Before the final release

- Two days before expected release date, change `stableBranch` to `true` in Hydra and wait for the channel to update

- Re-check that the release editors have completed their work on the release notes

- Merge the Pull Request that marks broken packages as broken

- Update [Upgrading NixOS](https://nixos.org/manual/nixos/stable/index.html#sec-upgrading) section of the manual to
  match new stable release version and backport this as well. This way the manual will already reflect the new version
  on release. Example: [22.05](https://github.com/nixos/nixpkgs/commit/cbaacfb8dfa2ddadfb152fa8ef163b40db9041af)

- Ensure the installer images are sufficiently tested on both aarch64 and x86_64 linux:
  - Graphical (GNOME/KDE)
  - Minimal

  All ISO images can be found on the `nixos/release-$NEWVER` hydra jobset.

  If you don't have any hardware to test the aarch64-linux on, [QEMU
  emulation](QEMU-aarch64.md) should allow to boot the images in a
  reasonable time to check the installer starts and is usable.

### Draft the release announcement

- Create a **draft** PR against [NixOS/nixos-homepage](https://github.com/nixos/nixos-homepage)
  and request a review from the marketing team. This allows them to review
  the announcement.
  
  Make sure to push to a branch on the `nixos-homepage` repository, not your
  own fork, so the CI actions work properly.

- The announcement is located under `core/src/content/blog/announcements/`
  ([25.05 example](https://github.com/NixOS/nixos-homepage/blob/7b1991b67a1565832170dcb53d5cf580d9cb3bcb/core/src/content/blog/announcements/2025-05-23_nixos-25.05.md)).

- Add a compressed version of the NixOS logo
  ([25.05 example](https://github.com/NixOS/nixos-homepage/blob/7b1991b67a1565832170dcb53d5cf580d9cb3bcb/core/src/assets/logo/nixos-logo-25.05-warbler-lores.png)).
  The logo should have a width of 512px.

- Ask your fellow release team members and artists how they want to be
- referred to in the release announcement: by full name or just by nickname?

#### Template

You can use this template as a basis for the announcement:

```
---
id: nixos-YY.MM
title: NixOS YY.MM released
date: YYYY-MM-DDT08:00:00.000Z
category: announcements
---

![NixOS YY.MM NEW_CODENAME logo](../../../assets/logo/nixos-logo-YY.MM-NEW_CODENAME-lores.png)

Hey everyone, we are [RELEASE_MANAGER_1](https://github.com/RELEASE_MANAGER_1) and
[RELEASE_MANAGER_2](https://github.com/RELEASE_MANAGER_2), the release managers of
the newest release of NixOS. We are very proud to announce the public availability
of NixOS YY.MM "NEW_CODENAME".

NixOS is a Linux distribution. Its underlying package repository Nixpkgs can also
be used on other Linux systems and macOS with the Nix package manager.

This release will receive bugfixes and security updates for seven months (up until NEW_EOL_DATE).
The old release YY.MM "OLD_CODENAME" is now officially deprecated and will reach
its end-of-life and stop receiving security updates after OLD_EOL_DATE.

- [NixOS Release Notes](/manual/nixos/stable/release-notes#sec-release-YY.MM)
- [Highlights](/manual/nixos/stable/release-notes#sec-release-YY.MM-highlights)
- [New Modules](/manual/nixos/stable/release-notes#sec-release-YY.MM-new-modules)
- [Backward Incompatibilities](/manual/nixos/stable/release-notes#sec-release-YY.MM-incompatibilities)
- [Other Notable Changes](/manual/nixos/stable/release-notes#sec-release-YY.MM-notable-changes)
- [Nixpkgs Release Notes](/manual/nixpkgs/stable/release-notes#sec-nixpkgs-release-YY.MM)
- [Highlights](/manual/nixpkgs/stable/release-notes#sec-nixpkgs-release-YY.MM-highlights)
- [Backward Incompatibilities](/manual/nixpkgs/stable/release-notes#sec-nixpkgs-release-YY.MM-incompatibilities)
- [Other Notable Changes](/manual/nixpkgs/stable/release-notes#sec-nixpkgs-release-YY.MM-notable-changes)
- [Nixpkgs Library](/manual/nixpkgs/stable/release-notes#sec-nixpkgs-release-YY.MM-lib)
- [Upgrade Instructions](/manual/nixos/stable/#sec-upgrading)
- [ISO Image Downloads](/download)

The YY.MM release was made possible due to the efforts of **TBD** contributors,
who authored **TBD** commits since the previous release.

## Highlights

Our vast and routinely maintained set of packages has also been updated.
This release of Nixpkgs

- Added TBD new packages
- Updated TBD existing packages
- Removed TBD outdated packages, in an effort to keep the package set maintainable and secure.

In addition to packages from Nixpkgs, the NixOS Linux distribution also features composable
configuration modules and integration tests for distributed systems.
This release of NixOS

- Added TBD new modules and TBD configuration options
- Removed TBD outdated modules and TBD configuration options.

### HIGHLIGHT 1

Lorem ipsum...

### HIGHLIGHT 2

Lorem ipsum...

## Special Thanks

We want to personally thank

- [RELEASE_EDITOR_1](https://github.com/RELEASE_EDITOR_1) and [RELEASE_EDITOR_2](https://github.com/RELEASE_EDITOR_2) for editorializing the release notes
- [RELEASE_ARTIST](https://github.com/RELEASE_ARTIST/) for the release logo
- The NixOS infrastructure team for their dutiful tending to our build infrastructure
- The Nixpkgs staging team for supporting our staging cycles and the patient fixing
  of many build errors.

We also want to thank all contributors who made this release possible!

## Reflections and closing

We are grateful for the opportunity to support the community as release managers and to
learn about and participate in the release process. Seeing all the contributors working
in their area of the project to improve it has been an exciting experience. We would
like to thank everyone in the community for that. We are looking forward to the next
release, NixOS FYFY.FMFM "FUTURE_CODENAME".
```

Make sure to replace the placeholders:
- release team members:
  - `RELEASE_MANAGER_1`, `RELEASE_MANAGER_2`
  - `RELEASE_EDITOR_1`, `RELEASE_EDITOR_2`
  - `RELEASE_ARTIST`
- previous Release:
  - `OYOY.OMOM`: previous release number (in `YY.MM` format)
  - `OLD_CODENAME`
  - `OLD_EOL_DATE` (in `YYYY-MM-DD` format)
- this release:
  - `YY.MM`: release number
  - `NEW_CODENAME`
  - `NEW_EOL_DATE` (in `YYYY-MM-DD` format)
- future release:
  - `FYFY.FMFM`: release number (in `YY.MM` format)
  - `FUTURE_CODENAME`
