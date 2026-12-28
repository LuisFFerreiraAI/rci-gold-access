# RCI Gold Access — Free Annual Cash Health Check

**Revenue & Cash Intelligence (RCI) · Tier 1 — Gold Access**

RCI Gold Access is a free, self-service annual cash health check for small businesses. It gives you a CFO-grade read on your receivables: what you invoiced, what cash was actually applied, what is still owed, what is overdue, and whether your customers pay on time.

- **Who it is for:** one business, one legal entity, one currency, credit sales only
- **Size:** about 5 invoices per month (~60 issued invoices per year), one closed 12-month period
- **Cost:** free — one annual run
- **Where it runs:** in *your own* AI environment, with your data under your control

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

1. Download the kit from the `kit/` folder:
   - `RCI-Gold-Access_F01_Customer-Data-Request.xlsx` — the data-request workbook
   - `RCI-Gold-Access_MP01_Agent-Prompt.txt` — the agent prompt
   - `RCI-Gold-Access_AG01_Agent-Definition.md` — the agent definition
   - `RCI-Gold-Access_F02_Results-Workbook-Template.xlsx` — the results workbook template
   - `RCI-Gold-Access_Quick-Start-Guide.pdf` — step-by-step guide
2. Fill in the F01 workbook with your invoices and payments for one closed 12-month period.
3. Open your own AI assistant environment, load the agent definition and prompt, and provide the completed F01 workbook and the blank F02 template.
4. Review the validation outcome, then your results workbook and executive CFO report.

See what the output looks like first: `sample/RCI-Gold-Access_Sample-CFO-Report_Fictional-Data.pdf` — a complete sample report built entirely on fictional data ("Pacific Business Solutions").

## Scope and limitations

Gold Access validates internal consistency only; it is not an audit, a revenue-recognition opinion, a tax validation, or a bank reconciliation. It does not include independent source reconciliation. No data is uploaded to our website — the kit runs in your environment.

## Learn more

**[AIPoweredO2C.com](https://AIPoweredO2C.com)** — RCI is the execution layer of the AI-Powered Order-to-Cash model.

---

*Luis F Ferreira Coello — Founder, AI-Powered Order-to-Cash (Grupo Seattle)*

*Free for client evaluation use — see [NOTICE](NOTICE.md).*
