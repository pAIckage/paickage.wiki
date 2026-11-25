# PAiCKAGE

Welcome to the paickage wiki!

**Small packages. Complete solutions. Built for AI.**

PAiCKAGE is an independent PHP-only ecosystem of small, complete, independently
installable libraries. One repository, one Project and one attached wiki support
the work. The decision to build the ecosystem is settled; research determines
which individual packages deserve implementation.

## Start here

- [Project overview](Project-Overview)
- [Architecture and owner approval](Architecture)
- [Development and validation commands](Development)
- [Workspace branches and independent versions](Versioning)
- [Production package boundary](Package-Boundaries)
- [Charter adoption and existing resources](Charter-Decision)

## Findings and first pilot

- [Package catalogue](Package-Catalogue)
- [Five-candidate comparison](Pilot-Comparison)
- [Bytes research](Research-Bytes), [BigInt](Research-BigInt), [Encoding](Research-Encoding), [Random](Research-Random), [Clock](Research-Clock)
- [Bytes architectural proposal revision 1](Bytes-Pilot-Proposal)
- [Distribution feasibility evidence](Distribution-Feasibility)
- [Reproduce the local archive experiment](Distribution-Experiment)

The archive experiment demonstrates local independent Composer installation of
two fixture versions without monorepo access. It is not a published package or
public registry. Bytes is the recommended pilot; its scope and proposed 64-bit
PHP constraint still need explicit owner approval. No production package has
been implemented, approved or published.

## Documents and AI access

The main repository keeps enforceable standards, machine-readable architecture,
owner approval records and operational [AGENTS.md](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/AGENTS.md). This wiki
provides the human guide and clearly marked one-way copies of useful documents.
The package archive must also carry its own consumer usage documentation.

Agents can explicitly read this wiki through the ignored local `wiki/` Git
checkout. The root harness points them here; links are navigation, not a promise
that every document is already in model context. Without this checkout, the
repository sources remain available. Use metadata/Git for wiki maintenance;
do not initialize or test it through a browser.

Every derived page links its exact authoritative source revision. Refresh from
that source after relevant changes instead of editing two competing versions.
The [Paickage Project](https://github.com/orgs/paickage/projects/2) is authoritative
for current lifecycle, task status, priorities, blockers and next actions.

Source snapshot: `42a7b5e3f610c6fa9c8905c8475f5afba5b463e8` (2026-11-25). Coordination summaries here are
explanatory snapshots; consult the Project for current state. No package release
or official tag was created for this preparation.

Guide expansion and derived mirrors: by-dolly
