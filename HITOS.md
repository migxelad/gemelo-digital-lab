Última actualización: 2026-12-12

# HITOS.md — Registro Cronológico del Proyecto

Este archivo registra el avance técnico del proyecto de forma estrictamente incremental. Las nuevas entradas se añaden siempre al final del documento.

---

## 2026-11-01 — Migración a Machine Simulator v5 y Consolidación HIL Base

- **Qué funciona ahora:**
  - Lazo de comunicación verificado entre Machine Simulator Suite v5 (Host PC) y VMware Workstation (TIA Portal V21 + S7-PLCSIM V21) mediante NetToPLCsim en puerto TCP 102.
  - Bucle Hardware-in-the-Loop (HIL) bidireccional probado: pulsador físico en protoboard con ESP32 (Modbus TCP, puerto 502) comanda la marcha de la simulación 3D; eventos virtuales conmutan el relé de 5V y LED de señalización física en mesa.
  - Lógica secuencial KOP de la Fase 1 (Buffer Station / Dosificación) validada y respaldada en vídeo demostrativo.

- **Qué cambió en el mapa de E/S o en bloques:**
  - Mapeo de memoria consolidado bajo la **Regla del Byte 10** (`%I10.0` y `%Q10.0` en adelante).
  - Variables analógicas de pesaje asignadas a `%ID100` (formato Real en kg directos).

- **Decisiones tomadas y por qué:**
  - Adopción definitiva de **Machine Simulator Suite v5** frente a Factory I/O por flexibilidad para importar modelos CAD 3D (`.obj`), edición libre de físicas y reducción de costes de licencia.
  - Distribución de agentes IA: Gemini Pro (arquitectura y master plan), Claude Code/Sonnet (desarrollo OT en SCL/Ladder), Gemini Notebook / NotebookLM (memoria grounded) y ChatGPT (sincronización auxiliar Git).

- **Pendiente / siguiente paso:**
  - Desarrollo de la **Fase 2: Estación de Inspección Híbrida** (secuenciador GRAFCET y función SCL para lectura analógica de peso `%ID100` y clasificación por matriz de altura S/M/L).

- **Archivos tocados:**
  - `CONTEXTO_MAESTRO.md`
  - `AGENTS.md`
  - `HITOS.md`
  - `README.md`

## 2026-11-03 — Validación de clasificación de altura al vuelo

- **Qué funciona ahora:** Clasificación S/M/L sin parada de cinta en Machine Simulator v5; comunicación con TIA Portal V21 / S7-PLCSIM mediante NetToPLCsim TCP 102 (Rack 0, Slot 1) en la IP validada `192.168.15.138`. La caja L conmuta `FormatID` a 3 en la Watch Table. `FC_HeightClassification` actualiza la receta activa y la conserva sin presencia.
- **Qué cambió en el mapa de E/S o en bloques:** Trigger cenital `IN_Sensor_Presencia` en `%I10.3`; fotocélulas S/M/L en `%I10.4`–`%I10.6`. OB1 acciona continuamente `Cinta1` (`%Q10.0`) y `Cinta2_DeteccionSize` (`%Q10.1`) y llama incondicionalmente a FC1. La FC prioriza L→M→S y actualiza `DB_Production.CurrentRecipe`.
- **Decisiones tomadas y por qué:** Se suprime el TON de parada en altura para evitar interrupciones mecánicas; la prueba observada en escena confirma la conmutación durante el avance. La parada de 1.0 s se reserva a la báscula para estabilizar la medida.
- **Pendiente / siguiente paso:** Crear tres contadores CTU por formato; integrar báscula con parada TON de 1.0 s; armonizar el mapa global, ya que las asignaciones anteriores de `IN_Sensor_BufferPre` (%I10.3) y `OUT_BladeStop` (%Q10.1) colisionan con las nuevas señales de altura y segunda cinta.
- **Archivos tocados:** `CONTEXTO_MAESTRO.md` y `HITOS.md` (documentación actualizada en este commit); proyecto TIA Portal `SortreingByWeight.zap21` (OB1, FC_HeightClassification [FC1], `typeRecipe` [UDT1]) y escena Machine Simulator v5 (pórtico y sensor cenital), según el hito aportado.

## 2026-11-03 — Versionado de FC_HeightClassification en SCL

- **Qué funciona ahora:** La lógica de clasificación S/M/L queda guardada como archivo SCL de texto en el repositorio y descrita en el contexto maestro.
- **Qué cambió en el mapa de E/S o en bloques:** Se añadió `tia_portal/exports/scl/FC_HeightClassification.scl`, con trigger `IN_Sensor_Presencia`, prioridad L→M→S y actualización de `DB_Production.CurrentRecipe`.
- **Decisiones tomadas y por qué:** El SCL se versiona por separado del contexto para facilitar revisión e importación a TIA Portal. Se normalizó `Tolereance_g` como `Tolerance_g`, nombre registrado en el UDT.
- **Pendiente / siguiente paso:** Importar/comparar el archivo con FC1 en TIA Portal y confirmar compilación; implementar los CTU de producción y la lógica de estabilización de báscula.
- **Archivos tocados:** `tia_portal/exports/scl/FC_HeightClassification.scl`, `CONTEXTO_MAESTRO.md`, `HITOS.md`.

## 2026-11-03 — Actualización de tags PLC según captura de TIA Portal

- **Qué funciona ahora:** Queda registrada como vigente la tabla visible de `PLC_1 [CPU 1511-1 PN]`: `Cinta1`, `Cinta2_HeightSize`, sensores de altura, trigger de presencia y `Lectura_Completada`, además de las marcas internas mostradas.
- **Qué cambió en el mapa de E/S o en bloques:** `%Q10.1` se identifica como `Cinta2_HeightSize`; `%I10.3` como `IN_Sensor_Presencia`; `%I10.4`–`%I10.6` como sensores S/M/L; `%M10.1` como `Lectura_Completada`. La tabla anterior del contexto se sustituyó por los tags confirmados en la captura.
- **Decisiones tomadas y por qué:** La captura más reciente prevalece sobre los mapas anteriores. Las señales que no aparecen en ella se consideran no confirmadas y no se les asignan direcciones por inferencia.
- **Pendiente / siguiente paso:** Actualizar el código SCL/OB1 para usar exactamente `Cinta2_HeightSize` y definir con una captura o exportación vigente los tags de Buffer, Blade Stop, pesaje y resto de estaciones antes de programarlos.
- **Archivos tocados:** `CONTEXTO_MAESTRO.md`, `HITOS.md`.

## 2026-11-03 — Reorganización del repositorio y retirada de artefactos de Factory I/O

- **Qué funciona ahora:** La raíz queda centrada en instrucciones, contexto, bitácora y configuración del firmware. El contexto canónico queda bajo `CONTEXTO_MAESTRO.md`; la fuente SCL sigue disponible en su carpeta de exportaciones.
- **Qué cambió en el mapa de E/S o en bloques:** No se modificaron direcciones ni lógica PLC. Se conservan en la documentación los tags vigentes de la captura de TIA Portal.
- **Decisiones tomadas y por qué:** Se retiraron la escena antigua `.factoryio` y la exportación XML generada por Factory I/O, cuyas direcciones no cumplen el mapa vigente. Los recursos se agruparon por tipo. Los dos MP4 que estaban en raíz tenían el mismo blob de solo 2 bytes, por lo que se movieron sin alterar su contenido, pero deben reemplazarse por grabaciones válidas.
- **Pendiente / siguiente paso:** Subir la escena nativa actual de Machine Simulator y un backup comprimido de TIA Portal en `tia_portal/project_backup/`; reemplazar los MP4 vacíos por los vídeos originales. Revisar el firmware HIL contra la configuración actual de ESP32/Modbus antes de presentarlo como integración activa.
- **Archivos tocados:** `.gitignore`, `README.md`, `AGENTS.md`, `CONTEXTO_MAESTRO.md`, `HITOS.md`, `src/main.cpp`; reubicados los vídeos y el diagrama; retirados los dos artefactos obsoletos de Factory I/O.

## 2026-11-03 — Priorización de tareas y continuación del proyecto

- **Qué funciona ahora:** Queda consolidada la clasificación S/M/L al vuelo y la fuente SCL versionada. La limpieza estructural del repositorio está registrada.
- **Qué cambió en el mapa de E/S o en bloques:** Sin cambios de E/S ni de lógica PLC; se crea `TAREAS_PENDIENTES.md` contrastado con los tags vigentes.
- **Decisiones tomadas y por qué:** Se marcan como realizadas las tareas ya reflejadas en commits. Las direcciones de peso, báscula y actuadores propuestas por Gemini se dejan sin confirmar porque no aparecen en la captura PLC actual. La siguiente sesión empezará verificando DB/OB1 y cerrando contadores por formato sin doble conteo.
- **Pendiente / siguiente paso:** Implementar y probar CTU S/M/L y total; después confirmar actuadores y secuencia de dosificación, y diseñar la báscula con tipos, unidades y direcciones verificados.
- **Archivos tocados:** `TAREAS_PENDIENTES.md`, `CONTEXTO_MAESTRO.md`, `README.md`, `HITOS.md`.

---

## 2026-12-12 — Contadores de producción (CTU) y totalizador en Estación de Altura

- **Qué funciona ahora:**
  - Conteo unitario por formato (`Count_small`, `Count_medium`, `Count_large`) y totalizador acumulado (`Total_Inspected`) en `DB_Production [DB1]` (tipo `DInt`), validados en S7-PLCSIM mediante `Watch Table` con monitorización online.
  - Verificación de las tres combinaciones de sensores de altura (`%I10.3 + %I10.4` -> `FormatID = 1`; `+ %I10.5` -> `FormatID = 2`; `+ %I10.6` -> `FormatID = 3`) con incremento exacto de `+1` por flanco positivo y rearme correcto al bajar `%I10.3` a `FALSE`.
- **Qué cambió en el mapa de E/S o en bloques:**
  - **`DB_Production [DB1]`:** Añadidas bajo `Static` (fuera de `"typeRecipe"` / `CurrentRecipe`) las variables `Count_small`, `Count_medium`, `Count_large` y `Total_Inspected` (`DInt`, `Start value = 0`, `Setpoint` desmarcado).
  - **`Main [OB1]`:** Segmento de contaje debajo de `FC_HeightClassification` con flanco positivo `|P|` sobre `"IN_Sensor_Presencia"` (`%I10.3`) y marca booleana auxiliar exclusiva, 3 comparadores `CMP ==` (`FormatID == 1 / 2 / 3`), 3 bloques `CTU` (`DInt`) hacia `DB_Production` y segmento inferior con bloque `ADD` (`DInt`, 3 entradas) hacia `Total_Inspected`.
  - **Backup:** Proyecto archivado localmente en formato `.zap21` dentro de la carpeta compartida `Factory-VM`.
- **Decisiones tomadas y por qué:**
  - Mantener los contadores fuera del UDT `"typeRecipe"` para separar parámetros de la pieza actual de métricas globales de producción.
  - Validar la lógica en aislado (`Watch Table` + PLCSIM) antes de conectar Machine Simulator v5.
  - Registrado requisito de diseño para Estación 2: descenso del eje Z a distinta cota según formato (`S`, `M`, `L`) y control de concurrencia sobre `CurrentRecipe`.
- **Pendiente / siguiente paso:**
  - Validar los 3 `CTU` y `Total_Inspected` en bucle cerrado dinámico con Machine Simulator v5.
  - Revisar control del eje Z del pórtico XY en Machine Simulator y continuar con Estación 3 (báscula dinámica + Quality Engine).
- **Archivos tocados:**
  - `HITOS.md`, `TAREAS_PENDIENTES.md`, `CONTEXTO_MAESTRO.md` (y proyecto TIA Portal archivado localmente en `.zap21`).
