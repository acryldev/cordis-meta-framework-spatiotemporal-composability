# Cordis Meta-Framework - Documentation Workspace

This repository contains documentation, tutorials, and helper scripts for
[ Cordis ](https://github.com/cordiverse/cordis). The upstream source is
tracked as the `cordis/` Git submodule on its `main` branch.

## Clone and initialize

```bash
git clone --recurse-submodules <this-repository-url>
```

For an existing clone:

```bash
./scripts/init-submodules.sh
```

## Update Cordis

```bash
./scripts/update-cordis.sh
git add cordis .gitmodules
git commit -m "chore: update Cordis submodule"
```

The update script fetches `cordiverse/cordis` and fast-forwards the local
submodule to its latest `main` commit. It stops if `cordis/` has local changes.

> A Git submodule is intentionally pinned to a commit. Run the update script
> and commit the changed `cordis` gitlink whenever this workspace should adopt
> a newer upstream revision.
