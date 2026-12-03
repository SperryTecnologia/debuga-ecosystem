[Português (Brasil)](../pt-br/architecture.md) · [Back to the README](../../README.md)

# Public architecture

This page shows functional relationships at a high level. It contains what the official sites already publish, plus statements by Sperry Tecnologia: the pilot result, the status of AI call answering and the stage of Agente Debuga.

## The ecosystem

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 38, "padding": 9}}}%%
flowchart TB
    ST["Sperry Tecnologia"] --> DB["Debuga"]
    DB --> VOZ["Debuga Voz<br/>answers and routes calls"]
    DB --> REDE["Debuga Rede<br/>diagnoses failures"]
    DB --> AG["Agente Debuga<br/>plans, executes, verifies"]
    VOZ --> T["The team's extensions"]
    REDE --> O["An operator approves"]
    AG --> R["The system owner decides"]
    classDef product fill:#0a0d09,stroke:#4a5835,stroke-width:1.5px,color:#eef0e6
    classDef edge fill:transparent,stroke:#7d8674,stroke-width:1px
    class VOZ,REDE,AG product
    class ST,DB,T,O,R edge
```

The third row shows the products. Every path ends with people in charge. This is the design, not the status: see [Products](products.md).

## The path of a call in Debuga Voz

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

## Published principles

- **Minimal Asterisk.** Debuga Voz is built on Asterisk, and Asterisk loads only the modules Debuga uses.
- **Isolation between companies.** Each company is isolated from the others. This is in the lab.
- **Optional AI.** The phone system works with or without AI, and the choice applies to the whole phone system.
- **Local first.** Debuga Voz Local, the current focus, is designed to run inside the customer's own network. Without Internet, the design keeps extensions, internal calls and fallback working, pending acceptance testing; the AI and carrier trunks need the Internet.
- **A person decides.** In Debuga Rede the AI assists and a person approves. In Agente Debuga, autonomy is supervised and whoever is responsible for the system decides.

## What is deliberately not published

- Product source code and internal AI configuration.
- Infrastructure details: addresses, hosts, ports, topology.
- Operational procedures and evidence from the lab or from the pilot.
- Customer data and the identity of the pilot.

Apart from the two diagrams above, this page has no component diagrams, protocols, interfaces or data flows. That is deliberate.
