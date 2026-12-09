# Roadmap

> Estado: Vigente (según `TRT-core/docs/firmware-v0.1-roadmap.md` y el changelog de TRT-cli). Resumen de onboarding; el plan formal con hitos M0–M7 es [ROADMAP](../08_Deliverables/ROADMAP.md) (documento canónico, línea base 2026-11-26).

## Orden de validación del protocolo V0.1

| Fase | Objetivo | Estado |
|---|---|---|
| 1. Núcleo | Runtime arranca, parsea tramas y responde a los 6 comandos obligatorios. | Hecho |
| 2. Simulador | Validar protocolo sin hardware (pruebas automáticas). | Hecho |
| 3. Arduino | Primera placa real por puerto serie. | Hecho (hito 2026-09-08, Arduino Uno) |
| 4. STM32 | Mismo perfil sobre STM32 (STM32CubeIDE), HWID, modos y `trt board update`. | Hecho (hito Versión 1.0.0, 2026-11-26, NUCLEO-L073RZ; NUCLEO-L476RG añadida después con `--board nucleo-l476rg`) |
| 4b. Encadenamiento I2C | Fase 1 (roles, direcciones, descubrimiento y asignación) y un salto de la Fase 2 (comandos del host a una placa encadenada, BEAT, diagnóstico del enlace). | Hecho en STM32 (maestro o esclavo); Arduino Uno solo como esclavo. Ver `TRT-core/docs/chaining.md` |
| 5. ESP32 | Mismo perfil y arquitectura de modos sobre ESP32. | PLANIFICADO (runtime existente en `boards/esp32/runtime`, sin validar en hardware) |
| Después | RP2040, comandos de periféricos, CRC16, configuración, depuración. | Pendiente |

## Hito Versión 1.0.0 (2026-11-26)

Primer estado validado de la plataforma: runtime, descubrimiento, heartbeat, HWID, arquitectura de modos, detección de MISMATCH, actualización de firmware y nueva ayuda del CLI. Detalle y limitaciones: [Modos y HWID](../02_Sistema/Modos_y_HWID.md).

## Siguiente fase

1. Retorno al Modo Base ante MISMATCH (la lectura de HWID ya tiene límite de intentos en STM32 y el HWID se revisa cada 100 ms en marcha).
2. Servicio de LED de estado común.
3. Arquitectura de modos en Arduino (Modo Base y lectura de HWID ya implementados y compilados para el Uno; faltan el resto de modos).
4. Arquitectura de modos en ESP32.
5. Hardware de la placa base (PCB, puesta en marcha, Board ID).
6. Ecosistema de placas hijas (descriptor, primeras familias).
7. Antes de una versión formal: CRC16, versión/BUILD_ID por compilación, pruebas automáticas de TRT-Core.

## Hardware (TRT_HW)

1. Esquemáticos de la placa base — hecho.
2. Ruteo de pistas del PCB — pendiente.
3. Fabricación y bring-up (JLCPCB) — pendiente.
4. Placas hijas — pendiente.

## Criterio de "hecho" para una placa nueva

Arranca, responde correctamente a los 6 comandos, devuelve `ERROR_UNSUPPORTED_COMMAND` al resto y sigue funcionando sin host conectado.
