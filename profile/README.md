<div align="center">
  <a href="https://theorvane.tech"><img src="https://raw.githubusercontent.com/Theorvane/.github/dev/profile/assets/theorvane-organization-banner.png" alt="Theorvane — independent software studio" width="100%" /></a>
  <h1>Theorvane</h1>
  <p><strong>Small tools. Clear boundaries. Work that stays yours.</strong></p>
  <p><a href="https://theorvane.tech">Explore the studio</a> · <a href="https://github.com/orgs/Theorvane/repositories">Browse public repositories</a></p>
</div>

We build developer tools, creative software, and infrastructure clients. Our projects make contracts visible, keep ownership explicit, and distinguish what is released from what is still being built.

## Released projects

| Project | What it does | Verified release |
| --- | --- | --- |
| [TypeMCP](https://github.com/Theorvane/TypeMCP) | Decorator-first MCP declarations for strict TypeScript, with validation, MCP SDK compilation, stdio, Streamable HTTP and a tools-only LangChain adapter. Applications own authorization, hosting, models and graph composition. | [v0.4.0](https://github.com/Theorvane/TypeMCP/releases/tag/v0.4.0) · [Website](https://typemcp.theorvane.tech) |
| [OpenScene](https://github.com/Theorvane/OpenScene) | Desktop video editing with an editing assistant, timeline, connected node canvas, transcript-grounded shorts and local FFmpeg export. Media is stored locally; authorized context can be sent to connected model providers. | [v0.11.0](https://github.com/Theorvane/OpenScene/releases/tag/v0.11.0) · [Website](https://openscene.app) |
| [LabFox](https://github.com/Theorvane/LabFox) | A Flutter GitLab workflow client for merge requests, reviews and CI/CD, including self-hosted instances. | [v0.1.9](https://github.com/Theorvane/LabFox/releases/tag/v0.1.9), with Windows downloads · [Website](https://labfox.theorvane.tech) |
| [PlanGuard](https://github.com/Theorvane/planguard) | Terraform-plan review in GitHub Actions, with optional bring-your-own AI explanation. Deterministic policy owns verdicts; your team owns apply. No hosted PlanGuard service is required. | [v1.0.4](https://github.com/Theorvane/planguard/releases/tag/v1.0.4) · [Website](https://planguard.theorvane.tech) |
| [Proxmox MCP](https://github.com/Theorvane/proxmox-mcp) | A safety-gated local stdio MCP server for Proxmox VE. Proxmox RBAC remains authoritative. Distributed as a GitHub archive with a checksum, not an npm package or HTTP service. | [v0.1.1](https://github.com/Theorvane/proxmox-mcp/releases/tag/v0.1.1) · [Website](https://proxmox.theorvane.tech) |

OpenScene release notes document platform limits: macOS builds are Developer ID signed but not notarized, and Windows/Linux builds are unsigned. Source-video generation, voice synthesis and mobile apps are outside its active product scope. LabFox platform targets do not establish that every store listing is available; use the release and project documentation for distribution details.

## In development

| Project | Current boundary |
| --- | --- |
| [OpenGranter](https://github.com/Theorvane/OpenGranter) | LLM access-control gateway with user/role policy, approved model/provider routes, accounting and audit evidence. Tested source modules and a process adapter; no production-ready release. |
| [TrueNavo](https://github.com/Theorvane/TrueNavo) | Unofficial TrueNAS dashboard and scoped management client. WebUI parity remains partial, and management-write testing is synthetic rather than real-appliance validation. No GitHub release is published. |

## Tools, examples and public sites

- [API-to-TypeMCP](https://github.com/Theorvane/type-mcp-api-agent-skill) — manifest-first Hermes skill for generating TypeMCP projects from supplied API evidence. The verified GitHub release is [v0.2.6](https://github.com/Theorvane/type-mcp-api-agent-skill/releases/tag/v0.2.6); development documentation can move ahead of a release.
- [Runnable examples](https://github.com/Theorvane/examples) — TypeChain and TypeMCP examples with explicit runtime boundaries.
- [TypeChain](https://typechain.theorvane.tech) — the public product site and documentation for the decorator-first LangChain JS authoring layer. Applications retain ownership of models, credentials, policy, state and deployment.
- [Website](https://github.com/Theorvane/website) — the studio and product-site monorepo.
- [.github](https://github.com/Theorvane/.github) — this profile and shared community guidance.

## Contribute with evidence

Start with a project's README, release notes and contribution guide. Search existing issues, propose a focused change, and keep implementation claims tied to the version people can actually use. Please follow our [security policy](https://github.com/Theorvane/.github/blob/dev/SECURITY.md) for security reports.

Portfolio reviewed on 7 December 2026 against public repositories, release assets and documentation. Availability changes over time; each project's release notes remain authoritative.
