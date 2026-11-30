# Discrete Spectrum Analyzer

<p align="center">
  <img src="assets/discrete-spectrum-analyzer-cover.webp" width="100%" alt="Discrete Spectrum Analyzer revision 1.3. KiCad render of the electronics with an ESP32 and four Ebyte radio modules.">
</p>

<p align="center">
  <a href="#hardware">Hardware</a> ·
  <a href="#open-the-project">Open the project</a> ·
  <a href="#board-step">Board STEP</a> · <a href="LICENSE">AGPLv3</a>
</p>

The **Discrete Spectrum Analyzer** is an electronics project built around an ESP32-WROOM-32U DevKit and four socketed Ebyte E01-2G4M27D radio modules. Revision 1.3 includes the carrier board and schematic. Firmware and antennas are separate from the electronics in this repository. The radios support received-power detection by channel, which firmware can use to scan 2.4 GHz activity.

> **Rev. 1.3 · Electronics design.** KiCad reports no ERC findings and no unconnected PCB items. Its DRC reports ten footprint library warnings and thirteen PCB-to-schematic field warnings. The current Gerber exports differ from the earlier fabrication package, so these design files are provided for review.

## 3D views

<p align="center">
  <a href="assets/discrete-spectrum-analyzer-top.webp"><img src="assets/discrete-spectrum-analyzer-top.webp" width="48%" alt="Top view of the ESP32, four Ebyte RF modules, and carrier PCB."></a>
  <a href="assets/discrete-spectrum-analyzer-bottom.webp"><img src="assets/discrete-spectrum-analyzer-bottom.webp" width="48%" alt="Bottom copper routing (B.Cu), with the solder mask hidden to show traces, pads, and copper pours."></a>
</p>

<details>
<summary>See the board in motion</summary>

<p align="center">
  <img src="assets/discrete-spectrum-analyzer-orbit.gif" width="95%" alt="Animation from native KiCad renders showing the assembled board from several angles.">
</p>

</details>

## Hardware

| Feature | Rev. 1.3 |
| --- | --- |
| Controller | ESP32-WROOM-32U DevKit, 38 pins |
| RF band | 2.4 GHz |
| Radio modules | Quad nRF24L01+, using four socketed Ebyte E01-2G4M27D modules with SMA connectors |
| Carrier | 81.50 × 88.75 mm, with copper routing on the bottom side and nine through-hole jumpers on top |
| Power | 5 V input to the ESP32 DevKit from an external boost converter |

## Open the project

- Open [the Protoflow project](hardware/ESP32_32U_E01_2G4M27D.protoflow).
- To inspect it in KiCad, open [the project file](hardware/ESP32_32U_E01_2G4M27D.kicad_pro), [the schematic](hardware/ESP32_32U_E01_2G4M27D.kicad_sch), or [the PCB](hardware/ESP32_32U_E01_2G4M27D.kicad_pcb). The populated 3D view uses external component models. The rendered views above show them installed.

## Board STEP

[Download the bare PCB STEP](mechanical/discrete-spectrum-analyzer-r1.3-board.step). It contains the board outline and hole geometry. The exported substrate measures 81.50 × 88.75 × 1.51 mm. The nominal finished PCB thickness is 1.60 mm.

## License

The electronics design is licensed under the [GNU Affero General Public License v3.0](LICENSE). See [NOTICE](NOTICE.txt).
