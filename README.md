### Hi, I'm Laurent

Eighteen years at Apple: Lead Genius in France and the UK, QA Lead Tester at Apple
headquarters in Cupertino, and six years as IS&T lead at the Paris flagship store. Before that, art director.

For the past few years I have been building **lifeOS**, a personal platform of about 160 services
on two Raspberry Pi 5 boards and a few Macs. It covers mail triage, health records, presence detection,
local LLM inference, and an iPhone app on top of SSO with passkeys, an internal PKI with mutual TLS and
off-site backups. The repositories below are standalone extracts of the parts I think are most worth showing.
Each one comes with tests and real measurements, and is honest about what is production and what is a prototype.

I build with Claude Code as a pair programmer. I set the requirements and the acceptance criteria,
review and test what is produced, and I am responsible for what runs.

---

<img src="https://raw.githubusercontent.com/lolfr/adeona/main/docs/icon/icon.png" width="60" align="top"> **[Adeona](https://github.com/lolfr/adeona)** — macOS menu-bar app that keeps a WireGuard tunnel on the best connection (Ethernet, Wi-Fi, iPhone), fails over without dropping sessions and brings it home. Swift, SwiftUI, Network Extension, patched wireguard-go.

---

#### Measuring LLMs before trusting them

| Repository | What it shows |
|---|---|
| [**local-llm-bench**](https://github.com/lolfr/local-llm-bench) | An evaluation harness for local models on a structured tool-calling task. A 27B model looked better than an 8B until the tool contract was fixed; after that, both scored **87.3 %**. Decode speed fits a memory-bandwidth law (log-log slope −1.04, R² 0.986). Speculative decoding brought nothing, and the prefix cache was the real lever. |
| [**gray-zone-cascade**](https://github.com/lolfr/gray-zone-cascade) | Deterministic stages first; an LLM only for the gray zone, constrained to a closed set of labels where `unknown` is a valid answer. In production the LLM was consulted for **17 %** of 3,142 events. A second classifier runs in shadow mode, and its disagreements are used to measure error. |
| [**kb-typed-link-graph**](https://github.com/lolfr/kb-typed-link-graph) | Every night a local model proposes typed links between knowledge-base articles (same cause, contradicts, generalizes…). The model proposes; deterministic code accepts or rejects each link, with a recorded reason. Articles are never modified, and every link has a history. |

#### Safety and agents

| Repository | What it shows |
|---|---|
| [**llm-sealed-vault**](https://github.com/lolfr/llm-sealed-vault) | How an assistant can use health records and a private journal without the data entering its context. The data sits in an encrypted vault with the key held only in memory. Every egress route is declared and closed by default; the assistant and owner doors share no code path. A local model reads inside an airlock and only validated summaries come out. Includes a threat model. |
| [**agent-capability-registry**](https://github.com/lolfr/agent-capability-registry) | Services publish manifests of what they produce and consume, and consumers subscribe to a type, never to a producer. Also included: a fail-closed OAuth 2.1 + passkey gateway that lets a hosted AI assistant reach private MCP servers through a tool allowlist. |

#### Measurement chains and sensors

| Repository | What it shows |
|---|---|
| [**csi-ab-lab**](https://github.com/lolfr/csi-ab-lab) | Qualifying the acquisition chain before trusting the signal. It diagnoses a Wi-Fi CSI stream from an ESP32-S3: loss detected from sequence gaps, corruption counted separately, inter-arrival jitter, and achieved vs announced rate. |
| [**argos-presence-fusion**](https://github.com/lolfr/argos-presence-fusion) | A presence judge that fuses vision, MLX90640 thermal and BLE IRK resolution into confidence levels from 0 to 3. Confidence rises slowly and drops immediately. The sensor node stores no identity. A proof of concept that runs on simulation. |

#### Design as a formal system

| Repository | What it shows |
|---|---|
| [**koine**](https://github.com/lolfr/koine) | A declarative display grammar: data sources declare what information *means*, never how it looks, and a validator rejects appearance leaks. N objects × M surfaces becomes N + M. This is where the art-director background meets code. |

#### Small tools

[nethealth](https://github.com/lolfr/nethealth) (macOS per-interface network health) ·
[mln-vault](https://github.com/lolfr/mln-vault) (local-AI media archive) ·
[refurb-watcher](https://github.com/lolfr/refurb-watcher)

All repositories are licensed AGPL-3.0-or-later.
