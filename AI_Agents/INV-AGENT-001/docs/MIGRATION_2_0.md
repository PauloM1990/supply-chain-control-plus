# Migración a Supply Chain Control+ 2.0.0

El candidato del proyecto **2.0.0** emite el esquema de reporte **1.1** para `OPENING_BALANCE`. La versión del proyecto, `report_version` y la versión del componente Inventory Agent se gestionan por separado. El formato del sobre de historial conserva `history_format_version: 1`.

## Cambios para los consumidores

| Campo | Reporte 1.0 | Reporte 1.1 |
| --- | --- | --- |
| `metrics.totals_by_unit` | Ausente | Mapa por identificador de unidad, con cantidades físicas y disponibles como cadenas decimales |
| `metrics.physical_quantity_total` y `metrics.available_quantity_total` | Cadenas decimales | `null` con unidades mixtas, cadenas con una sola unidad y `"0"` sin posiciones |
| `positions` | Cantidades e identificadores de unidad por posición | Misma granularidad por SKU, lote, estado, ubicación y unidad |

El lector estricto de la entrega v1.0.0 rechaza el campo nuevo incluso si el reporte tiene una sola unidad. Con unidades mixtas también rechaza los dos valores nulos.

## Actualizar un lector

1. Valida los reportes 1.0 y 1.1 con el lector actualizado. Para 1.1 usa `metrics.totals_by_unit`. Mantén cada unidad separada y lee sus cantidades como decimales.
2. Si necesitas totales por unidad para un histórico 1.0, recalcúlalos desde `positions`, agrupando por `unit_of_measure_id`. Conserva el archivo original y distingue la salida derivada. Los totales escalares heredados pueden mezclar unidades.
3. Verifica el historial con `--history-check`. Un sobre 1.0 con huella válida queda `VERIFIED`. Un archivo 1.0 directo queda `LEGACY_UNCHECKSUMMED`. La verificación no modifica los archivos. El consumidor de valorización requiere un sobre verificado.
4. Valida el cambio con una apertura monounidad, una mixta y una vacía. Compara posiciones y resultados de negocio por unidad. La huella cambia si cambia el documento fuente.

## Activar el cambio y volver al flujo anterior

- Actualiza primero los lectores y prueba la emisión 1.1 en un historial de ensayo. En el piloto CPPM/n8n, inicia nuevas ejecuciones con IDs nuevos. Reutilizar un ID anterior con otra entrada devuelve `409 RUN_ID_CONFLICT`.
- Para completar o reintentar una ejecución anterior, conserva la apertura 1.0, sus entradas, la aprobación y la versión del ejecutor que produjo la huella original. Mantén aparte las ejecuciones nuevas y sus revisiones.
- Para volver al flujo anterior, restaura su configuración y conserva los historiales 1.1 para el lector actualizado. Evita reescribir reportes o agregar unidades incompatibles para fabricar un escalar 1.0.

No se distribuye un adaptador genérico. Una proyección explícita a 1.0 podría evaluarse para un consumidor confirmado que acepte exclusivamente una unidad. La proyección tendría que rechazar unidades mixtas.

## Pruebas del candidato

Desde el directorio `AI_Agents/INV-AGENT-001`:

```sh
python -m pip install -e '.[dev]'
python -m pytest -q tests/test_scc_qa_002.py
python -m pytest -q
```

Las regresiones cubren lectura y verificación de históricos 1.0 directos y con huella, convivencia con 1.1 sin reescritura, rechazo de alteraciones, emisión con inventario mixto, monounidad y vacío, y conciliación de 118 posiciones frente a INV-003.

En el piloto local se ejecutaron CPPM y n8n 2.50.7 con aperturas sintéticas equivalentes 1.0 y 1.1. Coincidieron los saldos y costos por lote. En ambos recorridos se verificaron la aprobación previa al recálculo y el reintento idempotente. Las evidencias detalladas y las bases del piloto permanecen en el entorno local.
