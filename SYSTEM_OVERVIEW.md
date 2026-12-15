# SudoGary system and portfolio overview

Status: current public-safe overview. Review this document first when a change
affects the system's shared direction, project inventory, or public description.

## Purpose and ownership

SudoGary is the user-facing assistant for a set of connected home and personal
projects. ChatBotCentralCore owns assistant conversation, routing, policy, and
cross-service coordination. Capability services own their domain data and
operations; device clients provide input and output at the edge.

This file governs the shared project map and the order for keeping project
documentation current. It does not replace service-owned API contracts,
operational instructions, or deployment evidence. Those remain with the
corresponding private repository.

## Documentation authority

For implementation and operation, use each service's current README, API/MCP
contract, and dated acceptance evidence. The central ChatBotCentralCore docs
hold the cross-service architecture, documentation rules, roadmap, and index.
This public overview summarizes that direction; the profile `README.md` is the
short public introduction and project catalogue.

## Update order

For any system-wide change:

1. Update this overview first when the shared direction, ownership, policy, or
   project inventory changes. Record which service documents need to follow.
2. Update the affected service design, README, API contract, and acceptance
   record in the repository that owns each behavior.
3. Refresh the central documentation index and roadmap when ownership,
   integration, project status, or shared policy changes.
4. Update the profile README last, using only facts verified in the owning
   documentation and evidence.
5. Check every affected repository's identity file, registry binding, branch,
   and remote before publishing.

For a service repository, `service_identity.json` binds the checkout to the
runtime service registry. For a non-service project such as this portfolio,
`project_identity.json` binds it to the project registry. Both are checked by
the same pre-push repository identity guard. The project identity records the
GitHub target without adding this documentation project to the runtime service
inventory.

## Public disclosure

This repository is public. Keep the overview and profile README suitable for
any reader. Do not add credentials, private endpoints, device addresses,
household sensor observations, personal profile data, or links that grant
access to private repositories. Describe private projects at a level the owner
has chosen to share. Label proposals and prototypes clearly, and do not present
source code, deployment, and live verification as the same status.

## Awareness project status

SudoGary Awareness is a proposed project. Its architecture document describes
the intended sensing and awareness theory; no awareness service is implemented
or registered as a runtime capability. Keep public descriptions at that level
until implementation and evidence support a stronger claim.
