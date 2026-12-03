# Glosario

> Estado: Vigente. Estos términos se usan de forma consistente en toda la documentación.

| Término | Significado |
|---|---|
| **TRT** | *Tool Runtime Terminal*: el framework completo. |
| **TRT-cli** | Herramienta de línea de comandos en el PC (comando `trt`). |
| **TRT-core** | Runtime de firmware portable compartido por todas las placas. |
| **TRT_HW** | Repositorio de hardware (KiCad). |
| **Host** | El PC donde corre TRT-cli. |
| **Placa** (*board*) | Dispositivo con microcontrolador que corre TRT-core. |
| **Placa base** (*carrier board*) | Tarjeta principal de TRT_HW con el MCU STM32G474. Hoy la placa base de desarrollo es una NUCLEO-L073RZ. |
| **Placa hija / módulo de hardware** | Tarjeta que se conecta a la placa base por el conector B2B. No confundir con *módulo de firmware*. |
| **Módulo (firmware)** | Abstracción `IModule` de TRT-core que describe un complemento (LCD, relé, NeoPixel…). No confundir con *modo*. |
| **Familia de placas** | Grupo de placas con el mismo MCU/plataforma (`boards/arduino`, `stm32`, …). |
| **Simulador** | "Placa" en software para probar el protocolo sin hardware. |
| **Protocolo TRT** | Formato binario de comunicación CLI ↔ placa. |
| **Trama** (*frame*) | Un mensaje del protocolo (cabecera + payload + CRC16). |
| **Transporte** | Canal que mueve bytes (serie/USB CDC; futuro CAN, TCP). Interfaz `ITransport`. |
| **Capacidad** (*capability*) | Función que una placa declara soportar (GPIO, PWM, LCD…). |
| **Servicio** | Tarea periódica del firmware (encoder, botón, LED ring, comunicación…). |
| **Evento** | Mensaje placa → host sobre algo ocurrido (ej. giro de encoder). Va en una trama con `FLAGS = 0x02`. |
| **Heartbeat** | Evento (`0x9001`) que cada placa emite ~1 vez por segundo para indicar que está viva. No sustituye al descubrimiento. |
| **Beat** | Lo que `trt listen` muestra para una placa encadenada por I2C (ej. `202`, Transport `I2C 0x10`): su maestro la consulta cada segundo por I2C y, cada vez que responde, envía al PC un heartbeat en su nombre. Indica que el enlace I2C funciona, no que la placa lo haya enviado ella misma. |
| **CHAIN_LINK** | Evento de diagnóstico (`0x9004`, STM32) por cada trama que pasa por el enlace I2C de encadenamiento; lo muestra `trt listen-verbose`. |
| **Comando** | Petición host → placa. |
| **BoardContext** | Objeto del firmware que reúne info de placa, capacidades, módulos, transporte e interfaces. |
| **Dirección de placa** (*Board Address*) | Dirección TRT de la placa en cada trama (campo `BOARD_ID`) y en cada comando: `101`, `201`, `301` para placas autónomas (USB); `x02`–`x09` para placas encadenadas tras el maestro `x01` (`202` = puerto 1 de `201`). Modelo congelado: `TRT-core/docs/addressing.md`. Se usa en `trt board info 201`. **No** es un identificador de hardware. |
| **Board ID** | Identificador futuro de la **placa base**, para elegir su perfil. No implementado; previsto: divisor resistivo leído por ADC. **No** es el HWID. |
| **HWID** | Código de familia de 4 bits en las líneas HWID con el que la placa base identifica qué placa hija está conectada. Decide qué modo debe estar instalado. Tabla: [Modos y HWID](Modos_y_HWID.md). |
| **Modo** (*mode*) | Comportamiento del firmware para una familia de placa hija, `mode_<ID>_<nombre>`; el ID es el código HWID y es común a todas las plataformas. Sustituye a "programa"/"aplicación". |
| **Modo Base** (*Base Mode*) | Modo `0000`: runtime de recuperación y mantenimiento presente en toda imagen de firmware (descubrimiento, información, HWID, heartbeat, actualización). |
| **MATCH / MISMATCH** | Resultado de comparar el HWID leído con el que espera el modo instalado (`0010 / 0010 MATCH`). MISMATCH = hay que ejecutar `trt board update`. |
| **B2B** | *Board-to-board*, conector entre placa base y placa hija. |
