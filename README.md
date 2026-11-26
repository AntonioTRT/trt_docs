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
| [03_Hardware](TRT-Docs/03_Hardware/) | TRT_HW: placa base, módulos, identificación, esquemáticos, PCB, BOM. |
| [04_Software](TRT-Docs/04_Software/) | TRT-core (firmware), TRT-cli, entorno de desarrollo, bus I2C. |
| [05_Mecanica](TRT-Docs/05_Mecanica/) | Concepto mecánico y conexión magnética (pendiente). |
| [06_Marca](TRT-Docs/06_Marca/) | Identidad visual, logo, web (pendiente). |
| [07_Gestion](TRT-Docs/07_Gestion/) | Reglas de documentación, decisiones, riesgos. |
| [08_Deliverables](TRT-Docs/08_Deliverables/) | Entregables formales en inglés: requisitos, arquitectura, HWDD, SWDD, plan y resultados de pruebas, roadmap, riesgos, registro de cambios, especificación de encadenamiento (tabla de códigos HWID). |

## Estado del proyecto

**Hito Versión 1.0.0 (2026-11-26):** primer estado validado de la plataforma TRT. En una NUCLEO-L073RZ se validaron de extremo a extremo el runtime TRT-Core, el descubrimiento, el heartbeat, el reporte de HWID, la arquitectura de modos, la detección de MISMATCH y la actualización de firmware con `trt board update`, además del nuevo sistema de ayuda del CLI. No significa que todo esté terminado: las limitaciones abiertas están en [Modos y HWID](TRT-Docs/02_Sistema/Modos_y_HWID.md) y en `TRT-core/docs/release-1.0-readiness.md`.

## Estado de la documentación

Cada documento indica su estado al inicio: **Vigente** (basado en el código/diseño actual), **Parcial** o **Pendiente** (sin información en los repositorios; solo se deja la estructura). Los detalles técnicos finos viven en la carpeta `docs/` de cada repositorio y aquí solo se enlazan.
