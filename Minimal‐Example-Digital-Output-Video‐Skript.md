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

## Start QiTech Runtime without any hardware

```rust
let config = RuntimeConfiguration::new()
    .cycle_period(Duration::from_millis(100));

let session = session::debug::runtime();

let rt = Runtime::init(config, session).expect("Failed to create runtime!");
rt.run().expect("Runtime error!");
```

## Add EtherCAT (and connect hardware)

```rust
let config = RuntimeConfiguration::new()
    .cycle_period(Duration::from_millis(100))
    .ethercat(EtherCATConfig {
        interface_scan_interval: Duration::from_secs(1),
        master_config: None,
        stay_in_preop: false,
    });
```

Einmal ausführen → nichts geht. Dann cargo build und run mit sudo!

## Selbe Config mit TUI

```rust
let (session_rt, session_tui) = session::crossbeam(64);

thread::spawn(move || {
    let rt = Runtime::init(config, session_rt).expect("Failed to create runtime!");
    rt.run().expect("Runtime error!");
});

// run slightly faster than the export interval so we don't stay behind
let config = TuiConfiguration::new().refresh_rate(Duration::from_secs_f64(1.0 / 40.0));

let app = Tui::create(config).unwrap();
app.run(session_tui).unwrap()
```

## Neue Machine erstellen. Hier Beispielhaft den EL2004 Digital Output (LEDs an/aus)

Ziel: Eine LEDs über die TUI an/aus machen.

### Struct für Machine erstellen

```rust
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

### Dann MachineDescriptor. Das sagt, wie unsere Machine einzuordnen ist.

Die IDENTIFICATION gibt an, welche Klemmen für unsere Machine wichtig sind. Standard ist alles 0. QiTech Framework kann diese werte noch nicht setzten, kommt aber bald dazu

```rust
const IDENTIFICATION: MachineIdentification = MachineIdentification {
    vendor_id: 0,
    machine_id: 0,
};
```

Das SCHEMA zeigt auf eine YAML Datei. Hier steht drin, wie QiTech Framework die Daten der Machine nach außen (ua. in der TUI anzeigen soll).

```rust
const SCHEMA: &'static str = include_str!("../EL2004Machine.yml");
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