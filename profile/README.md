# Oriancy

**Independent EU B2B Software Studio — Local-first DevSecOps (`StackGuard`), Self-Hosted n8n Production Stacks (`StackBlueprint`), Zero-Egress Atlassian Forge Apps, EU Compliance SaaS (Shopify & HubSpot), US Tax Engine & Sovereign MCP Servers.**

[![Website](https://img.shields.io/badge/Website-oriancy.com-0f172a.svg)](https://oriancy.com)
[![Demos Hub](https://img.shields.io/badge/Live%20Demos-oriancy.com%2Fdemos-1e3a5f.svg)](https://oriancy.com/demos.html)
[![StackGuard npm](https://img.shields.io/npm/v/@oriancy/stackguard?label=npm%20%40oriancy%2Fstackguard)](https://www.npmjs.com/package/@oriancy/stackguard)
[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/oriancy.stackguard?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=oriancy.stackguard)
[![Open VSX](https://img.shields.io/open-vsx/v/oriancy/stackguard?label=Open%20VSX)](https://open-vsx.org/extension/oriancy/stackguard)
[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-5%20Servers%20Live-16a34a.svg)](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.oriancy)
[![Glama MCP](https://img.shields.io/badge/Glama.ai-4%2F4%20MCP%20Inspected-0f766e.svg)](https://glama.ai/mcp/servers/oriancy/stackguard)
[![DEV.to](https://img.shields.io/badge/DEV.to-%40oriancy-0A0A0A?logo=devdotto&logoColor=white)](https://dev.to/oriancy)

[Website](https://oriancy.com) · [Demos](https://oriancy.com/demos.html) · [StackGuard](https://stackguard.oriancy.com) · [StackBlueprint](https://stackblueprint.oriancy.com) · [Free n8n Templates](https://stackblueprint.oriancy.com/templates/index.html) · [Apify MCP Store](https://apify.com/oriancy) · [VS Code](https://marketplace.visualstudio.com/items?itemName=oriancy.stackguard) · [Open VSX](https://open-vsx.org/namespace/oriancy) · [DEV.to](https://dev.to/oriancy) · [YouTube (@stackblueprint-hq)](https://www.youtube.com/@stackblueprint-hq) · `support@oriancy.com`

---

## Core Engineering & Open-Core (MIT · 0 Bytes Uploaded)

| Product | Version / Scope | Live Channels |
| :--- | :--- | :--- |
| [**StackGuard**](https://github.com/oriancy/stackguard) | `v0.4.3` — **74 local AST rules** (TypeScript + native Rust binary) for MCP (`mcp.json`), n8n workflows, Docker Compose, Caddy & Traefik, local `--mcp` server, Auto-Fix Diff, SARIF 2.1.0 & SHA-256 reports | [Browser Checker](https://stackguard.oriancy.com/checker.html) · [VS Code](https://marketplace.visualstudio.com/items?itemName=oriancy.stackguard) · [Open VSX](https://open-vsx.org/extension/oriancy/stackguard) · [npm](https://www.npmjs.com/package/@oriancy/stackguard) · [Glama](https://glama.ai/mcp/servers/oriancy/stackguard) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**StackBlueprint**](https://stackblueprint.oriancy.com) | Self-hosted n8n production architecture, hardened MIT Compose starter, **5 StackGuard-audited MIT workflow templates**, 8 free browser-local TCO/sizing calculators & production kits | [Hub](https://stackblueprint.oriancy.com) · [5 Free Templates](https://github.com/oriancy/n8n-production-templates) · [MIT Starter](https://github.com/oriancy/n8n-production-starter) · [n8n.io #25052](https://n8n.io/workflows/25052-monitor-self-hosted-n8n-sre-health-with-slack-r2-postgres-and-redis/) · [YouTube](https://www.youtube.com/@stackblueprint-hq) |
| [**Ledger & Law (`@oriancy/us-tax-2026`)**](https://github.com/oriancy/us-tax-2026) | `v1.0.3` — **Offline 2026 U.S. Tax Engine CLI, stdio MCP Server & iOS v1.2 App** (OBBBA $40.4K SALT cliff, S-Corp QBI §199A + 51 states, Form 1040-ES Safe Harbor & Mega Backdoor Roth) | [97 Free Calculators](https://ledgerandlaw.oriancy.com/) · [iOS App v1.2](https://apps.apple.com/us/app/id6844470454) · [npm](https://www.npmjs.com/package/@oriancy/us-tax-2026) · [Glama](https://glama.ai/mcp/servers/oriancy/us-tax-2026) |
| [**RuleZero Sims**](https://github.com/oriancy/rulezero-motion-vision-sim) | Open-source MuJoCo + Python artificial life & computed evolution physics simulation lab | [Lab Hub](https://rulezerosims.pages.dev/) · [YouTube (@RuleZeroSims)](https://www.youtube.com/@RuleZeroSims) |
| [**Oriancy MCP Servers**](https://github.com/oriancy/oriancy-mcp-servers) | **6 Pure-HTTP MCP Actors** on Apify Store + **2 MIT stdio MCP bridges** (`@oriancy/eu-vat-siret-peppol-mcp`, `@oriancy/apify-eu-b2b-mcp`) indexed on Official MCP Registry & Glama.ai | [Apify Store](https://apify.com/oriancy) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.oriancy) · [Glama EU VAT](https://glama.ai/mcp/servers/oriancy/eu-vat-siret-peppol-mcp) · [Glama Apify](https://glama.ai/mcp/servers/oriancy/apify-eu-b2b-mcp) |

```bash
# Install StackGuard v0.4.3 locally (CLI + local --mcp server, zero telemetry)
brew install oriancy/tap/stackguard
npx @oriancy/stackguard@0.4.3 scan .
```

---

## B2B Marketplace, Compliance Suite & Open-Source Audit Kits (MIT)

| Ecosystem | Product | Scope & Open-Source Companion | Live Hub |
| :--- | :--- | :--- | :--- |
| **Atlassian Forge** *(Marketplace review)* | **DutyProof · IncidentProof · FreshGuard** | Read-only 0-egress Jira/JSM/Confluence SOC 2, DORA & ISO 27001 apps · MIT kit: [`atlassian-connect-eos-2027-forge-audit-kit`](https://github.com/oriancy/atlassian-connect-eos-2027-forge-audit-kit) | [dutyproof](https://dutyproof.oriancy.com) · [incidentproof](https://incidentproof.oriancy.com) · [freshguard](https://freshguard.oriancy.com) |
| **Chrome Web Store** *(LIVE)* | **AccessProof** | Local Chrome MV3 WCAG 2.2 AA & EU EAA scanner · MIT kit: [`wcag-eaa-ada-audit-kit`](https://github.com/oriancy/wcag-eaa-ada-audit-kit) | [accessproof.oriancy.com](https://accessproof.oriancy.com) |
| **HubSpot CRM** *(LIVE)* | **CertiVat EU** | Real-time EU VAT (VIES), INSEE SIRET, BODACC & Peppol guard · MIT MCP: [`@oriancy/eu-vat-siret-peppol-mcp`](https://github.com/oriancy/eu-vat-siret-peppol-mcp) | [certivat.oriancy.com](https://certivat.oriancy.com) |
| **Public Procurement (FR/EU)** *(LIVE)* | **Oriancy Veille Marchés** | Daily BOAMP + TED + DECP v3 tender monitoring · MIT CLI: [`boamp-ted-marches-publics-cli`](https://github.com/oriancy/boamp-ted-marches-publics-cli) | [marches.oriancy.com](https://marches.oriancy.com) |
| **Shopify EU** *(App Store review)* | **PackProof EU** | EU Packaging EPR, German ZSVR LUCID XML & PPWR DoC · MIT kit: [`eu-ppwr-epr-shopify-audit-kit`](https://github.com/oriancy/eu-ppwr-epr-shopify-audit-kit) | [ppwr.oriancy.com](https://ppwr.oriancy.com) |
| **Shopify POS** | **ConsignPOS** | Consignment, EU/UK Margin VAT & SHA-256 Livre de Police · MIT CLI: [`eu-margin-vat-livre-de-police-cli`](https://github.com/oriancy/eu-margin-vat-livre-de-police-cli) | [consign.oriancy.com](https://consign.oriancy.com) |
| **Agencies (White-Label)** | **Oriancy White-Label Suite** | Multi-vertical agency compliance starter kit: [`agency-whitelabel-compliance-starter`](https://github.com/oriancy/agency-whitelabel-compliance-starter) | [oriancy.com/whitelabel.html](https://oriancy.com/whitelabel.html) |

---

## Trust & Security Center
- Zero-egress browser & CLI tooling by default · [oriancy.com/security.html](https://oriancy.com/security.html) · [oriancy.com/llms.txt](https://oriancy.com/llms.txt)
- Security reports: `security@oriancy.com` · Support: `support@oriancy.com`
- Verified directories & demos: [oriancy.com/demos.html](https://oriancy.com/demos.html) · [SaaSHub (StackGuard)](https://www.saashub.com/oriancy-stackguard) · [SaaSHub (StackBlueprint)](https://www.saashub.com/stackblueprint-by-oriancy) · [TinyLaunch](https://www.tinylaunch.com/launch/40298-oriancy-stackguard)
