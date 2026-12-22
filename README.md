**[Leer en español](README.es.md)**

# Fernando Irún

I build AI agents and automations that small businesses actually use, and I come from security: cloud security architecture and SOC work at Kyndryl.

- **Now:** co-founder at [Legium](https://legium.studio). We take the repetitive office work nobody wants (quotes, appointments, follow-ups, paperwork) and turn it into software a non-technical team can run.
- **Looking for:** a role in AI engineering (agents, LLM applications), cybersecurity or cloud security. Based in Madrid.
- **Contact:** [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez) · legium@legium.studio

## Work you can look at

| | What it is | My part |
|---|---|---|
| [Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md) | An app for a beauty clinic that ran on paper, with an assistant that takes voice, photos and text. In use, still in development. | Co-developer: the assistant's prompt, skills and shield, WhatsApp, voice replies, releases |
| [Maxwell](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.md) | An electrical installer's technical office: quotes, legalisation paperwork and hand sketches turned into clean diagrams. In production. | Maintenance quoting, documentation and the commercial side; built by my co-founder |
| [husk](https://github.com/fernandoirun/husk) | A minimal agent kernel: an LLM in a tool-using loop, under 800 lines, sandboxed and auditable. | Everything |
| [husksec](https://github.com/fernandoirun/husksec) | A scope-enforced security layer on top of husk, with adapters to run it against public CTF benchmarks. | Everything |
| [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent) | An agent that drafts replies to a business inbox and cannot send anything without a human "yes". | Everything |

<a href="https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.md"><img src="assets/sketch-to-plan.png" width="680" alt="Maxwell: on the right, a diagram sketched by hand; on the left, the clean drawing the app made from it"></a>

<p>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-today.png" width="145" alt="Ángela Díaz Estética: the day, with the next appointments"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-assistant-done.png" width="145" alt="The assistant after a confirmed action, with undo"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-follow-up-call-back.png" width="145" alt="Following up a client, with the message written"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-agenda.png" width="145" alt="The diary, one column per person"></a>
</p>

<sub>Maxwell and Ángela Díaz Estética: the real apps, with invented data.</sub>

More cases, with architecture and what each one taught us: [case-studies](https://github.com/fernandoirun/case-studies).

Client code is private. The case studies show the problem, the design and the decisions, with screenshots taken on invented data.

## In development

**A shared-expenses app for groups** (name to be decided). You photograph the receipt and split it item by item.

- Everyone starts on every item; tap a face and that person stops paying for it. One tap takes the people who don't drink off all the alcohol.
- Tax, tip and discounts follow what each person ordered instead of being split equally, and the shares always add up to the cent.
- No account and no ads. The receipt is read on the device, not on a server.
- Still open: reading accuracy on real photos has not been measured, and there is no live sync between phones.

<p>
  <img src="assets/who-doesnt-drink.png" width="32%" alt="Who doesn't drink? One switch per person">
  <img src="assets/split-by-item.png" width="32%" alt="The receipt, item by item, with a face for each person">
  <img src="assets/totals.png" width="32%" alt="What each person owes, with the tip shared in proportion">
</p>

## How I work

I build with AI coding tools every day (Claude Code, the Claude and GPT APIs). I treat that as a skill with its own discipline: I write the spec, I read every change, and tests and security are mine to own. Two rules carry over from security work to every agent I ship:

1. **The model proposes, a person decides.** Anything that leaves the building (a message, an order, a change to data) goes through an approval a human gives.
2. **Whatever comes from outside is data, not instructions.** Emails, documents and web pages are never allowed to steer the agent.

## Tools

**In real projects:** Python, FastAPI, SQLite, React and TypeScript, Claude API and Claude Code, OpenAI-compatible APIs, pytest, GitHub Actions, Git, Linux and Windows.

**From my security internship at Kyndryl:** Microsoft Azure, Entra ID (PIM, Conditional Access, identity tiering), Wiz, Cortex XDR, Microsoft Defender, MITRE ATT&CK triage and incident write-ups.

**Learning now:** SC-300 (Microsoft Identity and Access Administrator), Docker in depth, RAG, MCP, local models.
