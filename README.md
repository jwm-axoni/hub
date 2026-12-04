# <picture><source srcset="docs/assets/cover@2x.webp 2x, docs/assets/cover.webp 1x"><img src="docs/assets/cover.webp" width="1000" alt="Agent Hub — a shared workspace for people and AI agents"></picture>

Hub brings agent chats, shared files, Pages, and recurring work into one workspace. A team can run its own installation, choose a model provider, and decide who can use each agent and what connected apps it can reach.

[Workspace](#workspace) · [Architecture](#architecture) · [Security and privacy](#security-and-privacy) · [Administration](#administration) · [Contribute](#want-to-contribute)

<a href="docs/assets/hub-workspace@2x.webp">
  <picture>
    <source srcset="docs/assets/hub-workspace@2x.webp 2x, docs/assets/hub-workspace.webp 1x">
    <img src="docs/assets/hub-workspace.webp" data-full="docs/assets/hub-workspace@2x.webp" width="1440" alt="Nova’s launch handoff, with team portraits in a row on the left and the rollout checklist and teammates in the sidecar on the right">
  </picture>
</a>

*Nova turns a fictional team’s launch notes into a handoff. The sidecar shows the checklist and the two agents who helped. Select any screenshot to see it at full size.*

## Workspace

| Area | What you can do |
| --- | --- |
| **Chats and agents** | Talk to a personal or shared agent. Give agents their own instructions, skills, and app access. |
| **Projects, Pages, and Library** | Group related work, edit shared Pages, and keep reference material in Library collections. |
| **Apps and automations** | Connect tools a team already uses, choose which agents can use them, and schedule recurring work. |

<a href="docs/assets/hub-profile@2x.webp">
  <picture>
    <source srcset="docs/assets/hub-profile@2x.webp 2x, docs/assets/hub-profile.webp 1x">
    <img src="docs/assets/hub-profile.webp" data-full="docs/assets/hub-profile@2x.webp" width="1440" alt="Nova’s profile beside the launch conversation, with her portrait, role, instructions, and memory">
  </picture>
</a>

*Select Nova’s name in a reply to open her profile beside the conversation. The Memory tab shows her instructions and what she remembers for you.*

## Architecture

<a href="docs/assets/architecture@2x.webp">
  <picture>
    <source media="(max-width: 600px)" srcset="docs/assets/architecture-mobile@2x.webp 2x, docs/assets/architecture-mobile.webp 1x">
    <source srcset="docs/assets/architecture@2x.webp 2x, docs/assets/architecture.webp 1x">
    <img src="docs/assets/architecture.webp" width="1000" alt="The browser sends requests to the Hub API. The API checks access, reads workspace records and files, and starts agent runs. The runtime calls the configured model and sends tool calls through the API. An optional sandbox handles code execution.">
  </picture>
</a>

- **Web and API.** Hub serves the React app and Hono API from the same production image. The image can run through Docker Compose or Kubernetes.
- **State and storage.** PostgreSQL stores workspace records, queued work, and events used by live replies. Uploads can use S3-compatible storage or local disk on a single server.
- **Agent runs.** Hub can process runs alongside the API or use separate workers. Its model runtime accepts an OpenAI-compatible endpoint. App access depends on the connection and the agent's tool permissions.

## Security and privacy

- **Identity and access.** Hub supports Google, Microsoft, company OIDC sign-in, and configured email and password sign-in. Server-side grants control access to shared agents, chats, Pages, and Library collections. SCIM can provision users and groups and revoke access when a user is deactivated.
- **Secrets and audit.** Hub encrypts the OIDC client secret when an admin configures it in the app. It records provisioning changes and selected admin actions in an audit log.
- **Isolation.** Self-hosters can put agent-generated Pages and apps on a separate browser origin. Optional Python and shell execution runs through a separate gVisor runner with per-chat isolation and no network access inside the sandbox.
- **Data boundaries.** The installation stores its workspace data and files. Model calls send prompts and selected workspace context to the configured provider. Connected apps have their own data and access rules.

## Administration

<a href="docs/assets/hub-admin@2x.webp">
  <picture>
    <source srcset="docs/assets/hub-admin@2x.webp 2x, docs/assets/hub-admin.webp 1x">
    <img src="docs/assets/hub-admin.webp" data-full="docs/assets/hub-admin@2x.webp" width="1120" alt="The dark Frosted Agents settings screen shows three demo agents, their portraits, and their access and enablement controls">
  </picture>
</a>

*Admins can reorder the team, change who can use an agent, and switch agents on or off.*

| Area | What admins manage |
| --- | --- |
| **People and sign-in** | Invitations, roles, groups, sign-in methods, and whether new users wait for approval. |
| **Agents and apps** | Workspace agents, organization apps, agent permissions, and shared skills. |
| **Models and usage** | Model choices, usage across people and agents, and spend limits. |
| **Infrastructure** | Optional host and sandbox metrics, plus workspace feature controls. |

## Want to contribute?

Tell us what you'd like to work on. You can propose a feature, help with testing or documentation, or request access to work on the code.

The application source is private. If there's a fit, we'll follow up on your GitHub issue about working together and invite you to the code repository if you need access.

[Tell us how you'd like to contribute](https://github.com/jwm-axoni/hub/issues/new?template=contribute.yml)
