# Execution Report — INV-AGENT-001

El CLI emite el esquema de reporte 1.1 para saldo de apertura. Los archivos históricos 1.0 siguen siendo legibles.

Consulta la [guía de migración a Supply Chain Control+ 2.0.0](MIGRATION_2_0.md) para actualizar un lector y comprobar la integridad del historial.

## Cambios del esquema 1.1

- El reporte registra las dos fuentes realmente leídas, maestro y apertura. Vincula el hash a su clave aunque cambie el orden de la solicitud. Las claves publicadas son `DATA_MODEL_V1_5` e `INV_003_V2_2`. Los manifiestos de pruebas y ejecuciones anteriores pueden usar `MODEL`/`OPENING` o `SYN_MODEL`/`SYN_OPENING`. Las fuentes de contexto pueden coexistir en la solicitud. Se rechazan claves duplicadas, roles sin clave y más de una clave para un mismo rol.
- `metrics.totals_by_unit` se indexa por `UnidadMedidaID`. Cada valor contiene `physical_quantity` y `available_quantity` como cadenas decimales. Los dos campos escalares antiguos son `null` cuando hay varias unidades, cadenas decimales con una sola unidad y `"0"` si no hay posiciones. Los consumidores del esquema 1.1 deben usar los valores por unidad.
- El lector conserva los valores antiguos de un reporte 1.0, incluidos sus posibles totales mixtos. Si falta `totals_by_unit`, su valor en memoria es `None`. La verificación de SHA-256 utiliza el JSON almacenado y no modifica el archivo original. Los lectores de v1.0.0 con esquema estricto requieren la actualización para leer reportes 1.1.
- `FechaHora` sin offset en INV-003 se interpreta en `America/Santiago`. El corte y los movimientos se comparan en UTC y el instante exacto de corte se incluye. Una hora local ambigua o inexistente se rechaza explícitamente. En Windows, `tzdata` proporciona la base IANA que usa `zoneinfo`.

## Contenido
- Identidad del agente, versión, identificador de ejecución y escenario.
- Estado de ejecución, fecha de corte y fecha de generación con zona horaria explícita.
- Manifiesto de fuentes: nombre, versión, clave y huellas SHA-256 antes/después de la lectura.
- Indicador de verificación de lectura sin cambios cuando las huellas coinciden.
- Métricas disponibles: movimientos procesados, posiciones reconstruidas, cantidades físicas y disponibles por unidad.
- Alertas estructuradas asociadas a la ejecución.
- Notas de alcance y limitaciones.

## Estados
| Estado | Significado |
|---|---|
| COMPLETED | Ejecución completada sin alertas de advertencia/bloqueo |
| COMPLETED_WITH_WARNINGS | Completada con alertas no bloqueantes |
| BLOCKED | Existe al menos una alerta marcada como bloqueante |
| FAILED | Reservado para una futura capa de orquestación que capture fallos |

El constructor actual produce reportes de ejecuciones completadas; los errores que interrumpen el motor siguen propagándose como excepciones. No se debe interpretar FAILED como ya implementado en el CLI.

## Límites explícitos
- Constructor inicial exclusivo para `OPENING_BALANCE`.
- No calcula valorización, IVA ni CPPM.
- No genera alertas automáticamente ni modifica las reglas del catálogo.
- No guarda reportes en archivos, bases de datos ni servicios externos.
- No registra duración ni número de validaciones porque esos datos aún no son medidos por el motor.
- Las rutas locales de los archivos fuente no se incluyen en el reporte; se registran sus huellas y metadatos declarados.
