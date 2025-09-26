# My notes for Planck Rev4 Keyboard Configuration with VIA and Backlighting

## Overview

This repository contains the necessary configuration files to build and flash custom QMK firmware for a Planck Rev4 keyboard. The primary here is to enable VIA compatibility while ensuring that the keyboard's backlighting is functional, as the default VIA-compatible firmware for this revision does not enable backlighting.

This guide provides a step-by-step process for setting up your development environment, compiling the firmware, and flashing it to your keyboard. It is intended to be a comprehensive resource for other users and for future reference.

## Prerequisites


* Clone the [QMK Firmware repository](https://github.com/qmk/qmk_firmware)
*   [Docker](https://www.docker.com/get-started) installed and running. This is the recommended method for building the firmware without setting up a complex local toolchain. 
*   You won't be able to flash with docker. The [QMK Toolbox](https://github.com/qmk/qmk_toolbox/releases) graphical user interface is used for this and needs to be installed.

## Setup and Installation

### 1. Clone the QMK Firmware Repository

If you haven't already, clone the official QMK firmware repository to your local machine.

```bash
git clone https://github.com/qmk/qmk_firmware.git
```

Navigate into the repository. For the rest of this guide, this directory will be referred to as `<qmk_firmware_root>`.

```bash
cd qmk_firmware
```

### 2. Copy Keymap Files

This repository contains a custom `via` keymap that enables backlighting. You need to copy the `keyboards/planck/keymaps/via` directory from this project into the corresponding spot in your cloned QMK firmware repository.

SIDENOTE: the reason i'm not just forking qmk for this is because the QMK repo is huge and I'm just as likely to lose these notes in it. 

### 3. Build the Firmware with Docker

Building the firmware with Docker is the most straightforward method. From the root of your `<qmk_firmware_root>` directory, run the following command:

```bash
SKIP_FLASHING_SUPPORT=1 util/docker_build.sh planck/rev4:via`
```
The SKIP_FLASHING_SUPPORT part is crucial because it skips checking for `docker-machine`, which is likely not running if you are using something else like rancher-desktop or podman...

This command tells the QMK build environment to compile the firmware for the `planck/rev4` keyboard using the `via` keymap. The compiled firmware file (e.g., `planck_rev4_via.hex`) will be placed in the `<qmk_firmware_root>` directory upon completion.

### 4. Flash the Firmware with QMK Toolbox

With the firmware compiled, the next step is to flash it to your keyboard.

1.  Open the QMK Toolbox application.
2.  Put your Planck keyboard into DFU (bootloader) mode. You can do this by pressing the reset button on the bottom of the keyboard's PCB.
3.  In QMK Toolbox, click the "Open" button and select the firmware file you just built (e.g., `planck_rev4_via.hex`).
4.  Click the "Flash" button to write the firmware to the keyboard.

Once the flashing process is complete, the keyboard will restart with the new firmware.
-- check to make sure that backlight works -- it should be the lower-left corner button.


## Configuration with VIA

After flashing, your keyboard is ready to be configured using VIA.

1.  Navigate to the [VIA web app](https://www.usevia.app/).
2.  The website should automatically detect your VIA-compatible keyboard.
3.  You can now configure your keymap, macros, and lighting settings directly in the graphical interface.

make sure not to open multiple tabs of via at once and to close tab when done -- it's not unsafe per se, but you might fat-finger and accidently remap some keys ;(


## Saved VIA Keymap

This repository includes a `VIA_KEYMAP.json` file. I'll probably post updates to this from time to time. Crucial to note that the command to toggle the backlight in the via keymap is `CUSTOM(65)`


