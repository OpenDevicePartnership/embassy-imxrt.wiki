# Introduction

This guide illustrates how to use the integrated debugger within VS Code to debug applications and examine peripheral register state.

# Requirements

1. Please see [Programming RT685EVK](https://github.com/pop-project/embassy-imxrt/wiki/Programming-RT685EVK) for initial hardware and software setup.
2. Ensure you have the recommended VS Code extensions installed.  
VS Code should prompt you if they are not installed, but if not, head to the `Extensions` tab and search for `@recommended:workspace`:

![extensions](https://github.com/user-attachments/assets/0cac3415-1f91-4d3d-bb45-feadab2b3a30)

# Guide

1. Set an initial breakpoint at the line you wish to begin debugging by clicking in the space to the left of the line number (should see a red dot).

![Breakpoint](https://github.com/user-attachments/assets/e64d530a-45c4-4eb9-9c20-aa7e9ef9cfc2)

2. Ensuring either a JLink or LINK USB connection is active, navigate to Run -> Start Debugging (or press F5).

![Start](https://github.com/user-attachments/assets/e3fc7946-368c-4b6e-9594-e69933a529a5)

3. You will then be prompted to enter the binary you wish to debug (the name should match the source .rs file in `examples/rt685s-evk`).  
e.g. To debug `examples/rt685s-evk/wwdt.rs`, enter `wwdt`.

![Choose](https://github.com/user-attachments/assets/4507b59b-8224-4d7c-bbdf-699141037699)

4. After making your selection, the binary will be built (which could take a minute or two) and probe-rs will begin flashing your device (as shown in the bottom-right corner).

![Flash](https://github.com/user-attachments/assets/653269c0-2c2c-46fe-b339-337419fea0c4)

5. If flashed successfully, you should see the debugger pause execution at your breakpoint.

![Paused](https://github.com/user-attachments/assets/7c4d7b55-cec2-484a-994e-326e6165d63e)

6. You can now set additional breakpoints, as well as control the flow of execution (Pause/Resume, Step Into, etc) using the control panel at the top of VS Code.

![Flow](https://github.com/user-attachments/assets/b9bbdc22-9d93-42ed-82ca-2db80df669d6)

# Additional Useful Things

## Variables/Registers/Peripherals Viewer

In the Debugging panel to the left of the window, you can view the state of variables, CPU registers, and peripheral registers.

![Viewer](https://github.com/user-attachments/assets/51731b56-74a8-4639-839d-3e7a50e9dbc6)

To specifically view peripheral registers, expand the `Peripherals` tab and select the peripheral you wish to view.

![Peripherals](https://github.com/user-attachments/assets/e317b84d-7f55-4fcd-8b83-6fd121bce1e2)


## Debug Console

You can use the `Debug Console` tab in the `Panel` (which may be in a different location for you, I prefer mine to the right of the window) to view debugger logs.

![DebugConsole](https://github.com/user-attachments/assets/5bd4d27b-81d6-47c1-b137-08cb20f141ae)

## Defmt Output

You can also use the `Terminal` tab in the same `Panel` to view `defmt` output as you would during normal execution of the binary.

![Defmt](https://github.com/user-attachments/assets/3b8e6a06-a572-491b-980d-e58d54deea57)




