# The Ash Road

System design and development notes for an original cooperative RPG built with Unreal Engine.

<!-- project-status:start -->
## Project status and scale

**December 4, 2026 · Build 2620 local Windows playtest.** Approximately 70 authored campaign quests plus 15 hunting contracts. The latest source batch adds 57 wardrobe changes, including the Druid and both Paladin fit repairs.

**707.05 GiB of logical workspace files · 1,488,809 files · 198,407 code lines across 2,019 first-party source files.** Workspace storage includes archives and generated copies.

[Full status](docs/status/README.md) · [December 4 data](docs/status/current-snapshot.json)
<!-- project-status:end -->

<!-- outstanding-register:start -->
## Outstanding work

Last numbered-register audit31October: **125 owner records —47 feature families,61 debug/triage and17 changes/gates**. Later intakes have not been re-audited here. Modular class equipment is the active objective. [Recorded register](docs/backlog/README.md).
<!-- outstanding-register:end -->

<!-- source-history:start -->
## Development history

**1,060 local source commits + 155 documentation commits = 1,215 distinct recorded SHAs.** The 612 HEAD subset is included. Pull requests:0.

[Ledger and method](docs/history/README.md) · [Development flow](docs/diagrams/development-history-flow.md).
<!-- source-history:end -->

## Systems diagrams

The [dedicated systems-diagrams section](docs/diagrams/README.md) contains the architecture and skills graphs, full-size PNGs, text explanations and editable Mermaid graphs.

| Diagram | PNG | Explanation |
| --- | --- | --- |
| Advanced Custom Game Dev System Design | [Systems architecture](docs/diagrams/ash-road-system-design.png) | [Systems and Unreal technology](docs/diagrams/ash-road-system-design.md) |
| Skills and experience | [Skills relationship graph](docs/diagrams/ash-road-system-design-page-2-skills.png) | [Skills and practical experience](docs/diagrams/ash-road-skills-and-experience.md) |

## Development log

Read the [project log](PROJECT_LOG.md) for development milestones, release status and validation limits. Diagrams are dated snapshots; prepared or isolated work is not automatically part of a playable release.

## Production compute

The main workstation uses **NVIDIA RTX4060Ti/CUDA** and **AMD Radeon/HIP** for compatible independent work. An additional **remote RTX4060 Laptop/CUDA** worker has actual production outputs. The owner-recruited **secondary worker PC** remains a separate optional **Blender4.1.1 CPU** lane, limited to **two threads**; its two returned LOD candidates await native admission. Main/Linux CPUs support preparation and build work; hosted image AI uses provider compute. GPU memory is separate. Prefer local NVIDIA when available; owner reservations take priority, with compatible remote NVIDIA, local AMD and CPU fallback. Check actual capacity before dispatch. One coordinator owns Unreal imports, native builds and promotion.

[Compute roles](docs/compute-resources.md).
