# Cordis Meta-Framework - Documentation Workspace

This repository contains documentation, tutorials, and helper scripts for
[ Cordis ](https://github.com/cordiverse/cordis). The upstream source is
tracked as the `cordis/` Git submodule on its `main` branch.


<div align="center">
  <h1 id="satori">Cordis</h1>
</div>

A Meta-Framework of Spatiotemporal Composability.

**Cordis is under active development. The API is not yet stable and may change without notice.**

- Paper: [_A Programming Paradigm for Spatiotemporal Composability_](https://github.com/cordiverse/paper)
- Documentation: [cordis-primer](https://deepseek-harness.github.io/deepseek-harness/reference/cordis-primer)

## Site (GitHub Pages)

This repository is published as a static documentation site. It is served
from the repository root, so every folder and file is reachable by its real
path (e.g. the visual explainers live under `visuals/`).

- **Site homepage:** <https://acryldev.github.io/cordis-meta-framework-spatiotemporal-composability/>
- **Coding-agent guide:** <https://acryldev.github.io/cordis-meta-framework-spatiotemporal-composability/visuals/cordis-coding-agent-guide.html>
- **Framework explainer:** <https://acryldev.github.io/cordis-meta-framework-spatiotemporal-composability/visuals/cordis-framework-explainer.html>
- **Paper explainer:** <https://acryldev.github.io/cordis-meta-framework-spatiotemporal-composability/visuals/cordis-paper-spatiotemporal-composability.html>

>The site uses a `.nojekyll` marker so files are served verbatim as a static
> webserver (no Jekyll build) — paths map 1:1 to repository paths.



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

## Community

- ⭐ Support ACRYL: [github.com/acryldev/acryl](https://github.com/acryldev/acryl)
- 💬 Join the ACRYL discussion on [Discord](https://discord.gg/cY9KXMex69)
