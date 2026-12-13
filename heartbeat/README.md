# Heartbeat — Dual `TLC555` CMOS (`Rev v1.1`)

Circuito portátil analógico de latido realista (*"lub-dub ... pausa ... lub-dub"*) alimentado por una celda tipo moneda **CR2032 (3.0 V)** y diseñado en **KiCad 10.0** para ensamblaje económico de **1 sola cara (PCBA)** en JLCPCB.

![Esquemático Heartbeat Dual TLC555](svg/heartbeat.svg)

## Características Principales

- **100% Analógico con Doble `TLC555CDR` (Texas Instruments LinCMOS)**: Operación garantizada desde `3.1 V` hasta `2.15 V` con consumo estático ultrabajo (~160 µA entre ambos timers).
- **Control Simultáneo de Ritmo (57 a 146 LPM) con un solo Potenciómetro**: Un potenciómetro SMD Bourns `TC33X-2-104E` (`100 kΩ`) modula de forma ratiométrica los pines `CONT` de ambos 555 a la vez, escalando la pausa diastólica y el ancho de pulso sin perder el doble golpe *"lub-dub"*.
- **12× LEDs Rojos *Reverse-Mount* (`XL-3216SURC-FB`)**: Todos los componentes SMD se montan en la cara trasera (`B.Cu`) brillando a través de la placa hacia un frente artístico libre de componentes expuestos.
- **Protección Ideal contra Polaridad Inversa (`AO3401A`) + Reservorio de Pulsos (`2× 47 µF`)**: Caída en conducción de apenas `~1.7 mV` y banco capacitivo para absorber los pulsos de `~21 mA` sin colapsar el voltaje de la pila `CR2032`.

## Desempeño Calculado

| Posición `RV1` | Ritmo (LPM) | Pulso 1 (*Lub*) | Pausa interna | Pulso 2 (*Dub*) | Ciclo útil LED | Autonomía continua (`CR2032`) |
|---|---:|---:|---:|---:|---:|---:|
| **0% (CCW)** | 57.4 LPM | ~60 ms | 104 ms | ~41 ms | ~10% | ~75 h |
| **50% (Medio)** | 90.5 LPM | ~53 ms | 104 ms | ~35 ms | ~14% | ~58 h |
| **100% (CW)** | 145.8 LPM | ~45 ms | 104 ms | ~30 ms | ~19% | ~45 h |

## Estructura de la Carpeta

- [`heartbeat.kicad_pro`](heartbeat.kicad_pro) / [`heartbeat.kicad_sch`](heartbeat.kicad_sch): Proyecto y esquemático nativo en KiCad 10 (`ERC = 0 violaciones`).
- [`heartbeat-schematic.pdf`](heartbeat-schematic.pdf) y [`svg/heartbeat.svg`](svg/heartbeat.svg): Exportaciones vectoriales del esquemático.
- [`bom/jlcpcb_bom.csv`](bom/jlcpcb_bom.csv) y [`bom/bom.csv`](bom/bom.csv): Lista de materiales de 21 líneas (15 *JLCPCB Basic* + 6 *Extended*, 100% con códigos `LCSC Cxxxxx`).
- [`datasheets/`](datasheets/): Hojas de datos oficiales PDF de los componentes activos, electromecánicos y optoelectrónicos.
- [`footprints/Heartbeat.pretty/`](footprints/Heartbeat.pretty/): Huella dedicada de referencia para el retenedor SMD `MYOUNG MY-2032-16`.
- [`docs/AUDITORIA_ESQUEMATICO.md`](docs/AUDITORIA_ESQUEMATICO.md): Informe completo de auditoría pre-layout pin a pin.
