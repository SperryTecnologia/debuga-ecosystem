[Português (Brasil)](../pt-br/debuga-voz.md) · [Back to the README](../../README.md)

# Debuga Voz: features and stages

Debuga Voz is a business phone system built on Asterisk, with optional AI and assisted deployment after a technical assessment. The product site is [voz.debuga.ai](https://voz.debuga.ai).

Where it stands today, as stated by Sperry Tecnologia:

<img src="../../assets/status/proven-en.svg" height="22" align="absmiddle" alt="Proven in pilot:" /> Extensions, internal calls and two-way audio, in a real pilot.<br />
<img src="../../assets/status/proven-en.svg" height="22" align="absmiddle" alt="Proven in pilot:" /> AI call answering, in our internal pilot: the AI voice attendant answers in Portuguese, identifies who is calling (company, office or person) and routes the call to the right extension. Not for sale yet.

**Proven in pilot** applies only to extensions, internal calls and two-way audio in those calls, and to AI call answering in our internal pilot: answering, identifying who is calling (company, office or person) and routing the call to an extension. No other feature carries that label. Nothing is open for purchase or subscription.

The product site labels Debuga Voz as in the lab and as a product in development. According to the product site:

- Nothing answers customers yet. Inbound calls from a carrier and the handoff to the team are in validation.
- The operational service has not passed acceptance testing, and sales are not open. Commercial deployment depends on acceptance testing.
- The phone system works with or without AI. The company chooses whether the AI answers first or the call goes straight to the extensions, and the choice applies to the whole phone system.

## How to read the stages

Each table below lists features and the stage of each one. The stages are the ones the product site publishes in its section for IT teams ("Para a equipe de TI"), read on 18 November 2026. No feature is shown at a later stage than its source states.

<img src="../../assets/status/proven-en.svg" height="22" align="absmiddle" alt="Proven in pilot:" /> Worked in controlled real use. Not a commercial offer.<br />
<img src="../../assets/status/lab-en.svg" height="22" align="absmiddle" alt="In the lab:" /> Works in an internal test environment.<br />
<img src="../../assets/status/validation-en.svg" height="22" align="absmiddle" alt="In validation:" /> Built, still being checked before any real use.<br />
<img src="../../assets/status/development-en.svg" height="22" align="absmiddle" alt="In development:" /> Being built. Cannot be used.<br />
<img src="../../assets/status/planned-en.svg" height="22" align="absmiddle" alt="Planned:" /> Stated direction, no date.<br />
<img src="../../assets/status/notoffered-en.svg" height="22" align="absmiddle" alt="Not offered today:" /> The product does not have this feature today.

In three rows, SIP extensions, the AI voice attendant and the handoff from the AI to the team, the label on the product site and the statement by Sperry Tecnologia differ. Both are shown, each with its source. Every label is defined in [Status labels](status-labels.md).

## Features by category

### Extensions and devices

| Feature | Stage |
|---|---|
| SIP extensions | **In the lab** on the product site. **Proven in pilot** according to Sperry Tecnologia, together with internal calls and two-way audio. |
| Devices and softphones, evaluated case by case | **In validation** |
| Presence (BLF) | **Not offered today** |

According to the product site, device compatibility is recorded by tested model and version, never by brand. There is no public list of approved models.

### Routes and business hours

| Feature | Stage |
|---|---|
| Business hours and holidays | **In the lab** |
| Fallback when nobody answers | **In the lab** |
| Inbound routes | **In validation** |
| Outbound calls | The phone system does not make them, by default |
| Keypad menu (IVR) | **Not offered today** |

### Queues and groups

| Feature | Stage |
|---|---|
| Ring groups, in sequence or simultaneous | **In the lab** |
| Call queues | **Planned** |

### AI call answering

| Feature | Stage |
|---|---|
| AI voice attendant | **In the lab** on the product site. **Proven in pilot** in our internal pilot, according to Sperry Tecnologia. Not for sale. |
| Phone system without AI | **In the lab** |
| Voice and instructions, set in the control panel | **In validation** |
| Natural interruption of speech | **In validation** |
| The customer's own AI key | **In validation** |
| AI spending limits | **In validation** |
| AI managed by Sperry | **Planned** |
| Lookups in the company's systems | **Planned** |

The other rows carry the labels of the product site. The pilot is internal. Release still depends on acceptance testing.

According to the product site, the phone system without AI was proven in the lab without calling any external provider. A customer's own AI key stays on the server only, encrypted.

### Transfers

| Feature | Stage |
|---|---|
| Handoff from the AI to the team | **In validation** on the product site. **Proven in pilot** in our internal pilot, as a transfer to an extension, according to Sperry Tecnologia. |
| Transfer from the device, and attended transfer | **Not offered today** |

### History and control

| Feature | Stage |
|---|---|
| Call history | **In validation** |
| Audit trail | **In validation** |
| Isolation between companies | **In the lab** |
| Audio recording | **Planned**. Today the system does not record. |
| Transcription | **Planned**. Today the system does not transcribe. |

### Carrier and numbers

| Feature | Stage |
|---|---|
| Inbound calls from a carrier (SIP trunk) | **In validation**. No real carrier has passed acceptance testing yet. |
| Number portability | **Planned**, studied case by case. |

## Delivery models

According to the [product site](https://voz.debuga.ai/#modelos), Debuga Voz Local is the focus of assisted deployment. Debuga Voz SaaS is planned and in preparation, with no date and no promised availability. Nothing is released for sale, and there is no commitment on availability, pricing or timelines before a proposal.

| Topic | Debuga Voz Local | Debuga Voz SaaS |
|---|---|---|
| Where it stands | Prioritized, subject to a technical assessment | **Planned**, no date |
| Where the phone system runs | In the customer's network | In Sperry's cloud |
| Who operates it | The customer, with support from Sperry | Planned: Sperry operates the phone system |
| How the AI comes in | Optional: no AI, or the customer's own AI key (**In validation**). AI managed by Sperry: **Planned** | The same, once this model is released |
| SIP trunk | Evaluated case by case: the customer's own or a partner's. No real carrier has passed acceptance testing yet | The same, subject to availability |
| Keeping the number | Evaluated in the diagnosis. No promise of portability or of a timeline | Evaluated in the proposal. No promise |
| If the Internet goes down | By design, pending acceptance testing: extensions, internal calls and fallback keep working. The AI does not | Anyone who depends on the cloud phone system loses calls through it |
| Outbound calls | The phone system does not make them, by default | The phone system does not make them, by default |

Debuga Voz Local is designed for companies that want the phone system inside their own network, for companies that already have a PBX or IP phones and prefer to migrate gradually, and for companies with an IT team to look after a server. Planned, after the assessment: the phone system installed on the customer's Ubuntu, on a virtual machine or a server. Who looks after what is in [Adopting Debuga Voz](adoption.md).

## What it does not do today

According to the product site:

- Outbound calls: the phone system does not make them. They are blocked by default.

<img src="../../assets/status/planned-en.svg" height="22" align="absmiddle" alt="Planned:" /> Audio recording. Today the system does not record audio.<br />
<img src="../../assets/status/planned-en.svg" height="22" align="absmiddle" alt="Planned:" /> Transcription. Today the system does not keep transcriptions.<br />
<img src="../../assets/status/notoffered-en.svg" height="22" align="absmiddle" alt="Not offered today:" /> Keypad menu (IVR).<br />
<img src="../../assets/status/notoffered-en.svg" height="22" align="absmiddle" alt="Not offered today:" /> Presence (BLF).<br />
<img src="../../assets/status/notoffered-en.svg" height="22" align="absmiddle" alt="Not offered today:" /> Transfer from the device, and attended transfer.

## Where this comes from

- **The product site.** [voz.debuga.ai](https://voz.debuga.ai), read on 18 November 2026. It is the source of the stages in the tables, of the delivery models and of the list of what the product does not do today.
- **Sperry Tecnologia.** Two statements on this page are the company's own: the pilot result, which covers extensions, internal calls and two-way audio, and the internal pilot of AI call answering, which answers, identifies who is calling and routes the call to an extension.

The product site also says that the product is in development, that features, delivery models and conditions may change until launch, and that prices are given on proposal. The source code of Debuga Voz is private, and there is no public repository for it.
