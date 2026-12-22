# Validation scope

Release audit (2026-12-18):

- Re-read all 134 existing upstream manifests and compared each name and Git blob SHA against the catalog.
- Selected 64 additional skills after inspecting original manifests, publisher repositories, Git trees and available adoption signals. No third-party skill files are distributed here.
- Matched all 198 manifest paths and blob SHAs to a full upstream commit across 28 public source repositories. Verified repository metadata and root license file locations; individual license declarations do not necessarily establish rights to all bundled files.
- Cross-checked repository-level stars, forks and push times using the GitHub REST API. Cross-checked available installation counts from individual skills.sh listings or named rows on repository pages; absent metrics are unavailable.
- Local regression tests cover catalog/schema validity, generated docs, duplicates, unsafe paths, metric scope and rounded values, upstream drift/unavailability, non-overwriting staging, and representative discovery across Go, Rust, Java, Spring Boot, Python/FastAPI, Angular, Vue, Windows desktop, Expo, Kubernetes, MongoDB, DuckDB, Godot, marketing and academic research.

## Installation and execution

The local tests stage only this repository's own discovery skill in a temporary directory, then verify byte identity and non-overwrite behavior. The same first-party manifest is copied into the Grok Build project skill folders and the Grok Bot and Grok host packs this repository publishes. No external agent runtime or third-party skill was installed, activated or executed. Native agent-specific installation and actual skill execution are unverified. Grok apps are documented as having no Agent Skills directory; Grok Bot library saves are a host action outside this repository. The documented integration flow requires the user/agent to review provenance, licensing, all supporting files, permissions and host requirements. Source verification is not a security audit or a functional test.

## Research sources

- [Agent Skills specification](https://agentskills.io/specification)
- [Grok Build Agents Window skills](https://docs.grok.com/build/agents-window/skills)
- [Grok Build Terminal UI skills](https://docs.grok.com/build/features/skills-plugins-marketplaces)
- [Grok Bot skills and routines](https://docs.grok.com/grok-bot/skills-routines-and-automations)
- [Grok apps overview](https://docs.grok.com/grok/overview)
- [skills.sh public registry and API reference](https://skills.sh/docs/api)
- [Official skills directory](https://officialskills.sh/)
- [Awesome list contribution conventions](https://github.com/sindresorhus/awesome)
- Original GitHub upstream repositories and their manifest paths are recorded in `skills.json`; observation sources and precision are in `metrics.json`.

The catalog is selective rather than exhaustive. It can grow through independent source verification and contributor submissions without platform lock-in.
