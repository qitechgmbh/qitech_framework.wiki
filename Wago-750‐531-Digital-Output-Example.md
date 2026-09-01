This guide walks you through the complete minimal example for driving a **Wago 750-531** 4-channel digital output module with the QiTech framework over EtherCAT. By the end you will be able to toggle the four outputs from the built-in TUI and see the integrated LEDs on the module light up.

---

## Hardware Overview

The **Wago 750-531** is a 4-channel digital output module (24 V DC). It cannot operate on its own - it must be plugged into a Wago fieldbus coupler that provides the EtherCAT connection.

### Components you need

| Component | Role |
|---|---|
| **Wago 750-354** | EtherCAT fieldbus coupler - bridges the EtherCAT network to the internal Wago module bus |
| **Wago 750-531** | 4-channel digital output module (24 V DC, 0.5 A per channel) |
| **Wago 750-600** | End module - terminates the module bus (required) |
| **24 V DC power supply** | Powers the coupler, the module bus, and the field-side outputs |
| **Ethernet cable** | Connects the coupler to your PC's EtherCAT-capable network interface |

### Physical wiring

```
 ┌─────────────────────────────────────────────────────────────────┐
 │  24 V DC PSU                                                    │
 │  ┌──────┐                                                       │
 │  │ +24V ├──────┬─── Coupler power input (24 V)                  │
 │  │      │      └─── 750-531 field-side power input (24 V)       │
 │  │  0V  ├──────┬─── Coupler power input (0 V)                   │
 │  │      │      └─── 750-531 field-side power input (0 V)        │
 │  └──────┘                                                       │
 └─────────────────────────────────────────────────────────────────┘

  Your PC                    Wago DIN-rail assembly
 ┌──────┐   Ethernet    ┌──────────┐  ┌──────────┐  ┌─────────┐
 │ NIC  ├──────────────►│ 750-354  │──│ 750-531  │──│ 750-600 │
 │(ETH) │               │ Coupler  │  │ 4x D.Out │  │ End Mod │
 └──────┘               └──────────┘  └──────────┘  └─────────┘
```

**Key points:**

- The modules snap together on a standard DIN rail. Order matters: coupler first, then I/O modules, then the end module.
- The coupler has **two** power sections: system power (for the coupler's logic) and field power (for the outputs). Consult the coupler datasheet for the exact terminal assignments.
- The 750-531 has **integrated LEDs** on each output channel. When an output is active, the corresponding LED lights up automatically - no external wiring is needed to verify that outputs are working.
- Make sure the Ethernet cable connects to the **EtherCAT** port on the coupler, not the configuration/web interface port (if present).

---

## Project Setup

### Cargo.toml

```toml
[package]
name = "wago_750_531"
version = "0.1.0"
edition = "2024"

[dependencies]
qitech_framework.workspace = true
qitech_framework_tui.workspace = true
qitech_lib.workspace = true
tokio = { workspace = true, features = ["full"] }
```

**What each dependency does:**

- **`qitech_framework`** - the core framework: provides the `Machine` trait and derive macro, the runtime, EtherCAT configuration, and the `ConfigProperty` mechanism for exposing values to the UI.
- **`qitech_framework_tui`** - a terminal-based user interface that lets you inspect and change `ConfigProperty` values at runtime (this is how you toggle the LEDs).
- **`qitech_lib`** - the hardware abstraction layer. Contains typed drivers for EtherCAT devices like the Wago 750-354 coupler and the 750-531 output module.
- **`tokio`** - async runtime, required because the framework's entry point is asynchronous.

> **Note:** These are workspace dependencies. Your workspace root `Cargo.toml` must declare them under `[workspace.dependencies]`. Refer to the repository root for the exact versions and paths/registry entries.

### Machine Configuration File (YAML)

Every machine needs a YAML configuration file that declares its identity and the configuration properties the TUI can modify. Place this file where the framework expects it (see your project's runtime docs).

```yaml
qms_version: 1.0
revision: 1
identification:
  name: wago_750_531
  vendor_id: 0
  machine_id: 0
config:
  led1_on: !boolean
  led2_on: !boolean
  led3_on: !boolean
  led4_on: !boolean
```

Each entry under `config` corresponds to a `ConfigProperty<bool>` in the Rust code. The `!boolean` tag tells the framework this is a boolean value - the TUI will render it as a toggle.

---

## Code Walkthrough

The full source lives in a single `main.rs`. The sections below explain each part in order.

### 1 - Imports

```rust
use qitech_framework::Machine;
use qitech_framework::TuiConfiguration;
use qitech_framework::machine::ActResult;
use qitech_framework::machine::BuildContext;
use qitech_framework::machine::BuildResult;
use qitech_framework::machine::ConfigProperty;
use qitech_framework::machine::Machine;
use qitech_framework::machine::MachineBuild;
use qitech_framework::machine_build;
use qitech_framework::run_with_tui;
use qitech_framework::runtime::EtherCATConfig;
use qitech_framework::runtime::RuntimeConfiguration;
use qitech_lib::ethercat_hal::devices::EthercatDevice;
use qitech_lib::ethercat_hal::devices::wago_modules::wago_750_354::Wago750_354;
use qitech_lib::ethercat_hal::devices::wago_modules::wago_750_531::Wago750_531;
use qitech_lib::ethercat_hal::io::digital_output::DigitalOutputDevice;
use std::cell::RefCell;
use std::rc::Rc;
```

The imports fall into three groups:

- **Framework types** (`Machine`, `MachineBuild`, `ConfigProperty`, `BuildContext`, …) - everything you need to define a machine, expose configuration, and react to user input.
- **Hardware drivers** (`EthercatDevice`, `Wago750_354`, `Wago750_531`, `DigitalOutputDevice`) - typed abstractions for the physical devices on the EtherCAT bus. The `EthercatDevice` trait provides the `as_any()` / `as_any_mut()` methods used for type-safe downcasting of slot devices.
- **Standard library** (`Rc`, `RefCell`) - shared ownership of the coupler, because the framework holds a reference to it as well.

### 2 - The async entry point

```rust
#[tokio::main]
pub async fn main() {
    let config_rt = RuntimeConfiguration::new()
        .ethercat(EtherCATConfig::default())
        .machine::<Wago750_531Machine>();
    run_with_tui(config_rt, TuiConfiguration::default())
        .await
        .unwrap();
}
```

This is the application's starting point. Three things happen here:

1. **`RuntimeConfiguration::new()`** - creates a blank runtime configuration.
2. **`.ethercat(EtherCATConfig::default())`** - enables the EtherCAT subsystem with default settings (it will scan the bus and discover all connected devices).
3. **`.machine::<Wago750_531Machine>()`** - registers your machine type. The framework will call its `build()` method during startup to construct it.

Finally, **`run_with_tui`** starts the framework with a terminal user interface so you can interact with the machine's config properties (the LED toggles) at runtime.

### 3 - The machine struct

```rust
#[derive(Machine)]
pub struct Wago750_531Machine {
    coupler: Rc<RefCell<Wago750_354>>,
    leds: [ConfigProperty<bool>; 4],
}

impl Machine for Wago750_531Machine {}
```

The `#[derive(Machine)]` macro generates the boilerplate the framework needs. The struct holds two things:

| Field | Purpose |
|---|---|
| `coupler` | A shared reference to the 750-354 fieldbus coupler. Wrapped in `Rc<RefCell<…>>` because the framework also keeps a reference. The 750-531 output module remains inside the coupler's `slot_devices` array and is accessed through this reference at runtime. |
| `leds` | Four `ConfigProperty<bool>` values - these are the toggles that appear in the TUI. |

Note that the 750-531 module is **not** stored as a separate field. It stays within the coupler's internal slot device list and is accessed on demand via a helper method (see below). This avoids taking ownership of the slot device away from the coupler.

The empty `impl Machine for Wago750_531Machine {}` is required by the trait system. You can override lifecycle hooks here if needed, but the defaults are fine for this example.

### 4 - The helper methods

```rust
impl Wago750_531Machine {
    /// Safe to unwrap because we validated the type in build().
    fn wago531(coupler: &mut Wago750_354) -> &mut Wago750_531 {
        coupler.slot_devices[0]
            .as_mut()
            .unwrap()
            .as_any_mut()
            .downcast_mut::<Wago750_531>()
            .unwrap()
    }

    fn update_led(&mut self, port: usize) -> ActResult {
        let value = self.leds[port].get();
        let mut coupler = self.coupler.borrow_mut();
        Self::wago531(&mut coupler).set_output(port, value);
        Ok(())
    }
}
```

There are two methods here:

**`wago531()`** is a static helper that borrows the 750-531 output module out of the coupler's `slot_devices` array. It performs an `as_any_mut().downcast_mut::<Wago750_531>()` to convert the trait object in the slot back to the concrete type. Both `unwrap()` calls are safe because the `build()` function (see below) validates at startup that slot 0 exists and contains a `Wago750_531`.

**`update_led()`** is the bridge between a UI change and the physical hardware:

1. **`self.leds[port].get()`** - reads the current boolean value of the config property (set by the user in the TUI).
2. **`self.coupler.borrow_mut()`** - mutably borrows the coupler through the `RefCell`.
3. **`Self::wago531(&mut coupler).set_output(port, value)`** - obtains the 750-531 from the coupler and writes the value to the corresponding physical output channel.

It returns `ActResult` (`Result<(), …>`) so the framework can handle errors uniformly.

### 5 - Building the machine (the `MachineBuild` implementation)

This is the most involved part. The `build()` function runs once at startup and is responsible for discovering hardware, initializing it, and wiring up the config properties.

#### 5a - Discover the coupler

```rust
let (coupler, coupler_addr) = ctx.find_ethercat_device_and_addr::<Wago750_354>(0)?;
let channel = ctx.get_ethercat_interface()?;
```

- **`find_ethercat_device_and_addr::<Wago750_354>(0)`** - asks the framework to find the first (`0`) Wago 750-354 coupler on the EtherCAT bus. Returns a shared reference and the device's EtherCAT address.
- **`get_ethercat_interface()`** - obtains the low-level EtherCAT communication channel needed for reading/writing process data.

#### 5b - Initialize the coupler's module bus and validate the 750-531

```rust
{
    let mut c = coupler.borrow_mut();
    let modules = Wago750_354::initialize_modules(channel.clone(), coupler_addr)
        .expect("Failed to initialize coupler modules");
    for module in modules {
        c.set_module(module);
    }
    c.init_slot_modules(channel, coupler_addr);

    // Validate type once at build time
    let slot_dev = c.slot_devices[0]
        .as_ref()
        .expect("No device in slot 0: is the 750-531 registered in init_slot_modules?");
    assert!(
        slot_dev.as_any().is::<Wago750_531>(),
        "Slot 0 is not a Wago 750-531"
    );
}
```

Step by step:

1. **Borrow the coupler mutably** inside a scoped block - we need to modify its internal state, and the borrow must be released before proceeding.
2. **`initialize_modules(…)`** - scans the coupler's internal module bus and returns a list of detected modules (the 750-531, the 750-600 end module, etc.).
3. **`set_module(module)`** - registers each discovered module with the coupler driver.
4. **`init_slot_modules(…)`** - performs the final initialization handshake for every slot module.
5. **`slot_devices[0].as_ref()`** - obtains a reference to the device in slot 0 *without* taking ownership. Slot numbering starts at 0 and follows the physical order after the coupler. Since the 750-531 is the first module after the coupler, it occupies slot 0.
6. **`slot_dev.as_any().is::<Wago750_531>()`** - validates at build time that the device in slot 0 is indeed a `Wago750_531`. This assertion makes the `unwrap()` calls in the `wago531()` helper method safe for the lifetime of the program.

The key design decision here is that the 750-531 **remains inside the coupler's `slot_devices` array**. Instead of taking ownership with `.take()`, the code validates the type once and then accesses the device through the coupler at runtime. This keeps the coupler's internal state intact.

> **Troubleshooting:** If `.as_ref()` returns `None` (the `expect` fires), the module was not detected. Check your physical wiring and make sure the end module is in place. If the assertion fails, the module in that slot is a different type than expected - verify the slot order on your DIN rail.

#### 5c - Create the config properties

```rust
let led1 = ctx
    .config::<bool>("led1_on")
    .on_external_changed(|m: &mut Wago750_531Machine| m.update_led(0))
    .build()?;
```

This pattern is repeated four times (once per LED). Here is what it does:

1. **`ctx.config::<bool>("led1_on")`** - declares a boolean config property named `"led1_on"`. The name must match the key in the YAML configuration file.
2. **`.on_external_changed(…)`** - registers a callback that fires whenever the value is changed externally (i.e. the user toggles it in the TUI). The closure receives a mutable reference to the machine and calls `update_led(0)` to push the new value to the hardware.
3. **`.build()?`** - finalizes the property and returns a `ConfigProperty<bool>` that is stored in the machine struct.

#### 5d - Return the constructed machine

```rust
Ok(Self {
    coupler,
    leds: [led1, led2, led3, led4],
})
```

The coupler reference and the four config properties are assembled into the struct and returned. The framework takes ownership and begins the main loop - the TUI is now live and the user can toggle LEDs. When a toggle fires, the `update_led()` callback borrows the coupler, reaches into its slot devices to get the 750-531, and writes the new output value.

---

## Running the Example

1. **Wire everything up** as shown in the wiring diagram above.
2. **Power on** the 24 V supply. The coupler's status LEDs should indicate that it is on the bus.
3. **Identify your network interface.** EtherCAT uses raw Ethernet frames, so you need to know the OS-level interface name (e.g. `eth0`, `enp3s0`). The framework's EtherCAT config may auto-detect it, or you may need to set it explicitly - consult the `EtherCATConfig` docs.
4. **Run the example** (typically requires root or `CAP_NET_RAW` for raw socket access):

   ```bash
      sudo cargo run --release -p wago_750_531
   ```

5. **Use the TUI.** You will see four boolean toggles: `led1_on` through `led4_on`. Toggle any of them to switch the corresponding physical output - the integrated LED on the 750-531 module should light up or turn off immediately.

---

## Digital Input (e.g. Wago 750-430)

> **Note:** This section is a placeholder. The Digital Input example follows the same architectural pattern - the key differences are listed below. A full code walkthrough will be added once the example code is available.

### Differences from Digital Output

| Aspect | Digital Output (750-531) | Digital Input (e.g. 750-430) |
|---|---|---|
| **Module type** | `Wago750_531` | `Wago750_430` (or similar input module) |
| **Trait** | `DigitalOutputDevice` - provides `set_output()` | `DigitalInputDevice` - provides `get_input()` |
| **Data direction** | You *write* values to the module | You *read* values from the module |
| **Config properties** | Booleans toggled by the user → pushed to hardware | Booleans read from hardware → displayed to the user |
| **Wiring** | Output terminal → load → 0 V | Switch or sensor → input terminal (24 V logic) |

### Expected wiring

```
  24 V ──── Switch/Sensor ──── Input terminal (e.g. I1)
                                │
                          750-430 reads HIGH when closed
```

Each input channel reads `true` when 24 V is present at the terminal and `false` when it is not. The framework and TUI can display these values in real time.
