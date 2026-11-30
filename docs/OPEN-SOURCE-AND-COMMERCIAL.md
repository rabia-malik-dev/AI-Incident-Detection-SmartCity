# Open repository vs commercial pilots

The source code is public so teams can **audit, evaluate, and self-host**. Customers still pay when the **value is hosted service, tuning, support, and time**—not a secret binary.

## What “public” means today

- Anyone can **clone**, read the SRS, and run **Docker Compose** locally.
- Pilot positioning and limitations are documented in [PILOT-OFFER.md](./PILOT-OFFER.md).
- A **LICENSE** file will state terms when added (e.g. MIT for core, or a split license—see below).

## Why buyers pay anyway

Most HSE/ops buyers **do not** want to hire engineers to maintain YOLO, SQL, and three services. They pay for:

| Paid value | Why clone does not replace it |
|------------|-------------------------------|
| **Hosted SaaS** | Uptime, backups, upgrades, HTTPS, support |
| **On-site / VM setup** | You deploy and hand over a working URL |
| **Pilot tuning** | Camera profiles, thresholds, rules for their clips |
| **Support & training** | 4-week pilot calls, export workflow for their team |
| **Liability & trust** | Named vendor, invoice, agreement—not a GitHub link |
| **Future features** | Multi-tenant, SSO, audit logs—may stay private or paid tier |

Cloning gives **capability**; the contract gives **outcome and responsibility**.

## Common models (pick one as you grow)

1. **Open core (recommended for you now)**  
   - Public: MVP orchestration + rules + docs.  
   - Paid: hosted instance, SLA, custom rules, integrations.

2. **Source-available + commercial license**  
   - Personal/evaluation: free.  
   - Production / resale: paid license (BUSL-style or custom).

3. **Services-only**  
   - Repo stays MIT; revenue = pilots and implementation hours (simplest to start).

## What to keep private later (optional)

Not required for first pilots, but common for revenue:

- Managed **hosting** configs and customer-specific rule packs  
- **SSO**, billing, multi-tenant admin  
- **Trained weights** tuned on a customer industry  
- **SLA** runbooks and monitoring

The public repo remains the **reference implementation**; production may run tagged releases you support.

## One-line for LinkedIn / pilot calls

> “The stack is open for transparency; you pay for deployment, tuning, and support—not for hiding the code.”

See also: [PILOT-OFFER.md](./PILOT-OFFER.md).