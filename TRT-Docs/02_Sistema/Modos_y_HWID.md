# Modos, HWID y actualización de firmware

> Estado: Vigente (hito Versión 1.0.0, 2026-11-26). Detalle técnico en inglés: `TRT-core/docs/modes.md`, `hwid-and-firmware-update.md`, `stm32-modes.md` y `release-1.0-readiness.md`. Tabla de códigos HWID: [TRT_CHAINING_SPEC_v0.1](../08_Deliverables/TRT_CHAINING_SPEC_v0.1.md), decisión D-09.

## Terminología congelada

| Término | Qué identifica | Ejemplo | Dónde se ve |
|---|---|---|---|
| **Dirección de placa** (*Board Address*) | Cómo habla TRT con una placa: la dirección en cada trama (campo `BOARD_ID`) y en cada comando. `x01` = placa autónoma (USB); `x02`–`x09` = placa encadenada tras el maestro `x01`. **No** identifica hardware. | `101`, `201`, `301`; `202` | `trt board info 201`; columna `Addr` de `trt boards` |
| **Board ID** | La **placa base** (*carrier*), para elegir su perfil. **No implementado**; previsto: identificación por divisor resistivo leído por ADC. **No** es el HWID. | NUCLEO-L073RZ, TRT Carrier RevA | Hoy: nombre, tipo y revisión en `trt board info` |
| **HWID** | La **placa hija** conectada: código de familia de 4 bits leído al arrancar y revisado mientras funciona (cada 100 ms). Decide qué modo debe estar instalado. | `0010` (= 2) | `trt board hwid 201` |
| **Modo** (*Mode*) | Lo que hace el firmware con esa placa hija: `mode_<ID>_<nombre>`; el ID del modo es el código HWID. Sustituye a "programa"/"aplicación". | `mode_0002_analog` | `trt board mode 201` |
| **Modo Base** (*Base Mode*) | Modo `0000`: runtime de recuperación y mantenimiento, presente en **toda** imagen de firmware. | `mode_0000_base` | |

Dirección ≠ Board ID ≠ HWID ≠ Modo. Una placa está bien cuando **HWID leído = ID del modo instalado**.

## Códigos HWID y modos

El CLI muestra el HWID como el patrón de las 4 líneas (bit 3 … bit 0): `0010` = 2.

| HWID | Modo | Familia |
|---|---|---|
| `0000` | `mode_0000_base` | Sin placa hija → **Modo Base** |
| `0001` | — | Módulo autodescriptivo: se lee su descriptor (módulos con MCU) |
| `0010` | `mode_0002_analog` | Analógico (potenciómetros, sliders) |
| `0011` | `mode_0003_keypad` | Teclado / matriz de interruptores |
| `0100` | `mode_0004_encoder` | Encoder |
| `0101` | `mode_0005_display_i2c` | Pantalla I2C (OLED) |
| `0110` | `mode_0006_display_spi` | Pantalla SPI (TFT) |
| `0111` | `mode_0007_led` | LED direccionable (anillos, tiras) |
| `1000`–`1011` | — | Reservados para familias futuras |
| `1100` | `mode_0012_blink` | Parpadeo / prueba (experimental, **nunca** en producción) |
| `1101` | `mode_0013_ledctl` | Experimental: control del LED por comando TRT (solo NUCLEO-L476RG) |
| `1110` | — | Útil de prueba de fábrica |
| `1111` | — | Fallo o inválido (todas las líneas en alto) |

En STM32 solo tienen comportamiento real el Modo Base, el analógico (tren de pulsos de 500 Hz en DAC1/PA4) y el de parpadeo (LD2); los demás son marcadores que ejecutan solo el Modo Base.

**Líneas HWID:** en la placa base TRT (STM32G474) son PC0–PC3 del conector B2B, con pull-downs de 10 kΩ ([HWDD](../03_Hardware/HWDD.md)). En la placa base de desarrollo actual, una NUCLEO-L073RZ, son los pines Arduino D3 (bit 0), D4, D5 y D6 (bit 3) con pull-down interno. VCC = 1; GND o abierto = 0.

## Modo experimental 0013: control de LED por comando TRT

Prueba de concepto de un **comando específico de modo**: `TRT-CLI → protocolo → dispatcher de TRT-Core → modo instalado → GPIO del LED`. Solo STM32 NUCLEO-L476RG (LD2 = PA5). Detalle técnico: `TRT-core/docs/modes.md`.

| Comando CLI | Efecto |
|---|---|
| `trt board led-on 201` / `led-off 201` | LED encendido / apagado (ACK) |
| `trt board led-pwm 201 50` | Brillo 0–100 % (ACK; la placa rechaza >100 con NACK `INVALID_ARGUMENT`) |
| `trt board led-status 201` | Lee el nivel (DATA) |
| `trt board reset 201` | Borra el estado guardado, LED apagado y reinicia la placa |

- **Flujo:** el CLI envía MODE_COMMAND (`0x0030`; payload: ID de modo 13, operación, argumento). TRT-Core solo lo entrega si el modo instalado registró un manejador; los demás modos responden NACK `UNSUPPORTED_COMMAND`. Con MISMATCH (HWID ≠ `1101`) el comando no se ejecuta (NACK `UNSUPPORTED_COMMAND`).
- **Persistencia:** el nivel se guarda en los registros de backup del RTC: sobrevive a reinicios por software y al botón NRST; **no** a un corte de alimentación. Por defecto (nada guardado, tras `reset` o `update`) el LED está apagado. `trt board update` solo actúa con MISMATCH y el modo descarta su estado cuando el HWID no es `1101`, así que el modo nuevo siempre arranca con el LED apagado.
- **Reset:** TRT-Core no tiene comando de reset real; `trt board reset` solo funciona con este modo (resto de placas: se rechaza como antes).
- **Banco de pruebas:** HWID `1101` = D6, D5 y D3 a 3V3, D4 abierto. Compilar con `trt build stm32 mode_0013_ledctl --board nucleo-l476rg` y `trt flash stm32 --board nucleo-l476rg`.
- **Procedimiento de prueba (hardware):** (1) `led-on` → LED encendido y ACK; (2) `led-off` → apagado; (3) `led-pwm 201 50` → ACK, `led-status` = 50; `led-pwm 201 101` → rechazo `invalid`; (4) `led-on`, pulsar NRST → el LED vuelve a encenderse (`led-status` = 100); igual con `led-off`; (5) `led-on`, `trt board reset 201` → LED apagado tras reiniciar; (6) `led-on`, cambiar el HWID (MISMATCH) → LED apagado y `led-on` rechazado con `not executed`; `trt board update 201` instala el modo del HWID con el LED apagado; (7) `trt discover`, `trt boards` y `trt listen` siguen funcionando.
- **Limitaciones conocidas:** no validado todavía en hardware (solo compilación y pruebas del CLI con transporte simulado); el estado se pierde al cortar la alimentación; reflashear no toca los registros de backup (por eso el modo se limpia solo con MISMATCH); `reset` es específico de este modo; `trt board update` en L476RG no está soportado de extremo a extremo (compila para L073RZ).

## Modo Base (0000)

No es un modo normal: es el runtime TRT de recuperación y mantenimiento, base obligatoria en todas las plataformas. Ofrece: TRT-Core en marcha, descubrimiento, información de la placa, versión, lectura del HWID, estado, heartbeat, diagnóstico y el camino de actualización de firmware. Permite descubrir, diagnosticar y actualizar una placa aunque su modo sea incorrecto o falle.

## MATCH / MISMATCH

`trt boards`, `trt discover`, `trt board info` y `trt board update` muestran lo mismo: **HWID leído del hardware / HWID que espera el modo instalado** y el estado.

```text
Addr  Transport  Name           Firmware       Mode              HWID         Status
201   COM9       am-modulation  0.1.0 #000001  mode_0002_analog  0010 / 0010  MATCH

Addr  Transport  Name           Firmware       Mode            HWID         Status
201   COM9       am-modulation  0.1.0 #000001  mode_0000_base  0010 / 0000  MISMATCH
  Board 201: update required. Run trt board update 201
```

Otros estados: `NO HWID` (firmware sin lectura de HWID: hacer el arranque inicial) y `NO MODE` (el firmware no declara un `mode_<ID>_*`).

**Hoy** una placa con el modo equivocado lo sigue ejecutando; el CLI detecta el MISMATCH. **Previsto** (no implementado): ante un MISMATCH el firmware no ejecuta el modo y se queda en Modo Base, sin perder la comunicación.

## Flujo de producción

```text
Solo placa base           → HWID 0000 → mode_0000_base          → 0000 / 0000 MATCH
Se conecta la placa hija  → HWID cambia (p. ej. 0010), sin reset → 0010 / 0000 MISMATCH
trt board update <dir.>   → compila, graba (SWD), reinicia, verifica
Modo correcto instalado   →                                        0010 / 0010 MATCH
```

Pasos del operador: `trt discover` → `trt boards` → si MISMATCH, `trt board update <dirección>` (termina con `Updated and verified`) → `trt listen` para ver el heartbeat. Para estaciones de prueba: `trt board update <dirección> --check` (código 0 = MATCH, 1 = no MATCH).

Arranque inicial de una placa con firmware anterior al HWID (`NO HWID`): `trt build stm32 mode_0000_base`, `trt flash stm32`, `trt discover`, y después `trt board update`.

## Heartbeat

Cada placa envía `HEARTBEAT` (`0x9001`) una vez por segundo, solo en sentido placa → PC. Confirma que el firmware y el bucle de TRT-Core funcionan y que el enlace placa → PC está bien. **No** prueba que la placa reciba comandos: si llegan heartbeats pero los comandos no responden, la placa no está recibiendo (reiniciar o `trt board update`). Ver [Protocolo TRT](Protocolo_TRT.md).

## Estado y limitaciones (hito 1.0.0)

Validado en una NUCLEO-L073RZ (COM9): lectura de HWID (comprobada contra los registros por SWD), detección de MISMATCH, `trt board update` de extremo a extremo (~16 s), visualización MATCH/MISMATCH y heartbeat. Pendiente (PLANIFICADO): retorno al Modo Base ante MISMATCH, LED de estado, modos adicionales en Arduino y modos en ESP32, CRC16, versión/BUILD_ID por compilación, Board ID. Ya resuelto después del hito: la lectura de HWID en el arranque tiene límite de intentos (STM32) y el HWID se revisa cada 100 ms en marcha (STM32 y Arduino). Lista completa: `TRT-core/docs/release-1.0-readiness.md`.
