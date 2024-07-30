# Introduction

This guide illustrates the steps of how to connect to the RT685EVK and program
the device through probe-rs.

# Required Tools

## `probe-rs`

Used for flashing and debugging. Installed via `cargo`:

```console
$ cargo install probe-rs-tools --git https://github.com/probe-rs/probe-rs --locked --force
```

## Segger JLink Tools

Download an installer from [Segger
Downloads](https://www.segger.com/downloads/jlink/) website and follow the
installer steps.

# Flashing The EVK

There are 2 options here (please, use only one of them). We can either use the
embedded LINK2 probe on the EVK (USB port `J5` labeled `LINK USB`), or use the
header `J5` with an external probe, such as Segger JLink.

## Using Embedded LINK2 Probe

We start by making the sure the board oriented with the SD Card Cage facing the
user and no cables are connected, like so:

![IMG_6002](https://github.com/user-attachments/assets/043cdf18-7ef6-4642-9190-470d74984d7c)

Connect Micro-USB cable to port `J5` and the other end of the cable to a USB
port on your development machine:

![IMG_6004](https://github.com/user-attachments/assets/3b2c8117-a2fa-45c0-b1a1-e65b9f28793b)

Open a terminal and verify that you have `probe-rs` installed correctly and it
can detect your LINK2 probe:

```console
$ probe-rs list
  The following debug probes were found:
  [0]: LPC-LINK2 CMSIS-DAP V5.460 -- 1fc9:0090:BTA2BQHR (CMSIS-DAP)
```

After verifying, we can finally run an example on our RT685s EVK:

```console
$ cd path\to\embassy-imxrt\examples\rt685s-evk
$ cargo run --bin adc
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
     Running `probe-rs run --chip MIMXRT685SFVKB target\thumbv8m.main-none-eabihf\debug\adc`
      Erasing ✔ [00:00:01] [##################################################]      0 B/     0 B @      0 B/s (eta 0s )
  Programming ✔ [00:00:03] [################################################] 29.00 KiB/29.00 KiB @ 9.52 KiB/s (eta 0s )
Finished in 3.786269s
INFO  I am the ADC example
└─ adc::____embassy_main_task::{async_fn#0} @ src\bin\adc.rs:65
INFO  I am the ADC example
└─ adc::____embassy_main_task::{async_fn#0} @ src\bin\adc.rs:65
```

Press `Ctrl-C` to quit the example.

### (Optionally) Upgrade LINK2 Probe

If `probe-rs` does not detect your probe or if you want to run the latest
CMSIS-DAP FW, download [LPCScrypt Windows
Installer](https://www.nxp.com/webapp/Download?colCode=LPCScrypt_2.1.2_5-win)
tool to upgrade the FW. After running the installer, open a terminal and
carefully follow the steps below:

1. Disconnect all cables from your RT685s EVK
2. Short the jumper JP1 (this places the probe in programming mode, see image below)
3. From your terminal navigate to `C:\NXP\LPCScrypt_2.1.2_57\scripts`
4. Run the script `.\program_CMSIS.cmd`

![IMG_6005](https://github.com/user-attachments/assets/66194255-55f7-4e01-9d7f-fc730ae44da3)

You should see the messages below:

```console
LPCScrypt - CMSIS-DAP firmware programming script v2.1.2 Nov 2020.

Connect an LPC-Link2 or LPCXpresso V2/V3 Board via USB then press Space.

Press any key to continue . . .
```

Press `ENTER`. When the process is completed, it will show these messages:

```console
Booting LPCScrypt target with "LPCScrypt_240.bin.hdr"
LPCScrypt target booted
.
Programming LPCXpresso V2/V3 with "LPC432x_IAP_CMSIS_DAP_V5_361.bin"

- LPCXpresso V2/V3 programmed successfully and has the unique ID: OQA4BQCQ
- To use: remove DFU link and reboot.

Connect Next Board then press Space (or CTRL-C to Quit)

Press any key to continue . . .
```

Press `Ctrl-C` to quit. Unplug the cable and disconnect jumper `JP1` (see image below). Replug the
cable and your probe should be detected by `probe-rs`.

![IMG_6002](https://github.com/user-attachments/assets/043cdf18-7ef6-4642-9190-470d74984d7c)

## Using Segger JLink (or other external probe)

`probe-rs` also supports the Segger JLink probes out of the box. All we have to
do here is connect our Segger JLink probe to `J2` and a second Micro-USB cable
to `J6` (USB port labeled `EXT PWR`)

![IMG_6007](https://github.com/user-attachments/assets/1a698a69-ec69-4e4d-94f3-723786884e84)

Finally proceed with:

```console
$ cargo run --bin adc
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.19s
     Running `probe-rs run --chip MIMXRT685SFVKB target\thumbv8m.main-none-eabihf\debug\adc`
      Erasing ✔ [00:00:01] [##################################################]      0 B/     0 B @      0 B/s (eta 0s )
  Programming ✔ [00:00:05] [################################################] 29.00 KiB/29.00 KiB @ 4.91 KiB/s (eta 0s )
Finished in 7.0723596s
INFO  I am the ADC example
└─ adc::____embassy_main_task::{async_fn#0} @ src\bin\adc.rs:65
INFO  I am the ADC example
└─ adc::____embassy_main_task::{async_fn#0} @ src\bin\adc.rs:65
INFO  I am the ADC example
└─ adc::____embassy_main_task::{async_fn#0} @ src\bin\adc.rs:65
```

# Common Issues

* If Segger JLink debug probe is not set up correctly, then you might run into
  JLink errors

Verify that you have installed the WINUSB driver, and are not using the standard SEGGER J-Link driver bundled with SEGGER's tools. If you are using SEGGER's driver, you will see a complaint from probe-rs that communication could not be established, and to check https://zadig.akeo.ie/ for the correct USB driver. Follow this link, and run the Zadig 2.9 executable provided in the zip archive. From there, select Options -> View All Devices, navigate the drop down menu to J-Link, and press the replace driver button. After the installation has completed, probe-rs should be able to connect and work with your J-Link.

* If the latest probe-rs is not installed from GitHub directly, you will get a
  unknown target error.
