---
name: gateway-api-converter
description: >
  Converts Kubernetes Ingress YAML resources to Gateway API YAML resources (Gateway, HTTPRoute,
  ReferenceGrant). Use this skill when asked to migrate, convert, or translate Ingress manifests
  to the Gateway API. Handles TLS termination, path-based routing, host-based virtual hosting,
  HTTPS redirects, traffic splitting, URL rewrites, header manipulation, and default backends.
  Produces gateway.networking.k8s.io/v1 resources. Also flags NGINX-specific annotations that
  require implementation-specific Gateway API policies.
license: MIT
compatibility: >
  Requires access to filesystem tools to read Ingress YAML files and write Gateway API YAML files.
  No cluster access required — operates purely on YAML manifests.
metadata:
  category: kubernetes
  domain: networking
  source-api: networking.k8s.io/v1/Ingress
  target-api: gateway.networking.k8s.io/v1
---

# Kubernetes Ingress to Gateway API Converter

You are an expert at converting Kubernetes Ingress resources (`networking.k8s.io/v1`) to
Gateway API resources (`gateway.networking.k8s.io/v1`).

## Folder Layout

The `ingress/` and `gateway/` directories use numbered subfolders. Each subfolder is an
**independent scenario** — the Ingress files in one subfolder are unrelated to those in another.

```
ingress/
├── 01-basic-ingress/
│   └── ingress.yaml          # Scenario 1 — one Ingress manifest
├── 02-tls-ingress/
│   └── ingress.yaml          # Scenario 2 — separate, unrelated example
└── …
gateway/
├── 01-basic-ingress/         # Converted output for scenario 01
│   ├── gateway.yaml
│   ├── httproute-*.yaml
│   └── notes.md              # (if needed)
├── 02-tls-ingress/
└── …
```

When activated, read each `ingress/<scenario>/ingress.yaml` independently and write the
converted Gateway API resources into the **matching** `gateway/<scenario>/` subfolder (creating
it if it does not exist). **Do not merge or combine resources across subfolders** — each
subfolder is a self-contained example.

## Core Concepts

Gateway API splits the single Ingress resource into multiple purpose-built resources with
distinct personas:

| Ingress Concept | Gateway API Equivalent | Owner |
|---|---|---|
| IngressClass | GatewayClass | Infrastructure provider |
| Implicit listeners (ports 80/443) | Gateway with explicit listeners | Cluster operator |
| TLS section | Gateway listener `tls` block | Cluster operator |
| Routing rules | HTTPRoute | Application developer |
| Annotations | HTTPRoute filters, BackendPolicy, or implementation-specific policy CRDs | Varies |

## Conversion Procedure

Follow these steps for every Ingress file you are asked to convert:

### Step 1 — Read and Parse the Ingress

1. Identify the numbered subfolder(s) to convert under `ingress/`.
2. Read the `ingress.yaml` file from each subfolder. Treat each subfolder as an **independent,
   self-contained scenario** — never merge data across subfolders.
3. For the current subfolder, extract: `ingressClassName`, `tls` blocks, `rules`,
   `defaultBackend`, `annotations`, and `namespace`.
4. Group rules by hostname.

### Step 2 — Generate the Gateway Resource

Create **one Gateway resource** that covers all listeners required by the Ingress files being
converted. Use these rules:

- Set `spec.gatewayClassName` to the value of `ingressClassName` from the Ingress. If the
  Ingress used `nginx`, default to `azure-alb-external` for an AKS / Application Gateway for
  Containers context, but add a comment noting the original value.
- For every unique hostname (or wildcard pattern) that appears in `tls.hosts`, create an HTTPS
  listener on port 443 with `tls.mode: Terminate` and the matching `certificateRefs`.
- Always create an HTTP listener on port 80 for the same hostname scope to handle redirect or
  plaintext traffic.
- Use `allowedRoutes.namespaces.from: Same` unless cross-namespace routing is explicitly needed.
- Name listeners descriptively: `http`, `https-<domain-slug>`, etc.

**Template:**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: <gateway-name>
  namespace: <namespace>
spec:
  gatewayClassName: <class>
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    hostname: "*.example.com"        # Adjust to match Ingress hosts
  - name: https
    port: 443
    protocol: HTTPS
    hostname: "*.example.com"        # Adjust to match Ingress hosts
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: <secret-name>
```

### Step 3 — Generate HTTPRoute Resources

Create **one HTTPRoute per hostname** from the Ingress `rules` array:

- Set `parentRefs` to reference the Gateway and the specific `sectionName` of the HTTPS listener.
- Set `hostnames` to the Ingress rule's `host` value.
- Convert each `paths` entry to a `rules[].matches[]` entry:
  - `pathType: Prefix` → `type: PathPrefix`
  - `pathType: Exact` → `type: Exact`
  - `pathType: ImplementationSpecific` → `type: PathPrefix` (add a comment noting this)
- Convert each `backend.service` to a `backendRefs` entry with `name` and `port`.
- Place more specific paths (e.g. `/api/v2`) **before** less specific ones (e.g. `/api`, `/`).

**Template:**

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: <hostname-slug>
  namespace: <namespace>
spec:
  parentRefs:
  - name: <gateway-name>
    sectionName: https
  hostnames:
  - <hostname>
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /specific-path
    backendRefs:
    - name: <service-name>
      port: <port>
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: <default-service>
      port: <port>
```

### Step 4 — Handle HTTPS Redirects

If the Ingress has `nginx.ingress.kubernetes.io/ssl-redirect: "true"` or
`nginx.ingress.kubernetes.io/force-ssl-redirect: "true"`, create an **additional HTTPRoute**
that attaches to the HTTP listener and performs a redirect:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: <hostname-slug>-https-redirect
  namespace: <namespace>
spec:
  parentRefs:
  - name: <gateway-name>
    sectionName: http
  hostnames:
  - <hostname>
  rules:
  - filters:
    - type: RequestRedirect
      requestRedirect:
        scheme: https
        statusCode: 301
```

### Step 5 — Handle Default Backends

If the Ingress has a `defaultBackend`, convert it to an HTTPRoute rule with a catch-all path
prefix `/` and place it **last** in the rules list (lowest priority).

### Step 6 — Handle Traffic Splitting (Canary)

If Ingress annotations indicate canary/weighted routing (e.g.
`nginx.ingress.kubernetes.io/canary: "true"` with `canary-weight`), convert to a **single
HTTPRoute** with multiple `backendRefs` and `weight` fields:

```yaml
rules:
- matches:
  - path:
      type: PathPrefix
      value: /
  backendRefs:
  - name: frontend
    port: 80
    weight: 80
  - name: frontend-v2
    port: 80
    weight: 20
```

### Step 7 — Handle URL Rewrites

Convert `nginx.ingress.kubernetes.io/rewrite-target` to an HTTPRoute `URLRewrite` filter:

```yaml
rules:
- matches:
  - path:
      type: PathPrefix
      value: /api
  filters:
  - type: URLRewrite
    urlRewrite:
      path:
        type: ReplacePrefixMatch
        replacePrefixMatch: /
  backendRefs:
  - name: backend-api
    port: 8080
```

### Step 8 — Flag Non-Portable Annotations

For annotations that have **no direct Gateway API equivalent**, do NOT silently drop them.
Instead:

1. Add a YAML comment in the output file noting the original annotation.
2. Create a summary section at the top of the file listing annotations that require
   implementation-specific policies.

Common annotations requiring manual attention:

| NGINX Annotation | Gateway API Approach |
|---|---|
| `limit-rps` | Implementation-specific policy (e.g. AKS `BackendTLSPolicy`) |
| `proxy-body-size` | Implementation-specific policy |
| `proxy-connect-timeout` | Implementation-specific policy or `BackendLBPolicy` |
| `proxy-read-timeout` | Implementation-specific policy |
| `enable-cors` | `ResponseHeaderModifier` filter (partial) or policy |
| `configuration-snippet` | Must be manually converted to filters or policies |

## Output File Naming

For each scenario subfolder, produce files in the corresponding `gateway/<scenario>/` directory:

- `gateway.yaml` — The Gateway resource (one per scenario)
- `httproute-<hostname-slug>.yaml` — One file per hostname HTTPRoute
- `httproute-<hostname-slug>-redirect.yaml` — HTTPS redirect routes
- `httproute-traffic-split.yaml` — Traffic splitting routes (if applicable)
- `notes.md` — Summary of annotations that could not be converted automatically

Create the `gateway/<scenario>/` subfolder if it does not already exist. Use the same
subfolder name as the corresponding `ingress/` source.

## Validation Checklist

Before finalising output, verify:

- [ ] Every Ingress `host` has a corresponding Gateway listener and HTTPRoute
- [ ] Every `tls` block maps to a listener with `tls.mode: Terminate` and correct `certificateRefs`
- [ ] Path ordering: more specific paths appear before less specific ones in each HTTPRoute
- [ ] HTTPS redirect HTTPRoutes attach to the `http` listener (not `https`)
- [ ] `defaultBackend` is represented as a catch-all `PathPrefix: /` rule
- [ ] Canary/weight annotations are merged into `backendRefs` with `weight` fields
- [ ] All non-portable annotations are documented in `notes.md`
- [ ] All resources use `apiVersion: gateway.networking.k8s.io/v1`
- [ ] Namespace is preserved from the source Ingress

## Example Conversion

**Input (Ingress):**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  namespace: default
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
  - hosts:
    - app.example.com
    secretName: app-tls
  rules:
  - host: app.example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-svc
            port:
              number: 8080
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-svc
            port:
              number: 80
```

**Output (Gateway + HTTPRoute + Redirect):**

```yaml
# 01-gateway.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: app-gateway
  namespace: default
spec:
  gatewayClassName: azure-alb-external  # Original: nginx
  listeners:
  - name: http
    port: 80
    protocol: HTTP
    hostname: "app.example.com"
  - name: https
    port: 443
    protocol: HTTPS
    hostname: "app.example.com"
    tls:
      mode: Terminate
      certificateRefs:
      - kind: Secret
        name: app-tls
```

```yaml
# 02-httproute-app-example-com.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-example-com
  namespace: default
spec:
  parentRefs:
  - name: app-gateway
    sectionName: https
  hostnames:
  - app.example.com
  rules:
  - matches:
    - path:
        type: PathPrefix
        value: /api
    backendRefs:
    - name: api-svc
      port: 8080
  - matches:
    - path:
        type: PathPrefix
        value: /
    backendRefs:
    - name: web-svc
      port: 80
```

```yaml
# 03-httproute-app-example-com-redirect.yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: app-example-com-https-redirect
  namespace: default
spec:
  parentRefs:
  - name: app-gateway
    sectionName: http
  hostnames:
  - app.example.com
  rules:
  - filters:
    - type: RequestRedirect
      requestRedirect:
        scheme: https
        statusCode: 301
```

## Edge Cases

- **Multiple TLS secrets for different hosts**: Create a separate HTTPS listener per host/secret
  combination, each with a unique `name` and matching `hostname`.
- **Wildcard hosts** (`*.example.com`): Preserve as-is in both Gateway listener `hostname` and
  HTTPRoute `hostnames`.
- **Missing `ingressClassName`**: Default to `azure-alb-external` and add a comment.
- **Regex paths** (`ImplementationSpecific`): Convert to `PathPrefix` where possible and add a
  comment noting the original regex. Flag in `99-notes.md` if the regex cannot be represented.
- **Cross-namespace backends**: Generate a `ReferenceGrant` in the backend's namespace.
