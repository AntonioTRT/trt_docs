# Protocolo TRT V0.1

> Estado: Vigente. Especificación completa en `TRT-core/docs/protocol*.md` y `TRT-core/docs/commands-v0.1.md`; aquí solo el resumen.

Es el contrato entre **TRT-cli** y **TRT-core**. Es binario, independiente del transporte y **congelado** en V0.1.

## Trama

```text
SYNC | VERSION | FLAGS | BOARD_ID | SEQ_ID | COMMAND | LENGTH | PAYLOAD | CRC16
 2 B     1 B      1 B      2 B       2 B      2 B       2 B     variable   2 B
```

- `SYNC` = `0xAA55`, `VERSION` = `0x01`. Tamaño mínimo: 14 bytes.
- `BOARD_ID` lleva la **dirección de placa** (ej. `101`, `201`); no es un identificador de hardware (ver [Glosario](Glosario.md)). `SEQ_ID` relaciona petición y respuesta.
- `CRC16`: el campo existe, pero hoy se emite como `0x0000` y no se valida.

## Comandos (PC → placa)

| ID | Comando | Para qué |
|---|---|---|
| 0x0001 | PING | ¿Estás vivo? |
| 0x0002 | FW_VERSION | Versión de firmware |
| 0x0003 | BOARD_VERSION | Versión/revisión de la placa |
| 0x0004 | INFO | Identidad de la placa |
| 0x0005 | STATUS | Estado actual |
| 0x0006 | CAPABILITIES | Qué soporta la placa |
| 0x0007 | BUILD_ID | Número de build (extensión) |
| 0x0008 | UPTIME | Milisegundos desde el arranque (extensión) |
| 0x0009 | RUNTIME | Estado del runtime: `0x01` RUNNING (extensión) |
| 0x000A | ACTIVE_MODE | Modo instalado, `mode_<ID>_<nombre>` (antes ACTIVE_PROGRAM; extensión) |
| 0x000B | HWID | HWID de la placa hija, 2 bytes (extensión, opcional por plataforma) |
| 0x0020 | CHAIN_ASSIGN_ID | Maestro → esclavo por el enlace I2C: asigna la dirección encadenada (x02..x09). Rango 0x0020–0x003F reservado para encadenamiento |
| 0x0021 | CHAIN_TOPOLOGY | PC → placa: rol, transporte, dirección, padre y placas encadenadas (solo lectura; STM32) |

Una placa es "compatible TRT V0.1" si implementa los comandos 0x0001–0x0006. Las extensiones devuelven `NACK` con `UNSUPPORTED_COMMAND` en firmware que no las tiene. Uso de HWID y ACTIVE_MODE: [Modos y HWID](Modos_y_HWID.md).

## Heartbeat (evento)

Toda implementación de TRT-core emite periódicamente un **heartbeat**: una trama de evento no solicitada por el host.

| Campo | Valor |
|---|---|
| `FLAGS` | `0x02` (EVENT) |
| `COMMAND` | `0x9001` (HEARTBEAT) |
| `BOARD_ID` | La placa que lo emite |
| `SEQ_ID` | Contador propio de la placa (no responde a ninguna petición) |
| Payload | Vacío (trama de 14 bytes) |

- **Frecuencia:** una vez por segundo (~14 bytes/s); la primera, nada más arrancar. Es constante en tiempo de compilación.
- **Para qué sirve:** confirma que el firmware corre, que la carga (flash) fue correcta, que el transporte funciona y que el runtime TRT está vivo. Pensado para desarrollo y validación; es seguro dejarlo activo.
- **No sustituye al descubrimiento:** el heartbeat solo indica presencia. La identidad sigue siendo cosa de `FW_VERSION`, `BOARD_VERSION` (GET_ID), `CAPABILITIES` y `BUILD_ID`.
- **Independiente del transporte:** la misma trama sirve por serie, USB, CAN o TCP.
- **En el PC:** se ve con `trt listen` o `trt board listen <id>`. Las peticiones normales ignoran las tramas de evento mientras esperan su respuesta.

Otros eventos: `0x9004` CHAIN_LINK (diagnóstico del enlace I2C, lo muestra `trt listen-verbose`); `0x9003` MODULE_EVENT (reservado por la especificación; lo envían los modos experimentales 0010 y 0011 de la NUCLEO-L476RG, payload: ID de modo + datos); `0x9002` TOPOLOGY_CHANGED sigue reservado y sin enviarse. Detalle: `TRT-core/docs/command-identifiers.md` y `chaining.md`.

Los eventos usan su propio rango de IDs (`0x9000` en adelante), separado de comandos (`0x0001`–`0x000B`, más el rango de encadenamiento y módulos `0x0020`–`0x003F`; `0x0030` MODE_COMMAND = comando específico de modo, hoy solo `mode_0013_ledctl`) y respuestas (`0x8001`–`0x8003`).

## Respuestas y errores

| Respuesta | ID | Significado |
|---|---|---|
| ACK | 0x8001 | Hecho, sin datos |
| NACK | 0x8002 | Rechazado; el payload lleva el error |
| DATA | 0x8003 | Hecho, con datos |

Errores: `UNKNOWN_COMMAND` (1), `UNSUPPORTED_COMMAND` (2), `INVALID_ARGUMENT` (3), `BUSY` (4), `TIMEOUT` (5), `INTERNAL` (6).

## Nota sobre documentos del CLI

`TRT-cli/docs/trt-protocol.md` es una especificación de diseño más amplia (V1) con comandos futuros, y `future-protocol.md` describe una trama anterior (`MAGIC "TR"`). **La fuente vigente de la trama implementada es la de TRT-core V0.1 descrita arriba.**
