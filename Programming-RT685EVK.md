# Introduction

This illustrates the steps of how to connect to the RT685EVK and program the device through probe-rs.

# Connection
Make sure the Segger JLink software is installed and setup correctly on development machine: https://www.segger.com/downloads/jlink/

There are 2 options here (only use one of them):
1. JLink debug probe to RT685 SWD header J2 and connect USB power to EXT PWR connection J6.
1. Single USB connection to LINK USB J5  
   * Make sure the LPC4330FET180 is programmed with CMSIS firmware through LPCscrypt

If the debug probe is connected and detected correctly, it will show up under `probe-rs list`
  ```
  $ probe-rs list
  The following debug probes were found:
  [0]: LPC-LINK2 CMSIS-DAP V5.460 -- 1fc9:0090:BTA2BQHR (CMSIS-DAP)
  ```

# Steps
1. Install the newest version of probe-rs from GitHub: `cargo install probe-rs-tools --git https://github.com/probe-rs/probe-rs --locked --force`
1. Navigate to embassy-imxrt repo under `examples/rt685s-evk` and run `cargo run --bin adc` to run the simple ADC example
1. If everything works correctly, you should see the following RTT prints from the MCU:
   ```
   INFO  I am the ADC example
   └─ adc::____embassy_main_task::{async_fn#0} @ src/bin/adc.rs:70  
   ```

# Common Issues
* If Segger JLink debug probe is not set up correctly, then you might run into JLink errors
* If the latest probe-rs is not installed from GitHub directly, you will get a unknown target error.
