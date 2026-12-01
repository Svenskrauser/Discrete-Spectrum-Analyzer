# Rev. 1.4.1 enclosure fit

The [populated STEP](https://raw.githubusercontent.com/Svenskrauser/Discrete-Spectrum-Analyzer/v1.4.1/mechanical/discrete-spectrum-analyzer-r1.4.1-assembly.step) contains the Rev. 1.4 carrier and 21 placed component references. The modeled envelope is **83.53 × 95.80 × 21.79 mm**, from Z = −4.325 mm at the charger to Z = 17.460 mm. Allow additional space for the external boost converter, battery, antennas, cables, and plugs.

The STEP uses millimeters and the PCB design origin. The carrier outline spans X = 27.00 to 108.50 and Y = −93.75 to −5.00. The bottom of the carrier is at Z = 0. The front-side mounting datum is Z = 1.595. STEP Y is the negative of PCB layout Y.

| Interface | Modeled position | Enclosure allowance |
| --- | --- | --- |
| Four SMA jacks (U2–U5) | X = 39.25, 58.75, 78.25, 97.75. Axis Z = 14.135. Tips at Y = +2.05, facing +Y. | 19.50 mm pitch. Tips extend 7.05 mm past the carrier. Allow clearance for the mating plug and its coupling nut. |
| Programming Micro-B (U1) | Opening center Y = −71.00, Z = 15.410. Front face at X = 27.10, facing −X. | The opening sits 0.10 mm inboard. Confirm the DevKit variant, the seated socket height, and the plug's insertion depth before cutting the enclosure. |
| Charging USB-C (U6) | Opening center Y = −74.00, Z = −3.005. Front face at X = 109.40, facing +X. | Shell envelope 8.42 × 2.64 mm. The shell extends 0.90 mm past the carrier. Provide space for the overmold and cable. |
| Slide switch (SW1) | Actuator tip at X = 110.531 with the SK12D07VG3 reference. Nominal travel 2.00 mm along Y. | Confirm the actuator shape and both travel limits on the installed switch. The reference and the specified 4 A switch share a footprint. |
| Battery JST XH (J2) | Top entry (+Z). Hole centers X = 93.40 and 95.90, Y = −84.9745. Mated height about Z = 11.395. | Allow space above the mating housing for the wire bend. |
| Mounting holes (H1–H4) | X/Y = (33.75, −18.75), (103.85, −19.10), (31.60, −89.10), (103.85, −89.10). | Four Ø3.20 mm holes. Use the individual centers for the standoffs. |

## Model sources and tolerances

- **Ebyte radios.** The E01-2G4M27D drawing sets the radio board outline. The SMA is modeled using a COAX Connectors 30-462-D3-1.1 reference with an explicit helical thread. The exact production jack and its internal contact geometry remain uncertain. Confirm the actual connector protrusion and axis height, including the socket stack. [Ebyte model notes in Portuguese](ebyte-sources.pt.md)
- **ESP32 DevKit.** Espressif's DevKitC V4 drawing locates the PCB and headers. The configured 38-pin clone uses a Micro-B connector modeled against a compatible KDRR drawing. The USB opening, connector seating, and other part placements may vary by lot. [DevKit model notes in Portuguese](devkit-sources.pt.md)
- **Capacitors.** The Panasonic ECA1CM100 uses a nominal Ø5 × 11 mm body and 2 mm lead pitch. Allow up to 12 mm of body height plus any assembly stand-off. [Capacitor model notes in Portuguese](capacitor-sources.pt.md)
- **Connectors and switch.** The top-side socket stack models an 8.50 mm female body and a fully seated 2.54 mm male insulator. Check the installed headers, slide switch and actual mating plugs for enclosure clearances. [JST XH series](https://www.jst-mfg.com/product/index.php?lang=2&series=277) · [Shou Han SK12D07VG3 drawing](https://datasheet.lcsc.com/datasheet/pdf/a6c7058a1128e5bef978d377dd232af8.pdf?productCode=C431547#page=4)

## Export and inspection

The STEP includes the full assembly transform of each component. The [placement data](assembly-placements.json) records these coordinates and the per-component bounds. The [interference report](assembly-interferences.json) records the volumetric check on the nominal assembly. The test covers the installed static geometry. Connector movement, contact elasticity, cable overmolds, and assembly tolerances still require room in the enclosure.

For a fresh assembly export from KiCad, open the project and enable **Substitute models** in the STEP export dialog. The WRL files are used for the aligned render previews and the corresponding STEP files for the mechanical export.

Assembly STEP SHA-256 is `9d5ff9fb7c7bbdaddd893e164a62c9ad463a1f5dc97aadba80847d416bdbc079`.
