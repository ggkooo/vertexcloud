<div align="center">

# VertexCloud

**Workspace that groups every VertexCloud repository**

![Repositories](https://img.shields.io/badge/repositories-5-blue)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)

</div>

---

## Overview

VertexCloud is a VPS/cloud provider running on owned hardware (Proxmox VE, Rio Grande do Sul, Brazil). This repository doesn't hold any code of its own: it pins each project as a Git submodule, so the whole platform can be cloned, browsed and kept in sync from a single place.

## Repositories

| Repository | Description | Stack |
|---|---|---|
| [`b-vertex-cloud`](https://github.com/ggkooo/b-vertex-cloud) | Platform API: VM provisioning on Proxmox, backups, billing, auth, live chat and admin tooling | Laravel 13, PHP 8.3 |
| [`f-vertex-cloud`](https://github.com/ggkooo/f-vertex-cloud) | Marketing site, customer dashboard and admin panel | React 19, TypeScript, Vite |
| [`b-vertexcloud-landing`](https://github.com/ggkooo/b-vertexcloud-landing) | API of the Mentoria landing page (votes, contacts, admin dashboard) | Laravel 13, SQLite |
| [`f-vertexcloud-landing`](https://github.com/ggkooo/f-vertexcloud-landing) | Mentoria landing page with live voting and its admin dashboard | React 19, TypeScript, Vite |
| [`t-vertexcloud`](https://github.com/ggkooo/t-vertexcloud) | Network tooling: creates customer VLANs on pfSense and the switch in one run | Python, pfSense REST API |

The prefix tells the role of each repository: `b-` backend, `f-` frontend, `t-` tooling.

## Project structure

```
vertexcloud/
├── b-vertex-cloud/          # Platform API
├── f-vertex-cloud/          # Platform web console
├── b-vertexcloud-landing/   # Landing page API
├── f-vertexcloud-landing/   # Landing page
└── t-vertexcloud/           # Network tooling
```

## Getting started

Requires Git with SSH access to the repositories above.

```bash
git clone --recurse-submodules git@github.com:ggkooo/vertexcloud.git
cd vertexcloud
```

Already cloned without the submodules:

```bash
git submodule update --init
```

Each repository has its own README with its setup, environment variables and scripts.

## Updating the pinned versions

Each submodule is pinned to a specific commit. To move them all to the latest commit of their branch and record it here:

```bash
git submodule update --remote
git add b-vertex-cloud f-vertex-cloud b-vertexcloud-landing f-vertexcloud-landing t-vertexcloud
git commit -m "chore: update the repositories"
```

## License

Private and proprietary.
