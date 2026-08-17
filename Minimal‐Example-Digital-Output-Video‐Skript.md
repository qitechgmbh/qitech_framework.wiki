# Minimal-Example Digital Output Video-Skript

A complete Skript according to the Video to walk you through a whole minimal example.
This is the template example for all QiTech Framework minimal machines. If you can follow this page, you can build the Digital In, Analog In, and Analog Out variants the same way.

In diesem Skript zeigen wir wie man das QiTech Framework nutzt um eine Digital-Output EtherCAT klemme anzusteuern.

# Introduction

The full QiTech Framework loop: 

YAML schema → machine struct → runtime → EtherCAT terminal → LED

and the other direction, how the achine shows in up in the TUI to operate it.
<img width="1312" height="720" alt="Screenshot 2026-08-17 at 12 57 29" src="https://github.com/user-attachments/assets/5d0309ac-db87-4459-862b-b5e27d8a395b" />



## Creating a new Project using cargo innit
## Neues Projekt erstellen mit cargo init

We build this example as a standalone Cargo project, no clone of the framework repository needed. Create an empty project and enter it:

​```bash
cargo init el2004_example
cd el2004_example
​```

`cargo init` generates the minimal skeleton of a Rust application:

- **`Cargo.toml`** — the project manifest. This is where we declare our dependencies in the next step.
- **`src/main.rs`** — the entry point, prefilled with a Hello-World `main()` that we will replace step by step.

Run `cargo run` once now — if it prints `Hello, world!`, your Rust toolchain works and we can start building.


## QiTech Framework als dependency

## QiTech Framework as dependency

Open `Cargo.toml` and add the framework crates under `[dependencies]`:

```toml
[dependencies]
qitech_framework = { git = "https://github.com/qitechgmbh/qitech_framework", rev = "812babfe83dd4d14a3e16d40e1174b5b4718e017" }
qitech_framework_tui = { git = "https://github.com/qitechgmbh/qitech_framework", rev = "812babfe83dd4d14a3e16d40e1174b5b4718e017" }
```

**What each crate provides:**

- **`qitech_framework`**:the machine toolkit and the runtime that executes your machine in a fixed cycle.
- **`qitech_framework_tui`**: the terminal interface we will operate the machine with.
- **`qitech_lib`**: the hardware abstraction layer; it contains the driver for the EL2004 terminal we use later.
<img width="436" height="701" alt="Screenshot 2026-08-17 at 13 09 11" src="https://github.com/user-attachments/assets/afc1447f-68bc-4bb7-9960-341e7c279abd" />



The framework is not published on crates.io yet, so we pull it straight from GitHub as a **git dependency**. The `rev` pins an exact commit: this guarantees the example builds identically for everyone, even as the framework keeps evolving. When you later target a newer framework version, update the `rev` values (and expect small API changes).

## Start the QiTech Runtime without any hardware

Replace the Hello-World `main()` with the smallest possible runtime start:

​```rust
use qitech_framework::runtime::RuntimeConfiguration;
use qitech_framework::run_with_tui;
use qitech_framework_tui::TuiConfiguration;

#[tokio::main]
pub async fn main() {
    let config_rt = RuntimeConfiguration::new();

    run_with_tui(config_rt, TuiConfiguration::default())
        .await
        .unwrap()
}
​```

**What happens here:**

- `RuntimeConfiguration::new()`: a builder for the runtime's settings. For now we keep the defaults: no EtherCAT, no machines, the runtime simply idles in its fixed cycle.
- `run_with_tui(…)`: starts the runtime in the background and opens the TUI in your terminal, already connected to it. The TUI is empty for now, but you can see the runtime beating.
- `#[tokio::main]`: the run helpers are `async`, so `main` needs an async executor. Add `tokio = { version = "1", features = ["full"] }` to your dependencies.

This is your first checkpoint: `cargo run` must open the TUI without errors before we touch any hardware.









Timur

```rust
#[tokio::main]
pub async fn main() {
    let config_rt = RuntimeConfiguration::new()
        .ethercat(EtherCATConfig::default())
        .machine::<MyMachine>();

    run_headless(config_rt).await.unwrap()
}
```


## Add EtherCAT (and connect hardware)

Now we tell the runtime to actually talk to the bus. Only the configuration changes, the rest of `main()` stays as it is:

​```rust
use std::time::Duration;
use qitech_framework::runtime::EtherCATConfig;

let config_rt = RuntimeConfiguration::new()
    .ethercat(EtherCATConfig {
        interface_scan_interval: Duration::from_secs(1),
        master_config: Default::default(),
        stay_in_preop: false,
    });
​```

**What the fields mean:**

- `interface_scan_interval`: the runtime scans your network interfaces once per second until it finds an EtherCAT bus. Plug the Ethernet cable directly from your PC into the EK1100's upper RJ45 port no switch or router in between, EtherCAT is not regular network traffic.
- `master_config`: tuning options for the EtherCAT master (cycle timing, real-time settings). The defaults are fine for this example.
- `stay_in_preop`: if `true`, devices are held in the Pre-OP state for debugging. We want them fully operational, so: `false`.

**Now try to run it and watch it find nothing:**

​```bash
cargo run
​```

The runtime starts, scans… and never finds a bus. That is expected. EtherCAT sends raw Ethernet frames, and opening a raw network socket requires root privileges. So build normally, then run with `sudo`:

​```bash
cargo build && sudo ./target/debug/el2004_example
​```

Now the scan succeeds: the TUI shows your EK1100 and EL2004, and after a moment they reach the **OP** (operational) state. Second checkpoint
done, the bus is alive.







vorher:

```rust
let config = RuntimeConfiguration::new()
    .ethercat(EtherCATConfig {
        interface_scan_interval: Duration::from_secs(1),
        master_config: Default::default(),
        stay_in_preop: false,
    });
```

Einmal ausführen → nichts geht. Dann cargo build und run!

## Dann ausführen mit der TUI

## Operating it in the TUI

Our `main()` has been using `run_with_tui` since step one, so there is no new code here, just an explanation of what it does and what you should see now that the bus is alive:

​```rust
run_with_tui(config_rt, TuiConfiguration::default())
    .await
    .unwrap()
​```

**What this call does:**

- `run_with_tui(runtime_config, tui_config)`: starts the runtime in the background and the TUI in the foreground, already wired together through an internal session. The call only returns when you close the TUI.
- `TuiConfiguration::default()`: sensible defaults; the builder also lets you tune things like the refresh rate.
- `.await.unwrap()`: the helper is `async` (hence `#[tokio::main]`), and `unwrap` surfaces any startup error immediately instead of failing silently.

**What you should see** (running with `sudo`, hardware connected):

1. The TUI opens with the runtime view, the cycle is beating.
2. After the interface scan finds the bus, the **EK1100** and **EL2004** appear in the device list and reach the **OP** state.
3. No machine yet: the list stays empty until we implement one in the next section. That is our cue.
<img width="721" height="721" alt="Screenshot 2026-08-17 at 14 04 03" src="https://github.com/user-attachments/assets/b9780c1a-a9fa-48b0-bfb9-d7b78f238083" />


Stop everything with the TUI's quit key or `Ctrl+C`.









vorher:



```rust
run_with_tui(config_rt, TuiConfiguration::default())
    .await
    .unwrap()
```

## Neue Machine erstellen. Hier Beispielhaft den EL2004 Digital Output (LEDs an/aus)

## Building the machine: EL2004 digital output (LEDs on/off)

Our Goal: toggle the terminal's LED outputs from the TUI. One boolean confignvalue, written to all four output ports, the smallest possible machine.

### The machine struct

A machine in the QiTech Framework is plain data: handles to its hardware and to its registered properties. Ours needs exactly two fields:

​```rust
use std::{cell::RefCell, rc::Rc};
use ethercat_hal::devices::beckhoff_modules::el2004::EL2004;
use qitech_framework::machine::ConfigProperty;

pub struct EL2004Machine {
    leds_on: ConfigProperty<bool>,
    el2004: Rc<RefCell<EL2004>>,
}
​```

- **`leds_on`**: a typed handle to the `leds_on` config value we will declare in the YAML schema. Reading `.get()` always returns the current value, no matter where it was last set (TUI, API, default).
- **`el2004`**: the handle to the terminal driver. `Rc<RefCell<…>>` because the runtime and the machine share access to the device.

The `EL2004` driver lives in the hardware library. Add it to your `Cargo.toml`:

​```toml
ethercat_hal = { git = "https://github.com/qitechgmbh/qitech_lib", rev = "530355c00baf6335f6085441c2a497d9ac060af6" }
​```

Don't worry that nothing compiles yet! The struct alone isn't a machine. The runtime demands three traits (`Machine`, `MachineDescriptor`, `MachineBuild`), and we implement them one by one in the next sections.
​





vorher:

Ziel: Eine LEDs über die TUI an/aus machen.

### Struct für Machine erstellen

```rust
#[derive(Machine)]
pub struct EL2004Machine {
    leds_on: ConfigProperty,
    el2004: Rc<RefCell>,
}
```

Eine weitere Dependency wird benötigt, für die Beckhoff Klemme

```toml
ethercat_hal = { git = "https://github.com/qitechgmbh/qitech_lib", rev = "530355c00baf6335f6085441c2a497d9ac060af6" }
```

### Machine bei Runtime Config angeben

### Register the machine with the runtime

Add the machine to the runtime configuration with `.machine::<…>()`:

​```rust
let config = RuntimeConfiguration::new()
    .cycle_period(Duration::from_millis(100))
    .ethercat(EtherCATConfig {
        interface_scan_interval: Duration::from_secs(1),
        master_config: None,
        stay_in_preop: false,
    })
    .machine::<EL2004Machine>();
​```

Try to compile **it fails on purpose:** the runtime demands three traits (`Machine`, `MachineDescriptor`, `MachineBuild`) that our struct doesn't implement yet. The compiler errors are our to-do list for the next sections.

### First trait: `Machine`

`act()` is called by the runtime **every cycle** (every 100 ms with our config), this is where a machine's continuous logic lives. For now it does nothing; we come back to it at the very end:

​```rust
impl Machine for EL2004Machine {
    fn act(&mut self, dt: Duration) -> qitech_framework::machine::ActResult {
        Ok(())
    }
}
​```

### The YAML schema

Create **`el2004_machine.yml` next to your `Cargo.toml`** this file is the machine's public interface:

​```

yaml
qms_version: 1.0
revision: 1

identification:
  name: EL2004
  vendor_id: 0
  machine_id: 0

config:
  leds_on: !boolean

​```

- **`qms_version` / `revision`**: the schema format version, and *your* machine's interface version (bump it when you change the interface).
- **`identification`**: the machine's identity. These values **must match** the ones in `MachineDescriptor` (next section), or the runtime rejects the machine at startup.
- **`config.leds_on: !boolean`** one switchable value. Everything under `config:` automatically becomes editable in the TUI that is our entire user interface, no UI code needed.








vorher:

```rust
let config = RuntimeConfiguration::new()
    .cycle_period(Duration::from_millis(100))
    .ethercat(EtherCATConfig {
        interface_scan_interval: Duration::from_secs(1),
        master_config: None,
        stay_in_preop: false,
    })
    .machine::();
```

Geht nicht, da Traits fehlen, die Implementieren wir jetzt

### Zunächst implementieren wir `Machine`

Leeres act() for now. Machine macht erst mal noch nichts

```rust
fn act(&mut self, dt: Duration) -> qitech_framework::machine::ActResult {
    Ok(())
}
```

### Yaml Datei erstellen

```yaml
qms_version: 1.0
revision: 1

identification:
  name: EL2004
  vendor_id: 0
  machine_id: 0

config:
  leds_on: !boolean
```

Config kann der Nutzer mit der TUI direkt schreiben. identification müssen gleich sein.

### Zuletzt noch MachineBuild implementieren

```rust
impl MachineBuild for EL2004Machine {
    fn build(ctx: &mut BuildContext) -> BuildResult<Self> {

    }
}
```

Wir finden unsere Klemme

```rust
let el2004 = ctx.find_ethercat_device::(1)?;
```

Wir hohlen uns den Wert aus dem Config Schema

```rust
let leds_on = ctx
    .config::("leds_on")
    .default(false)
    .build()?;
```

Und geben die Fertige Machine zurück

```rust
Ok(Self {
    el2004,
    leds_on,
})
```

### Zuletzt in act() die Werte überschreiben

```rust
let mut el2004 = self.el2004.borrow_mut();

for port in 0..el2004.get_port_count() {
    el2004.set_output(port, self.leds_on.get());
}

Ok(())
```