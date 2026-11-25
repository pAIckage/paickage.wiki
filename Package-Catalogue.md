# Package catalogue

Derived from [catalog.json](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/catalog.json) at `42a7b5e3f610c6fa9c8905c8475f5afba5b463e8`. Architecture comes from the catalogue; lifecycle, scheduling, blockers and next actions come from the [Project](https://github.com/orgs/paickage/projects/2).

All entries below are proposals. None has a production directory, architectural approval or public release. Verified design dependencies do not prove future implementation independence.

## paickage/bytes

Bounds-checked binary data manipulation.

- Namespace: `Paickage\Bytes`.
- Scope: **proposed** — Immutable binary sequences with exact slicing, concatenation, fixed-width replacement and checked unsigned 8/16/32-bit fields with explicit multibyte endianness; proposed 64-bit PHP platform constraint. Excludes signed/64-bit/float conversions, streams, encoding and generalized binary processing.
- Layer: **proposed 0**.
- Runtime packages: **verified** `[]`.
- Mandatory extra/native extension findings: **verified** `[]`.
- [Package tracking issue](https://github.com/paickage/paickage/issues/7) and [source research](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/research/bytes.md).

## paickage/bigint

Exact arbitrary-precision integer arithmetic.

- Namespace: `Paickage\BigInt`.
- Scope: **proposed** — Pure-PHP exact signed arbitrary-precision integers, canonical parsing, arithmetic and bounded base conversion; no decimal/fraction/money types, floating-point inputs or cryptographic guarantees.
- Layer: **proposed 0**.
- Runtime packages: **verified** `[]`.
- Mandatory extra/native extension findings: **verified** `[]`.
- [Package tracking issue](https://github.com/paickage/paickage/issues/8) and [source research](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/research/bigint.md).

## paickage/encoding

Strict binary-to-text encoding and decoding.

- Namespace: `Paickage\Encoding`.
- Scope: **proposed** — Coherent RFC 4648 Base16/Base32/Base32Hex/Base64/Base64URL profiles with explicit canonical decoding policy; excludes Crockford/Base58 follow-ons, streams and timing guarantees.
- Layer: **proposed 0**.
- Runtime packages: **verified** `[]`.
- Mandatory extra/native extension findings: **verified** `[]`.
- [Package tracking issue](https://github.com/paickage/paickage/issues/9) and [source research](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/research/encoding.md).

## paickage/random

Additional randomness capabilities beyond native PHP, if justified.

- Namespace: `Paickage\Random`.
- Scope: **proposed** — Only a future consumer-justified secure token or sampling policy beyond native Randomizer; no custom entropy/PRNG implementation or implicit deterministic production fallback.
- Layer: **proposed 0**.
- Runtime packages: **verified** `[]`.
- Mandatory extra/native extension findings: **verified** `["ext-random"]`.
- [Package tracking issue](https://github.com/paickage/paickage/issues/10) and [source research](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/research/random.md).

## paickage/clock

Predictable wall-clock and monotonic time abstractions.

- Namespace: `Paickage\Clock`.
- Scope: **proposed** — Owned injectable wall-clock interface with system, frozen and explicitly adjustable clocks returning immutable UTC instants; excludes monotonic-time conflation, schedulers and framework/interoperability adapters.
- Layer: **proposed 0**.
- Runtime packages: **verified** `[]`.
- Mandatory extra/native extension findings: **verified** `["ext-date"]`.
- [Package tracking issue](https://github.com/paickage/paickage/issues/11) and [source research](https://github.com/pAIckage/paickage/blob/42a7b5e3f610c6fa9c8905c8475f5afba5b463e8/planning/research/clock.md).

Catalogue mirror: by-dolly
