# Inverted pendulum on Pi Pico

## Build Environment

The Zephyr sample applications are built using the `west` tool and the Zephyr
SDK. Refer to these [instructions][1] if you don't already have a working
Zephyr development environment.

Set up the `west` environment with:

    west init -m https://github.org/randyscott/pico_inverted_pendulum --mr <branch>

Follow this with the command:

    west update

This will result in your current directory being populated with the following
set of directories:

  - `.west`
  - `bootloader`
  - `modules`
  - `nrf`
  - `nrfxlib`
  - `sera_nx040_sample_apps` (this repo)
  - `test`
  - `tools`
  - `zephyr`

## Building the Application

The samples are built using the `west build` command from the
`sera_nx040_sample_apps` directory:

    west build -b <board> -d build <sample>

For example, to build the `low_power_mode` sample for the `sera_nx040_dvk`
board, the command is:

    west build -b sera_nx040_dvk/nrf52833 -d build low_power_mode

The build output will be in the `build` subdirectory.


[1]: https://docs.zephyrproject.org/latest/develop/getting_started/index.html
