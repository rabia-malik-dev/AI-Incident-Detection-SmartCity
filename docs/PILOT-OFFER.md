# Operations pilot — site & yard video review

This platform is the same system described in the SRS: upload video, run detection + rules, store incidents, review on a dashboard, export CSV.  
For **early adopters**, we position it as an **internal review tool** for safety and operations teams—not automated enforcement or legal evidence.

---

## Who this is for

| Buyer role | Typical context |
|------------|------------------|
| **HSE / EHS manager** | Construction or industrial sites reviewing incident or near-miss clips |
| **Facilities / estate manager** | Campuses, yards, parking or access roads from fixed cameras |
| **Security operations lead** | Reducing manual CCTV scrubbing; structured incident list |
| **Logistics / yard supervisor** | Yard movement, flow conflicts, collision-risk heuristics on uploaded clips |

**Primary vertical (pilot messaging):** **construction & industrial sites**  
**Secondary:** logistics yards, warehouses, large facilities

**Geography:** Pilots can be run remotely (upload-based). Operator timezone: Pakistan (PKT); calls available for **UAE, UK, and Pakistan** business hours.

---

## Problem we address

Teams export or upload CCTV (or site camera) **clips** after an event. Someone watches long footage to find the moment, write notes, and share with management. That is slow and inconsistent.

**Outcome of the pilot:** Short clips go in → flagged moments with **snapshots**, type, confidence, and timestamp → officer/manager **reviews** on a web dashboard → **CSV export** for internal records.

---

## What is in scope (pilot)

- Secure login, video upload, camera profile (direction / calibration where relevant)
- Async processing (job status)
- Violation / incident list, filters, summary chart, CSV export
- JWT-protected evidence thumbnails
- Dockerized stack (deployable on your VM or ours for the pilot period)

**Detection types available today (configurable per pilot):**

- Wrong-direction / wrong-flow (movement vs camera profile)
- Possible accident / proximity (heuristic alert)
- Overspeeding (requires camera calibration)
- Helmet-missing (heuristic; mainly two-wheeler contexts)

---

## What is out of scope (pilot)

- Live RTSP / 24×7 city camera ingestion
- Certified enforcement, fines, or court-grade evidence chains
- Integration with police or government challan systems
- Guaranteed accuracy metrics without your labeled test clips
- On-prem legal sign-off or third-party audit (can be a later phase)

---

## Assistive disclaimer (read to stakeholders)

> Alerts are **assistive signals** produced by computer vision and rules. They support **human review** only. They are **not** proof of guilt, liability, or regulatory compliance by themselves. **PossibleAccident** and **HelmetMissing** use heuristics; operators must validate before any disciplinary or legal action.

This matches the product UI notice for heuristic rules.

---

## Pilot structure (suggested)

| Item | Detail |
|------|--------|
| **Duration** | 4 weeks |
| **Your effort** | Provide 5–15 short clips (anonymized if needed), one “camera profile” per viewpoint, named contact for feedback |
| **Our effort** | Hosted or guided Docker deploy, tune rule thresholds where possible, weekly 30-min check-in |
| **Success criteria** | Agreed upfront (e.g. “reduce manual review time”, “structured export for HSE meeting”) |

---

## Pilot pricing (indicative)

Pricing depends on hosting, clip volume, and customization. Use as a **starting point** for conversation—not a public list price on invoices without agreement.

| Tier | Indicative range | Includes |
|------|------------------|----------|
| **Remote pilot** | **USD 750 – 1,500** (or **PKR 200,000 – 400,000**) | Shared demo environment, up to ~20 clip processing runs, CSV export, email support |
| **Dedicated VM pilot** | **USD 1,500 – 3,000** | Single-tenant compose deploy, your branding optional, more tuning time |

**Payment:** 50% start, 50% end of pilot (or monthly for extended trials). Invoicing via bank transfer / Wise (no card checkout required for v1).

**After pilot:** Monthly SaaS or per-site license can be quoted from usage and hosting costs.

---

## Technical requirements (your side)

- MP4 clips (720p recommended for pilot; larger files supported per deploy config)
- Browser access to the web UI
- Optional: SQL access for your IT team (schema in `database/schema.sql`)

---

## Contact

Replace with your details when publishing outreach:

- **LinkedIn:** *(add your profile URL)*
- **Repository:** [AI-Incident-Detection-SmartCity](https://github.com/rabia-malik-dev/AI-Incident-Detection-SmartCity)
- **Email:** *(add a professional contact email you monitor)*

**CTA for conversations:** “Looking for **two** HSE/operations pilots in construction or logistics for a 4-week trial.”

---

## Related documentation

| Doc | Purpose |
|-----|---------|
| [README](../README.md) | Technical overview & quick start |
| [Chapter 5 — System Design](./Chapter5-System%20Design.md) | Architecture & data model |
| [Chapter 8 — ML pipeline](./Chapter8-ML-Detection-Pipeline.md) | Detection, tracking, rules |
| [DEPLOY](./DEPLOY.md) | Production-style Docker deploy |

*Optional later: separate product name (e.g. site-specific branding) only after a paid pilot asks for it.*