# NFC-business-card-PCB

Tarjeta de presentación NFC hecha como PCB en KiCad: al acercarla a un teléfono, le envía un enlace. Proyecto del Día 3 de Adviento.

## Descripción

Esta tarjeta usa el chip NFC NT3H2111W0FHKH conectado a una antena en espiral de 25x48 mm, dibujada con pistas de cobre en el borde de la placa. Al tocarla con un teléfono, este alimenta el chip y lee el enlace guardado en él, sin necesidad de batería.

Decisiones de diseño:

- **Antena en espiral por el borde:** la puse rodeando toda la placa para aprovechar el espacio y tener la mayor superficie de bobina posible, lo que mejora el alcance de lectura.
- **Vía para el extremo interior de la antena:** el extremo interior de la espiral tenía que llegar al chip sin cruzar las demás pistas, así que usé una vía para pasar a la otra capa de cobre y evitar un cortocircuito.
- **Componentes en el centro:** agrupé el chip, el condensador, la resistencia y el LED en el centro para dejar libre el área de la antena.
- **Contorno y serigrafía:** usé un contorno rectangular que envuelve la antena y puse mi nombre en serigrafía para que sea una tarjeta de presentación personal.

## Lista de materiales (BOM)

Costo de pedir las placas a JLCPCB: **$2.00 USD por 5 unidades** (verde, 1.6 mm, acabado OSP), sin envío.

| Referencia | Componente | Cantidad |
|---|---|---|
| U1 | NT3H2111W0FHKH (chip NFC) | 1 |
| AE1 | Antena NFC 25x48 mm (pistas en la PCB) | 1 |
| C1 | Condensador 220n | 1 |
| R1 | Resistencia 47 | 1 |
| D1 | LED | 1 |

Los componentes se sueldan aparte, no van incluidos en el pedido de placas. El archivo completo está en [`production/bom.csv`](production/bom.csv).

## Capturas

### Esquema

![Esquema](imagenes/esquema.png)

### PCB

![PCB](imagenes/pcb.png)

### Vista 3D

![Vista 3D](imagenes/3d.png)

