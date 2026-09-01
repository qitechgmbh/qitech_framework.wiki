This guide walks you through the complete minimal example for reading a **Wago 750-402** 4-channel digital input module with the QiTech framework over EtherCAT. By the end you will be able to see the state of the four input channels updating in real time in the built-in TUI.

---

## Hardware Overview

The **Wago 750-402** is a 4-channel digital input module (24 V DC). It cannot operate on its own - it must be plugged into a Wago fieldbus coupler that provides the EtherCAT connection.

### Components you need

| Component | Role |
|---|---|
| **Wago 750-354** | EtherCAT fieldbus coupler - bridges the EtherCAT network to the internal Wago module bus |
| **Wago 750-402** | 4-channel digital input module (24 V DC, 3 ms filter) |
| **Wago 750-600** | End module - terminates the module bus (required) |
| **24 V DC power supply** | Powers the coupler, the module bus, and provides the input reference voltage |
| **Ethernet cable** | Connects the coupler to your PC's EtherCAT-capable network interface |

### Physical wiring

```
 ┌─────────────────────────────────────────────────────────────────┐
 │  24 V DC PSU                                                    │
 │  ┌──────┐                                                       │
 │  │ +24V ├──────┬─── Coupler power input (24 V)                  │
 │  │      │      └─── 750-402 field-side power input (24 V)       │
 │  │  0V  ├──────┬─── Coupler power input (0 V)                   │
 │  │      │      └─── 750-402 field-side power input (0 V)        │
 │  └──────┘                                                       │
 └─────────────────────────────────────────────────────────────────┘

  Your PC                    Wago DIN-rail assembly
 ┌──────┐   Ethernet    ┌──────────┐  ┌──────────┐  ┌─────────┐
 │ NIC  ├──────────────►│ 750-354  │──│ 750-402  │──│ 750-600 │
 │(ETH) │               │ Coupler  │  │ 4x D.In  │  │ End Mod │
 └──────┘               └──────────┘  └──────────┘  └─────────┘

  Input wiring (repeat for each channel):

  24 V ──── Switch / Sensor ──── Input terminal (e.g. I1)
                                  │
                            750-402 reads HIGH when closed
```

**Key points:**

- The modules snap together on a standard DIN rail. Order matters: coupler first, then I/O modules, then the end module.
- The coupler has **two** power sections: system power (for the coupler's logic) and field power (for the inputs' reference voltage). Consult the coupler datasheet for the exact terminal assignments.
- Each input channel reads `true` when 24 V is present at the terminal and `false` when it is not. You can test with a simple wire jumper from the 24 V rail to an input terminal.
- The 750-402 has **integrated LEDs** on each input channel. When an input sees 24 V, the corresponding LED lights up automatically.
- Make sure the Ethernet cable connects to the **EtherCAT** port on the coupler, not the configuration/web interface port (if present).

---

## Project Setup

### Cargo.toml

```toml
[package]
name = "wago_750_402"
version = "0.1.0"
edition = "2024"

[dependencies]
qitech_framework.workspace = true
qitech_framework_tui.workspace = true
qitech_lib.workspace = true
tokio = { workspace = true, features = ["full"] }
```

**What each dependency does:**

- **`qitech_framework`** - the core framework: provides the `Machine` trait and derive macro, the runtime, EtherCAT configuration, and the `StateProperty` mechanism for exposing read-only values to the UI.
- **`qitech_framework_tui`** - a terminal-based user interface that lets you inspect `StateProperty` values at runtime (this is how you monitor the input channels).
- **`qitech_lib`** - the hardware abstraction layer. Contains typed drivers for EtherCAT devices like the Wago 750-354 coupler and the 750-402 input module.
- **`tokio`** - async runtime, required because the framework's entry point is asynchronous.

> **Note:** These are workspace dependencies. Your workspace root `Cargo.toml` must declare them under `[workspace.dependencies]`. Refer to the repository root for the exact versions and paths/registry entries.

### Machine Configuration File (YAML)

Every machine needs a YAML configuration file that declares its identity and the state properties the TUI can display. Place this file where the framework expects it (see your project's runtime docs).

```yaml
qms_version: 1.0
revision: 1
identification:
  name: wago_750_402
  vendor_id: 0
  machine_id: 0
state:
  in1: !boolean
  in2: !boolean
  in3: !boolean
  in4: !boolean
```

Each entry under `state` corresponds to a `StateProperty<bool>` in the Rust code. The `!boolean` tag tells the framework this is a boolean value - the TUI will render it as a read-only indicator that updates in real time.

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
use qitech_framework::machine::Machine;
use qitech_framework::machine::MachineBuild;
use qitech_framework::machine::StateProperty;
use qitech_framework::machine_build;
use qitech_framework::run_with_tui;
use qitech_framework::runtime::EtherCATConfig;
use qitech_framework::runtime::RuntimeConfiguration;
use qitech_lib::ethercat_hal::devices::EthercatDevice;
use qitech_lib::ethercat_hal::devices::wago_modules::wago_750_354::Wago750_354;
use qitech_lib::ethercat_hal::devices::wago_modules::wago_750_402::Wago750_402;
use qitech_lib::ethercat_hal::io::digital_input::DigitalInputDevice;
use std::cell::RefCell;
use std::rc::Rc;
use std::time::Duration;
```

The imports fall into three groups:

- **Framework types** (`Machine`, `MachineBuild`, `StateProperty`, `BuildContext`, `Duration`, …) - everything you need to define a machine, expose state, and implement the cyclic `act()` loop. Note the use of `StateProperty` (read-only, machine-driven) instead of `ConfigProperty` (read-write, user-driven) - inputs are reported by the hardware, not set by the user.
- **Hardware drivers** (`EthercatDevice`, `Wago750_354`, `Wago750_402`, `DigitalInputDevice`) - typed abstractions for the physical devices on the EtherCAT bus. The `EthercatDevice` trait provides the `as_any()` method used for type-safe downcasting of slot devices. `DigitalInputDevice` provides the `get_input()` method for reading channel state.
- **Standard library** (`Rc`, `RefCell`, `Duration`) - shared ownership of the coupler and the time delta parameter for the `act()` lifecycle hook.

### 2 - The async entry point

```rust
#[tokio::main]
pub async fn main() {
    let config_rt = RuntimeConfiguration::new()
        .ethercat(EtherCATConfig::default())
        .machine::<Wago750_402Machine>();
    run_with_tui(config_rt, TuiConfiguration::default())
        .await
        .unwrap();
}
```

This is the application's starting point. Three things happen here:

1. **`RuntimeConfiguration::new()`** - creates a blank runtime configuration.
2. **`.ethercat(EtherCATConfig::default())`** - enables the EtherCAT subsystem with default settings (it will scan the bus and discover all connected devices).
3. **`.machine::<Wago750_402Machine>()`** - registers your machine type. The framework will call its `build()` method during startup to construct it.

Finally, **`run_with_tui`** starts the framework with a terminal user interface so you can monitor the machine's state properties (the input channels) at runtime.

### 3 - The machine struct

```rust
#[derive(Machine)]
pub struct Wago750_402Machine {
    coupler: Rc<RefCell<Wago750_354>>,
    inputs: [StateProperty<bool>; 4],
}
```

The `#[derive(Machine)]` macro generates the boilerplate the framework needs. The struct holds two things:

| Field | Purpose |
|---|---|
| `coupler` | A shared reference to the 750-354 fieldbus coupler. Wrapped in `Rc<RefCell<…>>` because the framework also keeps a reference. The 750-402 input module remains inside the coupler's `slot_devices` array and is accessed through this reference at runtime. |
| `inputs` | Four `StateProperty<bool>` values - these are the read-only indicators that appear in the TUI. Unlike `ConfigProperty`, a `StateProperty` is written by the machine and displayed to the user, not the other way around. |

Note that the 750-402 module is **not** stored as a separate field. It stays within the coupler's internal slot device list and is accessed on demand via a helper method (see below).

### 4 - The `Machine` implementation and the cyclic loop

```rust
impl Machine for Wago750_402Machine {
    fn act(&mut self, _dt: Duration) -> ActResult {
        let coupler = self.coupler.borrow();
        let wago402 = Self::wago402(&coupler);
        for (port, state) in self.inputs.iter_mut().enumerate() {
            state.set(wago402.get_input(port).unwrap_or(false));
        }
        Ok(())
    }
}
```

This is the key difference from the digital output example. Instead of an empty `impl Machine`, the input example overrides the **`act()`** lifecycle hook. The framework calls `act()` on every cycle of the main loop, giving the machine a chance to read hardware and update its state.

Here is what happens on each cycle:

1. **`self.coupler.borrow()`** - immutably borrows the coupler through the `RefCell`. Only a shared (read-only) borrow is needed because we are reading inputs, not writing outputs.
2. **`Self::wago402(&coupler)`** - obtains an immutable reference to the 750-402 from the coupler's slot devices (see helper below).
3. **`wago402.get_input(port)`** - reads the current state of each input channel. Returns `Some(true)` if 24 V is present, `Some(false)` if not, or `None` if the port is invalid.
4. **`.unwrap_or(false)`** - defaults to `false` if the read fails.
5. **`state.set(…)`** - pushes the value into the `StateProperty`, which updates the TUI display in real time.

The `_dt: Duration` parameter is the time elapsed since the last cycle. It is unused in this example but is available for time-dependent logic (e.g. debouncing, timing measurements).

### 5 - The helper method

```rust
impl Wago750_402Machine {
    fn wago402(coupler: &Wago750_354) -> &Wago750_402 {
        coupler.slot_devices[0]
            .as_ref()
            .unwrap()
            .as_any()
            .downcast_ref::<Wago750_402>()
            .unwrap()
    }
}
```

This static helper borrows the 750-402 input module out of the coupler's `slot_devices` array. It performs an `as_any().downcast_ref::<Wago750_402>()` to convert the trait object in the slot back to the concrete type.

Note the difference from the digital output example: this helper takes an **immutable** reference (`&Wago750_354`) and returns an **immutable** reference (`&Wago750_402`), because reading inputs does not require mutable access. Both `unwrap()` calls are safe because the `build()` function (see below) validates at startup that slot 0 exists and contains a `Wago750_402`.

### 6 - Building the machine (the `MachineBuild` implementation)

This is the most involved part. The `build()` function runs once at startup and is responsible for discovering hardware, initializing it, and wiring up the state properties.

#### 6a - Discover the coupler

```rust
let (coupler, coupler_addr) = ctx.find_ethercat_device_and_addr::<Wago750_354>(0)?;
let channel = ctx.get_ethercat_interface()?;
```

- **`find_ethercat_device_and_addr::<Wago750_354>(0)`** - asks the framework to find the first (`0`) Wago 750-354 coupler on the EtherCAT bus. Returns a shared reference and the device's EtherCAT address.
- **`get_ethercat_interface()`** - obtains the low-level EtherCAT communication channel needed for reading/writing process data.

#### 6b - Initialize the coupler's module bus and validate the 750-402

```rust
{
    let mut c = coupler.borrow_mut();
    let modules = Wago750_354::initialize_modules(channel.clone(), coupler_addr)
        .expect("Failed to initialize coupler modules");
    for module in modules {
        c.set_module(module);
    }
    c.init_slot_modules(channel, coupler_addr);

    let slot_dev = c.slot_devices[0]
        .as_ref()
        .expect("No device in slot 0");
    assert!(
        slot_dev.as_any().is::<Wago750_402>(),
        "Slot 0 is not a Wago 750-402"
    );
}
```

Step by step:

1. **Borrow the coupler mutably** inside a scoped block - we need to modify its internal state, and the borrow must be released before proceeding.
2. **`initialize_modules(…)`** - scans the coupler's internal module bus and returns a list of detected modules (the 750-402, the 750-600 end module, etc.).
3. **`set_module(module)`** - registers each discovered module with the coupler driver.
4. **`init_slot_modules(…)`** - performs the final initialization handshake for every slot module.
5. **`slot_devices[0].as_ref()`** - obtains a reference to the device in slot 0 *without* taking ownership. Slot numbering starts at 0 and follows the physical order after the coupler. Since the 750-402 is the first module after the coupler, it occupies slot 0.
6. **`slot_dev.as_any().is::<Wago750_402>()`** - validates at build time that the device in slot 0 is indeed a `Wago750_402`. This assertion makes the `unwrap()` calls in the `wago402()` helper method safe for the lifetime of the program.

> **Troubleshooting:** If `.as_ref()` returns `None` (the `expect` fires), the module was not detected. Check your physical wiring and make sure the end module is in place. If the assertion fails, the module in that slot is a different type than expected - verify the slot order on your DIN rail.

#### 6c - Create the state properties

```rust
let in1 = ctx.state::<bool>("in1").build()?;
```

This pattern is repeated four times (once per input channel). Here is what it does:

1. **`ctx.state::<bool>("in1")`** - declares a boolean state property named `"in1"`. The name must match the key in the YAML configuration file.
2. **`.build()?`** - finalizes the property and returns a `StateProperty<bool>` that is stored in the machine struct.

Unlike config properties, state properties have **no `.on_external_changed()` callback**. The data flows in the opposite direction: the machine writes values into the state properties (in the `act()` loop), and the TUI displays them to the user as read-only indicators.

#### 6d - Return the constructed machine

```rust
Ok(Self {
    coupler,
    inputs: [in1, in2, in3, in4],
})
```

The coupler reference and the four state properties are assembled into the struct and returned. The framework takes ownership and begins the main loop - the TUI is now live and the input states update on every cycle. When a physical input sees 24 V, the `act()` method reads it from the 750-402 via the coupler and pushes the value into the corresponding `StateProperty`, which the TUI reflects immediately.

---

## Running the Example

1. **Wire everything up** as shown in the wiring diagram above.
2. **Power on** the 24 V supply. The coupler's status LEDs should indicate that it is on the bus.
3. **Identify your network interface.** EtherCAT uses raw Ethernet frames, so you need to know the OS-level interface name (e.g. `eth0`, `enp3s0`). The framework's EtherCAT config may auto-detect it, or you may need to set it explicitly - consult the `EtherCATConfig` docs.
4. **Run the example** (typically requires root or `CAP_NET_RAW` for raw socket access):

   ```bash
      sudo cargo run --release -p wago_750_402
   ```

5. **Use the TUI.** You will see four boolean indicators: `in1` through `in4`. Apply 24 V to an input terminal (e.g. with a switch or a jumper wire) and the corresponding indicator should update in real time. The integrated LED on the 750-402 module will also light up.

---

## Key Differences from Digital Output (750-531)

| Aspect | Digital Output (750-531) | Digital Input (750-402) |
|---|---|---|
| **Module type** | `Wago750_531` | `Wago750_402` |
| **Trait** | `DigitalOutputDevice` - provides `set_output()` | `DigitalInputDevice` - provides `get_input()` |
| **Data direction** | You *write* values to the module | You *read* values from the module |
| **Property type** | `ConfigProperty<bool>` - user-driven, writable from the TUI | `StateProperty<bool>` - machine-driven, read-only in the TUI |
| **Update mechanism** | `on_external_changed()` callback fires when the user toggles a value | `act()` lifecycle hook polls the hardware on every cycle |
| **Borrow type** | Mutable (`borrow_mut()`, `downcast_mut()`) - writing requires `&mut` | Immutable (`borrow()`, `downcast_ref()`) - reading only requires `&` |
| **Wiring** | Output terminal → load → 0 V | 24 V → switch/sensor → input terminal |
