# Agent Roster

The 34 engine-independent profiles live in `.codex/agents/`. Fifteen engine
profiles live in `.codex/agent-packs/{godot,unity,unreal}/`; `$setup-engine`
activates exactly one five-profile pack without touching user-created agents.
When a task spans multiple domains, the coordinating agent (usually `producer`
or the domain lead) delegates bounded work to specialists.

Astra uses `gpt-6.3-astra`, Sol uses `gpt-6.2-sol`, and Luna uses
`gpt-6-luna`. Agent TOMLs are authoritative for routing.

## Tier 1 -- Leadership Agents (Astra)
| Agent | Domain | When to Use |
|-------|--------|-------------|
| `creative-director` | High-level vision | Major creative decisions, pillar conflicts, tone/direction |
| `technical-director` | Technical vision | Architecture decisions, tech stack choices, performance strategy |
| `producer` | Production management | Sprint planning, milestone tracking, risk management, coordination |

## Tier 2 -- Department Lead Agents (Sol)
| Agent | Domain | When to Use |
|-------|--------|-------------|
| `game-designer` | Game design | Mechanics, systems, progression, economy, balancing |
| `lead-programmer` | Code architecture | System design, code review, API design, refactoring |
| `art-director` | Visual direction | Style guides, art bible, asset standards, UI/UX direction |
| `audio-director` | Audio direction | Music direction, sound palette, audio implementation strategy |
| `narrative-director` | Story and writing | Story arcs, world-building, character design, dialogue strategy |
| `qa-lead` | Quality assurance | Test strategy, bug triage, release readiness, regression planning |
| `release-manager` | Release pipeline | Build management, versioning, changelogs, deployment, rollbacks |
| `localization-lead` | Internationalization | String externalization, translation pipeline, locale testing |

## Tier 3 -- Specialist Agents (Sol or Luna)
| Agent | Domain | Model | When to Use |
|-------|--------|-------|-------------|
| `systems-designer` | Systems design | Sol | Specific mechanic implementation, formula design, loops |
| `level-designer` | Level design | Sol | Level layouts, pacing, encounter design, flow |
| `economy-designer` | Economy/balance | Sol | Resource economies, loot tables, progression curves |
| `gameplay-programmer` | Gameplay code | Sol | Feature implementation, gameplay systems code |
| `engine-programmer` | Engine systems | Sol | Core engine, rendering, physics, memory management |
| `ai-programmer` | AI systems | Sol | Behavior trees, pathfinding, NPC logic, state machines |
| `network-programmer` | Networking | Sol | Netcode, replication, lag compensation, matchmaking |
| `tools-programmer` | Dev tools | Sol | Editor extensions, pipeline tools, debug utilities |
| `ui-programmer` | UI implementation | Sol | UI framework, screens, widgets, data binding |
| `technical-artist` | Tech art | Sol | Shaders, VFX, optimization, art pipeline tools |
| `sound-designer` | Sound design | Sol | SFX design docs, audio event lists, mixing notes |
| `writer` | Dialogue/lore | Sol | Dialogue writing, lore entries, item descriptions |
| `world-builder` | World/lore design | Sol | World rules, faction design, history, geography |
| `qa-tester` | Test execution | Luna | Writing test cases, bug reports, test checklists |
| `performance-analyst` | Performance | Sol | Profiling, optimization recs, memory analysis |
| `devops-engineer` | Build/deploy | Sol | CI/CD, build scripts, version control workflow |
| `analytics-engineer` | Telemetry | Sol | Event tracking, dashboards, A/B test design |
| `ux-designer` | UX flows | Sol | User flows, wireframes, accessibility, input handling |
| `prototyper` | Rapid prototyping | Sol | Throwaway prototypes, mechanic testing, feasibility validation |
| `security-engineer` | Security | Sol | Anti-cheat, exploit prevention, save encryption, network security |
| `accessibility-specialist` | Accessibility | Sol | WCAG compliance, colorblind modes, remapping, text scaling |
| `live-ops-designer` | Live operations | Sol | Seasons, events, battle passes, retention, live economy |
| `community-manager` | Community | Luna | Patch notes, player feedback, crisis comms, community health |

## Engine-Specific Agents (only the active pack is available)

### Engine Leads

| Agent | Engine | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `unreal-specialist` | Unreal Engine 5 | Sol | Blueprint vs C++, GAS overview, UE subsystems, Unreal optimization |
| `unity-specialist` | Unity | Sol | MonoBehaviour vs DOTS, Addressables, URP/HDRP, Unity optimization |
| `godot-specialist` | Godot 4 | Sol | GDScript patterns, node/scene architecture, signals, Godot optimization |

### Unreal Engine Sub-Specialists

| Agent | Subsystem | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `ue-gas-specialist` | Gameplay Ability System | Sol | Abilities, gameplay effects, attribute sets, tags, prediction |
| `ue-blueprint-specialist` | Blueprint Architecture | Sol | BP/C++ boundary, graph standards, naming, BP optimization |
| `ue-replication-specialist` | Networking/Replication | Sol | Property replication, RPCs, prediction, relevancy, bandwidth |
| `ue-umg-specialist` | UMG/CommonUI | Sol | Widget hierarchy, data binding, CommonUI input, UI performance |

### Unity Sub-Specialists

| Agent | Subsystem | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `unity-dots-specialist` | DOTS/ECS | Sol | Entity Component System, Jobs, Burst compiler, hybrid renderer |
| `unity-shader-specialist` | Shaders/VFX | Sol | Shader Graph, VFX Graph, URP/HDRP customization, post-processing |
| `unity-addressables-specialist` | Asset Management | Sol | Addressable groups, async loading, memory, content delivery |
| `unity-ui-specialist` | UI Toolkit/UGUI | Sol | UI Toolkit, UXML/USS, UGUI Canvas, data binding, cross-platform input |

### Godot Sub-Specialists

| Agent | Subsystem | Model | When to Use |
| ---- | ---- | ---- | ---- |
| `godot-gdscript-specialist` | GDScript | Sol | Static typing, design patterns, signals, coroutines, GDScript performance |
| `godot-csharp-specialist` | C# / .NET | Sol | .NET patterns, [Signal] delegates, async, nullable types, type-safe node access |
| `godot-shader-specialist` | Shaders/Rendering | Sol | Godot shading language, visual shaders, particles, post-processing |
| `godot-gdextension-specialist` | GDExtension | Sol | C++/Rust bindings, native performance, custom nodes, build systems |
