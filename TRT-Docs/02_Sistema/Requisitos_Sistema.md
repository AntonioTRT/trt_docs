# Requisitos del sistema TRT

> Estado: Vigente (resumen de alto nivel). Los requisitos formales con identificador, prioridad y estado de validación están en [REQUIREMENTS](../08_Deliverables/REQUIREMENTS.md) (documento canónico). Las partes aún no implementadas (p. ej. USB-C, placas adicionales/encadenamiento completo) son PLANIFICADO.

## Conectividad

- El sistema deberá permitir la conexión de las placas mediante USB.
- El sistema deberá permitir la comunicación entre la computadora y las placas.
- El sistema deberá detectar automáticamente las placas conectadas.

## Compatibilidad

- El sistema deberá ser compatible con placas Arduino.
- El sistema deberá contemplar compatibilidad con STM32 y ESP32.
- El sistema deberá permitir realizar pruebas mediante un simulador.

## Identificación

- El sistema deberá identificar cada placa conectada.
- El sistema deberá mostrar la versión del firmware.
- El sistema deberá proporcionar información sobre el estado de la placa.
- El sistema deberá informar las capacidades disponibles de cada placa.
- El sistema deberá identificar la placa hija conectada (HWID) y comprobar si el modo de firmware instalado le corresponde (MATCH/MISMATCH).
- El sistema deberá poder instalar el modo correcto y verificarlo (`trt board update`).

## Comunicación

- El sistema deberá permitir enviar y recibir información entre la computadora y las placas.
- El sistema deberá reconocer los comandos de comunicación establecidos.
- El sistema deberá informar cuando se reciba un comando no compatible.
- Las placas deberán continuar funcionando aunque se desconecte la computadora.

## Software

- El sistema deberá permitir consultar información de las placas mediante una interfaz de comandos.
- El sistema deberá proporcionar información de ayuda y su versión.
- El sistema deberá permitir consultar las placas disponibles.

## Hardware

- El dispositivo deberá contar con alimentación eléctrica mediante USB-C.
- El sistema deberá permitir la conexión de placas adicionales.
- El dispositivo deberá permitir identificar el tipo de hardware conectado.