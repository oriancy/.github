# Oriancy

**Zero-egress DevSecOps CLIs, self-hosted n8n production stacks & MCP compliance servers.**

[Website](https://oriancy.com) · [StackBlueprint](https://stackblueprint.oriancy.com) · [Apify Store](https://apify.com/oriancy) · [VS Code Marketplace](https://marketplace.visualstudio.com/publishers/oriancy) · [Open VSX](https://open-vsx.org/namespace/oriancy) · `support@oriancy.com`

---

## DevSecOps Quartet (Local-First, Zero-Upload)

All four CLIs run 100% locally with zero telemetry, zero code uploads, deterministic SARIF 2.1.0 output, and native CI/CD exit codes.

| Tool | Version | Scope | Channels & Docs |
| :--- | :--- | :--- | :--- |
| [**StackGuard**](https://github.com/oriancy/stackguard) | `v0.3.1` IDE · `v0.4.0` CLI | Security linter for MCP (`mcp.json`), n8n workflows, Docker Compose, Caddy & Traefik with IDE Quick Fixes | [Docs](https://stackguard.oriancy.com) · [VS Code](https://marketplace.visualstudio.com/items?itemName=oriancy.stackguard) · [Open VSX](https://open-vsx.org/extension/oriancy/stackguard) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**ComplyProof**](https://github.com/oriancy/complyproof) | `v1.1.0` | EU AI Act (Omnibus 2026/1744), DORA Art. 28 ICT & CycloneDX 1.5 AI-BOM scanner (84 detectors, SHA-256 packs) | [Docs](https://complyproof.oriancy.com) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**RunnerProof**](https://github.com/oriancy/runnerproof) | `v1.1.0` | GitHub Actions supply-chain auditor, CVE-2025-30066 IOC scanner & 40-char commit SHA auto-pinner (32 rules) | [Docs](https://runnerproof.oriancy.com) · [Homebrew](https://github.com/oriancy/homebrew-tap) |
| [**LeastProof**](https://github.com/oriancy/leastproof) | `v1.1.0` | AWS IAM JSON & Terraform (`*.tf`) least-privilege auditor (36 rules, 0 AWS keys, SOC 2 CC6.1 / CIS AWS v5) | [Docs](https://leastproof.oriancy.com) · [Homebrew](https://github.com/oriancy/homebrew-tap) |

### Quick Install

```bash
# Homebrew (macOS & Linux)
brew tap oriancy/tap
brew install stackguard complyproof runnerproof leastproof

# npm / npx (zero-install)
npx stackguard@latest .
npx complyproof@latest .
npx runnerproof@latest .
npx leastproof@latest .
```

---

## Infrastructure, MCP & Distribution

| Repository | License / Registry | Description | Links |
| :--- | :--- | :--- | :--- |
| [**n8n-production-starter**](https://github.com/oriancy/n8n-production-starter) | MIT · `v1.0.0` | Hardened self-hosted Docker Compose stack for n8n + PostgreSQL 17 + Redis + Caddy (zero exposed DB ports, CI-verified) | [StackBlueprint](https://stackblueprint.oriancy.com) |
| [**oriancy-mcp-servers**](https://github.com/oriancy/oriancy-mcp-servers) | [Official MCP Registry](https://registry.modelcontextprotocol.io) (`io.github.oriancy/oriancy-mcp-servers`) | Pure-HTTP remote MCP servers for US SEC Form D funding signals, EU/FR public tenders, KYB/VAT verification & 6-list sovereign sanctions screening | [Apify](https://apify.com/oriancy) |
| [**homebrew-tap**](https://github.com/oriancy/homebrew-tap) | MIT | Official Homebrew formulas for the DevSecOps Quartet (`stackguard`, `complyproof`, `runnerproof`, `leastproof`) | [Formulas](https://github.com/oriancy/homebrew-tap) |

---

## Engineering Standards

- **Zero egress by default**: static analysis CLIs never phone home, never upload source files, and require no API keys or cloud accounts.
- **CI-native & auditable**: machine-readable SARIF 2.1.0 reports, deterministic exit codes, and reproducible SHA-256 verification artifacts.
- **Direct support**: security disclosures and enterprise inquiries via `support@oriancy.com` · [oriancy.com](https://oriancy.com).
