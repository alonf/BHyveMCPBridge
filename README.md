# BHyveMCPBridge

An independent, open-source project to bring Orbit B-hyve irrigation systems to
AI assistants and automation clients through the Model Context Protocol (MCP).
**This is not an official Orbit product.** Orbit does not sponsor or endorse it.

**Status — product design.** The [v0.2 requirements](Docs/BHyveMCPBridge-REQUIREMENTS.md)
describe the complete target. The repository contains documentation and project
governance tools. There is no working bridge, simulator, installation package or
verified device compatibility yet. All capabilities below are planned.

## What watered yesterday?

Imagine asking an assistant that question about two properties. A useful answer
would identify each controller and zone, show when it reported running in local
time, and flag any gaps in the record. If a program was scheduled but no run
appears in the available history, the answer should say what is missing.
Reported runtime alone cannot establish how much water reached the plants.

The goal is a self-hosted bridge that gives any authorized MCP client this
context and lets owners decide precisely what that client can change.

## Planned capabilities

| Owner's question | What the bridge should provide |
| --- | --- |
| What can I manage? | Discover authorized controllers, hubs, hose timers, zones and supported sensors. Show capabilities and limitations by model. |
| Why did a zone skip a run? | Compare native programs, smart watering, delays, connectivity and history. Identify what the provider actually explained. |
| How much water did we use? | Summarize and export records for a chosen interval, with units, coverage and the basis for measured or estimated volumes. |
| Can I change the schedule? | Preview the change, check permissions and conflicts, then verify the effective settings after an approved update. |
| Can I water or stop a zone? | Require an exact target, enforce run limits, disclose the actual scope of a stop and track the result with an operation receipt. |
| What changed while I was away? | Deliver authorized events and warnings, flag gaps after disconnects and help the owner reconcile uncertain operations. |

The target includes remote MCP over Streamable HTTP, local administration,
revocable permissions, backup and recovery, and a simulator for development
without vendor credentials. No specific cloud, AI provider, home automation
platform or notification service is required.

## Two properties, one installation

An owner could manage one controller directly and another through an account
with shared access. Each property groups explicitly mapped devices, even when
they span accounts. A gardener could see history for one property while a
different client could run one authorized zone for a limited time.

If both properties have a zone called “Herbs”, a request to “water Herbs” must
resolve the exact target before any command is sent. A request to stop must
make clear if the controller would stop every active zone.

Each receipt should distinguish dispatch, provider acknowledgement, observed
controller state and independent evidence of flow. A lost response should leave
an uncertain outcome visible for follow-up, without automatically repeating a
start. Model-specific limits and behavior need verification before controls
can be enabled.

## How other tools could use the evidence

The standalone bridge supplies authorized irrigation records, timestamps,
configuration and receipts. A separate agent can combine them with sources
the user authorizes independently. Examples from [Section 12](Docs/BHyveMCPBridge-REQUIREMENTS.md#12-cross-source-intelligence-irrigation-evidence-and-optimization)
include the following.

- **Check delivery.** Compare a reported run with a camera view of the same
  zone. A dry-looking image may warrant inspection, especially when the view
  is clear. Drip lines may be invisible.
- **Review planting changes.** Compare images over time or use a phone photo
  to flag a possible mismatch between the plants and the zone settings.
- **Reconcile a bill.** Compare irrigation volume over the exact billing
  interval with the household meter. Show missing days, estimates and other
  water uses before drawing conclusions.
- **Compare forecasts.** Match the location and forecast window. If Orbit's
  inputs are unavailable, label the independent forecast as separate advice.
- **Evaluate a change.** Explain the evidence for and against a bounded
  adjustment, seek authorization and review subsequent results.

These workflows do not require the bridge to ingest images, read mail or
access utility accounts. A recommendation grants no permission to water.

## Contributing

Start with the [requirements and acceptance scenarios](Docs/BHyveMCPBridge-REQUIREMENTS.md)
and [project workflow](AGENTS.md). During design, open an issue with a
requirement ID, the device family if relevant, and a reproducible example.
Distinguish vendor documentation, observations from community integrations
and behavior still to be verified. Implementation follows the project's
Specrew review and approval process.

Use synthetic examples. Keep credentials, account and device identifiers,
locations, personal images, bills and raw logs out of issues and pull requests.
Live testing requires separate, explicit owner authorization.

## License

[MIT License](LICENSE) · Copyright © 2027 Alon Fliess.
The project license grants no access to Orbit services or anyone's devices.
