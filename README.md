# NFC Business Card PCB

## English

An NFC business card designed in KiCad. When tapped with a compatible phone, its NT3H2111 NFC chip shares a link stored on the chip, with no battery required. The card uses a 25 × 48 mm spiral antenna made from copper traces around the board edge to maximize the coil area and reading range. A via routes the inner end of the antenna to the chip on the opposite copper layer, while the chip, capacitor, resistor, and LED sit in the center to keep the antenna area clear. The rectangular outline and the maker's name on the silkscreen make the PCB a personal business card.

### Bill of materials and manufacturing cost

The JLCPCB board order is **$25 USD for 5 boards**. The order with shipping is **$60 USD total** (shipping included). These amounts cover the bare PCBs; electronic components are purchased and soldered separately. See the exported BOM at [`production/bom.csv`](production/bom.csv) and the manufacturing Gerbers and drill files in [`production/JLCPCB-Gerbers/`](production/JLCPCB-Gerbers/).

| Reference | Component | Quantity |
|---|---|---:|
| U1 | NT3H2111W0FHKH NFC chip | 1 |
| AE1 | 25 × 48 mm NFC antenna (PCB copper traces) | 1 |
| C1 | 220 nF capacitor | 1 |
| R1 | 47 Ω resistor | 1 |
| D1 | LED | 1 |

### Screenshots

**Schematic**

![Schematic](imagenes/esquema.png)

**PCB**

![PCB](imagenes/pcb.png)

**3D view**

![3D view](imagenes/3d.png)

---

## Español

Tarjeta de presentación NFC diseñada en KiCad. Al acercarla a un teléfono compatible, el chip NFC NT3H2111 comparte un enlace guardado en él, sin necesitar batería. La tarjeta usa una antena en espiral de 25 × 48 mm formada por pistas de cobre alrededor del borde para maximizar el área de la bobina y el alcance de lectura. Una vía lleva el extremo interior de la antena al chip por la otra capa de cobre, mientras que el chip, el condensador, la resistencia y el LED están en el centro para dejar libre el área de la antena. El contorno rectangular y el nombre del creador en la serigrafía convierten la PCB en una tarjeta personal.

### Lista de materiales y costo de fabricación

El pedido de placas a JLCPCB cuesta **25 USD por 5 placas**. El pedido con envío cuesta **60 USD en total** (envío incluido). Estos valores cubren las PCB sin componentes; los componentes electrónicos se compran y sueldan por separado. Consulta el BOM exportado en [`production/bom.csv`](production/bom.csv) y los Gerbers y archivos de taladro en [`production/JLCPCB-Gerbers/`](production/JLCPCB-Gerbers/).

| Referencia | Componente | Cantidad |
|---|---|---:|
| U1 | Chip NFC NT3H2111W0FHKH | 1 |
| AE1 | Antena NFC de 25 × 48 mm (pistas en la PCB) | 1 |
| C1 | Condensador de 220 nF | 1 |
| R1 | Resistencia de 47 Ω | 1 |
| D1 | LED | 1 |

### Capturas

**Esquema**

![Esquema](imagenes/esquema.png)

**PCB**

![PCB](imagenes/pcb.png)

**Vista 3D**

![Vista 3D](imagenes/3d.png)
