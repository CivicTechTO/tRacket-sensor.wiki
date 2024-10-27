# Description

This is the third revision of the noisemeter (now tRacket) PCB. The design is more or less finalized at this point, and has been prepared for larger production and meeting safety and regulation requirements.

## Changelog

* Board dimensions were reduced to a rectangular form factor
* Replaced "Noisemeter" silkscreen with "tRacket" logo and URL
* Optimized BOM to reduce total component count
* Added electrostatic discharge (ESD) protection to the USB port and button
* Verified BOM to be RoHS complaint
* Cleaned up signal and power trace routing
* Boards are to be ordered with ENIG surface finishing


![](https://raw.githubusercontent.com/CivicTechTO/tRacket-sensor/refs/heads/main/hardware/pcb-rev3/media/tracket.jpg)

# Device Preparation

The PCB is simply programmed through its Micro-USB port; follow the repo's [programming instructions](https://github.com/CivicTechTO/tRacket-sensor/blob/main/noisemeter-device/BUILD.md).

The board's UUID will need to be uploaded to tRacket's server for device registration to work.
