# Ingress to Gateway API Converter — AI-Enabled Demo

This repository demonstrates using an [Agent Skill](https://agentskills.io/) to convert
Kubernetes **Ingress** resources (`networking.k8s.io/v1`) to **Gateway API** resources
(`gateway.networking.k8s.io/v1`) through a conversational AI workflow.

It accompanies a presentation on migrating from NGINX Ingress Controller to
[Application Gateway for Containers](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/overview)
on Azure Kubernetes Service (AKS).

## Repository Structure

```
.
├── gateway-api-converter.skill.md   # Agent skill — conversion instructions
├── ingress/                         # Source Ingress YAML manifests
│   ├── 01-basic-ingress/
│   │   └── ingress.yaml             #   Path-based routing
│   ├── 02-tls-ingress/
│   │   └── ingress.yaml             #   TLS termination & HTTPS redirect
│   ├── 03-multi-host-ingress/
│   │   └── ingress.yaml             #   Name-based virtual hosting
│   ├── 04-annotated-ingress/
│   │   └── ingress.yaml             #   NGINX annotations (CORS, rewrites, rate limits)
│   └── 05-default-backend-ingress/
│       └── ingress.yaml             #   Default backend & canary/weighted routing
└── gateway/                         # Target — converted Gateway API manifests
    ├── 01-basic-ingress/            #   (mirrors ingress subfolder names)
    ├── 02-tls-ingress/
    ├── 03-multi-host-ingress/
    ├── 04-annotated-ingress/
    └── 05-default-backend-ingress/
```

Each numbered subfolder is an **independent scenario**. The skill converts each one separately
and writes the output Gateway/HTTPRoute files into the matching `gateway/<NN>/` subfolder.

## What Is an Agent Skill?

An Agent Skill is a portable Markdown file (following the
[Agent Skills Specification](https://agentskills.io/specification)) that teaches an AI coding
agent **how** to perform a specific task. The skill file contains:

- **YAML frontmatter** — name, description, and metadata used for skill discovery.
- **Markdown body** — step-by-step instructions, templates, examples, and edge-case handling.

When placed in a recognised location, compatible AI agents automatically discover the skill and
activate it when a relevant prompt is detected.

## Setup

### Prerequisites

- A compatible AI coding agent (see below).
- This repository cloned locally.
- No cluster access is required — the skill operates purely on YAML files.

---

### GitHub Copilot in VS Code

1. **Enable Agent Skills** in VS Code settings:

   ```jsonc
   // settings.json
   {
     "chat.agentSkills.enabled": true
   }
   ```

2. **Place the skill** where Copilot can find it. Either:
   - Keep it in the repo root (Copilot scans the workspace automatically), **or**
   - Copy it to a `.github/skills/` directory:

     ```
     .github/
     └── skills/
         └── gateway-api-converter.skill.md
     ```

3. **Activate** — open Copilot Chat (agent mode) and ask:

   > Convert the Ingress files in the `ingress/` folder to Gateway API resources and write them
   > to the `gateway/` folder.

   Copilot will detect the skill from its description and follow the conversion procedure.

4. **Verify** — check the `/skills` panel in Copilot Chat to confirm the skill is loaded.

---

### GitHub Copilot CLI

1. **Place the skill** in one of these locations:
   - **Per-project:** the repository root (current working directory).
   - **Global:** `~/.copilot/skills/`

2. **Run** from the repo root:

   ```bash
   # Ask Copilot CLI to convert the Ingress files using the skill
   copilot "In this workspace you have an ingress folder with 5 independent ingress definitions. These each, individually, need to be converted into Gateway API resources for an AKS cluster using Azure Application Gateway for Containers. The output YAML files should be saved to the appropriately numbered folder under the gateway directory. Use the gateway-api-converter skill in this workspace."
   ```

   The CLI scans the workspace for `.skill.md` files and activates matching skills
   automatically.

---

### Claude Code

1. **Place the skill** in one of these locations:
   - **Per-project:** the repository root, or under `.claude/skills/`.
   - **Global:** `~/.claude/skills/`

2. **Run** from the repo root:

   ```bash
   claude "Convert the Ingress YAML files in ingress/ to Gateway API and write to gateway/"
   ```

   Claude Code discovers `.skill.md` files in the workspace and loads the matching skill when
   the prompt aligns with its description.

---

### Other Compatible Agents

Any agent that implements the [Agent Skills Specification](https://agentskills.io/specification)
can use this skill. Place the `.skill.md` file where the agent scans for skills (typically the
workspace root or a dedicated skills directory) and prompt it with a conversion request.

## Usage

Once the skill is loaded, you can prompt the agent in various ways:

| Prompt | What Happens |
|---|---|
| *"Convert all Ingress files to Gateway API"* | Converts every file in `ingress/` → `gateway/` |
| *"Migrate `04-annotated-ingress.yaml` to Gateway API"* | Converts a single file |
| *"What NGINX annotations can't be directly converted?"* | Lists non-portable annotations |
| *"Convert these Ingress resources for App Gateway for Containers"* | Uses `azure-alb-external` as the GatewayClass |

### Expected Output

The skill produces files in the `gateway/` directory:

| File | Contents |
|---|---|
| `gateway/<scenario>/gateway.yaml` | Gateway resource with listeners |
| `gateway/<scenario>/httproute-*.yaml` | One HTTPRoute per hostname |
| `gateway/<scenario>/httproute-*-redirect.yaml` | HTTPS redirect routes |
| `gateway/<scenario>/httproute-traffic-split.yaml` | Weighted routing (if applicable) |
| `gateway/<scenario>/notes.md` | Summary of annotations requiring manual attention |

## Key Mapping Reference

| Ingress Feature | Gateway API Equivalent |
|---|---|
| `ingressClassName` | `Gateway.spec.gatewayClassName` |
| `tls[].secretName` | `Gateway.spec.listeners[].tls.certificateRefs` |
| `rules[].host` | `HTTPRoute.spec.hostnames` |
| `rules[].http.paths[]` | `HTTPRoute.spec.rules[].matches[]` |
| `pathType: Prefix` | `path.type: PathPrefix` |
| `pathType: Exact` | `path.type: Exact` |
| `defaultBackend` | HTTPRoute rule with `PathPrefix: /` (catch-all) |
| `ssl-redirect` annotation | Separate HTTPRoute with `RequestRedirect` filter |
| `canary-weight` annotation | `backendRefs[].weight` on a single HTTPRoute |
| `rewrite-target` annotation | `URLRewrite` filter |

## Further Reading

- [Gateway API: Migrating from Ingress](https://gateway-api.sigs.k8s.io/guides/getting-started/migrating-from-ingress/)
- [Agent Skills Specification](https://agentskills.io/specification)
- [AKS: App Gateway for Containers](https://learn.microsoft.com/en-us/azure/application-gateway/for-containers/overview)
- [ingress2gateway CLI tool](https://github.com/kubernetes-sigs/ingress2gateway)

## Licence

MIT
