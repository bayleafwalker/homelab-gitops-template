# Plan

As of 25 December 2026. This is the owner plan for this template's part of row EE-22g in the
[estate evolution plan](https://github.com/bayleafwalker/agentops/blob/main/docs/plans/agentops/2026-10-17-estate-evolution-plan.md): name who the
template is for, and prove one reproducible use.

## Where it stands

- The template is for someone starting a cluster of one or two nodes. `bootstrapping.md` is
  their guide.
- The `Validate` workflow builds the Kustomize tree and runs `scripts/check-repo.sh` without a
  cluster. That is a source test.
- No bootstrap from a clean copy has been recorded.

## Next step

Follow `bootstrapping.md` from a fresh copy, with new keys, on one disposable virtual machine,
until Flux reports the starter services as reconciled. Note every step where the guide was wrong or
incomplete, and fix it here.

It is done when a second clean copy gets through the corrected guide without extra steps. Record the
commit, the tool versions and the result in this file.
