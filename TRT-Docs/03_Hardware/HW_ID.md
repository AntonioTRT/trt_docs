# Identificación de hardware (HWID)

> Estado: Vigente (hito 1.0.0). La tabla de códigos está en [TRT_CHAINING_SPEC_v0.1](../08_Deliverables/TRT_CHAINING_SPEC_v0.1.md) (decisión D-09); la relación código → modo y el flujo de actualización, en [Modos y HWID](../02_Sistema/Modos_y_HWID.md).

## Cómo funciona

El conector B2B tiene 4 líneas, `HWID_0..HWID_3`, conectadas a **PC0–PC3** del MCU (entradas ADC/digitales). La placa hija fija un valor en esas líneas (puentes o divisores resistivos) y el firmware lo lee al arrancar para saber qué módulo está conectado.

- Lectura digital: 4 bits → hasta 16 códigos. **Es la adoptada en v0.1.**
- Lectura analógica (ADC): daría más códigos sin cambiar la placa base; queda abierta (O-09 de la especificación).
- Placa base de desarrollo (NUCLEO-L073RZ): las mismas 4 líneas en los pines Arduino D3 (bit 0), D4, D5 y D6 (bit 3), con pull-down interno. Validado el 2026-11-26.

## Relación con el software

El firmware informa el código con la consulta HWID (`0x000B`) y el CLI lo compara con el ID del modo instalado: `0010 / 0010 MATCH`. Cada código de familia tiene su modo (`0010` → `mode_0002_analog`). El registro de la placa hija como módulo (`ModuleManager`) y la lectura del descriptor siguen pendientes.

## Pendiente

- Descriptor de módulo y registro en `ModuleManager`.
- Lectura con límite de intentos (hoy el firmware repite hasta obtener 3 lecturas iguales).

## Información pendiente

> TODO: Por hacer. Información no encontrada o no suficientemente documentada.

Falta: descriptor de módulo (código `0001` y detalles de variante) y comportamiento ante códigos reservados en el firmware.
