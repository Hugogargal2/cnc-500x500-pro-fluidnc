# CNC-500x500-PRO (FluidNC)

Fresadora CNC de escritorio de 3 ejes con arquitectura de pórtico móvil (*moving gantry*), diseñada para mecanizar **aluminio, madera, plásticos técnicos y PCBs** con precisión industrial y un área útil de trabajo de **500 × 500 × 110 mm**.

Puedes seguir el registro detallado de desarrollo y horas de diseño en [`JOURNAL.md`](./JOURNAL.md).

---

## Especificaciones Técnicas

| Parámetro | Especificación |
| :--- | :--- |
| **Área útil de mecanizado** | `500 mm (X) × 500 mm (Y) × 110 mm (Z)` |
| **Dimensiones exteriores del chasis** | `680 mm × 680 mm` |
| **Estructura** | Perfilería de aluminio Serie 40 Ranura 8 Tipo I (`40x80L`, `40x40L`, `40x120L`) |
| **Guiado lineal** | Raíles lineales `HGR15` + 12 patines de recirculación `HGH15CA` |
| **Transmisión** | Husillos de bolas `SFU1605` (Ø 16 mm, paso 5 mm) con soportes `BK12`/`BF12` y bloques `DSG16H` |
| **Motorización** | Motores paso a paso `NEMA 23` (`57BYGH76`, 2.0–2.4 Nm) |
| **Cabezal (Spindle)** | Electro-mandrino `1.5 kW` refrigerado por aire (24.000 rpm, pinza `ER11`, cuerpo Ø 65 mm) + VFD |
| **Placas personalizadas** | Aluminio `6061-T6` / `5083` de 10 mm mecanizado CNC |
| **Control y electrónica** | Controladora `ESP32` con firmware **FluidNC**, drivers `DM542` a `48V`, *Auto-Squaring* con sensores inductivos y sonda `Z-Probe` |

---

## Estado del Proyecto

- [x] Definición de arquitectura mecánica y balance dimensional (`X / Y / Z`)
- [x] Modelado de chasis base cerrado y guiado lineal del Eje Y (`HGR15` + `HGH15CA`)
- [x] Diseño de placas laterales del puente con base en "T" integrada y cierre del pórtico (`40x120L`)
- [ ] Montaje de transmisión y carro del Eje X (`SFU1605` + `Placa_Carro_X`)
- [ ] Montaje del Eje Z y soporte del electro-mandrino de `1.5 kW`
- [ ] Transmisión del Eje Y, mesa de sacrificio y verificación final de interferencias
- [ ] Exportación final de archivos `.STEP` / `.DXF` para fabricación y configuración de `FluidNC`
