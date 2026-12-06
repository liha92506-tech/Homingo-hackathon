# Foundry Firm: The Full-Stack AI Firm

**Homingo Hackathon · Edition 01 · Agents track · Problem A2**

An agent-run firm that does the whole job a service firm is paid for, not just one step of it. People step in only at the decisions that need judgment.

**Live demo:** https://thirusudalai17.github.io/REPO-NAME/

---

## The problem

The obvious move is to sell AI tools to accountants, lawyers and recruiters. The bigger move is to become the firm. An agent-run company can deliver the service itself, cheaper and faster, and serve customers a traditional firm would not take.

## Our solution

Foundry Firm is a working prototype of an AI-run service firm. A client picks a service, and a team of specialised agents handles it from start to finish. When a decision needs human judgment, the job pauses at the **Human desk**. After the person decides, the agents finish the job and deliver the result.

### Services

| Service | What the agents do | Where a human decides |
|---|---|---|
| Bookkeeping | Clean transactions, categorise them, build the ledger | Large or unclear expenses |
| Tax filing | Read documents, compute tax, prepare the return | Choice of filing route |
| Compliance | List deadlines, prepare returns and challans | Late filings and penalties |
| Insurance claims | Read the policy, check evidence, file the claim | Accept payout or contest it |
| Hiring | Screen resumes, score skills, schedule interviews | Final shortlist tie-break |
| Customer support | Triage and answer messages, check refunds | Policy exceptions |

## Key features

- **Agent pipeline:** every job shows each agent and each step as it runs.
- **Human desk:** the job pauses only at the one decision that needs judgment.
- **Live bookkeeping:** edit the transactions and the agents categorise them and build the ledger.
- **Cost and time comparison:** agent firm vs a traditional firm for every service.
- **Firm dashboard:** jobs delivered, % of steps done by agents, human decisions, money saved.
- **Works everywhere:** mobile friendly, dark mode, keyboard accessible.
- **No backend:** runs fully in the browser, so there is nothing to break at demo time.

## How to use

1. Open the live demo.
2. Choose a service from the tabs.
3. Press **Run this job**.
4. Watch the agents work, then make the decision when the Human desk asks.
5. Read the delivered result and check the dashboard totals.

## Tech stack

- HTML, CSS and vanilla JavaScript in a single `index.html`
- Hosted on GitHub Pages
- No frameworks, no API keys, no server

## Run locally

Download `index.html` and open it in any browser. No installation needed.

## Deploy on GitHub Pages

1. Keep the file named `index.html` in the repo root.
2. Go to **Settings → Pages**.
3. Source: *Deploy from a branch*, Branch: `main`, Folder: `/ (root)`.
4. Save, wait 1–2 minutes, then open the live link.

## Note

This is a prototype. Agent steps are simulated to show the workflow, and fees and times are illustrative estimates, not real quotes.

## Future scope

- Connect real LLM agents for document reading and drafting
- Upload real documents (invoices, bank statements, resumes)
- Audit trail and confidence scores for every agent decision
- Client login and job history
- More services such as payroll, legal drafting and invoicing

## Author

**spark**
1st Year CSE, EASA College of Engineering and Technology
Solo entry, Homingo Hackathon Edition 01
