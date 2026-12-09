# Bus I2C entre módulos

> Estado: Parcial. El **enlace I2C de encadenamiento entre placas** está implementado (ver abajo); el **bus I2C de módulos/placas hijas** (mapa de direcciones, descriptor) sigue PLANIFICADO.

## Lo que existe

- La placa base expone **I2C1** (SDA=PB9, SCL=PB8) en el conector B2B, con pull-ups de 2,2 kΩ conmutables por PC15. Ver [HWDD](../03_Hardware/HWDD.md).
- El protocolo de comunicación definido hoy es el [Protocolo TRT](../02_Sistema/Protocolo_TRT.md); se reutiliza sin cambios sobre el enlace I2C de encadenamiento entre placas, pero **no** se aplica al bus de módulos/placas hijas.

## Implementado: enlace de encadenamiento entre placas

- Cada enlace es un segmento I2C punto a punto con un maestro (la placa conectada por USB) y un esclavo; el esclavo escucha como I2C target en la dirección `0x10` (oculta al usuario).
- Por el enlace viajan las mismas tramas TRT V0.1 que por el puerto serie; el maestro las reenvía (TX_FRAME / RX_FRAME) y asigna la dirección con `CHAIN_ASSIGN_ID` (p. ej. 202 detrás del maestro 201).
- Roles en ejecución: STANDALONE, MASTER, SLAVE; transporte UART o I2C. Estado: Fase 1 y un salto de la Fase 2 en STM32 (NUCLEO-L073RZ y NUCLEO-L476RG, maestro o esclavo) y esclavo en Arduino Uno. No implementado: eventos del esclavo distintos del BEAT, actualización de firmware por la cadena, CRC, varios saltos, más de un puerto I2C por maestro.
- Detalle: `TRT-core/docs/chaining.md`, `TRT-core/docs/addressing.md` y la especificación [TRT_CHAINING_SPEC_v0.1](../08_Deliverables/TRT_CHAINING_SPEC_v0.1.md) (el modelo de direcciones sustituye a los path IDs de D-08).

## Por definir (PLANIFICADO: bus de módulos)

- Mapa de direcciones por tipo de placa hija.
- Velocidad del bus y formato de mensajes.
- Manejo de errores y colisiones.
- Relación con el HWID ([HW_ID](../03_Hardware/HW_ID.md)).

## Información pendiente

> TODO: Por hacer. Información no encontrada o no suficientemente documentada.

Falta: mapa de direcciones, velocidad, formato de mensajes y manejo de errores del bus I2C entre módulos.
