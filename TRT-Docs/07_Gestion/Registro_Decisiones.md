# Registro de decisiones

> Estado: Vigente (registro histórico: no se borran entradas). Las decisiones D-xx de la especificación y las del apartado de decisiones de [ARCHITECTURE](../08_Deliverables/ARCHITECTURE.md) numeran por separado. Decisiones inferidas de la documentación de los repositorios; añadir fecha cuando se conozca.

| # | Decisión | Motivo |
|---|---|---|
| 1 | La placa es autónoma y el bucle principal no bloquea | Funcionar sin host y procesar entradas en tiempo real |
| 2 | Comandos piden intención, no manejan hardware | La máquina de estados mantiene el comportamiento determinista |
| 3 | Trama V0.1 congelada | Evitar ambigüedad entre CLI, simulador y placas |
| 4 | V0.1 sin comandos de periféricos | Validar primero descubrimiento e identidad |
| 5 | Capacidades declaradas por la placa; el CLI no filtra por placa | Un solo CLI para todas las placas |
| 6 | Orden de validación: simulador → Arduino → ESP32/STM32 | Reducir riesgo del protocolo antes del hardware |
| 7 | Un único código de TRT-core con flags de compilación (sin versión "lite") | Evitar bifurcar el runtime por la RAM de AVR |
| 8 | STM32 se compila con STM32CubeIDE y TRT-core entra como librería | CubeIDE es el entorno validado; no duplicar su build |
| 9 | `upload.py` genera un proyecto aislado en `.trt-build/` | No modificar los sketches originales |
| 10 | CLI en capas (comandos → servicios → protocolo → transporte) | Aislar la lógica de la UI y del transporte |
| 11 | Carrier board con bit PB8/BOOT0 forzado por option bytes | PB8 es SCL con pull-up y arrancaría en DFU |
| 12 | (2026-11) Terminología congelada: dirección de placa, Board ID, HWID, modo | Evitar confundir cómo se habla con la placa, qué placa base es, qué placa hija tiene y qué firmware corre |
| 13 | (2026-11) "Programas" pasan a ser **modos** `mode_<ID>_<nombre>`, con ID = código HWID de D-09 | Un mismo ID significa la misma placa hija en todas las plataformas; la tabla HWID de la especificación de encadenamiento manda |
| 14 | (2026-11) Modo Base `0000` en toda imagen como runtime de recuperación y mantenimiento | Poder descubrir, diagnosticar y actualizar siempre una placa |
| 15 | (2026-11) Actualización dirigida por el PC: `trt board update` compara HWID y modo, compila, graba, reinicia y verifica | Validar el flujo de producción antes de tener bootloader |
| 16 | (2026-11) Ayuda del CLI en tres niveles y comandos simulados ocultos | Que un usuario nuevo entienda el flujo en segundos |
| 17 | (2026-11-26) Hito Versión 1.0.0 con limitaciones documentadas | Congelar una línea base validada antes de la siguiente fase |
| 18 | (2026-12) Direcciones de placa deterministas x01 / x02–x09 en lugar de los path IDs de D-08 de la especificación de encadenamiento; el enlace I2C usa la dirección oculta `0x10` | El usuario escribe solo direcciones TRT (`trt board info 202`); ver `TRT-core/docs/addressing.md` |
| 19 | (2026-12) HWID vigilado en marcha (muestras cada 100 ms, 3 iguales) y lectura de arranque acotada | Seguir un cambio de placa hija sin reiniciar y no bloquear el arranque |
| 20 | (2026-12) Perfiles de placa STM32 (`--board nucleo-l073rz`, `nucleo-l476rg`) y comandos de desarrollo ocultos (`trt --dev`) | Varias NUCLEO con el mismo proyecto; herramientas de desarrollo fuera de la ayuda de usuario |
