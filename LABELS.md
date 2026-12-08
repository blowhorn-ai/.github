# Labels

`labels.yml` is the one list of labels for every blowhorn-ai repository. The
`Sync labels` workflow applies it whenever it changes on `master`: it creates
missing labels and fills empty descriptions, and never deletes or recolors.

| Axis | Use | Examples |
|---|---|---|
| `kind/*` | What the item is | `kind/bug`, `kind/feature`, `kind/epic`, `kind/spike` |
| `component/*` | Which part of the product | `component/desktop`, `component/engine`, `component/mcp` |
| `feat/*`, `plan/*` | Roadmap theme and tier | `feat/platforms`, `plan/pro-tier` |
| `area/*` | Cross-cutting discipline | `area/ci`, `area/release`, `area/video`, `area/competitive` |
| `os/*` | Operating-system specific | `os/windows` |
| Unprefixed | Roadmap marker and product-area themes kept from ROADMAP.md | `roadmap`, `free-tool/tells`, `pricing-licensing`, `entitlement/permissions`, `permission` |
| `priority/*` | Urgency, mirrors the project Priority field | `priority/high` |
| `status/*` | A state the project Status cannot express | `status/blocked`, `status/on-hold` |

Workflow state (Triage, Ready, In progress, Now/Next/Later) and size live in the
organization's GitHub Projects (Blowhorn Roadmap, Blowhorn Backlog, Blowhorn
Content), not in labels. Group work under an epic with sub-issues rather than a
label.

Retired names and where they went: `bug` and `enhancement` to `kind/*`;
`documentation`, `question`, `spike` to `kind/*`; `testing` to `area/tests`;
`e2e`, `marketing`, `video`, `competitive` to `area/*`; `product-launch` to
`area/launch`; `hold` to `status/on-hold`; `duplicate`, `invalid`, `wontfix` and
`issue/blocked` to `status/*`.
