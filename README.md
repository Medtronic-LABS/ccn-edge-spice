# ccn-edge-spice

CCN **edge coordinator for SPICE**. It connects SPICE to the Care Coordination
Network: speaking Beckn (BAP and/or BPP) to the fabric, and translating between
fabric domain objects and SPICE's data model.

> SPICE is Medtronic Labs' platform for managing chronic / non-communicable disease care. Adjust this description to match your team's framing.

## What it does

- Exposes SPICE on the network as a CCN node.
- Maps CCN fabric domain objects ⇄ SPICE records.
- Calls SPICE's APIs to read and write data for coordination flows.
- Handles node identity, signing, and registry registration.

## Built on

- `ccn-edge-sdk` — the common edge interface and template.
- `ccn-fabric-schemas` (pinned release) — the contracts.

## Configuration

TODO: SPICE connection details, node identity/keys, registry endpoint, schema
version to pin.

## Getting started

TODO: stack, run, and test instructions. Conformance: run against `ccn-reference-cc`.

## License

TODO — note SPICE's own license when choosing.
