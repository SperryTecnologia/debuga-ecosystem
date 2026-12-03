<h1 align="center">
  <picture>
    <source media="(max-width: 640px)" srcset="assets/debuga-hero-compact.svg" />
    <img src="assets/debuga-hero.svg" alt="Debuga: Debuga Voz, Debuga Rede and Agente Debuga, by Sperry Tecnologia" width="100%" />
  </picture>
</h1>

<p align="center">
  <a href="#products"><b>Products</b></a> ·
  <a href="#architecture"><b>Architecture</b></a> ·
  <a href="#adopting-debuga-voz"><b>Adoption</b></a> ·
  <a href="docs/en/roadmap.md"><b>Roadmap</b></a> ·
  <a href="#faq"><b>FAQ</b></a> ·
  <a href="SECURITY.md"><b>Security</b></a>
  <br />
  English · <a href="README.pt-BR.md">Português (Brasil)</a>
</p>

<h3 align="center">AI to answer customers, look after infrastructure and turn goals into action.</h3>

<p align="center">
  Debuga is the applied AI brand of <a href="https://www.sperrytecnologia.com.br">Sperry Tecnologia</a>. This repository is its public documentation: what each product is, what already works, what is being built and what does not exist yet.
</p>

> [!IMPORTANT]
> **Documentation only.** Product source code is private, and no Debuga product is open for purchase yet.

## Products

### <img src="assets/brand/dot-voz.svg" width="11" height="11" alt="" /> Debuga Voz

A business phone system built on Asterisk. AI call answering is optional: the phone system works with or without it. See [voz.debuga.ai](https://voz.debuga.ai).

<img src="assets/status/proven-en.svg" height="22" align="absmiddle" alt="Proven in pilot:" /> Extensions, internal calls and two-way audio, in a real pilot.<br />
<img src="assets/status/lab-en.svg" height="22" align="absmiddle" alt="In the lab:" /> Ring groups, business hours and holidays, fallback when nobody answers.<br />
<img src="assets/status/proven-en.svg" height="22" align="absmiddle" alt="Proven in pilot:" /> AI call answering, in our internal pilot: the AI voice attendant answers in Portuguese, identifies who is calling (company, office or person) and routes the call to the right extension. Not for sale yet.<br />
<img src="assets/status/validation-en.svg" height="22" align="absmiddle" alt="In validation:" /> Inbound calls from a carrier.

Every feature and its stage is listed in [Debuga Voz: features and stages](docs/en/debuga-voz.md). Download, installation guides and release progress: **[debuga-voz-releases](https://github.com/SperryTecnologia/debuga-voz-releases)**, coming soon.

### <img src="assets/brand/dot-rede.svg" width="11" height="11" alt="" /> Debuga Rede

AI to diagnose failures and support infrastructure operations, with the AI assisting and a person approving. See [debuga.ai/rede](https://debuga.ai/rede).

<img src="assets/status/development-en.svg" height="22" align="absmiddle" alt="In development:" /> Early stage. It cannot be used yet. Six areas are planned and none is finished.

### <img src="assets/brand/dot-agente.svg" width="11" height="11" alt="" /> Agente Debuga

Agentic AI to plan, execute and verify engineering and security tasks, with supervised autonomy. See [debuga.ai/agente](https://debuga.ai/agente).

<img src="assets/status/development-en.svg" height="22" align="absmiddle" alt="In development:" /> Technical foundation. No finished feature yet.

**Proven in pilot** means it worked in controlled real use. It is not a commercial offer. Every label is defined in [Status labels](docs/en/status-labels.md).

## Architecture

The path of a call in Debuga Voz, with the stage of each part. The internal call path and AI call answering with routing to an extension are proven in our internal pilot.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 38, "padding": 9}}}%%
flowchart TB
    EXT["An extension"] ==>|"internal call"| PBX["Debuga Voz<br/>based on Asterisk"]
    PBX ==>|"internal call"| TEAM["The team's<br/>extensions"]
    CAR["Carrier<br/>SIP trunk"] -.->|"inbound call"| PBX
    PBX ==>|"AI answers first,<br/>optional"| AI["AI voice<br/>attendant"]
    AI ==>|"transfer to<br/>an extension"| TEAM
    classDef product fill:#0a0d09,stroke:#4a5835,stroke-width:1.5px,color:#eef0e6
    classDef edge fill:transparent,stroke:#7d8674,stroke-width:1px
    class PBX,AI product
    class EXT,CAR,TEAM edge
    linkStyle 0,1,3,4 stroke:#9caf7a,stroke-width:3px
    linkStyle 2 stroke:#7d8674,stroke-width:1.2px
```

Thick green lines: proven in pilot. That covers the internal call path, extension to extension, and AI call answering with routing to an extension, in our internal pilot. Dotted line: inbound calls from a carrier, in validation. Business hours, rules and ring groups are in the lab.

What the product site publishes about the design:

- It is built on Asterisk, and Asterisk loads only the modules Debuga uses.
- Each company is isolated from the others. This is in the lab.
- The AI is optional. The company chooses whether the AI answers first or the call goes straight to the extensions.
- Debuga Voz Local, the current focus, is designed to run inside the customer's own network, after a technical assessment. Nothing is released for sale.

Nothing beyond this level is published. See [Public architecture](docs/en/architecture.md).

## Adopting Debuga Voz

Six steps, from a technical assessment to a controlled cutover, with the new phone system set up next to the current one before the switch. The product site labels this path as in validation: it is a process, not a promise of results. Nothing is contracted or activated automatically. See [Adopting Debuga Voz](docs/en/adoption.md).

## Security

What the product site states about the design of Debuga Voz. These are not guarantees: each item carries its stage.

- Outbound calls are blocked by default.
- Calls are not recorded or transcribed. Both are planned.
- Each company is isolated from the others. This is in the lab.
- A customer's own AI key stays on the server, encrypted. This is in validation.

To report a vulnerability, follow [SECURITY.md](SECURITY.md). This repository never publishes source code, internal AI configuration, infrastructure details, operational procedures or customer data.

## Documentation

| Document | English | Português |
|---|---|---|
| Debuga Voz: features and stages | [debuga-voz.md](docs/en/debuga-voz.md) | [debuga-voz.md](docs/pt-br/debuga-voz.md) |
| The three products | [products.md](docs/en/products.md) | [products.md](docs/pt-br/products.md) |
| Public architecture | [architecture.md](docs/en/architecture.md) | [architecture.md](docs/pt-br/architecture.md) |
| Adoption and responsibilities | [adoption.md](docs/en/adoption.md) | [adoption.md](docs/pt-br/adoption.md) |
| Roadmap, without dates | [roadmap.md](docs/en/roadmap.md) | [roadmap.md](docs/pt-br/roadmap.md) |
| Frequently asked questions | [faq.md](docs/en/faq.md) | [faq.md](docs/pt-br/faq.md) |
| Status labels | [status-labels.md](docs/en/status-labels.md) | [status-labels.md](docs/pt-br/status-labels.md) |
| Legacy repositories | [legacy.md](docs/en/legacy.md) | [legacy.md](docs/pt-br/legacy.md) |

**For customers:** start with a [technical assessment](https://voz.debuga.ai/#formulario) or try the [simulator](https://voz.debuga.ai/#simulador) in your browser.

**For integrators:** installation, update, rollback and package verification are documented in [debuga-voz-releases](https://github.com/SperryTecnologia/debuga-voz-releases), as drafts until the first release. There is no public API reference or SDK. SIP devices are evaluated by model and firmware, and there is no public list of approved models.

## FAQ

<details>
<summary><b>Can I buy or subscribe to a Debuga product today?</b></summary>

No. None of the three products is open for purchase. You can request a technical assessment for Debuga Voz or register your interest at [debuga.ai](https://debuga.ai).
</details>

<details>
<summary><b>Does Debuga Voz work without AI?</b></summary>

Yes. The product site states that this mode was proven in the lab without calling any external provider.
</details>

More answers are in the [FAQ](docs/en/faq.md).

## Legacy repositories

Six earlier repositories on this account belong to the previous generation of Debuga. They stay public for reference, are not being developed, and do not describe the products above. They are listed in [Legacy repositories](docs/en/legacy.md).

## License

This content is public documentation of Sperry Tecnologia. All rights reserved. Product source code is private and is not licensed through this repository.

## Contact

- **Debuga:** [debuga.ai](https://debuga.ai), with a form to register your interest
- **Debuga Voz:** [voz.debuga.ai](https://voz.debuga.ai), with a [technical assessment](https://voz.debuga.ai/#formulario) request
- **Sperry Tecnologia:** [sperrytecnologia.com.br](https://www.sperrytecnologia.com.br) · [contact form](https://www.sperrytecnologia.com.br/diagnostico)
- **Vulnerability reports:** privately on GitHub, as described in [SECURITY.md](SECURITY.md)

<p align="center">
  <sub>Debuga is a brand of <a href="https://github.com/SperryTecnologia">Sperry Tecnologia</a> · Porto Alegre, Brazil</sub>
</p>
