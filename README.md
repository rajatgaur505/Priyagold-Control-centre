# Priyagold Control Tower — FMCG decision command center

A single-file web app that turns FMCG sales data into a short list of decisions: **what is going wrong, how many rupees it costs, who should fix it, and whether the fix worked.**

Built by **Rajat Gaur** as an interview concept for a Business Analyst – Founder's Office role.

> **Disclaimer:** This is an independent interview prototype. It is not affiliated with or endorsed by Priyagold. All built-in figures and the sample dataset are **simulated**, not company data.

![Command Center](docs/screenshots/cc_top.png)

## Try it

- **Online:** enable GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). The app is then live at `https://<your-username>.github.io/priyagold-control-tower/`.
- **Offline:** download `index.html` and open it in Chrome or Edge. Nothing to install, and no internet needed.

It opens with simulated demo data. To use your own data, go to **Auto Insights (any file)** and upload an Excel or CSV file. Try `data/Complete_Dataset.xlsx`, which switches on every page.

Uploaded files are read inside your browser and are never sent anywhere.

## The problem it solves

In FMCG the data already exists (billing, distributor sales, stock, schemes, payments), but it sits in separate reports. Someone still has to connect the dots, put a rupee value on each problem and decide who acts. Power BI and Tableau show *what happened*. This tool is the **decision layer** on top of them:

| | Power BI / Tableau | Control Tower |
|---|---|---|
| Answers | What happened? | So what, who acts, did it work? |
| Output | Charts to explore | Problems ranked by ₹, each with an owner and a next step |
| Follow-up | Outside the tool | The Action Log checks next month's data automatically |

## Features

- **Command Center:** a one-paragraph brief, 8 key numbers with plain-language explanations, and red flags ranked by ₹ at stake.
- **21 business rules:** for example, distributor stock build-up, slow payments, a margin squeeze, schemes that don't pay back, lost shops, plant bottlenecks, quick-commerce stock-outs and month-end target gaps. Every limit can be changed.
- **Cause checks:** each linked problem shows three steps. 1) Linked in the data, 2) compared with similar distributors or regions, 3) checked in the field.
- **Story mode:** 5 slides built live from the data, with speaker notes, full screen and Save as PDF.
- **Action Log:** assign a problem to an owner and agree the success test up front. When newer data arrives, the tool marks it "Verified by data" or "Not yet".
- **Pages:** Region P&L, SKU portfolio, Scheme ROI, Outlets & salesman visits, Distributor scorecard, Supply & plants, Margin simulator, Competition & quick-commerce, Month-end forecast.
- **Auto Insights:** upload any Excel/CSV with any column names, in lakh/crore and with Indian date formats. It detects columns, lists any it doesn't use, and writes insights with a "So what" for each.
- **Self-checks:** totals reconcile across pages, and every number has an **i** button that shows its formula and figures.
- **Extras:** dark/light mode, link a data file for one-click refresh, a shared project file for teams, and a switch that replaces brand names with generic ones.

## Data

| File | What it is |
|---|---|
| `data/Complete_Dataset.xlsx` | Simulated 36-month workbook (sales plus 13 supporting sheets) that switches on every feature. The READ ME sheet lists the problems planted in it. |
| `data/generate_dataset.py` | Script that builds the workbook (`pip install openpyxl`, then `python generate_dataset.py`) |
| `data/samples/` | Messy real-world-style files used for testing: lakh values, months as columns, repeated targets, a non-sales HR file |

Supporting tables go on extra sheets in the same workbook. The tool recognises each sheet by its column names.

## Documentation

- [User guide (PDF)](docs/User_Guide.pdf): how to read every page, what to say on each slide, the 2-minute pitch, questions stakeholders will ask, and a glossary.

## Screenshots

| Story mode | Cause checks | Action Log |
|---|---|---|
| ![](docs/screenshots/story1.png) | ![](docs/screenshots/story4.png) | ![](docs/screenshots/actions.png) |

| Red-flag card | Column matching | Dark mode |
|---|---|---|
| ![](docs/screenshots/flag_patna.png) | ![](docs/screenshots/mapper.png) | ![](docs/screenshots/dark_mode.png) |

## Tech

One self-contained HTML file: vanilla JavaScript, hand-built SVG charts, and an Excel/CSV reader built in. No frameworks, no server, no tracking.

## Limits

- It reads exported files, not live systems such as SAP or a distributor billing system.
- The data shows links between problems; only a field visit confirms the cause.
- Estimated rupee figures use stated, editable assumptions.
