# Discrete Spectrum Analyzer

<p align="center">
  <img src="assets/discrete-spectrum-analyzer-cover.webp" width="100%" alt="Discrete Spectrum Analyzer revision 1.4. KiCad render of the ESP32 and four Ebyte radio modules on the green carrier board.">
</p>

<p align="center">
  <a href="#hardware">Hardware</a> ·
  <a href="#open-the-project">Open the project</a> ·
  <a href="#fabrication">Fabrication</a> ·
  <a href="#board-step">Board STEP</a> ·
  <a href="LICENSE">AGPLv3</a>
</p>

The **Discrete Spectrum Analyzer** is an electronics project built around an ESP32-WROOM-32U DevKit and four socketed Ebyte E01-2G4M27D radio modules. The radios support received-power detection by channel, which firmware can use to scan 2.4 GHz activity. Firmware and antennas are separate from the electronics in this repository.

**Rev. 1.4** moves the TP4056 V107 charger to the underside of the carrier. The module solders directly to six pads, with four clearance slots under its USB-C connector. The connector is offset by 2 mm along the board edge relative to Rev. 1.3.

## 3D views

<p align="center">
  <a href="assets/discrete-spectrum-analyzer-top.webp"><img src="assets/discrete-spectrum-analyzer-top.webp" width="48%" alt="Top view of the ESP32, four Ebyte RF modules, and carrier PCB."></a>
  <a href="assets/discrete-spectrum-analyzer-bottom.webp"><img src="assets/discrete-spectrum-analyzer-bottom.webp" width="48%" alt="Bottom copper routing (B.Cu) with the solder mask and component models hidden to show traces, pads, and pours."></a>
</p>

<details>
<summary>See the underside and the board in motion</summary>

<p align="center">
  <a href="assets/discrete-spectrum-analyzer-underside.webp"><img src="assets/discrete-spectrum-analyzer-underside.webp" width="48%" alt="Assembled underside showing the blue TP4056 charger module and its edge-facing USB-C connector."></a>
</p>

<p align="center">
  <img src="assets/discrete-spectrum-analyzer-orbit.gif" width="95%" alt="Animation from native KiCad renders showing the assembled board from several angles.">
</p>

</details>

## Hardware

| Feature | Rev. 1.4 |
| --- | --- |
| Controller | ESP32-WROOM-32U DevKit, 38 pins |
| RF band | 2.4 GHz |
| Radio modules | Quad nRF24L01+, using four socketed Ebyte E01-2G4M27D modules with SMA connectors |
| Carrier | 81.50 × 88.75 mm, 1.60 mm nominal thickness, B.Cu routing, nine top-side through-hole jumpers, and zero vias |
| Charging | TP4056 USB-C V107 module on six bottom-side SMD pads |
| DevKit power | 5 V from an external boost converter |

## Open the project

- Open [the Protoflow project](hardware/ESP32_32U_E01_2G4M27D.protoflow).
- In KiCad, open [the project file](hardware/ESP32_32U_E01_2G4M27D.kicad_pro), [the schematic](hardware/ESP32_32U_E01_2G4M27D.kicad_sch), or [the PCB](hardware/ESP32_32U_E01_2G4M27D.kicad_pcb). The populated 3D view requires external component models. The renders show those models installed.

## Fabrication

- [Gerbers and Excellon drill files](fabrication/discrete-spectrum-analyzer-r1.4-gerbers.zip)
- [Charger assembly notes](fabrication/assembly.md)
- [Bill of materials in Portuguese](fabrication/bill-of-materials.csv)

KiCad reports zero ERC findings, zero DRC errors and zero unconnected items. The remaining warnings cover ten footprint library mismatches, one silkscreen overlap, and thirteen PCB-to-schematic field mismatches. The Rev. 1.4 Gerber and drill geometry matches the package supplied with this revision.

## Board STEP

[Download the Rev. 1.4 bare PCB STEP](mechanical/discrete-spectrum-analyzer-r1.4-board.step) for enclosure design. It includes the board outline, drill geometry, and the four USB-C clearance slots.

## License

The electronics design is licensed under the [GNU Affero General Public License v3.0](LICENSE). See [NOTICE](NOTICE.txt).
