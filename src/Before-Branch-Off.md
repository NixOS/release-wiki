# Before Branch-Off

Some steps need to be done a few days prior to branch-off.

## Jobset creation

The [infrastructure team](https://matrix.to/#/#infra:nixos.org) can create the necessary jobsets
in advance. They will not evaluate because the release branch doesn't exist but it allows the
infrastructure team and the release team to work more asynchronously. Reach out to them 1-2 days
before release to create the necessary Hydra Jobsets. You can link them this section.

- [https://hydra.nixos.org/project/nixos](https://hydra.nixos.org/project/nixos)
  - release-26.11
  - release-26.11-small
  - staging-next-26.11-small
- [https://hydra.nixos.org/project/nixpkgs](https://hydra.nixos.org/project/nixpkgs)
  - release-26.11
  - staging-next-26.11
  - staging-26.11

The easiest way to create the new jobsets is to clone the ones from the previous release and rewrite the version number.

Example configuration: [nixos:release-26.05](https://hydra.nixos.org/jobset/nixos/release-25.11#tabs-configuration)

|Field|Value|
|-|-|
|State|Enabled|
|Description|NixOS 26.05 release branch|
|Nix expression|`nixos/release-combined.nix` in input `nixpkgs`|
|Check interval|151200|
|Scheduling shares|5000000 (8.32% out of 60071636 shares)|
|Enable Dynamic RunCommand Hooks:|No (not enabled by server)|
|Number of evaluations to keep|1|

### Inputs for `nixos/release-26.11`, `nixos/release-26.11-small`:

|Input name|Type|Values|
|-|-|-|
|`nixpkgs`|Git checkout|`https://github.com/NixOS/nixpkgs.git release-26.11`|
|`stableBranch`|Boolean|`false`|
|`supportedSystems`|Nix expression|`[ "aarch64-linux"  "x86_64-linux" ]`|

`stableBranch` influences the `versionSuffix` in NixOS and the channel tarball.

  - `true` leads to `26.11.1234.0abs3fe`
  - `false` leads to `26.11pre1234.0abs3fe`

Note that changing this leads to a rebuild of most NixOS tests!

### Inputs for `nixpkgs/release-26.11`:

|Input name|Type|Values|
|-|-|-|
|`nixpkgs`|Git checkout|`https://github.com/NixOS/nixpkgs.git release-26.11`|
|`officialRelease`|Boolean|`false`|
|`supportedSystems`|Nix expression|`[ "aarch64-linux" "aarch64-darwin" "x86_64-linux" ]`|

`officialRelease` influences the `versionSuffix` of the release tarball

  - `true` leads to `26.11.1234.0abs3fe`
  - `false` leads to `26.11pre1234.0abs3fe`

## Update nixpkgs branch protection ruleset

The same as for the jobsets applies to Nixpkgs branch protection rulesets, which can be updated by NixOS org owners in advance.
You can propose the changes as a Pull Request to the NixOS/org repository.

New release branches `release-YY.MM` and `staging-nixos-YY.MM` should be added to the `includes` list in:
- [rulesets/nixpkgs/require-merge-queue.json](https://github.com/NixOS/org/blob/main/rulesets/nixpkgs/require-merge-queue.json) and
- [rulesets/nixpkgs/require-merge-queue-except-periodic-merges.json](https://github.com/NixOS/org/blob/main/rulesets/nixpkgs/require-merge-queue-except-periodic-merges.json)

Example: [NixOS/org#313](https://github.com/NixOS/org/pull/313/files)