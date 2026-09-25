# Flynn Infrastructure

Infrastructure, provisioning, and deployment tooling for the Flynn PaaS rebuild on Debian 13 (Trixie) with cgroups v2 support.

## Directory Structure

- `vagrant/` -- Vagrant cluster definitions and provisioning scripts (libvirt/KVM)
- `specs/` -- Technical specifications (dev environment, dev machine, TUF setup, TUF/IPFS mirror, architecture)
- `flynn/` -- Git submodule: Flynn source checkout (see below)
- `flynn-tuf-repo/` -- Git submodule: TUF repository checkout (see below)
- `tufdump/` -- small Go utility for dumping TUF repository metadata
- `build/` -- local build output (image artifacts)
- `layer-cid-map.json` -- squashfs layer blob -> IPFS CID mapping cache
- `Dockerfile.dev`, `docker-compose.yml`, `.tool-versions`, `opencode.json` -- dev container and toolchain/agent config
- `schema` -- symlink to a local `flynn/schema` checkout (only resolves on the original dev box; dangling elsewhere)
- `implementation-plan.md` -- Project status, phase tracking, key decisions, and the project todo lists
- `AGENTS.md` -- AI agent instructions for working on this project

## Related Repositories

- [consolving/flynn](https://github.com/consolving/flynn) -- Flynn source code (Go monorepo; `main` is the active branch, work happens on feature branches based on `main`; `debian13-cgroups-v2-bootstrap` is the historical bootstrap branch)
- [consolving/flynn-tuf-repo](https://github.com/consolving/flynn-tuf-repo) -- TUF repository metadata and artifacts (published via GitHub Pages)

## Quick Start

Single-node Flynn cluster on a KVM-capable host:

```sh
cd vagrant/
vagrant up node1
```

Three-node cluster:

```sh
cd vagrant/
NUM_NODES=3 vagrant up
```

See `vagrant/provision.sh` and the Vagrantfile header for configuration options.
