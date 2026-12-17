NFC-business-card-PCB

🇬🇧 English | 🇪🇸 Español

English

An NFC business card made as a PCB in KiCad: when you tap it on a phone, it sends them a link. Advent Day 3 project.

Description

This card uses the NT3H2111W0FHKH NFC chip connected to a 25x48 mm spiral antenna, drawn with copper traces around the edge of the board. When a phone touches it, the phone powers the chip and reads the link stored in it, with no battery needed.

Design decisions:

Spiral antenna around the edge: I ran it around the whole board to make the most of the space and get the largest possible coil area, which improves read range.
Via for the inner end of the antenna: the inner end of the spiral had to reach the chip without crossing the other traces, so I used a via to switch to the other copper layer and avoid a short circuit.
Components in the center: I grouped the chip, capacitor, resistor and LED in the middle to keep the antenna area free.
Outline and silkscreen: I used a rectangular outline that wraps around the antenna and added my name in silkscreen to make it a personal business card.
Bill of materials (BOM)

Cost of ordering the boards from JLCPCB: $25.00 USD for 5 units (green, 1.6 mm, OSP finish), shipping not included.

Reference	Component	Quantity
U1	NT3H2111W0FHKH (NFC chip)	1
AE1	NFC antenna 25x48 mm (traces on the PCB)	1
C1	220n capacitor	1
R1	47 resistor	1
D1	LED	1

The components are soldered separately and are not included in the board order. The full file is in production/bom.csv.

Screenshots
Schematic

Schematic

PCB

PCB

3D view

3D view

Español

Tarjeta de presentación NFC hecha como PCB en KiCad: al acercarla a un teléfono, le envía un enlace. Proyecto del Día 3 de Adviento.

Descripción

Esta tarjeta usa el chip NFC NT3H2111W0FHKH conectado a una antena en espiral de 25x48 mm, dibujada con pistas de cobre en el borde de la placa. Al tocarla con un teléfono, este alimenta el chip y lee el enlace guardado en él, sin necesidad de batería.

Decisiones de diseño:

Antena en espiral por el borde: la puse rodeando toda la placa para aprovechar el espacio y tener la mayor superficie de bobina posible, lo que mejora el alcance de lectura.
Vía para el extremo interior de la antena: el extremo interior de la espiral tenía que llegar al chip sin cruzar las demás pistas, así que usé una vía para pasar a la otra capa de cobre y evitar un cortocircuito.
Componentes en el centro: agrupé el chip, el condensador, la resistencia y el LED en el centro para dejar libre el área de la antena.
Contorno y serigrafía: usé un contorno rectangular que envuelve la antena y puse mi nombre en serigrafía para que sea una tarjeta de presentación personal.
Lista de materiales (BOM)

Costo de pedir las placas a JLCPCB: $25.00 USD por 5 unidades (verde, 1.6 mm, acabado OSP), sin envío.

Referencia	Componente	Cantidad
U1	NT3H2111W0FHKH (chip NFC)	1
AE1	Antena NFC 25x48 mm (pistas en la PCB)	1
C1	Condensador 220n	1
R1	Resistencia 47	1
D1	LED	1

Los componentes se sueldan aparte, no van incluidos en el pedido de placas. El archivo completo está en production/bom.csv.

![alt text](3d.png) ![alt text](esquema.png) ![alt text](pcb.png)
