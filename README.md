**[Leer en español](README.es.md)**

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/hero-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/hero-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/hero-en-light-mobile.png">
  <img src="assets/hero-en-light.png" alt="Fernando Irún. AI agents and automation, with a security mindset.">
</picture>

Hi, I'm Fernando, from Madrid. Daniel Alarcón and I have a small company, [Legium](https://legium.studio), where we build AI agents and automations for businesses with a lot of paperwork.

I studied systems and networks (ASIR, two years) and then did a seven-month internship at Kyndryl, between cloud security and the SOC. I like security, but AI is what I like most, and I'm looking for a job in either of the two. The easiest way to reach me is [LinkedIn](https://www.linkedin.com/in/fernando-irun-de-fez).

## Legium

We write programs for people who do their quotes by hand, keep the diary on paper or fill in the same forms again and again. The first visit is free and we agree the price before starting. You can write to legium@legium.studio, and [this page](https://github.com/fernandoirun/case-studies/blob/main/cases/legium.md) tells you how we work and who does what.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/legium-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/legium-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/legium-en-light-mobile.png">
  <img src="assets/legium-en-light.png" alt="How a job goes: a free visit, a trial with your data and a written plan, testing with you, and then live.">
</picture>

Three clients already use what we made for them. The code is private, so what you'll find in the pages below are the real screens with invented data.

**[Ángela Díaz Estética](https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md)** is a beauty centre that did everything on paper. Now they use an app every day for the diary, the client cards and the numbers of the month, and it has an assistant they can talk to, write to or send a photo. I build it with [Daniel](https://github.com/DAJA24). The first version was his, and what I do now is the assistant, WhatsApp, the spoken replies and the releases.

For **[Maxwell](https://github.com/fernandoirun/case-studies/blob/main/cases/maxwell.md)**, an electrical installer, the program does quotes and certification paperwork and turns the sketches they draw by hand into clean diagrams. Daniel designed and built that one and I help with the maintenance quotes, the documentation and the commercial side. The **[purchasing desk](https://github.com/fernandoirun/case-studies/blob/main/cases/purchasing-desk.md)** for a department of a vocational school is Daniel's too, except some of the first n8n flows, which are mine.

<p>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-today.png" width="145" alt="Ángela Díaz Estética: the day, with the next appointments"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-assistant-done.png" width="145" alt="The assistant after a confirmed action, with undo"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-follow-up-call-back.png" width="145" alt="Following up a client, with the message written"></a>
  <a href="https://github.com/fernandoirun/case-studies/blob/main/cases/angela-diaz-estetica.md"><img src="assets/angela-agenda.png" width="145" alt="The diary, one column per person"></a>
</p>

Ángela's assistant is a pine cone with glasses (Daniel first made it as a candle). In this video it gets a request for the diary and warns that two appointments clash. It's the real app on a local copy with invented data, and the model's answers were recorded separately.

https://github.com/user-attachments/assets/54afb69f-d9da-4563-99f3-ce93bbec668b

<details>
<summary>Two attempts to trick it: an order hidden in a message, and a fake technician</summary>
<br>

https://github.com/user-attachments/assets/01f33c5a-8e6c-4a89-8240-4850df000877

</details>

You can fool a model with a well written email, so the first thing I look at in an agent is what it can touch. Here messages, orders, money and health data wait until someone on the team says yes.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/work-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/work-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/work-en-light-mobile.png">
  <img src="assets/work-en-light.png" alt="The path of a request in six steps, from the moment it arrives until it is written down.">
</picture>

I also test them, which doesn't prove they're safe but it does find mistakes. The last time I wrote it down, on 9 December, the centre's assistant got 48 of 49 requests right, more than half of them made to trick it, and nothing leaked in the one it failed. I explain how I do all this in [a guide](https://github.com/fernandoirun/how-i-build-ai-agents), and there are [ten questions](https://github.com/fernandoirun/how-i-build-ai-agents/blob/main/docs/en/5-for-companies.md) in it for people who don't code and are thinking about an agent for their company.

## My projects

[**self-hosted-automation-stack**](https://github.com/fernandoirun/self-hosted-automation-stack) is a whole server to answer the enquiries a company gets, with n8n, Postgres, a rules service in Python and a local model if you want one. It leaves the draft written and nothing goes out until someone approves it. The company is made up and nobody uses it for real yet. To see it running:

```bash
git clone https://github.com/fernandoirun/self-hosted-automation-stack.git
cd self-hosted-automation-stack && ./stack up
```

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/stack-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/stack-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/stack-en-light-mobile.png">
  <img src="assets/stack-en-light.png" alt="Architecture: Caddy in front, n8n, a rules service in Python, an optional local model, mail and PostgreSQL.">
</picture>

<a href="https://github.com/fernandoirun/self-hosted-automation-stack#the-flow"><img src="assets/n8n-workflow.png" alt="The workflow as you see it in n8n"></a>

I made [**event-scout**](https://github.com/fernandoirun/event-scout) because I didn't want to look for AI and security events one by one. It reads 22 sources twice a day and shows me the ones I care about on my phone. The ones in the screenshot don't exist.

<a href="https://github.com/fernandoirun/event-scout"><img src="assets/event-scout.png" alt="Four event-scout screens"></a>

[**receipt-splitter**](https://github.com/fernandoirun/receipt-splitter) is for dinners. You take a photo of the receipt, say who doesn't drink, and that person doesn't pay for the wine. You can [open it now](https://fernandoirun.github.io/receipt-splitter/), although I still have to measure how well it reads real photos.

<p>
  <img src="assets/who-doesnt-drink.png" width="32%" alt="Who doesn't drink? One switch per person">
  <img src="assets/split-by-item.png" width="32%" alt="The receipt, item by item, with a face for each person">
  <img src="assets/totals.png" width="32%" alt="What each person owes, with the tip shared in proportion">
</p>

Smaller ones:

- [husk](https://github.com/fernandoirun/husk), an agent from scratch in less than 800 lines of code
- [approval-inbox-agent](https://github.com/fernandoirun/approval-inbox-agent), a demo that writes email replies and can't send any without permission (the sending is simulated)
- [ai-lab](https://github.com/fernandoirun/ai-lab), the kit I want to take to AI competitions, with templates, scored cases and twelve attacks

## Security

The AWS and Azure projects are tested with an invented company and haven't run in a real account.

[**stolen-aws-keys**](https://github.com/fernandoirun/stolen-aws-keys) is a Splunk app that tells you when somebody is using a stolen AWS key. It follows the keys and sessions the thief makes with it and gives you the commands to switch them off. Apart from my own cases, I tried it with a theft that Splunk staged in 2018 for a competition.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/aws-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/aws-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/aws-en-light-mobile.png">
  <img src="assets/aws-en-light.png" alt="The path of the thief, from a key inside a Docker image to a new administrator.">
</picture>

[**azure-zero-trust-baseline**](https://github.com/fernandoirun/azure-zero-trust-baseline) is the Azure of a company of 25 people written in Terraform, so that one stolen password doesn't open everything. To test it I break the configuration in 145 ways, one at a time, and see if the tests notice.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="assets/azure-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/azure-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="assets/azure-en-light-mobile.png">
  <img src="assets/azure-en-light.png" alt="Access to a portal in Azure: Entra ID in front, a private network behind it and the logs in Sentinel.">
</picture>

There's also a husk for authorised security testing, [husksec](https://github.com/fernandoirun/husksec), with no results published yet, and the [lab](https://github.com/fernandoirun/cybersecurity-home-lab) with pfSense and Kali that I built in class.

## Background

- Legium, founder, with Daniel Alarcón. Madrid, since 2026.
- Kyndryl, full-time internship, January to July 2026. About five months in Zero Trust architecture for the cloud and two in the SOC.
- ASIR, systems and network administration (Spanish higher vocational degree), Madrid, 2024 to 2026. Average 8.61 out of 10, and a 9 for the final project, a secure network.
- IT Specialist, Network Security (Certiport, 2025). English B2.

For Legium I use Python, FastAPI, SQLite, React, TypeScript, Claude Code, pytest, GitHub Actions, Linux and Windows. In my own projects also Terraform, KQL, Splunk, the Claude API, Docker, n8n, PostgreSQL, Caddy, Prometheus, Grafana and Ollama.

At Kyndryl I worked with Azure, Entra ID (PIM, Conditional Access), Wiz, Cortex XDR, Defender and MITRE ATT&CK.

Right now I'm learning Docker, RAG and MCP, and going through AZ-900 and SC-300.
