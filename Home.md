The QiTech Framework is a Rust framework for building machines that run on EtherCAT and Modbus hardware. The **Runtime** runs the machines. A **controller**, such as the [TUI](TUI), the [Hub](Hub) or your own implementation, connects to the Runtime to watch and operate them.

## ⚠️ Development Status
This repository is currently under active development. Breaking changes are expected, and the API and functionality may change without notice.
External issues and feature requests may not be addressed until the project reaches a more stable stage.

## Start here

- **New to the framework?** Build your first machine with the [Digital Output minimal example](Minimal-Example-Digital-Output-Video-Script). Then read [Creating a Machine](Creating-a-Machine) for the full guide.
- **Need to understand how a machine talks to the world?** Start with [Resources](Resources).
- **Writing a controller or integration?** Read the [Protocol](Protocol) page, then the [Hub](Hub) page.

## Guides

| Page | What it covers |
|---|---|
| [Creating a Machine](Creating-a-Machine) | Building a machine from an empty crate to a running machine controlled from the TUI |
| [Minimal Example: Digital Output](Minimal-Example-Digital-Output-Video-Script) | Step-by-step video script: toggling the LEDs of a Beckhoff EL2004 from the TUI |
| [Minimal Example: Wago Digital I/O](Minimal-Example-Wago-Digital-IO) | Reading inputs and driving outputs on Wago 750-402 / 750-531 modules |

## Concepts

| Page | What it covers |
|---|---|
| [Resources](Resources) | The named config properties, state properties, measurements, commands and events that form a machine's interface |
| [Quantities and Units](Quantities-and-Units) | Physical values with units, defined in `quantities.toml` |
| [Vendors](Vendors) | Vendor and machine ids that make each machine type globally unique |
| [Journals](Journals) | The Runtime's append-only log of resource changes between reports |
| [Reports](Reports) | The periodic message the Runtime sends to the controller |
| [Subscriptions](Subscriptions) | How one machine reads another machine's values inside the Runtime |
| [Protocol](Protocol) | How the Runtime and the controller talk: rules, session phases, messages and transports |

## Controllers

| Page | What it covers |
|---|---|
| [TUI](TUI) | Terminal user interface for running and testing machines |
| [Hub](Hub) | Async controller framework for building integrations such as APIs, database writers and automation |
