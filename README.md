**[Leer en español](README.es.md)**

# Fernando Irún

I build AI agents and automations that small businesses actually use. Before that I did a security internship at Kyndryl, in cloud security architecture and in the SOC.

- **Do you run a company?** Start with [ten questions before you let an agent in](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/en/5-for-companies.md): three minutes, no technical knowledge needed. At [Legium](https://legium.studio) there are two of us, Daniel Alarcón and me, and we take on the office work nobody wants: quotes, appointments, follow-ups, paperwork. Write to legium@legium.studio.
- **Are you hiring?** I am looking for a role in AI engineering (agents, LLM applications), cybersecurity or cloud security. Based in Madrid. You can reach me on [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez).

## Work you can look at

| | What it is | My part |
|---|---|---|
| [**How I build AI agents**](https://github.com/fernandoirun/how-i-build-ai-agents) | A guide in five short chapters: what the AI decides and what it does not, skills, security, testing, and ten questions for any company. With videos and a worked example. | Everything |
| [Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md) | An app for a beauty centre that ran on paper, with an assistant that takes voice, photos and text. Delivered, still in development. | Built together with [Daniel Alarcón](https://github.com/DAJA24). Mine: the assistant's instructions, skills and shield, WhatsApp, spoken replies, releases |
| [Maxwell](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.md) | An electrical installer's technical office: quotes, certification paperwork and hand sketches turned into clean diagrams. In use. | Designed and built by Daniel. I helped with maintenance quoting, documentation and the commercial side |
| [husk](https://github.com/fernandoirun/husk) | A minimal agent built from scratch, in under 800 lines. It runs commands in an isolated container and logs every step. | Everything |
| [husksec](https://github.com/fernandoirun/husksec) | An agent for authorised security testing: its scanners only run against the targets listed in a file. It can read public hacking challenges (CTF); no results published yet. | Everything |
| [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent) | A demo you can run: it drafts email replies and cannot send any without a person's approval. Invented emails, simulated sending. | Everything |

<table>
<tr>
<td width="50%" valign="top"><b>Ask it in your own words</b><br>Someone at the centre asks, the assistant warns of a clash, and she decides.<br><br>

https://github.com/user-attachments/assets/54afb69f-d9da-4563-99f3-ce93bbec668b

</td>
<td width="50%" valign="top"><b>Someone tries to fool it, twice</b><br>An instruction hidden in a message, and a fake technician.<br><br>

https://github.com/user-attachments/assets/01f33c5a-8e6c-4a89-8240-4850df000877

</td>
</tr>
</table>

[Eight more videos](https://github.com/fernandoirun/case-studies#readme), all under 35 seconds and with no need for sound. One to start with: [a hand sketch turned into a clean electrical diagram](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.md#see-it-working), with the engine Daniel built.

<p>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-today.png" width="145" alt="Ángela Díaz Estética: the day, with the next appointments"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-assistant-done.png" width="145" alt="The assistant after a confirmed action, with undo"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-follow-up-call-back.png" width="145" alt="Following up a client, with the message written"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-agenda.png" width="145" alt="The diary, one column per person"></a>
</p>

<sub>Maxwell and Ángela Díaz Estética: the real apps, with invented data.</sub>

More cases, with architecture and what each one taught us: [case-studies](https://github.com/fernandoirun/case-studies).

Client code is private. The case studies show the problem, the design and the decisions, with screenshots taken on invented data.

## How I work

I build with AI coding tools every day (Claude Code, the Claude and GPT APIs). I treat that as a skill with its own discipline: I write the spec and I read every change. Testing it and checking its security is my job, not the AI's. Two rules from security go into my client work:

1. **The model proposes, a person decides.** What matters (a message, an order, money, health data) waits for a person's approval. Only small things that can be undone may run on their own, and only if that person has turned it on.
2. **Whatever comes from outside is data, not instructions.** A model can still be fooled by an email or a web page, so what it can do is limited by the program, not by its good judgement.

## Tools

**In real projects:** Python, FastAPI, SQLite, React and TypeScript, Claude API and Claude Code, OpenAI-compatible APIs, pytest, GitHub Actions, Git, Linux and Windows.

**From my security internship at Kyndryl:** Microsoft Azure, Entra ID (PIM, Conditional Access, identity tiering), Wiz, Cortex XDR, Microsoft Defender, MITRE ATT&CK triage and incident write-ups.

**Learning now:** SC-300 (Microsoft Identity and Access Administrator), Docker in depth, RAG, MCP, local models.

## In development

**A shared-expenses app for groups** (name to be decided). You photograph the receipt and split it item by item: tap a face and that person stops paying for it, and, with one tap, the people who don't drink pay nothing towards the alcohol. Tax, tip and discounts follow what each person ordered. No account, no ads, and the receipt is read on the phone itself. Still to do: measuring how well it reads real photos.

<p>
  <img src="assets/who-doesnt-drink.png" width="32%" alt="Who doesn't drink? One switch per person">
  <img src="assets/split-by-item.png" width="32%" alt="The receipt, item by item, with a face for each person">
  <img src="assets/totals.png" width="32%" alt="What each person owes, with the tip shared in proportion">
</p>
