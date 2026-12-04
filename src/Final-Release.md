# Final Release

Set the following environment variables to execute the commands below

```bash
# The version of the previous stable release
export OLDVER=26.11
# The version that is about to be released
export NEWVER=27.05
export NEWCODENAME=Axolotl
# The future version to be released after $NEWVER
export NEXTVER=27.11
```

## At final release time
### Gather statistics for the release annountement

- Gather the following information about the release for the final announcement and update the numbers in the release announcement PR on [NixOS/nixos-homepage](https://github.com/nixos/nixos-homepage):

  - Number of non-merge commits for the release:

    ```bash
    git log upstream/release-$OLDVER..upstream/release-$NEWVER --no-merges --format=%an | wc -l
    ```

  - Number of contributors for this release:

    ```bash
    git log upstream/release-$OLDVER..upstream/release-$NEWVER --no-merges --format=%an | sort | uniq | wc -l
    ````

  - New/updated/removed packages:

    ```bash
    git switch release-$OLDVER
    NIX_PATH= nix-env -f $PWD -qaP --json --out-path > old.json

    git switch release-$NEWVER
    NIX_PATH= nix-env -f $PWD -qaP --json --out-path > new.json
    ```

    ```python
    #!/usr/bin/env python3

    import json

    with open('old.json') as f:
        old = json.load(f)
    with open('new.json') as f:
        new = json.load(f)

    n_removed = 0
    n_new = 0
    n_updated = 0
    for pkgname,pkg in new.items():
        if pkgname not in old:
            n_new += 1
            continue
        if pkg["version"] != old[pkgname]["version"]:
            n_updated += 1
    for pkgname in old.keys():
        if pkgname not in new:
            n_removed += 1

    print(f"New: {n_new}")
    print(f"Rem: {n_removed}")
    print(f"Upd: {n_updated}")
    ```

    Best to check how the previous announcement post was formulated to see what needs to
    be included.

  - Added/removed modules:

    ```bash
    git diff release-$OLDVER..release-$NEWVER nixos/modules/module-list.nix | grep ^+ | wc -l
    git diff release-$OLDVER..release-$NEWVER nixos/modules/module-list.nix | grep ^- | wc -l
    ```

  - Added/removed options:

    Download the result of the `nixos.options` job in Hydra from both your release and the previous release, then do:

    ```bash
    # removed options:
    comm -23 <(jq -r 'keys[]' old.json | sort) <(jq -r 'keys[]' new.json | sort) | wc -l
    # new options:
    comm -13 <(jq -r 'keys[]' old.json | sort) <(jq -r 'keys[]' new.json | sort) | wc -l
    ```

### On the master branch

1. Create these PRs on master and backport to the release branch:

   1. Update `nixos/doc/manual/release-notes/rl-$NEWVER.section.md` and `doc/release-notes/rl-2511.section.md` with the final release date.

   1. Commit and push all changes.
   
      ```bash
      git commit -m "Release NixOS $NEWVER" -S
      git push upstream master
      ```

### On the release branch

1. Switch to the release branch

   ```bash
   git switch release-$NEWVER
   ```

1. Cherry-pick the release commit from master

1. Push the commit to the release branch

   ```bash
   git push
   ````

1. Find the commit id and tag the release **on the release branch**:

   ```bash
   git tag --annotate --message="Release $NEWVER" "$NEWVER" <COMMIT_ID>
   git push upstream "$NEWVER"
   ```

1. Update [nixos-homepage](https://github.com/NixOS/nixos-homepage) for the release.

   Examples: [24.05](https://github.com/NixOS/nixos-homepage/pull/1453)

   This step requires the released ISOs, from the hydra evaluation with `stableBranch` enabled, to be available.

   1. Update the [`flake.nix`](https://github.com/NixOS/nixos-homepage/blob/5587a754b21aa34310cb1752ddc03da232e2e9d2/flake.nix#L11)
      input `released-nixpkgs-stable` to $NEWVER and then run:

   1. Run `nix flake update` (this updates flake.lock to updated channel).

   1. Merge the announcement PR.

   The website is hosted by a CDN so you may occasionally see the old site for a couple of minutes/hours (?) after your changes

1. Update `channels.nix` in the [infra](https://github.com/NixOS/infra) repository to reflect the `stable` channel
   status for $NEWVER and the `deprecated` status for $OLDVER.
   
   Examples: [25.11](https://github.com/NixOS/infra/pull/907)

1. Create a new topic on [Discourse](https://discourse.nixos.org/) to announce the release.

   Examples: [22.11](https://discourse.nixos.org/t/nixos-22-11-released/23637), [22.05](https://discourse.nixos.org/t/nixos-22-05-released/19404)

1. To mark the channel as released on [search.nixos.org](https://search.nixos.org), trigger a dependabot bump:
   - Go to [github.com/NixOS/nixos-search/network/updates](https://github.com/NixOS/nixos-search/network/updates)
   - Click `flake.nix`' `Recent update jobs` and then `Check for updates`

## After Release

1. Update issue templates to mark the newly released version as stable ([26.11 example](https://github.com/NixOS/nixpkgs/pull/597006))

1. Add the new release to repology. Don't remove old releases, they want to keep them around.

   Example: [26.11](https://github.com/repology/repology-updater/pull/1657)

1. Update [osinfo-db](https://gitlab.com/libosinfo/osinfo-db) entries.

   Example: [26.11](https://gitlab.com/libosinfo/osinfo-db/-/merge_requests/930)

   ```bash
   nix-shell -p "python3.withPackages (p: [ p.lxml p.requests ])" -p cdrkit
   ./scripts/updates/nixos.py --release "$NEWVER" --codename "$NEWCODENAME" --release-date $(date +%F) --next-release "$NEXTVER"
   git add .
   git commit -s -m "nixos: Add $NEWVER release"

   # Run tests to validate your changes
   nix-shell -p "python3.withPackages (p: [ p.lxml p.requests p.pytest ])" -p cdrkit osinfo-db-tools gettext --run "make check"
   # Then create the MR
   ```

1. Check that the AMI image references have been updated: [nixos.github.io/amis](https://nixos.github.io/amis/).
   If not, ping the maintainers of [NixOS/amis](https://github.com/NixOS/amis) to generate new AMI images.  
   The PR needs to be created by a maintainer as the smoke tests require AWS permissions. ([source](https://github.com/NixOS/amis/pull/391#issuecomment-7390225731))

1. Close the [milestone](https://github.com/NixOS/nixpkgs/milestones)

1. Close the [blockers project](https://github.com/orgs/NixOS/projects)

1. Close all issues you opened for the release and unpin them if necessary

1. Ask someone with the appropriate permissions to update the description of the NixOS and NixOS Dev Matrix rooms to include the new release

1. Create an announcement for the retrospective, some days after the old channel is discontinued.
 
   Examples: [22.11](https://discourse.nixos.org/t/nixos-22-11-retrospective/23858), [22.05](https://discourse.nixos.org/t/22-05-retrospective/19413)
