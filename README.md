# Documentación TRT

**TRT** (*Tool Runtime Terminal*) es un framework para controlar hardware embebido desde un PC. Se compone de tres módulos:

| Módulo | Carpeta | Qué es |
|---|---|---|
| TRT-cli | `TRT-cli` | Herramienta de línea de comandos (Python) que corre en el PC. |
| TRT-core | `TRT-core` | Runtime de firmware (C++) que corre dentro de las placas. |
| TRT_HW | `TRT_HW` | Diseño de hardware (KiCad): placa base y placas hijas. |

Se comunican así: `TRT-cli  →  Protocolo TRT  →  TRT-core (firmware)  →  TRT_HW (hardware)`.

## Cómo leer esta documentación

Para entender el framework en 15 minutos, lee en este orden:

1. [Descripción del proyecto](TRT-Docs/01_Proyecto/Descripcion_Proyecto.md)
2. [Arquitectura del sistema](TRT-Docs/02_Sistema/Arquitectura_Sistema.md)
3. [Glosario](TRT-Docs/02_Sistema/Glosario.md)
4. [Modos, HWID y actualización de firmware](TRT-Docs/02_Sistema/Modos_y_HWID.md)
5. [Visión por módulos (SysDD)](TRT-Docs/02_Sistema/SysDD.md)
6. El documento del módulo en el que vayas a trabajar (ver índice).

## Índice

| Carpeta | Contenido |
|---|---|
| [01_Proyecto](TRT-Docs/01_Proyecto/) | Descripción, alcance, fuera de alcance, roadmap, nombre. |
| [02_Sistema](TRT-Docs/02_Sistema/) | Arquitectura global, glosario, protocolo TRT, modos y HWID, requisitos, visión por módulos. |
| [03_Hardware](TRT-Docs/03_Hardware/) | TRT_HW: placa base, módulos, identificación, esquemáticos, PCB, BOM (planificado). |
| [04_Software](TRT-Docs/04_Software/) | TRT-core (firmware), TRT-cli, entorno de desarrollo, enlace I2C de encadenamiento. |
| [05_Mecanica](TRT-Docs/05_Mecanica/) | Concepto mecánico y conexión magnética (pendiente). |
| [06_Marca](TRT-Docs/06_Marca/) | Identidad visual, logo, web (pendiente). |
| [07_Gestion](TRT-Docs/07_Gestion/) | Reglas de documentación, decisiones, riesgos (resumen; formal en 08). |
| [08_Deliverables](TRT-Docs/08_Deliverables/) | Entregables formales en inglés: requisitos, arquitectura, HWDD, SWDD, plan y resultados de pruebas, roadmap, riesgos, registro de cambios, especificación de encadenamiento (tabla de códigos HWID). |

## Estado del proyecto

**Hito Versión 1.0.0 (2026-11-26):** primer estado validado de la plataforma TRT. En una NUCLEO-L073RZ se validaron de extremo a extremo el runtime TRT-Core, el descubrimiento, el heartbeat, el reporte de HWID, la arquitectura de modos, la detección de MISMATCH y la actualización de firmware con `trt board update`, además del nuevo sistema de ayuda del CLI. No significa que todo esté terminado: las limitaciones abiertas están en [Modos y HWID](TRT-Docs/02_Sistema/Modos_y_HWID.md) y en `TRT-core/docs/release-1.0-readiness.md`.

Después del hito: soporte de la NUCLEO-L476RG, HWID vigilado en marcha, encadenamiento de placas por I2C (Fase 1 y un salto de la Fase 2 en STM32; Arduino Uno como esclavo), Modo Base y HWID en Arduino y comandos de desarrollo ocultos (`trt --dev`). Plataformas: STM32 y Arduino validadas; ESP32 con runtime existente e integración PLANIFICADA.

## Estado de la documentación

Cada documento indica su estado al inicio: **Vigente** (basado en el código/diseño actual), **Parcial** o **Pendiente/PLANIFICADO** (sin información en los repositorios; solo se deja la estructura).

### Clasificación

| Clase | Significado | Documentos |
|---|---|---|
| ACTIVO | Implementado y usado | 01_Proyecto (Descripción, Alcance, Fuera de alcance, Nombres, Roadmap); 02_Sistema (Arquitectura, Glosario, Modos y HWID, Protocolo TRT, Requisitos, SysDD); 03_Hardware (HWDD, HW_ID, Esquemáticos, Arquitectura de módulos y PCB: parciales); 04_Software (Arquitectura CLI/Firmware, Entorno, SWDD, Protocolo I2C: parcial); 07_Gestion; 08_Deliverables (línea base 2026-11-26; registros históricos TEST_RESULTS, TEST_REPORT y CHANGE_DESIGN_REVISION se conservan por trazabilidad) |
| LEGACY | Antiguo pero necesario | Informe parcial de pruebas del 2026-10-30 dentro de `TEST_REPORT.md`; proyecto PlatformIO STM32 (`TRT-stm32/src`, ver TRT-core) |
| OBSOLETO | Reemplazado y sin uso | Ninguno en este repositorio (`99_Archivo/` no existe todavía). La decisión D-08 (path IDs) de la especificación de encadenamiento quedó superada por el modelo de direcciones x01/x02–x09 y está marcada en el propio documento |
| PLANIFICADO | Futuro, no implementado | BOM; 05_Mecanica; 06_Marca; descriptor y bus de módulos; ESP32 (modos/HWID); retorno al Modo Base ante MISMATCH; CRC16; Board ID; placas hijas |

**Documentos canónicos:** los entregables de `08_Deliverables/` (HWDD, SWDD, ROADMAP, RISK_REGISTER, ARCHITECTURE, REQUIREMENTS) son la fuente formal; los resúmenes en español de 01–07 (p. ej. `03_Hardware/HWDD.md`, `04_Software/SWDD.md`, `01_Proyecto/Roadmap.md`, `07_Gestion/Riesgos.md`) enlazan a ellos. Los detalles técnicos finos viven en la carpeta `docs/` de cada repositorio y aquí solo se enlazan.
