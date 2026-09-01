<p>This guide walks you through the complete minimal example for driving a <strong>Wago 750-531</strong> 4-channel digital output module with the QiTech framework over EtherCAT. By the end you will be able to toggle the four outputs from the built-in TUI and see the integrated LEDs on the module light up.</p>
<hr>
<h2>Hardware Overview</h2>
<p>The <strong>Wago 750-531</strong> is a 4-channel digital output module (24 V DC). It cannot operate on its own - it must be plugged into a Wago fieldbus coupler that provides the EtherCAT connection.</p>
<h3>Components you need</h3>

Component | Role
-- | --
Wago 750-354 | EtherCAT fieldbus coupler - bridges the EtherCAT network to the internal Wago module bus
Wago 750-531 | 4-channel digital output module (24 V DC, 0.5 A per channel)
Wago 750-600 | End module - terminates the module bus (required)
24 V DC power supply | Powers the coupler, the module bus, and the field-side outputs
Ethernet cable | Connects the coupler to your PC's EtherCAT-capable network interface


<p>The empty <code>impl Machine for Wago750_531Machine {}</code> is required by the trait system. The <code>Machine</code> trait provides the <code>act()</code> lifecycle hook which runs every cycle. Here the body is empty because we use <code>on_external_changed</code> callbacks instead - they fire only when the user toggles a value in the TUI, which is more efficient than polling every cycle.</p>
<h3>4 - The helper and callback</h3>
<pre><code class="language-rust">impl Wago750_531Machine {
    /// Safe to unwrap because we validated the type in build().
    fn wago531(coupler: &amp;mut Wago750_354) -&gt; &amp;mut Wago750_531 {
        coupler.slot_devices[0]
            .as_mut()
            .unwrap()
            .as_any_mut()
            .downcast_mut::&lt;Wago750_531&gt;()
            .unwrap()
    }

    fn update_led(&amp;mut self, port: usize) -&gt; ActResult {
        let value = self.leds[port].get();
        let mut coupler = self.coupler.borrow_mut();
        Self::wago531(&amp;mut coupler).set_output(port, value);
        Ok(())
    }
}
</code></pre>
<p><strong><code>wago531()</code></strong> is a helper that reaches into the coupler's <code>slot_devices</code> array and downcasts the trait object in slot 0 to the concrete <code>Wago750_531</code> type. The downcast chain works as follows:</p>
<ol>
<li><code>coupler.slot_devices[0].as_mut().unwrap()</code> - gets a mutable reference to the <code>Box&lt;dyn DynamicEthercatDevice&gt;</code> in slot 0.</li>
<li><code>.as_any_mut()</code> - converts it to <code>&amp;mut dyn Any</code> (provided by the <code>EthercatDevice</code> trait).</li>
<li><code>.downcast_mut::&lt;Wago750_531&gt;().unwrap()</code> - standard <code>Any</code> downcast to the concrete type.</li>
</ol>
<p>The <code>unwrap()</code> calls are safe because we validate the type during <code>build()</code>.</p>
<p><strong><code>update_led()</code></strong> is the callback that bridges a UI change to the physical hardware:</p>
<ol>
<li><code>self.leds[port].get()</code> - reads the current boolean value of the config property (set by the user in the TUI).</li>
<li><code>self.coupler.borrow_mut()</code> - borrows the coupler mutably.</li>
<li><code>Self::wago531(&amp;mut coupler).set_output(port, value)</code> - writes the value to the corresponding physical output channel.</li>
</ol>
<h3>5 - Building the machine</h3>
<p>This is the most involved part. The <code>build()</code> function runs once at startup and is responsible for discovering hardware, initializing it, and wiring up the config properties.</p>
<pre><code class="language-rust">impl MachineBuild for Wago750_531Machine {
    #[machine_build(Wago750_531Machine)]
    fn build(ctx: &amp;mut BuildContext) -&gt; BuildResult&lt;Self&gt; {
        let (coupler, coupler_addr) = ctx.find_ethercat_device_and_addr::&lt;Wago750_354&gt;(0)?;
        let channel = ctx.get_ethercat_interface()?;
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
                slot_dev.as_any().is::&lt;Wago750_531&gt;(),
                "Slot 0 is not a Wago 750-531"
            );
        }
        let led1 = ctx
            .config::&lt;bool&gt;("led1_on")
            .on_external_changed(|m: &amp;mut Wago750_531Machine| m.update_led(0))
            .build()?;
        let led2 = ctx
            .config::&lt;bool&gt;("led2_on")
            .on_external_changed(|m: &amp;mut Wago750_531Machine| m.update_led(1))
            .build()?;
        let led3 = ctx
            .config::&lt;bool&gt;("led3_on")
            .on_external_changed(|m: &amp;mut Wago750_531Machine| m.update_led(2))
            .build()?;
        let led4 = ctx
            .config::&lt;bool&gt;("led4_on")
            .on_external_changed(|m: &amp;mut Wago750_531Machine| m.update_led(3))
            .build()?;
        Ok(Self {
            coupler,
            leds: [led1, led2, led3, led4],
        })
    }
}
</code></pre>
<p>The <code>#[machine_build(Wago750_531Machine)]</code> attribute generates boilerplate that connects the build function to the framework.</p>
<h4>5a - Discover the coupler</h4>
<pre><code class="language-rust">let (coupler, coupler_addr) = ctx.find_ethercat_device_and_addr::&lt;Wago750_354&gt;(0)?;
let channel = ctx.get_ethercat_interface()?;
</code></pre>
<ul>
<li><code>find_ethercat_device_and_addr::&lt;Wago750_354&gt;(0)</code> - asks the framework to find the first Wago 750-354 coupler on the EtherCAT bus. Returns a shared reference and the device's EtherCAT address.</li>
<li><code>get_ethercat_interface()</code> - obtains the low-level EtherCAT communication channel needed for SDO reads during module discovery.</li>
</ul>
<h4>5b - Initialize the coupler's module bus</h4>
<pre><code class="language-rust">let mut c = coupler.borrow_mut();

let modules = Wago750_354::initialize_modules(channel.clone(), coupler_addr)
    .expect("Failed to initialize coupler modules");

for module in modules {
    c.set_module(module);
}

c.init_slot_modules(channel, coupler_addr);
</code></pre>
<p>Step by step:</p>
<ol>
<li><strong>Borrow the coupler mutably</strong> - we need to modify its internal state.</li>
<li><strong><code>initialize_modules(...)</code></strong> - scans the coupler's internal module bus via SDO reads and returns a list of detected modules.</li>
<li><strong><code>set_module(module)</code></strong> - registers each discovered module with the coupler driver.</li>
<li><strong><code>init_slot_modules(...)</code></strong> - reads the PDO mappings to determine each module's bit offset within the process data, then instantiates device structs and stores them in <code>coupler.slot_devices[]</code>.</li>
</ol>
<h4>5c - Validate the device type</h4>
<pre><code class="language-rust">let slot_dev = c.slot_devices[0]
    .as_ref()
    .expect("No device in slot 0: is the 750-531 registered in init_slot_modules?");
assert!(
    slot_dev.as_any().is::&lt;Wago750_531&gt;(),
    "Slot 0 is not a Wago 750-531"
);
</code></pre>
<p>We check once at build time that slot 0 contains a <code>Wago750_531</code>. This makes the <code>unwrap()</code> calls in the <code>wago531()</code> helper safe for the lifetime of the machine. The device stays inside the coupler's <code>slot_devices</code> array - we do not take it out.</p>
<h4>5d - Create the config properties</h4>
<pre><code class="language-rust">let led1 = ctx
    .config::&lt;bool&gt;("led1_on")
    .on_external_changed(|m: &amp;mut Wago750_531Machine| m.update_led(0))
    .build()?;
</code></pre>
<p>This pattern is repeated four times (once per LED):</p>
<ol>
<li><code>ctx.config::&lt;bool&gt;("led1_on")</code> - declares a boolean config property named <code>"led1_on"</code>. The name must match the key in the YAML schema.</li>
<li><code>.on_external_changed(...)</code> - registers a callback that fires whenever the value is changed externally (i.e. the user toggles it in the TUI). The closure receives a mutable reference to the machine and calls <code>update_led(0)</code> to push the new value to the hardware.</li>
<li><code>.build()?</code> - finalizes the property and returns a <code>ConfigProperty&lt;bool&gt;</code> that is stored in the machine struct.</li>
</ol>
<h4>5e - Return the constructed machine</h4>
<pre><code class="language-rust">Ok(Self {
    coupler,
    leds: [led1, led2, led3, led4],
})
</code></pre>
<p>All pieces are assembled into the struct and returned. The framework takes ownership and begins the main loop - the TUI is now live and the user can toggle LEDs.</p>
<hr>
<h2>Running the Example</h2>
<ol>
<li>
<p><strong>Wire everything up</strong> as shown in the wiring diagram above.</p>
</li>
<li>
<p><strong>Power on</strong> the 24 V supply. The coupler's status LEDs should indicate that it is on the bus.</p>
</li>
<li>
<p><strong>Identify your network interface.</strong> EtherCAT uses raw Ethernet frames, so you need to know the OS-level interface name (e.g. <code>eth0</code>, <code>enp3s0</code>). The framework's EtherCAT config auto-detects it by default.</p>
</li>
<li>
<p><strong>Build and run</strong> (requires root or <code>CAP_NET_RAW</code> for raw socket access):</p>
<pre><code class="language-bash">cargo build -p wago_750_531 &amp;&amp; sudo ./target/debug/wago_750_531
</code></pre>
</li>
<li>
<p><strong>Use the TUI.</strong> You will see four boolean toggles: <code>led1_on</code> through <code>led4_on</code>. Toggle any of them to switch the corresponding physical output - the integrated LED on the 750-531 module should light up or turn off immediately.</p>
</li>
</ol>
<hr>