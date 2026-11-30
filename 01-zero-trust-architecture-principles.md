# Zero-Trust Architecture Principles (Never Trust, Always Verify; Assume Breach)

## 1. ELI5 & Mental Model

**The castle vs. the modern office building.** A medieval castle has a moat and one gate. Once you're inside, you can walk into the armory, the treasury, and the king's bedroom. That's *perimeter security*: a hard shell, a soft interior.

A modern secure office works differently: you badge in at the lobby, **and** you badge again at every floor, **and** the server room needs your badge plus a fingerprint, **and** the system logs every door you open. Being "inside the building" grants you nothing by itself. Every door asks: *who are you, are you allowed here right now, and is your badge/device still healthy?*

Zero Trust is that second building, applied to software. Three slogans:

* **Never trust, always verify** — network location (being "on the VPN" or "in the VPC") is not identity.
* **Assume breach** — design as if an attacker is already inside, so you limit blast radius and detect quickly.
* **Least privilege, per request** — access is decided per request, using identity + context, and expires fast.

## 2. Why It Matters in Production & Interviews

**Real-world failures of perimeter thinking**

* **Target (2013):** attackers stole an HVAC vendor's credentials, got into the flat internal network, and pivoted to payment systems (~40M cards).
* **Capital One (2019):** an SSRF on a WAF-fronted app reached the cloud metadata service, obtained an over-privileged IAM role, and exfiltrated ~100M records. The "perimeter" was fine; the *internal* trust was not.
* **SolarWinds (2020):** a trusted, signed update was the attack vector. "Inside the perimeter" and "trusted software" both failed.
* **Lateral movement** is the common thread: attackers rarely win at the edge, they win by moving sideways through implicit trust.

**When interviewers test it:** any system design question with "internal services," "microservices," "multi-tenant," or "SaaS to enterprise." A strong answer replaces "it's in a private subnet" with *authenticated, authorized, encrypted, observable* service-to-service calls.

**What fails with perimeter-only/naive defaults**

* A single compromised pod/laptop/CI runner = access to everything on the flat network.
* Long-lived static credentials (shared API keys, `AdministratorAccess` roles) survive breaches.
* VPN = "everyone on it is trusted"; stolen VPN creds = full access.

## 3. Attack & Defense Flow Diagram

```mermaid
flowchart LR
    subgraph GOOD["Zero-Trust model (GOOD)"]
        direction LR
        U["User / Workload"] -->|"1. strong identity\n+ device posture"| PEP["Policy Enforcement\nPoint\nproxy / mesh sidecar"]
        PEP -->|"2. ask: allow?"| PDP["Policy Decision Point\nidentity + context +\nrisk"]
        PDP -->|"3. short-lived,\nscoped decision"| PEP
        PEP -->|"4. mTLS, per-request authz"| SA["Service A"]
        SA -->|"5. mTLS + own identity"| SB[("Service B / DB")]
        PEP -.->|"6. every decision logged"| SIEM[("Telemetry / SIEM")]
    end

    subgraph BAD["Perimeter model (BAD)"]
        direction LR
        ATK["Attacker phishes\none employee"] -->|"blocked: stolen creds alone\ninsufficient, no lateral path"| VPN["Gets on VPN /\ninternal net"]
        VPN --> FLAT[("Flat network:\nDB, admin, secrets")]
    end

    ATK -.-> PEP
```

**Trust boundaries:** every arrow crossing a box is a boundary requiring authentication *and* authorization. The Policy Decision Point (PDP) and Policy Enforcement Point (PEP) are separated so policy changes don't require redeploying services.

## 4. How It Works (Step-by-Step)

The NIST SP 800-207 model, made practical:

1. **Inventory identities and resources.** Humans, workloads (pods, VMs, lambdas), devices, data stores. Everything that can request or serve gets a *cryptographic* identity (OIDC token, X.509 SVID, device cert), not an IP address.
2. **Authenticate strongly, every time.** Humans: phishing-resistant MFA (passkeys/FIDO2). Workloads: mTLS with SPIFFE IDs or workload-identity federation. Credential lifetimes: minutes to hours, not months.
3. **Evaluate context at request time.** PDP considers: identity, group/role/relationship, device posture (patched? disk encrypted?), location/time anomalies, resource sensitivity, request risk.
4. **Authorize with least privilege.** Grant the minimum action on the minimum resource (`orders:read` on `tenant=42`), not "network access."
5. **Enforce at a PEP close to the resource.** Identity-aware proxy, service-mesh sidecar, or in-app authorization library. Default-deny.
6. **Encrypt everything in transit (mTLS)** — the internal network is treated as hostile.
7. **Micro-segment.** Network policies and identity policies both limit which workload can reach which. Compromise of A must not imply reach to Z.
8. **Continuously monitor and re-evaluate.** Sessions are re-checked; revoke on posture change or anomaly. Log every allow/deny with identity, resource, decision reason.
9. **Rotate and expire.** Certificates ~hours, tokens ~minutes, secrets dynamic. Revocation path is rehearsed.
10. **Practice assume-breach.** Run game days: "pod X is compromised; what can it reach? How fast do we detect it?"

## 5. Practical Code / Config / Policy Example

Default-deny at the network layer plus identity-based authorization at the app/mesh layer. Neither alone is Zero Trust.

**Kubernetes: default-deny all traffic in a namespace**

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: payments
spec:
  podSelector: {}       # selects every pod in the namespace
  policyTypes: [Ingress, Egress]
  # No rules => nothing allowed. Add explicit allow policies per flow.
```

**Istio: require mTLS mesh-wide (no plaintext fallback)**

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: istio-system
spec:
  mtls:
    mode: STRICT
```

**Istio: only the `checkout` workload identity may call `POST /charge`**

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: payments-allow-checkout
  namespace: payments
spec:
  selector:
    matchLabels: { app: payments-api }
  action: ALLOW
  rules:
    - from:
        - source:
            principals: ["cluster.local/ns/shop/sa/checkout"]  # SPIFFE-style identity
      to:
        - operation:
            methods: ["POST"]
            paths: ["/charge"]
```

Because an `ALLOW` policy exists, anything not matching is denied. Identity comes from the mTLS certificate, not the source IP.

## 6. Trade-offs, Latency/Operational Costs & Pitfalls

| Dimension | Perimeter (VPN + flat network) | Zero Trust |
| :--- | :--- | :--- |
| **Security posture** | Weak interior; one breach $\rightarrow$ lateral movement | Strong; blast radius limited per identity |
| **Latency overhead** | ~0 internal | mTLS handshake amortized by connection reuse (~sub-ms steady state); PDP call 1–10 ms unless cached/local |
| **Operational complexity** | Low initially, high on incident | Higher up-front: PKI, policy authoring, observability |
| **Credential/token revocation speed** | Slow (rotate shared secrets, VPN list) | Fast: short-lived certs/tokens, central policy push |
| **Debuggability** | Easy (`curl` anywhere) | Harder; need good identity-aware tracing and deny logs |
| **Compliance evidence** | Weak per-access audit | Strong: every decision logged |

**Common security footguns & mitigations**

| Footgun | Why it hurts | Mitigation |
| :--- | :--- | :--- |
| "Zero Trust" = buying a product | Marketing label, no architecture change | Treat as a design principle; verify with threat-model and game days |
| Trusting source IP / "internal header" (`X-Forwarded-User`) | Spoofable by any compromised internal node | Verify cryptographic identity (mTLS cert, signed JWT) |
| Permissive mesh mode left on (`PERMISSIVE`) | Plaintext fallback = bypass | Move to `STRICT` after migration; alert on plaintext flows |
| Allow-all fallback when PDP is down (fail-open) | Attacker DoSes the PDP to bypass | Fail closed for sensitive actions; local cached policy with TTL |
| Authenticating but not authorizing | "Any valid service identity can call anything" | Pair identity with explicit per-route/per-resource policy |
| Long-lived tokens/certs | Stolen credential valid for months | Short TTLs, automated rotation, revocation drills |
| Ignoring humans' devices | Valid creds + compromised laptop | Device posture signals in the policy decision |
| Over-broad service accounts | Confused deputy / privilege escalation | One identity per workload; least-privilege roles |

## 7. Interview & Threat-Model Cheat Sheet

**Q1. What's the difference between zero trust and "put everything behind a VPN"?** A VPN authenticates once at the edge and then grants broad network reach, so one stolen credential enables lateral movement. Zero trust authenticates and authorizes every request against identity and context, so network location confers no privilege.

**Q2. An attacker owns one pod in your cluster. What does zero trust give you?** Default-deny NetworkPolicies and identity-based mesh authorization mean the pod can only reach what its own workload identity was explicitly allowed to, with short-lived certs that expire soon after eviction. Telemetry on denied calls also gives early detection of the pivot attempt.

**Q3. Where do you put the policy decision, and what happens when it's unreachable?** Separate the PDP from enforcement points and push policy bundles/caches to PEPs so decisions are local and fast. For sensitive operations fail closed; for low-risk reads you may allow stale-but-bounded cached decisions with a hard TTL.
