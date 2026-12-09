# Arquitectura del firmware (TRT-core)

> Estado: Vigente. Detalle: `TRT-core/docs/architecture.md`, `execution-model.md`, `state-machine.md`, `portability.md`.

## Qué es

Runtime de firmware portable compartido por todas las placas. **No** es una aplicación ni firmware de una placa concreta: está entre el protocolo y la implementación de cada placa.

## Capas

```text
Protocolo TRT → Transporte (ITransport) → TRT-core → Interfaces (IGpio, IPwm…) → Placa (boards/<familia>)
```

## Componentes (`TRT-core/trt-core/`)

| Carpeta | Responsabilidad |
|---|---|
| `core/protocol/` | Parser y encoder de tramas; IDs de comandos |
| `core/dispatcher/` | Registro de comandos y despacho al manejador |
| `core/board/` | `BoardInfo` (identidad) y `BoardContext` (reúne todo lo de la placa) |
| `core/capabilities/` | `CapabilityManager`: qué soporta la placa |
| `core/services/` | `SystemService`: responde los comandos V0.1 |
| `core/errors/`, `core/logging/` | Códigos de error y log |
| `core/config/features.h` | Flags de compilación (STL, memoria dinámica, módulos, tamaño de trama) |
| `interfaces/` | Contratos de hardware: GPIO, PWM, ADC, DAC, I2C, SPI, UART, LCD, NeoPixel, relé, storage |
| `modules/` | `IModule` y `ModuleManager` (módulos concretos aún vacíos) |
| `simulator/` | Placa simulada para pruebas sin hardware |
| `configs/` | Valores por defecto de configuración |

## Integración por placa (`TRT-core/boards/`)

Cada familia implementa las interfaces y un `ITransport`, registra capacidades y módulos y ejecuta el bucle:

| Familia | Estado |
|---|---|
| `arduino` | Integrada (runtime serie en `boards/arduino/runtime`, variante de memoria estática); validada en el Uno (2026-09-08), con Modo Base, lectura de HWID y enlace I2C esclavo en código |
| `stm32` | Integrada y validada: proyecto STM32CubeIDE `TRT-stm32/am modulation` con HWID, arquitectura de modos, dirección 201 y encadenamiento I2C; NUCLEO-L073RZ (hito 1.0.0) y NUCLEO-L476RG (`--board`) |
| `esp32` | Runtime existente (`boards/esp32/runtime`, dirección 301), sin validar en hardware; sin modos ni HWID (PLANIFICADO) |
| `rp2040`, `simulator` | RP2040: solo estructura (PLANIFICADO); simulador: placa de pruebas |

## Flujo en ejecución

```text
bytes → Parser → cola RX → cola de comandos → Dispatcher → máquina de estados → Servicio → cola TX → Transporte
                                              eventos: Servicio → cola de eventos → cola TX
```

El bucle principal es **cooperativo y no bloqueante**: actualiza servicios, procesa eventos y comandos, actualiza el estado y transmite pendientes, con un máximo de elementos por iteración. Nunca espera mensajes del host.

## Heartbeat

Toda implementación debe emitir el evento HEARTBEAT (`FLAGS 0x02`, `COMMAND 0x9001`, sin payload, ~1 por segundo). Es el primer evento implementado y no sustituye al descubrimiento. Ver `Protocolo_TRT.md`.

- **Generación:** `HeartbeatService` en `core/services/`, compartido por todas las plataformas y sin código específico de placa.
- **Integración:** el runtime de cada placa le da un reloj en milisegundos y llama a `poll()` en su bucle (Arduino y ESP32: `millis()`; STM32: contador SysTick, que debe consultarse más de una vez por segundo).
- **Transporte:** solo escribe por `ITransport`, sin saber si es serie, USB, CAN o TCP. Funciona en la variante de memoria estática y en la completa.
- **Estado:** Arduino, ESP32 y STM32 sí; simulador no; RP2040 aún sin runtime. Todo nuevo puerto debe incluirlo (ver `porting-guide.md`).

## Modos y HWID

Cada imagen de firmware es **TRT-Core + Modo Base + un modo** (`mode_<ID>_<nombre>`, ID = código HWID de la placa hija). Al arrancar, el lanzador lee el HWID, arranca TRT-Core (Modo Base) y llama al modo. El firmware informa HWID (`0x000B`) y modo instalado (`0x000A`). Hoy STM32 completo; Arduino con Modo Base y HWID en código; ESP32 sin modos (PLANIFICADO). Ver [Modos y HWID](../02_Sistema/Modos_y_HWID.md).

## Conceptos clave

- **Capacidades**: la placa declara lo que soporta; lo demás recibe `ERROR_UNSUPPORTED_COMMAND`.
- **Máquina de estados** (BOOT, IDLE, READY, BUSY, WARNING, ERROR, FIRMWARE_UPDATE): decide el comportamiento; los comandos piden intención, no manejan hardware.
- **Servicios**: encoder, botón, LED ring, comunicación, módulos, configuración.
- **Un solo código fuente**: los flags `TRT_HAS_*` eligen la variante de memoria estática (AVR) o completa; el protocolo no cambia.

## Implementado hoy vs. diseñado

Implementado: parser/encoder, dispatcher, capacidades, `SystemService` con los comandos V0.1 y las extensiones (UPTIME, RUNTIME, ACTIVE_MODE, HWID), simulador y pruebas, runtimes Arduino, ESP32 y STM32, heartbeat, arquitectura de modos en STM32, encadenamiento I2C (STM32; Arduino esclavo). Diseñado pero sin implementar: máquina de estados, servicios de encoder/botón/LED, cola de eventos, configuración persistente, validación CRC16, retorno al Modo Base ante MISMATCH, LED de estado, modos adicionales en Arduino y modos en ESP32 (PLANIFICADO).

## Cómo añadir una placa

Ver `TRT-core/docs/porting-guide.md`. Regla: nada específico de placa dentro de `core/`.
