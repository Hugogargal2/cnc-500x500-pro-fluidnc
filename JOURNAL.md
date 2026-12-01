---
title: "CNC-500x500"
github: "https://github.com/Hugogargal2/cnc-500x500-pro-fluidnc"
description: "Una fresadora CNC de escritorio de 500x500 mm diseñada desde cero en aluminio mecanizado, sin piezas impresas en 3D, para lograr la rigidez necesaria al cortar madera, plásticos, aluminio y fabricar mis propias placas PCB. Incluye una controladora propia con ESP32 (FluidNC) y sensores automáticos de posición y altura para calibrar la herramienta con precisión y agilizar la creación de futuros proyectos de hardware."
created_at: "2026-11-30"
total_time: "13h 30m"
---

# November 30, 2026: Configuración inicial y comienzo del diseño CAD

• **Configuración del proyecto**: Creación del repositorio en GitHub y estructuración de la documentación técnica.

• **Arquitectura y BOM inicial**: Definición de las especificaciones de la fresadora CNC de escritorio con un área útil de trabajo de 500x500x110 mm, seleccionando guiado lineal HGR15, husillos de bolas SFU1605, motores NEMA 23 y electro-mandrino de 1.5 kW.

• **Primeros bocetos CAD en Onshape**: Modelado inicial de la estructura base, el puente y las primeras versiones de las placas estructurales de aluminio para validar dimensiones generales y proporciones antes de pasar a componentes comerciales exactos.

![](https://fabricate.hackclub-assets.com/ada16a3e77bc7f21c62defdc083154220f13c69fe188e982912f835b323474fe/image-png/Captura%20de%20pantalla%202026-11-30%20230716.png)
![](https://fabricate.hackclub-assets.com/b8ddab40a3efb27a308774170eff23f55e9dd44280d73b514fde2d54ff109b40/image-png/Captura%20de%20pantalla%202026-11-30%20233629.png)
![](https://fabricate.hackclub-assets.com/a0915aebfbdba9c3c43fb91d64f845b88a6c6e17d1cdf82af98acafe8a6ea2af/image-png/Captura%20de%20pantalla%202026-11-30%20233635.png)
![](https://fabricate.hackclub-assets.com/9c0dfbbd2c33e6ec5673d2e248fba77b97ff5666dff6134783d1c4666fbce815/image-png/Captura%20de%20pantalla%202026-11-30%20233639.png)
![](https://fabricate.hackclub-assets.com/70e33b7fc67f885c8c83259079a450194cb7a61298a412e5145efe3544e20dbb/image-png/Captura%20de%20pantalla%202026-11-30%20233643.png)
![](https://fabricate.hackclub-assets.com/506c333cad1484a11c7beaaa0f10a5d7c4f8df9295bfcbf3797f8665b2b26da2/image-png/Captura%20de%20pantalla%202026-11-30%20225910.png)

**Total time spent: 4h**

# December 1, 2026: Primer intento de diseño (Fallido)

En este primer prototipo modelé la estructura base completa desde cero para dimensionar el área de trabajo de 500x500 mm, pero detecté varios problemas clave de fabricabilidad y ensamblaje:

• **Falta de compatibilidad comercial**: Al dibujar los perfiles estructurales como bloques macizos genéricos sin ranuras ni cotas estándar, las uniones y taladros no coincidían con herrajes reales y obligarían a mecanizar piezas a mano.

• **Poca flexibilidad paramétrica**: Un fallo en una cota obligaba a rehacer el conjunto entero en lugar de ajustar longitudes fácilmente.

**Solución para la siguiente iteración**: Voy a rehacer el diseño desde cero utilizando perfiles industriales estándar Serie 40 Ranura 8 (40x80L y 40x40L) mediante FeatureScript paramétrico y modelos .STEP reales de proveedores (Motedis / estándar industrial) para garantizar un encaje 1:1 antes de fabricar.

![](https://fabricate.hackclub-assets.com/dd29e5d4b625618e87587ad239d161ed3f70fb8cc04a28c55107fba8125f87fb/image-png/Captura%20de%20pantalla%202026-12-01%20172502.png)

**Total time spent: 2h 30m**

# December 1, 2026: Primera base profesional y funcional

Después de 7 horas de diseño CAD en Onshape, he terminado la estructura base y el pórtico móvil completo de la fresadora CNC, cuidando cada tolerancia al milímetro para fabricarla sin modificaciones manuales:

• **Chasis base y perfilería**: Modelé e integré los perfiles de aluminio Serie 40 junto con las escuadras estructurales de fundición.

• **Guiado lineal del eje Y**: Adapté los raíles lineales HGR15 a 680 mm con sus taladros avellanados M4 cada 60 mm, monté los 4 patines HGH15CA y configuré sus relaciones cinemáticas comprobando que deslizan suavemente sin interferencias.

• **Iteración de las placas laterales del puente (3 revisiones)**: Reediseñé la placa lateral trapezoidal de aluminio (10 mm de espesor) tras probar distintas uniones con escuadras sueltas y taladrados de canto inviables. Finalmente integré una base única en "T" invertida de 34 mm de ancho (con alas laterales de 12x5 mm) calcando en contexto los 8 taladros M4 reales de cada pareja de patines para mecanizado CNC directo.

• **Cierre del pórtico móvil**: Dupliqué la placa lateral al segundo raíl y uní la viga principal del puente (perfil 40x120L de 640 mm) alineando los 6 taladros superiores M8 por lado, dejando todo el conjunto superior rígido y funcional.

• **Librería de componentes**: Importé y verifiqué los modelos 3D comerciales de los motores NEMA 23, husillos de bolas SFU1605 (con soportes BK12/BF12 y bloques DSG16H) y el electro-mandrino de 1.5 kW listos para montar la transmisión en la siguiente sesión.

![](https://fabricate.hackclub-assets.com/b32eeca427b0f8fcd76a7d6fe92d305bdc10fb479c0c016c6cec8fb115ed9a33/image-png/Captura%20de%20pantalla%202026-12-01%20225332.png)
![](https://fabricate.hackclub-assets.com/1d35b185925450538ac4a354ba25fef4dcc1566e1ffcdd1548c79f1e48f2efd1/image-png/Captura%20de%20pantalla%202026-12-01%20225349.png)

**Total time spent: 7h**
