# EOL cleanup

The old release reaches its end of life one month after the new release
gets released. At that point a few cleanup tasks need to be done.

1. Set the EOL channel status from `deprecated` to `unmaintained` in `infra`. Examples:
    - [channels: Deprecate NixOS 22.05](https://github.com/NixOS/infra/pull/229)
    - [channels: Mark 21.11 as unmaintained](https://github.com/NixOS/infra/pull/211)
    - [channels:21.05 is unmaintained](https://github.com/NixOS/infra/pull/201)

1. Once this is merged, update the [`nixos-search`](https://github.com/NixOS/nixos-search)
   repository to reflect that status on [search.nixos.org](https://search.nixos.org).
   - Go to [github.com/NixOS/nixos-search/network/updates](https://github.com/NixOS/nixos-search/network/updates)
   - Click `flake.nix`' `Recent update jobs` and then `Check for updates`

1. Close all pull requests that target one of the the old release- or staging-branches
   - Use `is:pr state:open base:release-YY.MM base:staging-YY.MM base:staging-nixos-YY.MM` as filter.
<!-- TODO: Write a tiny script using the GitHub API -->

1. Prune old [backport labels](https://github.com/NixOS/nixpkgs/labels?q=backport)

1. Ping the [NixOS/amis](https://github.com/NixOS/amis) maintainers to prune old AMIs.

Now create a PR that contains the following changes:

1. Remove the old release from the [periodic merge workflows](https://github.com/NixOS/nixpkgs/commit/8befefd1a72da597bdb1d01e97127e0c9866912e)

1. Remove the references to the old release in `.github/PULL_REQUEST_TEMPLATE.md`

   Examples: [25.05](https://github.com/NixOS/nixpkgs/commit/23454de4554d675d144a5cbeaf0be391a43e5f7f)

1. Remove the references to the old release in `.github/ISSUE_TEMPLATE/*`

   Examples: [25.05](https://github.com/NixOS/nixpkgs/commit/7a31ddea37d998b8f0d5813e71abda0a6a6e75c0)

1. Remove the old release branch from auto-labeler in `.github/labeler-no-sync.yml`

   Examples: [25.05](https://github.com/NixOS/nixpkgs/commit/e83d9fbf169c90bfd9d784f11c8fcc303181e388)

1. Increase the `oldestSupportedRelease` in `lib/trivial.nix` to match
   the oldest supported release.

   Note: This may need a separate PR as it can be breaking.

   Examples: [22.05](https://github.com/NixOS/nixpkgs/pull/180152)

1. Remove old release from LXC/Incus image server

   Ping [Adam C. Stephens](https://github.com/adamcstephens) or open a Pull Request to [lxc/lxc-ci](https://github.com/lxc/lxc-ci/blob/720a50e23f9a122694056d7394226476ae24f973/jenkins/jobs/image-nixos.yaml#L19-L21)

1. Update the nixpkgs branch protection rules in [NixOS/org](https://github.com/NixOS/org) and remove the old branches from the Merge Queue rules at:
   - [rulesets/nixpkgs/require-merge-queue.json](https://github.com/NixOS/org/blob/main/rulesets/nixpkgs/require-merge-queue.json)
   - [rulesets/nixpkgs/require-merge-queue-except-periodic-merges.json](https://github.com/NixOS/org/blob/main/rulesets/nixpkgs/require-merge-queue-except-periodic-merges.json)

   Example: [NixOS/org#226](https://github.com/NixOS/org/pull/226/changes)
