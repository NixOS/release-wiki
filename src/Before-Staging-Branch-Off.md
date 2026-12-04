# Before Staging Branch-Off

## Update nixpkgs branch protection ruleset

New staging branches (i.e. `staging-YY.MM` and `staging-next-YY.MM`) should be added to
[rulesets/nixpkgs/require-merge-queue-except-periodic-merges.json](https://github.com/NixOS/org/blob/977414a805a7d540c4c64b97aecbadf9fbc0a469/rulesets/nixpkgs/require-merge-queue-except-periodic-merges.json).

You can propose the changes as a Pull Request to the [NixOS/org](https://github.com/NixOS/org) repository.
They can be applied by NixOS org owners or nixpkgs admin in advance.

Example: [NixOS/org#258](https://github.com/NixOS/org/pull/258/changes)