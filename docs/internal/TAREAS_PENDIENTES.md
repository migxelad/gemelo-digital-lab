# Tareas pendientes y punto de continuación

Etiquetas: [codex] constructor · [claude] inspector · [miguel] responsable · [A→B] A implementa, B valida. Ver agentes/AGENTS.md §8.

**Proyecto:** `gemelo-digital-lab`  
**Entorno:** TIA Portal V21 / S7-PLCSIM en VMware, NetToPLCsim TCP 102 y Machine Simulator Suite v5.  
**Estado contrastado con el repositorio:** 2026-12-12.  
**Fuente de tags:** captura vigente de PLC tags descrita en [CONTEXTO_MAESTRO.md](../../CONTEXTO_MAESTRO.md). Los mapas anteriores y el XML exportado por Factory I/O están obsoletos.

## Estado ya alcanzado

- [x] Retirar de seguimiento la escena antigua de Factory I/O y su XML de tags obsoleto.
- [x] Ordenar el contexto como `../../CONTEXTO_MAESTRO.md`, organizar los recursos visuales y añadir `.gitignore`.
- [x] Actualizar README y registrar la clasificación de altura al vuelo en `HITOS.md`.
- [x] Validar en la Watch Table que una caja L produce `FormatID = 3` sin detener la cinta.
- [x] Versionar `FC_HeightClassification.scl`: trigger `IN_Sensor_Presencia`, prioridad L→M→S, receta en `DB_Production.CurrentRecipe` y retención cuando no hay presencia.

**Pendiente de esta sección de repositorio:** subir la escena nativa actual de Machine Simulator y un backup comprimido de TIA Portal. Las carpetas están preparadas, pero esos archivos no se han proporcionado. Los dos MP4 actualmente en `docs/videos/` son placeholders de 2 bytes; reemplazarlos por las grabaciones originales.

## Próxima sesión — cerrar contadores de clasificación

### 1. Verificar el estado real del proyecto TIA

- [ ] [miguel+claude] Abrir `DB_Production`, `Main [OB1]`, `FC_HeightClassification [FC1]` y `typeRecipe` en la versión actual de TIA Portal.
- [x] [miguel+claude] Confirmar si `Count_Small`, `Count_Medium`, `Count_Large` y `Total_Inspected` existen ya en el DB. Si faltan, declararlos como `DINT` y exportar el cambio SCL/UDT o documentación compatible. *(2026-12-12: declarados como `DInt` en `DB_Production [DB1]` bajo `Static`, fuera de `typeRecipe`; nombres en TIA: `Count_small`, `Count_medium`, `Count_large`, `Total_Inspected`.)*
- [ ] [miguel+claude] Confirmar el uso previsto de `Lectura_Completada` (`%M10.1`) en el proyecto. No reasignar esta marca ni asumir que ya evita dobles conteos sin revisar OB1/FC1.

### 2. Implementar el conteo por formato

- [x] [codex→claude] Generar un único evento de conteo por caja, con detección de flanco positivo de `IN_Sensor_Presencia` (`%I10.3`) o una estrategia equivalente validada en la secuencia actual.
- [x] [codex→claude] Capturar el `FormatID` correspondiente a esa lectura y activar el contador ascendente del formato:
  - `FormatID = 1` → `CTU_Small` → `Count_Small`.
  - `FormatID = 2` → `CTU_Medium` → `Count_Medium`.
  - `FormatID = 3` → `CTU_Large` → `Count_Large`.
- [x] [codex→claude] Incrementar `Total_Inspected` una sola vez por caja clasificada (bloque `ADD` de 3 entradas en `Main [OB1]`).
- [ ] [miguel+claude] Definir e implementar el reset opcional (`R`) de los contadores y de `Total_Inspected`.
- [ ] [codex→claude] Mantener la llamada de clasificación y el mapa de E/S vigentes en [CONTEXTO_MAESTRO.md](../../CONTEXTO_MAESTRO.md); no reintroducir tags del mapa antiguo.

### 3. Validar el conteo en la simulación

- [x] [claude] Observar S, M y L en la Watch Table y comprobar un incremento por caja. *(2026-12-12: validado en aislado con S7-PLCSIM + Watch Table, `+1` por flanco positivo de `%I10.3`; pendiente la prueba dinámica de abajo.)*
- [ ] [claude] Validar los 3 `CTU` y `Total_Inspected` en bucle cerrado dinámico con Machine Simulator v5.
- [ ] [claude] Dejar la presencia activa durante varios ciclos PLC para comprobar que no se cuentan duplicados.
- [ ] [claude] Comprobar que el siguiente envase puede clasificarse y contarse sin limpiar la receta ni detener cintas.

## Después — dosificación y báscula

### Dosificación y actuadores

- [ ] [miguel+claude] Inspeccionar en Machine Simulator los actuadores reales del cabezal y el retenedor.
- [ ] [codex→claude] Añadir a la tabla PLC solo los tags y direcciones de actuadores que se confirmen en la escena y en TIA; respetar E/S de proceso a partir de `%Q10.0`.
- [ ] [codex→claude] Vincular la secuencia de llenado a `DB_Production.CurrentRecipe.FillTime` y validar el ciclo.
- [ ] [miguel+claude] Comprobar si el eje Z del pórtico XY es analógico (`NozzleTargetZ` en `typeRecipe`) o digital, para adaptar la cota de descenso del llenado a los formatos `S`, `M` y `L`.
- [ ] [codex→claude] Evitar la sobrescritura de `CurrentRecipe` mientras hay varias cajas en proceso (retención con `Blade Stop` o registro `DB_Tracking_FIFO`).

### Báscula dinámica y descarte

- [ ] [miguel+claude] Confirmar en TIA y Machine Simulator el tag de peso, tipo de dato, escala/unidad, tara y peso nominal objetivo por formato.
- [ ] [miguel+claude] Confirmar direcciones actuales para presencia/centrado, cinta de báscula, captura de peso y empujador. Las propuestas `%ID100`, `%I11.0`, `%Q10.2`, `%Q10.4` y `%Q10.5` del borrador recibido **no están validadas por la captura actual**; tratarlas como hipótesis hasta verificarlas.
- [ ] [codex→claude] Diseñar el secuenciador Ladder de entrada, parada y estabilización de 1.0 s con TON, evaluación y salida PASS/REJECT.
- [ ] [codex→claude] Implementar `FC_WeightEvaluation` en SCL comparando peso medido con el objetivo confirmado y `CurrentRecipe.Tolerance_g`.
- [ ] [claude] Validar PASS, REJECT, estabilización, reanudación de cinta y expulsión por el `WorkPart Destroyer`.

## Decisiones todavía abiertas

- [ ] [miguel] Resolver la numeración de estaciones: el contexto maestro llama a pesaje “Estación 4”, mientras que la lista original de Gemini lo enumera como “Estación 3”. Usar por ahora el nombre funcional “báscula dinámica”.
- [ ] [miguel] Elegir la cinemática de packaging final.
- [ ] [miguel] Planificar la transferencia y pruebas en un S7-1500 físico.

## Reglas vigentes

- El mapa de tags más reciente es el que aparece en [CONTEXTO_MAESTRO.md](../../CONTEXTO_MAESTRO.md); no usar direcciones anteriores no presentes en esa tabla.
- Las E/S digitales de proceso deben comenzar en Byte 10.
- Los cambios de arquitectura y memoria también deben quedar reflejados en `../../CONTEXTO_MAESTRO.md` y en `HITOS.md`.
- Seguir también las reglas de roles y ramas de [agentes/AGENTS.md §8](agentes/AGENTS.md#8-roles-de-agentes-y-reglas-anti-solapamiento).
