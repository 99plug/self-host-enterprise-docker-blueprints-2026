# 35 Production Self-Host Enterprise Docker Blueprints (2026)

[![99plug Verified TCO: Keycloak + ERPNext OSS](https://99plug.com/api/v1/badge/verified?vendor=Keycloak%20SSO&savings=97&score=98)](https://99plug.com/self-host)

Production Docker Compose blueprints and 3-year Total Cost of Ownership (TCO) benchmarks replacing 35 high-tax enterprise SaaS platforms behind **Caddy automatic HTTPS (`Caddyfile`)**, zero-egress KVM VPS nodes, and open-source PostgreSQL/ClickHouse data stores.

- **35 Self-Host Blueprints Catalog:** [https://99plug.com/self-host](https://99plug.com/self-host)
- **India SaaS FinOps & GST Calculator (2.36% MDR + RCM):** [https://99plug.com/india-finops](https://99plug.com/india-finops)
- **CFO SaaS Renewal Battle & .ics Alarms:** [https://99plug.com/battle](https://99plug.com/battle)
- **100 Role-Segmented Buyer Guides:** [https://99plug.com/guides](https://99plug.com/guides)
- **Autonomous FinOps JSON Feed:** [https://99plug.com/api/v1/autonomous-feed](https://99plug.com/api/v1/autonomous-feed)

## 10 Flagship Enterprise Open-Source Replacements (3-Year TCO Matrix)

| Category | Legacy SaaS Stack | Open-Source Replacement | Legacy 3-Yr TCO | Self-Hosted 3-Yr TCO | 3-Yr Savings | Blueprint |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ERP & GST Accounting** | SAP Business One / Zoho Books ($65–$190/mo) | **ERPNext + India Compliance** | $2,340–$6,840 | $504 ($14/mo VPS) | 78%–93% | [99plug.com/self-host/erpnext](https://99plug.com/self-host/erpnext) |
| **Enterprise SSO & IAM** | Auth0 / Okta SAML Tax ($700/mo @ 50+ seats) | **Keycloak + PostgreSQL** | $25,200 | $432 ($12/mo VPS) | 98.3% | [99plug.com/self-host/keycloak](https://99plug.com/self-host/keycloak) |
| **Design & Prototyping** | Figma Org / Enterprise ($600–$900/mo, 20 seats) | **Penpot OSS** | $21,600–$32,400 | $504 ($14/mo VPS) | 97.7%–98.4% | [99plug.com/self-host](https://99plug.com/self-host) |
| **Mesh VPN & Zero-Trust** | Tailscale Enterprise ($18/user/mo, 50 seats) | **Headscale Control Server** | $32,400 | $216 ($6/mo VPS) | 99.3% | [99plug.com/self-host](https://99plug.com/self-host) |
| **Observability & APM** | Datadog APM + Logs + Status ($1,400/mo) | **OneUptime / SigNoz** | $50,400 | $864 ($24/mo VPS) | 98.3% | [99plug.com/self-host](https://99plug.com/self-host) |
| **PaaS & App Hosting** | Vercel Pro + Add-ons ($1,140/mo, 10 devs) | **Coolify OSS** | $41,040 | $504 ($14/mo VPS) | 98.8% | [99plug.com/self-host/coolify](https://99plug.com/self-host/coolify) |
| **Social & Content Ops** | Hootsuite Business ($249/mo) | **Postiz OSS** | $8,964 | $360 ($10/mo VPS) | 96.0% | [99plug.com/self-host](https://99plug.com/self-host) |
| **Workflow Automation** | Zapier Team ($734/mo @ 100k tasks) | **n8n Queue Mode + Redis** | $26,424 | $504 ($14/mo VPS) | 98.1% | [99plug.com/self-host/n8n](https://99plug.com/self-host/n8n) |
| **BI & Analytics** | Looker Enterprise ($3,000/mo) | **Metabase OSS** | $108,000 | $504 ($14/mo VPS) | 99.5% | [99plug.com/self-host/metabase](https://99plug.com/self-host/metabase) |
| **Customer Support AI** | Intercom + Fin ($0.99/res, $500/mo) | **Chatwoot + LLM Cascade** | $18,000 | $504 ($14/mo VPS) | 97.2% | [99plug.com/self-host](https://99plug.com/self-host) |

## Caddy Auto-SSL Reverse Proxy Pattern (Zero-Config TLS)

Every blueprint terminates TLS automatically with Caddy (`Caddyfile`), eliminating Nginx Certbot cron jobs and per-domain proxy fees:

```caddyfile
sso.yourdomain.com {
  reverse_proxy keycloak:8080
}

erp.yourdomain.com {
  reverse_proxy erpnext-frontend:8080
}

design.yourdomain.com {
  reverse_proxy penpot-frontend:80
}
```

## License & Attribution

CC-BY-4.0 — Attribution: **99plug FinOps & Self-Host Lab** ([https://99plug.com/self-host](https://99plug.com/self-host)).
