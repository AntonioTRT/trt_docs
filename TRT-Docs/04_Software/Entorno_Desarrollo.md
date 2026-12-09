# Entorno de desarrollo

> Estado: Vigente. Detalle: `TRT-core/docs/development-environment.md`, `TRT-core/tools/README.md`, `TRT-cli/QUICKSTART.md`.

## TRT-cli

```bash
cd TRT-cli
pip install -e .
trt discover
trt board info 101
trt listen
pytest
```

## TRT-core: cargar un sketch Arduino

1. Instalar: `python -m pip install platformio truststore python-certifi-win32` (Python 3.10+).
2. Editar las constantes al inicio de `TRT-core/tools/upload.py` (`COM_PORT`, `PROJECT`, `BOARD`, `BOARD_ID`, `FW_VERSION`…).
3. Ejecutar `python tools/upload.py`.

La herramienta no toca el sketch original: genera un proyecto aislado en `.trt-build/<proyecto>/`, compila y sube. Si todo sale bien añade una fila a `build_registry.csv` (ID de build, placa, versión, commit).

En redes corporativas con inspección SSL, `truststore` resuelve los errores de certificados de PlatformIO.

## TRT-core: simulador y pruebas

Se construyen con CMake (`TRT-core/trt-core/CMakeLists.txt`); el simulador implementa los comandos V0.1 sin hardware.

## STM32

Proyecto STM32CubeIDE `TRT-core/TRT-stm32/am modulation` (CMake). `trt flash stm32` requiere STM32CubeProgrammer (`STM32_Programmer_CLI`), Arm GNU Toolchain (`arm-none-eabi-gcc`) y CMake (`cmake`) en el `PATH`; si faltan, el CLI usa los que trae STM32CubeIDE en `C:\ST`. Flujo validado: compilar, grabar, verificar, reiniciar, esperar el arranque y verificar modo/HWID.

```bash
trt list-modes stm32
trt build stm32 mode_0002_analog
trt flash stm32
# NUCLEO-L476RG: añadir --board nucleo-l476rg a build/flash (por defecto nucleo-l073rz)
trt board update 201      # o, directamente: elige, compila, graba y verifica el modo según el HWID
```

## Verificación rápida de todo el flujo

Cargar un sketch en un Arduino → `trt listen` (debe verse `Board <BOARD_ID>: HEARTBEAT` cada segundo) → `trt discover` → `trt board info <BOARD_ID>`.

`trt listen` valida firmware, carga, transporte y runtime; `trt discover` valida la identidad. Ver `Arquitectura_CLI.md`.

## Comandos de desarrollo

`trt --dev` (debe ser el primer argumento) lista comandos ocultos de desarrollo; p. ej. `trt board hwid-pins [--platform stm32|arduino|esp32]` muestra los pines HWID de un perfil de placa. Arduino: `trt build arduino <modo>` y `trt flash arduino uno [modo]`; ESP32: solo `tools/upload.py` (sin modos ni HWID, PLANIFICADO). Ver `TRT-cli/docs/cli-reference.md`.
