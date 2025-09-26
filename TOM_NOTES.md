These are mostly notes for how to setup planck rev 4 with via compatibility and backlighting

* Don't bother trying to build the qmk firmware. it takes forever and it's a pain. Instead, use the docker image to build the firmware and then install/(flash) by qmk_toolkit

* VIA WEBSITE: https://www.usevia.app/

* The keyboard needs to be flashed with via-compatible firmware if you want to use via. via supplies rev4 compatible firmware, but it doesn't have the backlight turned on for the planck rev 4. 
* This repository has the keymap I used to compile the firmware. Put it in `keyboards/planck/keymaps/via' from the root of the qmk repo (https://github.com/qmk/qmk_firmware)
* compile through docker with `SKIP_FLASHING_SUPPORT=1 util/docker_build.sh planck/rev4:via`
* use gui qmk_toolbox to install.
If all goes well, backlight should default to being controllable on button in lower left corner.

After the firmware is flashed, you should be able to just hop to via and configure everything else. A saved version of the via keymap is saved here too







