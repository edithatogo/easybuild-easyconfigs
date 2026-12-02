# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/easybuild-easyconfigs` on `develop`, starting from
commit `ccc076be65a809037f755cee6c8296f4744ac944` and tree `c9580981e8abac3a0cf0b4f04db29ef8d734315a`. It belongs to the
repositories-with-open-PRs cohort; no assertion that every current PR is
conflict-free is made.

This maintenance caller applies only to the develop branch of this EasyBuild easyconfigs fork, following its contribution guide. Easyconfig recipes, compiler/MPI toolchains, source checksums, licenses, framework/easyblock versions and release notes retain their existing scope. No scientific package, build toolchain or recipe payload is installed or executed; no upstream contribution is implied.

Both central references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`. The caller grants
only `contents: read` and `pull-requests: read`, with no local checkout, steps
or inherited secrets. The shared job checks out its fixed central source
without persisted credentials, reads current metadata and may acquire bounded
public Git objects to prepare at most two isolated proposals within 12 minutes.
Repository writes, PR publication, merging, model execution and automatic
consumer acceptance remain outside that authority.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The three reconciliation workflow
names are excluded from self-triggering. Serial GitHub concurrency may coalesce
pending events and does not promise a separate run for every event.

## Ownership and source validation

Complete current open-PR file inventories were checked: #4 (`7b503a4f079f`). None of the prepared
paths overlaps them. Existing workflows, native source, settings, required checks
and scientific or data controls are preserved.

Preparation used only exact root/GitHub/workflow tree metadata and the small
applicable text files. Native Git independently reconstructed every changed
ancestor's original tree identity before creating the scoped maintenance tree.
Unchanged subtree and blob identities are retained without acquiring their
payloads. This is a bounded source view, not a complete working checkout.

The caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1. Exact
canonical-source/caller checks retain the same 16 rejected source, permission,
execution, checkout, timeout and event-boundary negative controls. The
prepared files passed the existing pinned Gitleaks 8.30.1 staged scanner in a
disposable source view, using the unchanged shared configuration. Repository
ignore files and inline allowances cannot waive that check. This does not
claim full-history privacy or native application-suite qualification.

The native Static Analysis workflow runs flake8 plus easyconfig-specific rules. Its unchanged unit-test matrix installs EasyBuild framework/easyblocks and Lmod, runs python -O -m test.easyconfigs.suite, checks source distributions and builds M4. Those native commands require the complete repository and additional runtime/toolchain acquisition, and were not run in this bounded source view. Native CI and full-history privacy gates remain required; the caller checks do not qualify recipes or HPC software.

## Integration and rollback

- [x] Prepare the scoped source change and exact tree/file evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream contribution, local-computer
installation, runtime migration, data release or additional authority is implied.

## Applicable source context

- [README.rst](https://github.com/edithatogo/easybuild-easyconfigs/blob/ccc076be65a809037f755cee6c8296f4744ac944/README.rst)
- [CONTRIBUTING.md](https://github.com/edithatogo/easybuild-easyconfigs/blob/ccc076be65a809037f755cee6c8296f4744ac944/CONTRIBUTING.md)
- [setup.cfg](https://github.com/edithatogo/easybuild-easyconfigs/blob/ccc076be65a809037f755cee6c8296f4744ac944/setup.cfg)
- [.github/pull_request_template.md](https://github.com/edithatogo/easybuild-easyconfigs/blob/ccc076be65a809037f755cee6c8296f4744ac944/.github/pull_request_template.md)
- [.github/workflows/linting.yml](https://github.com/edithatogo/easybuild-easyconfigs/blob/ccc076be65a809037f755cee6c8296f4744ac944/.github/workflows/linting.yml)
- [.github/workflows/unit_tests.yml](https://github.com/edithatogo/easybuild-easyconfigs/blob/ccc076be65a809037f755cee6c8296f4744ac944/.github/workflows/unit_tests.yml)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/easybuild-easyconfigs/blob/ccc076be65a809037f755cee6c8296f4744ac944/.github/workflows/privacy-secrets.yml)
