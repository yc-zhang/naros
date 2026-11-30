# NAROS Project Concept

> **Network AI · Rust · Open Source**

**Standalone AI Agent for Network Engineers**  
**Rust-based · Open source · Model-decoupled**

> **Know your network. Understand what's happening. Find out why.**

*Built by network engineers, for network engineers.*

---

## 1. Project Name

# NAROS

The name **NAROS** is a newly coined word built from the project's core technical identity:

- **N** — Network
- **A** — AI
- **R** — Rust
- **O** — Open
- **S** — Source

NAROS is pronounced **“NAH-ross”**.

The name is intentionally short, distinctive, and not tied to a single monitoring product, model provider, or network vendor. It can grow with the project as its capabilities expand.

---

## 2. Vision

NAROS 的新愿景是打造一个面向数字化基础设施运维的智能工作台。

Our vision is to build a new, intelligent workbench for digital infrastructure operations.

Starting with network operations, the workbench would connect facts about the infrastructure with records of work and the rules and knowledge engineers use to make decisions.

NAROS is an open-source, standalone AI agent created specifically for network engineers.

Network knowledge is usually fragmented across many systems and formats:

- Device configurations
- Inventory
- Interfaces
- Physical and logical links
- Network topology
- Routing information
- Performance metrics
- Logs
- Alerts
- Events
- Incidents
- Change records
- Operational documentation

NAROS aims to connect these sources and turn them into a usable understanding of the network.

The goal is not simply to display network data or provide another dashboard. The goal is to help network engineers answer three practical questions:

1. **What does the network look like?**
2. **What is happening now?**
3. **Why is it happening?**

---

## 3. Product Positioning

NAROS is:

- A **standalone AI agent**, not only a web dashboard
- Built for **network engineering and operations**
- Implemented primarily in **Rust**
- **Open source** and designed for community contribution
- **Model-decoupled**, allowing different AI models and providers
- Able to work with local, private, cloud-hosted, or enterprise-approved models
- Designed to bring topology, configuration, metrics, logs, events, and incidents together
- Intended to support investigation, correlation, troubleshooting, and engineering workflows

NAROS is not intended to be:

- A replacement for every existing monitoring platform
- Limited to one network vendor
- Locked to one AI model or cloud provider
- A generic chatbot with network-related prompts
- Only a visualization layer

---

## 4. Core Principles

### 4.1 Standalone by Design

NAROS should be deployable as an independent service in an engineer-controlled environment.

The project should support environments where:

- Network data cannot leave the organization
- Internet access is restricted
- Local AI models are preferred
- Existing monitoring systems must remain in place
- Engineers need control over data collection, storage, and model access

### 4.2 Model-Decoupled

AI models will continue to change. NAROS should not make one model provider part of its permanent architecture.

The model integration layer should allow interchangeable backends, such as:

- Local models
- OpenAI-compatible APIs
- Azure-hosted models
- Anthropic-compatible services
- Ollama or similar local runtimes
- Future model providers and internal enterprise gateways

Core network data, correlation logic, tools, and workflows should continue to function independently of the selected model.

### 4.3 Network-Native

NAROS should understand network engineering concepts as first-class objects, including:

- Devices
- Interfaces
- Links
- Neighbors
- VLANs and virtual routing instances
- Routes and paths
- Configurations
- Dependencies
- Metrics and time-series signals
- Logs and events
- Incidents and changes

The project should build network context rather than treating all input as unstructured text.

### 4.4 Evidence Before Conclusions

NAROS should distinguish between:

- Confirmed facts
- Correlated evidence
- Likely explanations
- Assumptions
- Missing evidence

When proposing a cause, NAROS should identify the configuration, metric, log, event, topology relationship, or change record that supports the explanation.

### 4.5 Engineer-Controlled Automation

NAROS may recommend or prepare actions, but potentially disruptive network changes should remain reviewable and auditable.

The initial approach should favor:

- Read-only discovery
- Evidence collection
- Correlation
- Suggested commands
- Proposed changes
- Explicit approval before execution

---

## 5. Core Data Model

NAROS brings together:

> **Configuration + Links + Topology + Metrics + Logs + Events + Incidents**

These are not independent views. They describe the same network from different perspectives.

For example, an interface-down incident may involve:

- The device and interface from inventory
- The physical neighbor from topology
- Interface state and error counters from metrics
- Link-state messages from logs
- A configuration change made shortly before the failure
- Related alerts from monitoring systems
- Business or service dependencies affected by the link

NAROS should connect these elements into one investigation context.

---

## 6. Initial Capability Areas

### 6.1 Discovery and Inventory

- Import device configurations
- Identify devices, interfaces, and addresses
- Discover vendor and platform information
- Maintain normalized network inventory
- Track configuration versions and changes

### 6.2 Topology and Relationships

- Parse interface and neighbor relationships
- Build upstream and downstream connections
- Represent physical and logical topology
- Identify dependencies and potential impact paths
- Expose topology through an API and user interface

### 6.3 Metrics and Health

- Integrate with Prometheus-compatible sources
- Read interface utilization, errors, discards, latency, reachability, and device health
- Correlate health signals with topology and configuration
- Support current and historical investigation

### 6.4 Logs, Events, and Alerts

- Ingest or query logs from existing platforms
- Normalize device and system events
- Associate events with devices, interfaces, links, and incidents
- Reduce duplicate or cascading alerts through topology context

### 6.5 Incident Investigation

- Build incident timelines
- Identify affected network objects and dependencies
- Correlate configuration changes, metrics, logs, and events
- Highlight evidence gaps
- Produce an explainable investigation summary

### 6.6 AI-Assisted Engineering

- Answer questions using network-specific context
- Explain topology and dependencies
- Summarize device configurations
- Compare configuration versions
- Suggest investigation steps
- Generate safe diagnostic commands
- Explain why a conclusion was reached

---

## 7. Example Questions

NAROS should eventually help answer questions such as:

- What is connected to this interface?
- What is upstream of this switch?
- Which services could be affected if this link fails?
- What changed before the incident started?
- Is the issue isolated to one device, one path, or one location?
- Are the interface errors consistent with congestion, optics, or a physical fault?
- Which alerts are likely symptoms of the same underlying event?
- What evidence supports the suspected root cause?
- What additional data is needed before reaching a conclusion?
- Which diagnostic commands should the engineer run next?

---

## 8. Proposed Architecture Direction

The initial architecture should remain modular.

```text
Data Sources
  |- Device configurations
  |- Network APIs and CLI collectors
  |- Prometheus-compatible metrics
  |- Logs and event platforms
  |- Alert and incident systems
  |- Engineering documentation
          |
          v
Collection and Adapters
          |
          v
Normalized Network Model
  |- Inventory
  |- Topology graph
  |- Configuration state
  |- Metrics references
  |- Events and incidents
          |
          v
Correlation and Tool Layer
          |
          v
Model-Decoupled AI Agent
          |
          v
CLI / API / Web Interface
```

Rust should be used where it provides clear value:

- Reliable long-running services
- Concurrent data collection
- Safe parsers and adapters
- High-performance topology processing
- Portable binaries
- Low runtime overhead

The project does not need to force every component into Rust if another format or tool is more appropriate. Open interfaces and clear module boundaries are more important than language purity.

---

## 9. Model-Decoupling Approach

The AI layer should interact with models through a provider-neutral interface.

A model adapter should define capabilities such as:

- Chat or completion
- Tool calling
- Structured output
- Embeddings, when required
- Context limits
- Streaming
- Authentication
- Local and remote endpoints

The rest of NAROS should not depend directly on a provider-specific request format.

A possible configuration pattern:

```yaml
model:
  provider: openai-compatible
  endpoint: http://localhost:11434/v1
  model: selected-model
  api_key_env: NAROS_MODEL_API_KEY
```

The configuration above is illustrative. Final fields and formats will be defined during implementation.

---

## 10. User Experience

NAROS should support multiple interfaces over time:

### CLI

Suitable for:

- Engineers working from terminals
- Automation and scripting
- Local investigation
- Headless deployment

Example interaction:

```text
naros ask "Why did the uplink on access-switch-23 go down?"
naros trace access-switch-23 --interface Gi1/0/48
naros topology --from access-switch-23 --upstream
naros incident explain INC-1024
```

### API

Suitable for:

- Integration with existing dashboards
- Custom engineering tools
- Automated workflows
- External user interfaces

### Web Interface

Suitable for:

- Interactive topology
- Incident timelines
- Evidence review
- Metrics and event correlation
- AI-assisted investigations

---

## 11. Brand and Voice

### Primary Name

# NAROS

### Primary Description

> **Standalone AI Agent for Network Engineers**

### Technical Line

> **Rust-based · Open source · Model-decoupled**

### Primary Slogan

> **Know your network. Understand what's happening. Find out why.**

### Community Line

> *Built by network engineers, for network engineers.*

### Optional Easter Egg

> *Because sometimes, it's actually the shark.* 🦈

The shark should remain a mascot and project joke rather than part of the NAROS acronym.

---

## 12. Mascot Direction

The proposed mascot is a small shark interacting with an undersea fiber-optic cable.

The concept comes from the network engineering joke about sharks damaging undersea communication cables.

Preferred visual characteristics:

- Technical and slightly mischievous
- Friendly rather than aggressive
- Simple enough for a GitHub avatar and favicon
- Recognizable in light and dark themes
- Suitable for stickers, terminal art, documentation, and web UI
- Potentially holding, following, inspecting, or biting a fiber cable

Possible mascot states:

- Following a cable: path tracing
- Looking at connected nodes: topology discovery
- Holding a magnifying glass: investigation
- Biting a cable: physical link failure
- Surrounded by alerts: active incident
- Sleeping beside a healthy link: normal operation

---

## 13. Repository Initialization

A practical initial repository layout could be:

```text
naros/
|- README.md
|- LICENSE
|- CONTRIBUTING.md
|- CODE_OF_CONDUCT.md
|- SECURITY.md
|- Cargo.toml
|- crates/
|  |- naros-core/
|  |- naros-agent/
|  |- naros-models/
|  |- naros-topology/
|  |- naros-collectors/
|  `- naros-cli/
|- docs/
|  |- concept.md
|  |- architecture.md
|  |- model-providers.md
|  `- roadmap.md
|- examples/
|- tests/
`- .github/
   |- ISSUE_TEMPLATE/
   `- workflows/
```

This layout is a starting point, not a fixed architecture. The initial implementation may begin with fewer crates and split them only when boundaries become clear.

---

## 14. Suggested Initial Milestones

### Milestone 0 — Repository Foundation

- Initialize the Rust workspace
- Select an open-source license
- Add contribution and security guidelines
- Establish formatting, linting, testing, and CI
- Define the first architecture decision records

### Milestone 1 — Network Model and Configuration Import

- Define normalized device, interface, and link objects
- Import sample network configuration files
- Parse basic interface and neighbor information
- Build an initial topology graph
- Provide CLI queries for inventory and relationships

### Milestone 2 — Model Adapter and Agent Shell

- Define the provider-neutral model interface
- Add one local or OpenAI-compatible adapter
- Implement structured tool calling
- Allow the agent to query the normalized network model
- Make evidence visible in responses

### Milestone 3 — Metrics and Event Correlation

- Add Prometheus-compatible metric queries
- Associate metrics with network objects
- Import or query basic log and event records
- Build an incident timeline
- Provide an initial “find out why” workflow

### Milestone 4 — Interactive Experience

- Add an API service
- Build an initial topology and investigation interface
- Show configuration, metrics, events, and incidents in one context
- Add exportable investigation summaries

---

## 15. Open Decisions

The following decisions should remain open during repository initialization:

- Final open-source license
- Supported model providers for the first release
- Graph storage approach
- Metrics and log integration strategy
- Configuration parser scope
- Plugin or adapter architecture
- Web framework and front-end approach
- Whether data is stored locally, queried on demand, or both
- Authentication and multi-user requirements
- Scope of approved automation and configuration changes

---

## 16. Naming Status

**NAROS is the selected working name for the project.**

Before a public launch, the name should still undergo a formal availability review across:

- GitHub and GitLab
- crates.io
- PyPI and npm
- Docker Hub and container registries
- Relevant domain names
- Existing software products
- Applicable trademark databases

Repository initialization can proceed with NAROS as the working project name while the broader name review is completed.

---

## 17. Short README Introduction

The following text can be used as the opening section of the repository README:

> # NAROS
>
> **Standalone AI Agent for Network Engineers**
>
> NAROS is a Rust-based, open-source, model-decoupled AI agent designed to help network engineers connect topology, configuration, metrics, logs, events, and incidents.
>
> **Know your network. Understand what's happening. Find out why.**
>
> *Built by network engineers, for network engineers.*

---

## 18. One-Sentence Project Description

> **NAROS is a standalone, Rust-based, open-source, model-decoupled AI agent that helps network engineers understand network state, investigate incidents, and find out why problems happen.**
