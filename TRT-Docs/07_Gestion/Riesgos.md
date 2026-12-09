# Riesgos

> Estado: Vigente (riesgos detectados al revisar los repositorios). Resumen de onboarding; el registro formal con probabilidad, impacto y responsable es [RISK_REGISTER](../08_Deliverables/RISK_REGISTER.md) (documento canónico).

| Riesgo | Impacto | Mitigación |
|---|---|---|
| El runtime general no compila en AVR (STL, memoria dinámica, 2 KB RAM) | Arduino Uno solo funciona con el runtime mínimo actual | Variante de memoria estática (`TRT_HAS_STL=0`) ya usada por el Uno; vigilar RAM/flash al añadir funciones |
| CRC16 no se calcula ni valida | Tramas corruptas no se detectan | Definir el algoritmo y activarlo en parser y encoder en ambos lados |
| Ruteo del PCB sin hacer | Retrasa la fabricación | Completar siguiendo el checklist de layout |
| PB8 compartido con BOOT0 | La placa arranca en DFU si no se configuran los option bytes | Configurarlos en el primer arranque |
| Documentación de hardware contradictoria (LDO, B2B 20 vs 16 pines) | Errores en BOM/ensamble | Confirmar con los esquemáticos y unificar los README |
| Documentos del CLI con protocolo distinto (`future-protocol.md`, trama V1) | Confusión al implementar | Tratar [Protocolo TRT](../02_Sistema/Protocolo_TRT.md) como fuente vigente; esos documentos son diseño/archivo (`TRT-cli/docs/archive`, `docs/design`) |
| Placas hijas sin firmware real (modos marcadores salvo analógico) | Hardware propio sin comportamiento | Implementar los modos por familia tras el hito 1.0.0 |
| Una placa con el modo equivocado lo sigue ejecutando | El modo puede manejar mal una placa hija distinta | Retorno al Modo Base ante MISMATCH (siguiente fase) |
| Lectura de HWID sin límite de intentos | Una línea inestable puede bloquear el arranque antes de TRT | Mitigado en STM32 (lectura acotada a 50 muestras y monitor de HWID cada 100 ms); revisar en Arduino y ESP32 |
| Bus I2C de módulos y descriptor aún no implementados (el encadenamiento entre placas sí, Fase 1) y HWID ya definido en D-09 | Bloquea las placas hijas autodescriptivas | Seguir [TRT_CHAINING_SPEC_v0.1](../08_Deliverables/TRT_CHAINING_SPEC_v0.1.md) |
| Errores de certificados de PlatformIO en redes corporativas | Falla la carga de firmware | Usar `truststore` (ya integrado en `upload.py`) |
