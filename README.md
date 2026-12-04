# JFrog License Entitlements Analyzer

**Internal Professional Services tool** — open `index.html` in a browser (no build, no server).

> Not officially supported by JFrog. Contracts can negotiate custom entitlements. Always confirm with the account team / SFDC order before architecture, sizing, or SOW language.

```sh
open index.html
```

---

## Why this exists

Before any customer engagement (install, migration, security rollout, multi-site), PS needs a clear answer to:

1. **What platform tier** did they buy?
2. **How many** of each thing (servers, tenants, edges, project buckets)?
3. **Which add-on products** are on the order?
4. **How much SaaS consumption** (SaaSInstance / storage units)?
5. **How many security seats** (contributing developers)?

This page turns those order-form fields into a readable **licensed capability map** plus a **PS kickoff checklist**.

---

## Files

| File | Purpose |
|------|---------|
| [`index.html`](./index.html) | Standalone UI — order inputs + results |
| [`entitlements.js`](./entitlements.js) | License matrix, analyzer, render |
| [`sf-product-map.js`](./sf-product-map.js) | Salesforce product name → analyzer field map |
| [`license-data.js`](./license-data.js) | Generated browser dataset from official sources |
| [`data/license-data.json`](./data/license-data.json) | Generated machine-readable dataset + source hashes |
| [`scripts/refresh-license-data.mjs`](./scripts/refresh-license-data.mjs) | Fetch, parse, validate, and regenerate license data |
| [`common.css`](./common.css) | Shared styles (same family as `jfrog-sizing`) |
| [`PS-CHECKLIST.md`](./PS-CHECKLIST.md) | Full PS “what you must know” reference |

---

## Inputs (map from the order / SFDC)

| Field | Typical order meaning |
|-------|------------------------|
| **License type** | Pro · Pro X · Enterprise X · Enterprise + |
| **Deployment model** | SaaS · Self-managed · **Hybrid (both)** — Cloud Enterprise+ and Enterprise+ MP can appear on the same order |
| **Platform quantity** | SaaS: primary tenant packs · Self-managed: base packs (1 / 3 / 6 servers included per pack by tier) |
| **IaaS + regions** | AWS / Azure / GCP / On-Prem — place Primary / Additional Instance / Edge counts per region for the architecture diagram |
| **Additional products + qty** | Unified / Ultimate, Curation, JAS, Catalog, AppTrust, Runtime Impact, Additional Platform Instance, Edge, additional servers, ML credits, project buckets, Smart Archiving, 99.99% |
| **SaaSInstance units** | Storage / consumption units on the SaaS line (or total TB if unit size = 1000 GB) |
| **GB per unit** | Default `1000` (= 1 TB/unit) — change if the order defines another unit |
| **Security seats** | Contributing developers on AdvSec / Unified / Ultimate / Curation lines |
| **Order notes / SF paste** | Paste opportunity Product / Qty / # Units / Provider / Region lines → **Parse SF paste** |

### Salesforce paste

1. From the opportunity/quote, copy the product table (tab-separated works best).
2. Paste into **Order notes / Salesforce paste**.
3. Click **Analyze entitlements** (or **Parse SF paste**) — the form fills platform, Cloud/SH, add-ons, seats, consumption TB, IaaS, and region topology, then Analyze runs.
4. Results include a **Salesforce paste map** (matched / unmapped). Dollar amounts, refunds, commissions, and other commercial noise are skipped and never shown.

Mapped from the SF family browser you can see (Cloud Subscription / Usage / Security) plus real order SKUs. Platform naming:

| Order product | Deployment |
|---------------|------------|
| **JFrog Cloud Enterprise+** (often `… - MP`) | **SaaS** |
| **JFrog Enterprise+ MP** (no “Cloud”) | **On-Prem / self-managed** |
| Same pattern for Enterprise X | Cloud = SaaS · MP without Cloud = On-Prem |

Also mapped: `Additional Platform Instance`, `Distribution Cloud Edge Nodes`, `Base/Additional Data Consumption`, `JFrog Curation Cloud - MP`, `Additional Curation Users - Cloud`, Unified/Ultimate bundles, AI Catalog, App Trust, Runtime Impact, ML credits, Smart Archiving, Premium Availability, Dedicated.

**Multi-IaaS topology:** each region row has its own **Provider** (AWS / Azure / GCP / On-Prem DC) and **Site** (SaaS JPD vs On-Prem JPS). The top radio is only the default for new rows. Hybrid example: SaaS tenant on **GCP** + self-managed JPS on **Azure** — diagram title shows `GCP + Azure · Hybrid…` and each box is labeled with its provider.

Not in that SF browser view but still parsed when present on an order: Edge, Additional Platform Instance, On-Prem Enterprise+ MP, Curation seats. Extend aliases in `sf-product-map.js` when you hit an unmapped line.

---

## Outputs

- **Licensed baseline** + blockers / watches (wrong tier for an add-on, AppTrust without Ent+, region vs order mismatches, etc.)
- **Capacity cards:** sites/servers, projects, security seats, SaaS consumption, IaaS/topology
- **Architecture diagram** — regions with Primary JPDs, Additional Platform Instances, Edges, and **animated** federation / distribution links, plus **traffic overlays** when the order is **hybrid** or includes **Edge** nodes: green = CI publish / build resolve to writable JPD/JPS; amber = deploy pull to Edge (or optional hybrid SH read-cache); dashed gray = not supported (e.g. CI deploy → Edge). **Hybrid** orders also draw an optional **self-hosted full Artifactory** read-cache tier (smart remote to SaaS). A **Traffic & cache patterns** table under the diagram summarizes capabilities and how to keep CI on one publish endpoint while regional consumers pull from Edge. Plus a client/network-access overview band: internal clients, an On-Prem ↔ Cloud VPN/Direct Connect link, corporate DNS with a **conditional DNS resolver hop**, and a load balancer — every arrow in the whole diagram animates (not just federation/distribution), and every resource gets a **real icon**: AWS/Azure/GCP service icons on the cloud-side boxes, and JFrog's own logo on every Primary/Additional/Edge box and the routing box, all embedded as self-contained images (not references to draw.io's internal shape-library names — see the `.drawio`/Lucid note below for why). **Private Endpoint(s)** sit in their own box next to the **JFrog-side DNS routing (public)** box — both fan directly into every writable site, but never into each other: per [DNS Routing in MyJFrog](https://docs.jfrog.com/administration/docs/dns-routing-in-myjfrog), the public routing URL's failover/geo-routing does not extend to PrivateLink/Private Link/PSC connections, which are pinned one-per-JPD, so the diagram wires them as two separate, parallel paths. Rounding it out: a SaaS/self-managed auth callout and a monitoring callout tailored to the deployment model and cloud provider(s). Two diagram options under **Topology**: **Show CI/CD traffic flows** toggles the publish/pull/unsupported-CI-deploy overlay directly (no longer auto-derived from hybrid/Edge); **Show Load Balancer** is optional — unchecked, the LB box drops out of the SaaS/hybrid access chain (DNS Resolver Endpoint then feeds Private Endpoint and JFrog-side DNS routing directly, same pattern mTLS already uses) and, for Self Managed, drops both the Global and per-site Regional LB tiers so VPN'd and cloud-native clients fan straight to each JPD/JPS's own Router.

  **On-prem CI/CD clients are always shown, regardless of what was purchased.** On-prem CI/CD reaching a cloud-hosted JFrog instance is a scenario every customer has, whether or not their order includes an actual On-Prem JPS region — so the whole client-connectivity picture is drawn unconditionally, with three paths off "Internal clients": (1) **via VPN** — On-Prem ↔ Cloud → Corporate DNS (*conditional forwarder* for the `pe.jfrog.io` zone) → **DNS Resolver Endpoint** (a cloud-side inbound resolver in the VPC/VNet — Route 53 Resolver inbound endpoint on AWS, Azure DNS Private Resolver inbound endpoint on Azure, Cloud DNS inbound server policy on GCP) → Load Balancer → Private Endpoint; (2) **cloud-native** — a client/service already inside the same VPC/VNet skips the VPN and DNS bridge entirely and reaches the Private Endpoint directly; (3) **public** — no private connectivity at all, straight to the public routing URL via JFrog-side DNS. The On-Prem JPS/JPD box itself in the writable-site grid still only appears when the order actually includes one. The **PS kickoff checklist** spells out the exact private-path setup: create the inbound resolver endpoint, note its IP(s), then add a conditional forwarder on the on-prem DNS server (Windows DNS, BIND, Infoblox, etc.) for that zone pointing at those IPs, and validate with `nslookup` before cutover.
- **What they can use** vs **not licensed / needs purchase**
- **PS kickoff checklist** tailored to the config, including concrete setup steps for PrivateLink/Private Link/PSC, corporate DNS + load balancer wiring, On-Prem↔Cloud connectivity, and JFrog-side DNS routing — sourced from JFrog's own MyJFrog documentation
- **Export JSON** / **Import JSON** for notes / handoff (import restores the form and re-runs Analyze)

**Load example** pre-fills a hybrid multi-cloud sketch: SaaS primary + additional on **GCP**, On-Prem JPS + Edges on **Azure**.

### Architecture diagram: animation and portability

Flow direction is animated so the diagram reads correctly in a live walkthrough: green dashes travel Primary → Additional Platform Instances (repository / access federation) and amber dashes travel Primary → Edges (Release Bundle distribution push). When traffic overlays are shown, additional animated paths mark **CI publish** (to writable sites) and **deploy pull** (to Edge / optional hybrid read-cache). **Pause animation** freezes it for screenshots, and the animation is skipped automatically for anyone with the OS "reduce motion" preference set.

Three downloads sit under the diagram:

| Download | Best for | Animation |
|----------|----------|-----------|
| `.svg` | Slides, docs, the HTML/PDF report | Yes — the CSS keyframes live inside the file, so it animates in any browser |
| `.xml` | Editing in [draw.io](https://app.diagrams.net) directly; **Lucidchart via a round-trip through draw.io** (see below) | Yes in draw.io (`flowAnimation=1`), no in Lucid |
| `.png` | **Lucid Spark**, or anywhere only a flat image is needed | No — static raster, rasterized client-side from the `.svg` via `<canvas>` |

The `.xml` file is an uncompressed draw.io document built from the same layout pass as the SVG: lanes, role labels, node boxes, and real source→target connectors (never a bare source/target-less "point" edge). It opens directly and reliably in draw.io as native, editable shapes. Cloud-provider icons (VPN, DNS, DNS resolver, load balancer, private endpoint) are embedded as self-contained `image=data:image/svg+xml;base64,...` shapes — the exact same vector/image data used in the live SVG preview — rather than references to draw.io's internal shape-library names (e.g. `shape=mxgraph.gcp2.*`). An earlier version used those internal names for GCP, guessed by naming convention and never actually confirmed against draw.io's registry; they rendered blank for users. Embedding the icon directly has no such dependency and can't go stale across draw.io versions.

**Lucidchart will reject this (or any hand-built) `.xml`/`.drawio` file if uploaded to it directly**, even one that is byte-for-byte structurally identical to a real export — per [Lucid's own docs](https://help.lucid.co/hc/en-us/articles/16389149809428-Import-files-into-Lucidchart), "you cannot import .xml files that were exported from other tools." This is a provenance check, not a format check, so there is no header or structure that makes a non-draw.io-generated file pass it. The reliable path into Lucidchart is a round-trip through the real app:

1. Open the downloaded `.xml` in [app.diagrams.net](https://app.diagrams.net) (File → Open).
2. Save/export it from draw.io itself (so the file has genuinely been produced by draw.io).
3. Import *that* file into Lucidchart via **File → Import Diagram**.

**Lucid Spark cannot import draw.io/`.xml`/`.drawio` files at all** — Spark's import list is CSV (as cards), PNG, PDF, and content from Miro/MURAL/FigJam; `File → Import Diagram` is Lucidchart-only even though both products share one Lucid account. Use the **.png** download and insert it as a flat image on the board — shapes and connectors won't be individually editable there, but the diagram will render correctly.

---

## Daily license-data refresh

The scheduled workflow `.github/workflows/refresh-license-data.yml` runs once daily at **07:17 UTC**. It:

1. Fetches official JFrog Pricing, product matrix, feature matrix, Projects, and Advanced Security pages.
2. Parses product activation plus numeric thresholds (projects, servers, SaaS base consumption, contributing developers, and the 90-day window).
3. Fails without replacing data if required assertions cannot be parsed.
4. Writes `data/license-data.json` and browser-ready `license-data.js`.
5. Commits only when generated data changes.

Run it locally:

```sh
npm run refresh
npm run check
```

`npm run check` syntax-checks the scripts, runs the Salesforce parser tests, and runs a headless DOM test (`scripts/test-ui.mjs`, via the `jsdom` devDependency) that exercises the region rows, multi-provider topology, SVG diagram output (including the animation stylesheet), and the draw.io export. The app itself still ships as plain HTML/CSS/JS with no runtime dependencies.

The page shows the dataset date, source links, all scraped feature rows for the selected self-managed tier, and source conflicts. Conflicts carry the tiers they apply to, so an Enterprise X discrepancy is not raised on an Enterprise+ analysis. Ambiguous claims are marked **Review required** and are not used to auto-enable products. The signed order/SFDC contract remains authoritative.

---

## Professional Services — details you should know

See **[PS-CHECKLIST.md](./PS-CHECKLIST.md)** for the full list. Critical distinctions:

| Topic | Rule of thumb |
|-------|----------------|
| **SaaS vs On-Prem SKU** | **Cloud Enterprise+** = SaaS. **Enterprise+ MP** (no Cloud) = On-Prem. Same for Ent X. **Both can be on one order (hybrid).** |
| **Site vs HA node** | One JPS (Router URL) = one Platform Site. HA replicas are nodes *inside* that site, not extra writable sites. |
| **Second writable JPS** | Needs its own deployment / subscription entitlements (US+EU, SaaS+on-prem hybrid, etc.). |
| **SaaS Pro → scanning** | Upgrade to **Enterprise X**, not Pro X. |
| **Security seats** | Contributor = developer whose artifacts were scanned by **Advanced Security in the last 90 days** — not named seats. |
| **SaaSInstance** | Usually feeds the **storage + transfer** consumption meter; overage is billed, not hard-blocked. |
| **Projects** | Pro/Pro X = **3** (hard). Ent X = **30**. Ent+ = **300** + buckets of **+100**. Quota is **subscription-wide**. |
| **Self-managed servers** | Pro X **1** · Ent X **3** · Ent+ **6** included; Edge is **separate**. |
| **Unified vs Ultimate** | Unified: Curation + JAS + Runtime base. Ultimate: + Catalog + AppTrust. Contributor base is refreshed from Pricing by platform (currently Ent X **50** / Ent+ **200**); the order overrides it. |
| **AppTrust** | Expect **Enterprise +** platform + **Ultimate** (or AppTrust SKU). |
| **Verify live** | `jf api` JAS / Curation / Router health — missing modules are often **license**, not config. |

---

## Suggested kickoff flow

1. Get order lines (or AE screenshot) → fill this tool  
2. Resolve blockers with AE/CSM  
3. Confirm topology against server/tenant math  
4. Validate entitlements on the live JPS  
5. Only then size (`jfrog-sizing`) and draft the SOW  

---

## Sources

- [JFrog Pricing & Security Bundles](https://jfrog.com/pricing/)
- [Projects subscription allocation](https://docs.jfrog.com/projects/docs/projects-subscription-allocation)
- [Self-managed feature comparison matrix](https://docs.jfrog.com/installation/docs/feature-comparison-matrix-for-self-mangaged-jpds)
- Sibling doc: `new-member-onboarding-labs` → Chapter 03 Licenses quick reference
