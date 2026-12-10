# Arquitectura del CLI (TRT-cli)

> Estado: Vigente. Detalle: `TRT-cli/docs/architecture.md`, `cli-reference.md`, `adding-commands.md`.

## Qué es

Aplicación Python (comando `trt`) que descubre y controla placas TRT desde el PC. Versión 1.0.0: validada con un Arduino Uno (2026-09-08) y, en el hito Versión 1.0.0 (2026-11-26), con una STM32 NUCLEO-L073RZ, incluida la actualización de firmware por HWID. Después: `--board nucleo-l476rg` para compilar/grabar la NUCLEO-L476RG, placas encadenadas por I2C.

## Capas

```text
Comandos (Typer/Rich) → Servicios → ProtocolClient → Transporte → Placa
```

| Carpeta (`src/trt/`) | Responsabilidad |
|---|---|
| `cli.py`, `commands/` | Leer argumentos, llamar a servicios, mostrar resultados. Sin lógica de negocio. |
| `services/` | Lógica de aplicación: placas, descubrimiento, capacidades, LCD, LED, actualización. |
| `protocol/` | Peticiones/respuestas tipadas y clientes de protocolo (serie y mock). |
| `transport/` | `SerialTransport` (puertos COM), `MockTransport` (pruebas). |
| `repositories/` | Almacén del estado de placas. |
| `core/` | Modelos de dominio independientes del hardware. |

Dirección de dependencias: de arriba hacia abajo; las capas inferiores no conocen a las superiores.

## Comandos principales

| Comando | Para qué |
|---|---|
| `trt discover` | Enumera puertos serie, sondea las placas TRT y muestra la misma tabla que `trt boards` |
| `trt boards` | Lista las placas: dirección, nombre, firmware, modo, HWID leído / esperado y MATCH/MISMATCH |
| `trt board info <dirección>` | Bloque de estado (el mismo de `trt boards`) y detalles (puerto, revisión, capacidades) |
| `trt board hwid <dirección>` / `mode <dirección>` | HWID de la placa hija / modo instalado |
| `trt board update <dirección> [--check]` | Instala el modo que corresponde al HWID y lo verifica (`--check`: solo informa) |
| `trt listen` / `trt board listen <dirección>` | Tabla en vivo de heartbeat (placas USB) y beat (placas encadenadas por I2C) |
| `trt listen-verbose` | Cada trama en una línea, incluido el tráfico del enlace I2C (eventos `0x9004`) |
| `trt list-modes stm32`, `trt build stm32 <modo>`, `trt flash stm32 [modo]` | Desarrollo: listar, compilar y grabar modos STM32 |
| `trt`, `trt --help`, `trt help` | Ayuda en tres niveles: inicio rápido, comandos agrupados, referencia completa |
| `trt version`, `trt update` | Versión del CLI y actualización del propio CLI (no de la placa) |

Comandos simulados (`trt lcd`, `trt led`, `trt protocol` y los periféricos de `trt board`) siguen disponibles pero ocultos en la ayuda porque no hablan con hardware. Los nombres antiguos `trt list-programs` y `trt board active-program` funcionan como alias ocultos.

## Escucha, heartbeat y beat

`trt listen` muestra una tabla con una fila por placa y puerto (`Board`, `Transport`, `HWID`, `Message`). `Message` reúne el latido, los mensajes del sistema (`POWER-ON`, `HWID CHANGED`, durante 10 s) y, en bruto y sin convertir, los valores que envía el modo (evento `0x9005` MODE_VALUE), p. ej. `HEARTBEAT  POWER-ON  A0=3409`. Cada placa TRT-core envía un `HEARTBEAT` aproximadamente cada segundo; una placa encadenada por I2C detrás de un maestro (ej. `202`) aparece como `BEAT` con Transport `I2C 0x10`, porque es el maestro quien envía ese latido en su nombre cada vez que la placa le responde por I2C. El mensaje se enciende en rojo brillante con cada latido, pasa a rojo oscuro y a gris oscuro tras unos dos latidos perdidos; la fila desaparece a los 5 s. No sustituye a `trt discover` ni a `trt board info <dirección>`.

`trt listen` sigue los puertos: sin placas espera con la tabla vacía, abre los puertos nuevos (cada segundo) y cierra los de placas desconectadas. Solo envía un PING al abrir un puerto y cuando la placa se reinicia, para que un maestro empiece a consultar su puerto I2C; la respuesta no se muestra. Con dos placas por USB ambas se vuelven maestras: para encadenar, solo el maestro va por USB. `trt listen-verbose` muestra lo mismo como una línea por trama, incluidos los eventos del enlace I2C. Encadenamiento: `TRT-core/docs/chaining.md`.

```text
commands/listen.py → services/listen_service.py (ListenService) → transport/frame_reader.py (FrameReader) → puerto serie
```

- `ListenService` lee cada puerto en su propio hilo y filtra por placa; `FrameReader` es un lector de tramas que se resincroniza tras ruido.
- No pasa por `ProtocolClient`; el PING de arranque usa SEQ `0xFFFF` y su respuesta se descarta. Las peticiones normales de `SerialTransport` descartan las tramas de evento mientras esperan la respuesta, para que un heartbeat no corrompa un descubrimiento.
- Otros eventos se muestran como `EVENT 0x<id> payload=<hex>`.
- Solo un programa puede usar un puerto serie a la vez: cierre otros monitores antes. El simulador no emite heartbeat.

## Cómo añadir un comando

1. Definir petición/respuesta en `protocol/models.py`.
2. Añadir la lógica en un servicio.
3. Crear el manejador en `commands/` y registrarlo en `cli.py`.

Guía completa: `TRT-cli/docs/adding-commands.md`.

## Pruebas

`pytest` (en `tests/`). El mock existe solo como soporte de pruebas.
