# FT3683Touch

Windows ARM64 KMDF driver for the FocalTech FT3683G touchscreen over SPI on
the Redmi Note 13 Pro 5G. It expects the `ACPI\FTTS3683` device exposed by
[UEFI-Garnet](https://github.com/GarnetWoA/UEFI-Garnet).

Use the [GarnetWoA driver kit](https://github.com/GarnetWoA/GarnetWoA/blob/main/docs/DRIVER_KIT.md)
for installation with [GarnetPower](https://github.com/GarnetWoA/GarnetPower).
To build separately, prepare [GarnetKit](https://github.com/GarnetWoA/GarnetKit)
beside this checkout and run `sh build.sh` on Linux. The default output is
`Ft3683Touch-unsigned.sys`. See [INSTALL.md](INSTALL.md) for signing and tests.

The driver and project modifications use the [MIT license](LICENSE).
Preserve the original authors' notices listed in [NOTICE.md](NOTICE.md).
Project modifications copyright © 2026 Scarpy19.
