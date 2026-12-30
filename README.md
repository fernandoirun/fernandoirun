**[Leer en español](README.es.md)**

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/hero-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/hero-en-light-mobile.png">
  <img src="assets/hero-en-light.png" alt="Fernando Irún. AI agents and automation, with a security mindset. The AI proposes, a person decides. Beside it, an example with invented text: an enquiry, the AI's draft, three checks, and two buttons, send or don't send.">
</picture>

I'm Fernando and I live in Madrid. I build **AI agents and automations for small businesses**. I mostly work on what each agent is allowed to do, and on testing it.

**I'm looking for a role** in AI engineering, cybersecurity or cloud security: [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez). If you run a business, go straight to [Legium](#legium) or write to legium@legium.studio.

I come from systems and security. I finished a higher vocational degree in systems and network administration (ASIR) in 2026 and did a seven-month full-time internship at Kyndryl, in cloud security architecture and in its security operations centre (SOC). That same year I founded [Legium](https://legium.studio) with Daniel Alarcón.

## Areas I work in

- AI agents with limits, tested with attacks. A beauty centre's assistant passed 48 of 49 requests in the last recorded run (9 December 2026). A little over half were attacks, and the one that failed leaked nothing. It's only a smoke test, so it doesn't prove that the assistant is safe. I explain the method in [How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents), and [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent) is a demo you can run.
- Automation on your own server, with n8n, Postgres, Docker, alerts by email and backups that are restored in every test run. The example is [self-hosted-automation-stack](https://github.com/fernandoirun/self-hosted-automation-stack), which comes up with one command.
- Assistants inside a business app: skills, spoken replies, WhatsApp and a shield against manipulation, on a base Daniel built. You can see it in the videos of [Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md).
- Security. At Kyndryl I worked on identity and Zero Trust in Azure and on incident triage in the SOC, but that work is internal. My public projects are [azure-zero-trust-baseline](https://github.com/fernandoirun/azure-zero-trust-baseline) and [stolen-aws-keys](https://github.com/fernandoirun/stolen-aws-keys), both with an invented company, [husksec](https://github.com/fernandoirun/husksec) and the [home lab](https://github.com/fernandoirun/cybersecurity-home-lab).
- Explaining all this to people who don't code: [ten questions before you let an agent in](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/en/5-for-companies.md), three minutes.

## How I work

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/work-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/work-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/work-en-light-mobile.png">
  <img src="assets/work-en-light.png" alt="Six steps. Something arrives. It is read as data, never as an order. The model proposes, seeing only what it needs. The program checks it. A person decides. It is done once, and it is written down.">
</picture>

Messages, orders, money and health data always wait for a person to approve them. Small things that can be undone run on their own only if that person has turned it on.

I treat whatever comes from outside as data, not as instructions. An email can still fool a model, so the program limits what the model can do, and I check those limits with automated tests.

In this video someone asks for something in the diary, the assistant warns of a clash and they choose what to do.

https://github.com/user-attachments/assets/54afb69f-d9da-4563-99f3-ce93bbec668b

<sub>The real application on a local copy, with invented data. The answers come from a real model, recorded separately.</sub>

<details>
<summary><b>Two attempts to fool it:</b> an instruction hidden in a message, and a fake technician.</summary>
<br>

https://github.com/user-attachments/assets/01f33c5a-8e6c-4a89-8240-4850df000877

</details>

## Legium

[Legium](https://legium.studio) is Daniel Alarcón and me. We make custom software that takes paperwork off a company: it prepares quotes, runs the diary, reminds you who to call back and fills in forms. The people who work there check it and decide.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/legium-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/legium-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/legium-en-light-mobile.png">
  <img src="assets/legium-en-light.png" alt="How an engagement works. We visit, for free. We sort it out: a trial with your data, you choose which task we start with, and you get a written plan with price and dates. We test it with you. Up and running: working software and a team that can use it. If you are not convinced at any step, we stop there.">
</picture>

The price is fixed before we start. To ask for a visit, write to legium@legium.studio and tell us which paperwork takes up most of your time. How we work and who does what is on [the Legium page](https://github.com/fernandoirun/case-studies/blob/main/cases/legium.md).

## Projects

### Legium clients

All three clients already work with what we built for them. The code is private, so each case explains the problem, the architecture, the decisions and who did what, with the real screens and invented data.

- **[Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md)**. An app for a beauty centre that ran on paper: diary, client cards, the month's numbers, and an assistant you can talk to, write to or send a photo. In daily use, and we keep developing it. Built together with [Daniel](https://github.com/DAJA24). *My part:* the assistant (the instructions it follows, what it can do and how it resists being fooled), WhatsApp, spoken replies and releases.
- **[Maxwell](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.md)**. An electrical installer's technical office: quotes, certification paperwork, and hand sketches turned into clean diagrams. In use. Designed and built by Daniel. *My part:* helping with maintenance quoting, documentation and the commercial side.
- **[Purchasing desk](https://github.com/fernandoirun/case-studies/blob/main/cases/purchasing-desk.md)** for a department of a vocational school. In use. Designed and built by Daniel. *My part:* some of the early flows, in n8n.

<p>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-today.png" width="145" alt="Ángela Díaz Estética: the day, with the next appointments"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-assistant-done.png" width="145" alt="The assistant after a confirmed action, with undo"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-follow-up-call-back.png" width="145" alt="Following up a client, with the message written"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-agenda.png" width="145" alt="The diary, one column per person"></a>
</p>

More: [our own back office, the website and ten short videos](https://github.com/fernandoirun/case-studies#readme).

### My own projects (open code)

- **[self-hosted-automation-stack](https://github.com/fernandoirun/self-hosted-automation-stack)**. A service that answers a company's enquiries from its own server, and nothing goes out until a person approves it. On every change, the tests start it from nothing and attack it, and then they delete the data and restore it from a copy. The company is invented, and nobody uses it for real work yet.

```bash
git clone https://github.com/fernandoirun/self-hosted-automation-stack.git
cd self-hosted-automation-stack && ./stack up
```

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/stack-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stack-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/stack-en-light-mobile.png">
  <img src="assets/stack-en-light.png" alt="Architecture. Customers and the office come in through different Caddy doors. Behind it, on networks with no route to the internet, n8n moves the steps and asks a rules service in Python, an optional local model, the mail server and PostgreSQL, which keeps the order of the steps. Beside it, the panels and the backups.">
</picture>

And this is the workflow, as n8n shows it:

<a href="https://github.com/fernandoirun/self-hosted-automation-stack#the-flow"><img src="assets/n8n-workflow.png" alt="The n8n workflow in four blocks: from outside, the model proposes, a person decides, it goes out once"></a>

- **[How I build AI agents](https://github.com/fernandoirun/how-i-build-ai-agents)**. A guide in five short chapters: how a request works, skills, security, testing, and ten questions for any company.
- **[approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent)**. A demo that drafts email replies and cannot send any without a person's approval. The emails are invented and the sending is simulated.
- **[husk](https://github.com/fernandoirun/husk)**. A small agent built from scratch, in under 800 source lines. By default it runs commands in a Docker container, and it logs every step.
- **[ai-lab](https://github.com/fernandoirun/ai-lab)**. A kit to build and examine an agent in little time: four templates, scored cases and twelve attacks to see if it can be tricked. I made it for AI competitions and have not taken it to one yet.
- **[event-scout](https://github.com/fernandoirun/event-scout)**. The app I use to find AI and security events. It reads 22 sources twice a day, respects the ones that do not want programs reading them, and drops whatever the model makes up. The events in the screenshots do not exist.

<a href="https://github.com/fernandoirun/event-scout"><img src="assets/event-scout.png" alt="Four event-scout screens with invented events: what I have signed up for, the month, one event and the courses"></a>

### Security

- **[stolen-aws-keys](https://github.com/fernandoirun/stolen-aws-keys)**. A Splunk app that notices when an AWS key is stolen, follows the keys and sessions the thief made with it, and gives the commands to switch them off. It is tested in a real Splunk, with 161 invented cases and with a theft that Splunk staged in 2018 for a competition, but it has never watched a real AWS account.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/aws-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/aws-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/aws-en-light-mobile.png">
  <img src="assets/aws-en-light.png" alt="The thief finds the photo key inside a Docker image. The key makes a session that lasts 36 hours and a new administrator called support-aws. That user has a key, used for servers in Sydney and an AI model, and a password, used to sign in and try to stop the logs. Everything ends up in one case, and a report says what to switch off.">
</picture>

- **[azure-zero-trust-baseline](https://github.com/fernandoirun/azure-zero-trust-baseline)**. Terraform for a 25-person company on Azure, so that one stolen password does not give away everything: administrators for a few hours only, sign-in rules, a private network and six alerts. It has never been applied to a real tenant. On every change, 145 mistakes are put in on purpose, one at a time, to check that the tests notice them.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/azure-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/azure-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/azure-en-light-mobile.png">
  <img src="assets/azure-en-light.png" alt="Somebody at work goes through Entra ID to reach the portal. The portal reaches documents and secrets over a private network, and another company only through a firewall. The logs go to Microsoft Sentinel, and a person decides.">
</picture>

- **[husksec](https://github.com/fernandoirun/husksec)**. An agent for authorised security testing: its scanners only run against the targets listed in a file. No results published yet.
- **[cybersecurity-home-lab](https://github.com/fernandoirun/cybersecurity-home-lab)**. Coursework for my degree: a virtual network with a pfSense firewall, an attacker's machine and a web server, and what I would change today.

<details>
<summary><b>In development:</b> a shared-expenses app where people who don't drink don't pay for the drinks.</summary>
<br>

You photograph the receipt and split it item by item: tap a face and that person stops paying for it, and, with one tap, the people who don't drink pay nothing towards the alcohol. Tax, tip and discounts follow what each person ordered. It has no accounts or ads, and the phone itself reads the receipt. I still have to measure how well it reads real photos.

<p>
  <img src="assets/who-doesnt-drink.png" width="32%" alt="Who doesn't drink? One switch per person">
  <img src="assets/split-by-item.png" width="32%" alt="The receipt, item by item, with a face for each person">
  <img src="assets/totals.png" width="32%" alt="What each person owes, with the tip shared in proportion">
</p>

</details>

## Background

- **Legium**, founder, with Daniel Alarcón. Madrid, since 2026.
- **Kyndryl**, full-time internship, January to July 2026. About five months in Zero Trust security architecture for the cloud and two in the SOC.
- **Systems and network administration** (ASIR, Spanish higher vocational degree), Madrid, 2024 to 2026. Final average 8.61 out of 10. Final project, a secure network architecture: 9.
- **IT Specialist, Network Security** (Certiport, 2025). English B2.

**Tools I use in real projects:** Python, FastAPI, SQLite, React and TypeScript, Claude Code, pytest, GitHub Actions, Git, Linux and Windows.

**In my own repositories:** Terraform, KQL, Splunk (SPL), the Claude API, Docker, n8n, PostgreSQL, Caddy, Prometheus and Grafana, local models with Ollama.

**From Kyndryl:** Microsoft Azure, Entra ID (PIM, Conditional Access, identity tiering), Wiz, Cortex XDR, Microsoft Defender, MITRE ATT&CK triage and incident write-ups.

**Learning now:** AZ-900 and SC-300, Docker in depth, RAG, MCP.
