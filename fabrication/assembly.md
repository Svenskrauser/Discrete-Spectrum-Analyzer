# Rev. 1.4 charger assembly

U6 is the TP4056 USB-C V107 module. Mount it on the underside of the carrier with the charger's components facing outward and its USB-C connector facing the adjacent board edge. Align the B+ and OUT+ markings and check that the USB-C connector fits over the four non-plated clearance slots.

Solder the module directly to the six 2.50 × 2.50 mm pads. The bottom paste layer has four paste openings per pad. IN+ and IN− serve as mechanical solder pads and are electrically isolated from the other carrier nets.

Before applying power, check continuity from J2.1 to B+, J2.2 to B−, OUT+ to SW1.2, and OUT− to load ground. On a milled board, also check isolation between exposed copper and the underside of the charger module.

If you are reusing a Rev. 1.3 enclosure, check rear clearance and allow for the 2.00 mm USB-C shift along the edge. The USB-C center is at Y = 74.00 mm in the Rev. 1.4 PCB layout.

[Assembled underside](../assets/discrete-spectrum-analyzer-underside.webp) · [Bill of materials](bill-of-materials.csv) · [PCB layout](../hardware/ESP32_32U_E01_2G4M27D.kicad_pcb)
