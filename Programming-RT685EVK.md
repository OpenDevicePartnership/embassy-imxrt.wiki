# Introduction

This illustrates the steps of how to connect the JLink debug probe to the RT685EVK and program the device through probe-rs.

# Steps
1. Make sure the Segger JLink software is installed and setup correctly on development machine: https://www.segger.com/downloads/jlink/
1. Connect JLink debug probe to RT685 SWD header J2 (next to the Reset Button) and then connect USB power to EXT PWR connection J6.
1. Install the newest version of probe-rs from GitHub: `cargo install probe-rs-tools --git https://github.com/probe-rs/probe-rs --locked --force`
1. Navigate to embassy-imxrt repo under `examples/rt685s-evk` and run `cargo run --bin adc` to run the simple ADC example (pending a PR submission)
1. If everything works correctly, you should see the following RTT prints from the MCU:
   ```
   INFO  I am the ADC example
   └─ adc::____embassy_main_task::{async_fn#0} @ src/bin/adc.rs:70  
   ```

# Common Issues
* If Segger JLink debug probe is not set up correctly, then you might run into JLink errors
* If the latest probe-rs is not installed from GitHub directly, you will get a unknown target error.
