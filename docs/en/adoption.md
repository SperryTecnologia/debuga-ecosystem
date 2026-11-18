[Português (Brasil)](../pt-br/adoption.md) · [Back to the README](../../README.md)

# Adopting Debuga Voz

The product site describes the path below and labels it as in validation. It is a process, not a promise of results. Nothing is contracted or activated automatically, and pricing, timelines and terms are only set in a proposal.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 22, "rankSpacing": 38, "padding": 9}}}%%
flowchart TB
    A["1. Technical assessment"] -.-> B["2. Review of the<br/>current phone system"]
    B -.-> C["3. Diagnosis"]
    C -.-> D["4. Parallel deployment"]
    D -.-> E["5. Test calls"]
    E -.-> F["6. Controlled cutover"]
    classDef edge fill:transparent,stroke:#7d8674,stroke-width:1px
    class A,B,C,D,E,F edge
```

Dotted lines: the whole path is in validation.

1. **Technical assessment.** You describe your current phone system in the [form](https://voz.debuga.ai/#formulario). The Sperry team answers through the channel you choose.
2. **Current system review.** Extensions, numbers, devices and carrier.
3. **Diagnosis.** Compatibility is checked case by case.
4. **Parallel deployment.** When the assessment recommends it, the new phone system is set up next to the current one.
5. **Tests.** Test calls before the switch.
6. **Controlled cutover.** The switch happens at an agreed time, with a planned way back.

## What the assessment checks

- Devices and firmware.
- Audio codecs.
- Local network and Internet access.
- Carrier and current numbers.
- Inventory of extensions and numbers.

Compatibility is recorded by tested model and version, never by brand. There is no public list of approved models.

## Who looks after what in Debuga Voz Local

As published on the product site:

| Item | The customer | Sperry Tecnologia |
|---|---|---|
| Server | Provides and maintains the virtual machine or server | States the requirements in the assessment. Sizing is still being defined |
| Updates | Applies them on its own infrastructure | Delivers the versions and guides the update |
| Backup | Runs and keeps the server backups | Explains what needs to be copied |
| Availability | Keeps the server and the local network running | Support. No availability commitment is defined |
| Connectivity | Internet and local network | States what the AI needs from the connection |
| Telephony | Contracts and maintains numbers and trunks | Configures the phone system to receive them, once the carrier passes acceptance testing |
| Costs | Server, network and carrier | On proposal, after the technical assessment |

## What Debuga Voz Local does not promise

- To work without Internet: the AI and the trunks depend on the connection. By design, pending acceptance testing, extensions, internal calls and fallback keep working.
- That your current PBX or phones will work: that comes out of the assessment.
- Pricing, timelines or service levels before the proposal.

## First step

Request a [technical assessment](https://voz.debuga.ai/#formulario), or try the [simulator](https://voz.debuga.ai/#simulador) in your browser first.
