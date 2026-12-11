# Nereo FC 1.2 PCB

Flight controller. Revisione 1.2

Firmware: [nereo_FC_firmware](https://github.com/PoliTOcean/nereo_FC_firmware)

[![Interactive BOM](https://img.shields.io/badge/Interactive_BOM-open-1B7F3B)](https://politocean.github.io/nereo_FC1.2_pcb/)

| Top | Bottom |
| --- | --- |
| ![Top](docs/img/Nereo_FC_1-2-top.png) | ![Bottom](docs/img/Nereo_FC_1-2-bottom.png) |

![3D](docs/img/Nereo_FC_1-2-3d.png)

## File di produzione

Gerber, forature e PDF dello schema si scaricano da **Actions → ultima run → pcb-outputs**.

## Struttura

```text
hardware/            progetto KiCad
hardware/lib/local/  simboli, footprint e modelli 3D usati solo da questa scheda
docs/                render e interactive BOM (generati dal bot, non modificare)
```