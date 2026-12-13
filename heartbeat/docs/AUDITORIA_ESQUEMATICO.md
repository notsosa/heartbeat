# Auditoría de Ingeniería del Esquemático — Heartbeat Dual `TLC555` (`Rev v1.1`)

**Proyecto:** [`heartbeat.kicad_pro`](../heartbeat.kicad_pro) (KiCad `10.0.7`, 1 hoja A3, 52 componentes en 21 líneas BOM)  
**Esquemático auditado:** [`heartbeat.kicad_sch`](../heartbeat.kicad_sch) · [`heartbeat-schematic.pdf`](../heartbeat-schematic.pdf)  
**Herramientas ejecutadas:** `kicad-cli sch erc`, `analyze_schematic.py`, `project_quality_gate`, `sch_check_power_flags`, `sch_get_population_status`, `bom_manager.py`, más verificación directa contra **8 datasheets PDF** y archivos `.kicad_mod`.

> [!IMPORTANT]
> **Veredicto Final: APROBADO PARA LAYOUT DE PCB (`Rev v1.1`)**  
> La auditoría detectó y corrigió **1 defecto crítico de huella/componente** en el portapilas `BT1` y **2 mejoras de confiabilidad analógica/protección** antes del layout. El esquemático actualizado `v1.1` cierra con **0 errores ERC, 0 advertencias ERC, 100/100 en puntaje cosmético y 100% de cobertura MPN/LCSC en stock SMT de JLCPCB**.

---

## 1. Hallazgos Detectados y Resueltos (`v1.0` → `v1.1`)

| Severidad | ID | Hallazgo en `v1.0` | Corrección Aplicada en `v1.1` | Estado |
|---|---|---|---|---|
| **CRITICAL** | `AUD-01` | **Incompatibilidad física y eléctrica en `BT1`**: el socket plástico `XDCR-2032-603` (`32 mm` entre extremos, `pad 1 = +`, `pad 2 = -` con pines guía Ø1.3 mm) estaba asignado a `BatteryHolder_LINX_BAT-HLD-012-SMT` (celda de **12 mm** donde ambos pads exteriores son `pad 1 (+)`). | Se migró `BT1` al retenedor SMD compacto **`MYOUNG MY-2032-16` (`C2902340`, altura 3.75 mm)** sobre `Battery:BatteryHolder_Keystone_3002_1x2032` (`pad 1` alas `+` y `pad 2` centro `-` plano sin pasta) + huella dedicada en [`BatteryHolder_MYOUNG_MY-2032-16.kicad_mod`](../footprints/Heartbeat.pretty/BatteryHolder_MYOUNG_MY-2032-16.kicad_mod). | **RESUELTO** |
| **WARNING** | `AUD-02` | **Sin protección contra batería invertida**: insertar la `CR2032` al revés aplicaría `-3.0 V` directo a `U1`/`U2` (`TLC555CDR` soporta máx. `-0.3 V`). | Se añadió el P-MOSFET ideal **`Q3` (`AO3401A`, `C347476`, SOT-23)** tras `SW1`: caída de apenas **~1.7 mV** a 21 mA, `0 µA` de consumo estático y corte total ante polaridad inversa. | **RESUELTO** |
| **WARNING** | `AUD-03` | **Caída interna en `U2.OUT` a batería baja (`< 2.4 V`)**: con `R11 = 3.3 kΩ`, la base de `Q2` exigía ~0.66 mA desde `U2.OUT` ($R_{OH} \approx 220\text{–}270\text{ }\Omega$), restando ~145 mV al nodo de carga de `C2`. | Se subió `R11` a **`6.8 kΩ` (`C23212`, Basic)**: mantiene saturación profunda en `S8050 J3Y` ($h_{FE} = 200\text{–}350$, $V_{CE(sat)} < 40\text{ mV}$) y reduce a la mitad la caída en `U2.OUT`, extendiendo operación limpia hasta ~2.15 V. | **RESUELTO** |

---

## 2. Verificación Pin-a-Pin: Símbolo ↔ Datasheet PDF ↔ Huella `.kicad_mod`

| Ref | Componente / MPN | Símbolo KiCad | Huella Asignada | Datasheet PDF | Estado |
|---|---|---|---|---|---|
| `BT1` | `MY-2032-16` (`C2902340`) | `Device:Battery_Cell` (`1=+`, `2=-`) | `Battery:BatteryHolder_Keystone_3002_1x2032` | [`MY-2032-16.pdf`](../datasheets/MY-2032-16.pdf) p. 1 | **Verified** |
| `SW1` | `MSK12C02` (`C431540`) | `Switch:SW_SPDT` (`1=A`, `2=Com`, `3=C`) | `Button_Switch_SMD:SW_SPDT_Shouhan_MSK12C02` | [`MSK12C02.pdf`](../datasheets/MSK12C02.pdf) p. 1 | **Verified** |
| `Q3` | `AO3401A` (`C347476`) | `Transistor_FET:AO3401A` (`1=G`, `2=S`, `3=D`) | `Package_TO_SOT_SMD:SOT-23` | [`AO3401A.pdf`](../datasheets/AO3401A.pdf) §3 p. 1 | **Verified** |
| `U1, U2` | `TLC555CDR` (`C6986`) | `Timer:TLC555xD` (`1..8` estándar) | `Package_SO:SOIC-8_3.9x4.9mm_P1.27mm` | [`TLC555CDR.pdf`](../datasheets/TLC555CDR.pdf) §5 p. 4, p. 38 | **Verified** |
| `RV1` | `TC33X-2-104E` (`C719186`) | `Device:R_Potentiometer_Trim` (`1, 2, 3`) | `Potentiometer_SMD:Potentiometer_Bourns_TC33X_Vertical` | [`TC33X-2-104E.pdf`](../datasheets/TC33X-2-104E.pdf) p. 1 | **Verified** |
| `Q1, Q2` | `S8050 J3Y` (`C2146`) | `Transistor_BJT:Q_NPN_BEC` (`1=B`, `2=E`, `3=C`) | `Package_TO_SOT_SMD:SOT-23` | [`S8050_J3Y.pdf`](../datasheets/S8050_J3Y.pdf) p. 1, p. 3 | **Verified** |
| `D1` | `BAV99,215` (`C2500`) | `Diode:BAV99` (`1=A1`, `2=K2`, `3=K1/A2`) | `Package_TO_SOT_SMD:SOT-23` | [`BAV99.pdf`](../datasheets/BAV99.pdf) Table 2 p. 2 | **Verified** |
| `D2..D13` | `XL-3216SURC-FB` (`C3646938`) | `Device:LED` (`1=K`, `2=A`) | `LED_SMD:LED_1206_3216Metric_ReverseMount_Hole1.8x2.4mm` | [`XL-3216SURC-FB.pdf`](../datasheets/XL-3216SURC-FB.pdf) p. 7 | **Verified** |

---

## 3. Nota DFM para la Fase de Layout PCB

- En `LED_1206_3216Metric_ReverseMount_Hole1.8x2.4mm`, la perforación oval NPTH (`1.8 × 2.4 mm`) queda a `0.175 mm` del borde interior de los pads (`±1.075 mm`). Durante el layout de la PCB se abrirá la separación interior de pads a `2.0 mm` (`±1.50..1.65 mm`, conforme a la cota recomendada en [`XL-3216SURC-FB.pdf`](../datasheets/XL-3216SURC-FB.pdf) p. 7) para asegurar `≥ 0.25 mm` de margen NPTH-a-cobre en JLCPCB.
