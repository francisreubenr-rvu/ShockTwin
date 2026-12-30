<p align="center">
  <img src="docs/images/banner.webp" alt="ShockTwin. Find the supplier your suppliers share, before a storm finds it for you. A map shows you, your five suppliers, and one hidden plant that three of them depend on." width="100%">
</p>

<p align="center">
  <a href="https://github.com/francisreubenr-rvu/ShockTwin/actions/workflows/ci.yml"><img src="https://github.com/francisreubenr-rvu/ShockTwin/actions/workflows/ci.yml/badge.svg" alt="Tests"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licence-MIT-d6952f?labelColor=143b47" alt="MIT licence"></a>
</p>

You can have five suppliers and still depend on one factory, because three of them buy from it. ShockTwin finds links like that, shows what would happen if the factory stopped, and lines up spare capacity nearby. A person approves every order.

Built for SAP HackFest 2026, Resilient Supply Chains.

> [!NOTE]
> Every company, price and stock level here is made up. The model learned from synthetic data, so its scores say nothing about a real supply chain. Orders go to a mock, not to SAP.

![The whole demo in four steps: detect, simulate, respond and approve](docs/screenshots/demo.gif)

## Three steps

**1. Detect.** A GraphSAGE model suggests supplier links nobody told you about, each with a confidence score. You confirm or reject them.

![The risk map. Three of five suppliers are linked by dashed lines to one shared resin plant near a cyclone.](docs/images/risk-map.webp)

**2. Simulate.** Pick a shock and see your stock day by day, with and without a replacement. In the demo, a cyclone stops the resin plant and stock runs out on day 18. Switching on day 3 keeps the line running to the end of the 30-day simulation.

![The simulator. Without action, resin reaches zero on day 18. With a replacement from day 3, it holds at 1,500 units.](docs/images/simulator.webp)

**3. Respond.** CapacityMesh ranks spare capacity near you and drafts the order. It then waits in someone's inbox. Nothing is bought without them.

![CapacityMesh. A ranked list of nearby plants with spare moulding capacity and a button to draft an order.](docs/images/capacitymesh.webp)

## Run it

You need Node.js 20.19 or newer, Python 3.11 or newer, and Git. The first install downloads PyTorch, so it takes some disk space. No SAP account or paid key is needed.

```bash
git clone https://github.com/francisreubenr-rvu/ShockTwin.git
cd ShockTwin
npm install        # also sets up the Python part
npm run seed       # loads the made-up data
npm run dev        # opens http://localhost:4004
```

Then follow the five steps in [DEMO.md](DEMO.md). To start over, run `npm run seed` again.

| Command            | What it does                                                           |
| ------------------ | ---------------------------------------------------------------------- |
| `npm test`         | Tests the rules and the services                                       |
| `npm run test:ml`  | Tests the model                                                        |
| `npm run test:e2e` | Clicks through the whole demo, after `npx playwright install chromium` |
| `npm run demo`     | Replays the demo through the API                                       |

If something doesn't start, `http://localhost:4004/health` shows which part is down.

## How it's built

```mermaid
flowchart LR
  UI["Screens<br/>SAPUI5"] --> CAP["Services<br/>SAP CAP, Node.js"]
  CAP <--> DB[("SQLite")]
  CAP --> ML["Link model<br/>GraphSAGE, FastAPI"]
  CAP --> WF["Approvals<br/>and audit trail"]
  CAP <--> M["Mock SAP orders<br/>and warning signals"]
```

Each local part has an SAP service it's meant to become, such as HANA Cloud for the database. None of those has been deployed or tried yet. [Settings and SAP deployment](docs/SETUP_AND_DEPLOYMENT.md) has the full list.

## Files

```text
app/            the four screens
srv/            the services behind them
db/             the data model and made-up records
ml/             the model: training, checks and saved weights
integrations/   mock SAP orders and warning signals
workflow/       the approval steps
tests/          rules, services, model and browser
docs/           plans, architecture, sources and screenshots
presentations/  the pitch deck
```

## Read more

- [Architecture](docs/ARCHITECTURE.md) and [product plan](docs/PRD.md)
- [What was tested, and the results](docs/BUILD_REPORT.md)
- [How the screenshots were taken](docs/SCREENSHOT_PROVENANCE.json)
- [Sources for the outside figures](docs/REFERENCES.md)
- Pitch deck: [PDF](presentations/ShockTwin_SAP_HackFest.pdf) or [PowerPoint](presentations/ShockTwin_SAP_HackFest.pptx)

## Team

Francis Reuben R, Avaneesh, Affan and Vivek, B.Tech CSE at RV University, Bengaluru.

[MIT licence](LICENSE). Third-party software and the bundled fonts keep their own licences.
