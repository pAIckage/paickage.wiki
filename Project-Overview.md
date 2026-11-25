> Derived copy of [README.md](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/README.md) at `42a7b5e3f610c6fa9c8905c8475f5afba5b463e8`. The repository is authoritative. Edit its source and refresh this copy; do not maintain a competing wiki standard.

# PAiCKAGE

**Small packages. Complete solutions. Built for AI.**

PAiCKAGE is an independent ecosystem of modern PHP libraries for human developers
and AI coding agents. One monorepo, one Project and one wiki support independently
installable, independently versioned packages. Minimum language baseline: PHP 8.4.
License: MIT.

No production package has been implemented, approved or published yet. The first
research candidates are Bytes, BigInt, Encoding, Random and Clock. These are
proposals, not installation promises.

- [Architecture and approval](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/standards/architecture.md)
- [Development commands](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/standards/development.md)
- [Workspace and package versioning](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/standards/versioning.md)
- [Package catalogue](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/catalog.json) and [schema](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/catalog.schema.json)
- [Paickage Project](https://github.com/orgs/paickage/projects/2)
- [Human guide](https://github.com/paickage/paickage/wiki)
- [Charter adoption record](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/decisions/0001-monorepo-charter.md)
- [Five findings and pilot comparison](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/research/pilot-comparison.md)
- [Local distribution feasibility](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/research/distribution-feasibility.md)
- [Bytes pilot proposal — owner approval pending](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/proposals/bytes-pilot.md)

The root Composer project is a development workspace. Consumers will install
individual packages through a distribution mechanism verified during the pilot;
they will not install this workspace. Public package publication needs separate
owner authorization.

Runtime packages have no third-party Composer dependencies. Layer 0 packages also
have no PAiCKAGE dependencies. Approved higher-layer packages may depend only on
approved lower-layer PAiCKAGE packages. PHP and declared native extensions form
the accepted foundation.

Wiki mirror: by-dolly
