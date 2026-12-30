# RCI Gold Access — Free Annual Cash Health Check

**Revenue & Cash Intelligence (RCI) · Tier 1 — Gold Access · Kit version 2.0.0**

RCI Gold Access is a free, self-service annual cash health check for small businesses. It gives you a CFO-grade read on your receivables: what you invoiced, what cash was actually applied, what is still owed, what is overdue, and whether your customers pay on time.

- **Who it is for:** one business, one legal entity, one currency, credit sales only
- **Size limit (one rule, everywhere):** Gold Access analyzes up to **60 invoice records in total, including prior-open records**. If you submit more than 60, the exercise does not stop: it runs on the **first 60 records as listed in your workbook**, and your validation report and executive report disclose how many records were received and how many were analyzed — the remainder is excluded and can be covered by an assisted (paid) assessment.
- **Cost:** free — one annual run
- **Where it runs:** in *your own* AI environment, with your data under your control

## Before you download — can your AI run this?

Gold Access runs inside your own AI assistant, and the kit's quality gate is strict: your AI environment must be able to

1. **read XLSX workbooks**,
2. **recalculate a workbook and save it without losing its formulas**, and
3. **generate a PDF report and verify that it opens and is searchable**.

Most AI chat tiers *without* a code-interpreter / file-analysis feature cannot do steps 2–3, and the agent is instructed to stop rather than fake it. **Do the 5-minute preflight in the Quick Start Guide (Step 0) before you fill in any data** — three tiny test tasks tell you whether your AI can finish the run, so you never discover a limitation after hours of preparation.

## The method — four steps

1. **Request** — you complete the Customer Data Request workbook (F01) with your invoices and payments & adjustments for the period.
2. **Validate** — the agent checks your data for completeness and internal consistency before any number is produced. If the data fails validation, you get corrections to make — not results built on bad data.
3. **Analyze** — the agent computes the five CFO indicators and builds your accounts-receivable bridge.
4. **Report** — you receive a results workbook (F02) and an executive CFO report with prioritized collection actions.

## The five CFO indicators

| # | Indicator | What it tells you |
|---|----------|----|
| K01 | **Gross invoiced** | Total credit sales invoiced in the period |
| K02 | **Cash applied** | Payments actually applied against invoices |
| K03 | **Outstanding AR** | What is still owed to you at period end |
| K04 | **Overdue AR** | How much of that is past its due date |
| K05 | **On-time payment rate** | The share of due invoices settled on time |

## Governance

> **Agents propose, humans approve.**

The agent validates, computes and recommends. It never invents missing data, never makes financial entries, and never contacts your customers. Every proposed action is yours to approve — with a complete audit trail.

## How to run it

**Step 0 — Preflight (5 minutes).** Open the Quick Start Guide and run its three test tasks with your AI. Continue only if all three pass.

**Step 1 — Download the kit** from the `kit/` folder (or the one-click ZIP attached to the latest GitHub release):

   - `RCI-Gold-Access_F01_Customer-Data-Request.xlsx` — the data-request workbook you fill in
   - `RCI-Gold-Access_MP01_Agent-Prompt.txt` — the agent prompt (the instructions your AI follows)
   - `RCI-Gold-Access_AG01_Agent-Definition.md` — the agent definition (**operator reference**: the role specification behind the prompt; you don't need to edit it)
   - `RCI-Gold-Access_F02_Results-Workbook-Template.xlsx` — the results workbook template (leave it blank; your AI fills it)
   - `RCI-Gold-Access_Quick-Start-Guide.pdf` — step-by-step guide, including the Step 0 preflight
   - `assets/` — the Grupo Seattle logo your AI uses for report branding (you don't need to open it)

**Step 2 — Fill in F01** with your invoices and payments for one closed 12-month period. **Budget 1–3 hours the first time.** The heaviest item: every payment needs its actual receipt date. If your accounting system only exports posting dates, that is fine — declare **"Posting-date basis"** in F01 (section 8) and the agent will use posting dates and label your on-time rate (K05) as posting-date-based. F01 flags arithmetic and duplicate-ID problems while you type, so fix the flags before you submit.

**Step 3 — Run it in your AI.** The same three lines work in any capable tool:

   - **ChatGPT** (with file analysis / Advanced Data Analysis): start a new chat, attach the completed F01, the blank F02 and the sample PDF, paste the full text of MP01, and send as your first message: **"Run the Gold Access assessment."**
   - **Claude** (with analysis / code execution enabled): start a new chat, attach the completed F01, the blank F02 and the sample PDF, paste the full text of MP01, and send as your first message: **"Run the Gold Access assessment."**
   - **Gemini** (with code execution enabled): start a new chat, attach the completed F01, the blank F02 and the sample PDF, paste the full text of MP01, and send as your first message: **"Run the Gold Access assessment."**

**Step 4 — Review the outputs.** You receive a validation report (V01) for every submission; only a V01 marked **READY FOR ANALYSIS** leads to results. Review your F02 workbook and executive CFO report, and confirm current balances before acting on any recommendation.

See what the output looks like first: `sample/RCI-Gold-Access_Sample-CFO-Report_Fictional-Data.pdf` — a complete sample report on fictional data ("Pacific Business Solutions"), produced end-to-end by the released v2.0.0 procedure (V01 → F02 → executive report). Page 1 of the sample:

![Sample executive report, page 1](sample/preview-report-p1.png)

The F02 executive dashboard you receive:

![F02 executive dashboard preview](sample/preview-f02-dashboard.png)

## Built by an operator

<img src="presentation/founder-photo.jpg" alt="Luis F. Ferreira Coello" width="130" align="left" hspace="12">

**Luis F. Ferreira Coello** — Enterprise AI Transformation Leader; former Global Director of Order Lifecycle & Business Transformation at Precor | Peloton, and a Microsoft finance & operations executive (Azure billing and order-to-cash). Author of the *AI-Powered Order-to-Cash* series and creator of RCI. He built Gold Access from the method he ran in production operations — and gives Tier 1 away free.

**[Meet the founder — and see what's coming in T2–T5 →](presentation/RCI-Founder-Presentation.pdf)**

<br clear="left">

## Beyond Gold Access — the road to T2–T5

Gold Access is Tier 1 of a five-tier method. The higher tiers are available on request; no prices are published yet.

| Tier | Volume | What it adds | Status |
|------|--------|--------------|--------|
| **T1 · Gold Access** | 1–5 invoices/mo (~60/yr) | K01–K05, the five CFO indicators, behind the V01 validation gate | **Free · Available** |
| **T2 · Small Business Cash Intelligence** | 6–50/mo | K06–K08 (DSO, AR >90 days, top-3 concentration) + independent source reconciliation | Available on request |
| **T3 · Growth RCI** | 51–500/mo | Master-data and invoice-line integrity, duplicate-invoice detection, expanded adjustments, error-rate / unapplied-cash measures | Available on request |
| **T4 · Advanced O2C Intelligence** | 501–5,000/mo | Order-to-invoice trace, price & discount verification, tax-treatment checks, quantified leakage | Available on request |
| **T5 · Enterprise RCI** | 5,001+/mo | Multi-entity, multi-currency intelligence: entity & consolidated AR, subledger-to-GL reconciliation, control coverage, sign-off workflow | Available on request |

**Outgrowing Gold Access?** If your operation runs past 60 invoices a year, or you need DSO, independent reconciliation or the deeper checks above, connect with Luis on LinkedIn — **[linkedin.com/in/luisfferreirac](https://www.linkedin.com/in/luisfferreirac)** — and tell him what you need. Early conversations shape the roadmap.

## Scope and limitations

Gold Access validates internal consistency only; it is not an audit, a revenue-recognition opinion, a tax validation, or a bank reconciliation. It does not include independent source reconciliation. No data is uploaded to our website — the kit runs in your environment.

## Learn more

**[AIPoweredO2C.com](https://AIPoweredO2C.com)** — RCI is the execution layer of the AI-Powered Order-to-Cash model.

---

*Luis F Ferreira Coello — Founder, AI-Powered Order-to-Cash (Grupo Seattle)*

*Free for client evaluation use — see [NOTICE](NOTICE.md) and [LICENSE](LICENSE). Kit version 2.0.0, December 29, 2026.*
