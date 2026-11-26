# Roadmap

> Estado: Vigente (según `TRT-core/docs/firmware-v0.1-roadmap.md` y el changelog de TRT-cli).

## Orden de validación del protocolo V0.1

| Fase | Objetivo | Estado |
|---|---|---|
| 1. Núcleo | Runtime arranca, parsea tramas y responde a los 6 comandos obligatorios. | Hecho |
| 2. Simulador | Validar protocolo sin hardware (pruebas automáticas). | Hecho |
| 3. Arduino | Primera placa real por puerto serie. | Hecho (hito 2026-09-08, Arduino Uno) |
| 4. STM32 | Mismo perfil sobre STM32 (STM32CubeIDE), HWID, modos y `trt board update`. | Hecho (hito Versión 1.0.0, 2026-11-26, NUCLEO-L073RZ) |
| 5. ESP32 | Mismo perfil y arquitectura de modos sobre ESP32. | Pendiente |
| Después | RP2040, comandos de periféricos, CRC16, configuración, depuración. | Pendiente |

## Hito Versión 1.0.0 (2026-11-26)

Primer estado validado de la plataforma: runtime, descubrimiento, heartbeat, HWID, arquitectura de modos, detección de MISMATCH, actualización de firmware y nueva ayuda del CLI. Detalle y limitaciones: [Modos y HWID](../02_Sistema/Modos_y_HWID.md).

## Siguiente fase

1. Retorno al Modo Base ante MISMATCH y lectura de HWID con límite de intentos.
2. Servicio de LED de estado común.
3. Arquitectura de modos en Arduino.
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
