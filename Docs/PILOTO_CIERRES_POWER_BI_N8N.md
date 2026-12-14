# Piloto de cierre diario con Power BI y n8n

## Demostración en Power BI

La captura del README corresponde al informe local de prueba. La copia de demostración incorpora el tema base requerido por el informe. Se verificaron la apertura y el refresco de ambas páginas en Power BI Desktop, con cinco cortes y cuatro transiciones sin diferencias.

Abre [Cierres_Piloto.pbip](../Power_BI/Cierres_Piloto/Cierres_Piloto.pbip) como proyecto en Power BI Desktop y selecciona **Actualizar**. El proyecto contiene dos páginas con datos sintéticos incluidos en el modelo. La consulta [Conciliación de cinco cortes](../Power_BI/Cierres_Piloto/Cierres_Piloto.SemanticModel/DAXQueries/Conciliacion%20de%20cinco%20cortes.dax) comprueba el arrastre por SKU, lote, estado, ubicación y unidad.

| Cierre simulado | Unidades | Litros |
| --- | ---: | ---: |
| 4 de diciembre de 2026 | 15 | 2,50 |
| 5 de diciembre de 2026 | 13 | 4,00 |
| 6 de diciembre de 2026 | 12 | 4,00 |
| 7 de diciembre de 2026 | 12 | 4,50 |
| 8 de diciembre de 2026 | 10 | 4,50 |

En el piloto local, Power BI Desktop completó cinco actualizaciones separadas, con 4, 12, 20, 28 y 36 filas acumuladas. Los cuatro arrastres conciliaron cuatro posiciones cada uno y cero diferencias. La página **Cierres de pedidos web** muestra por separado la revisión vigente y la anterior para cada fecha. El cierre simulado del día 7 pasó de un pedido a dos al registrar un pedido tardío.

## Corte de pedidos web

El piloto usa un panel Excel de carga manual. La hora del pedido determina su fecha comercial en `America/Santiago`. La hora de registro determina si queda disponible en el cierre inicial. Un pedido registrado a partir de medianoche conserva su fecha de origen. Una llegada posterior al cierre genera una revisión vinculada a la anterior. El registro de un pedido web no genera por sí mismo un movimiento de inventario.

El ejemplo público usa [cuatro pedidos sintéticos](../Automations/SCC-OPS-001/pedidos-sinteticos.json) y [el servicio de demostración](../Automations/SCC-OPS-001/corte_web.py). Desde la raíz del repositorio, usa Python 3.10 o posterior y una base SQLite nueva. En Windows puede ser necesario instalar `tzdata` para resolver `America/Santiago`.

```text
python Automations/SCC-OPS-001/corte_web.py --database cierre-demo.sqlite --observed-at 2026-12-08T00:30:00-03:00
python Automations/SCC-OPS-001/corte_web.py --database cierre-demo.sqlite --observed-at 2026-12-08T00:45:00-03:00
python Automations/SCC-OPS-001/corte_web.py --database cierre-demo.sqlite --observed-at 2026-12-08T00:46:00-03:00
```

Las tres ejecuciones muestran el cierre original, la revisión por llegada tardía y la reutilización de esa revisión. Para probar el [workflow n8n](../Automations/SCC-OPS-001-corte-web-piloto.json), inicia el mismo servicio con `--serve` y ejecuta manualmente el workflow desde un n8n local con acceso a `127.0.0.1:8768`. La hora programada de las 00:30 es un parámetro del piloto y el workflow importable está inactivo.

## Estado

Se probaron localmente publicación atómica, preservación del último corte válido, reintentos idempotentes, aprobación humana previa al recálculo de costos y restauración del historial SQLite. Power BI Desktop se actualizó de forma manual. La activación programada queda pendiente de medir la disponibilidad real de los pedidos y acordar la operación del vivero.

## Prueba local de exportación del historial

El 7 de diciembre de 2026 se probó en Windows, con pedidos sintéticos y solicitudes HTTP directas al lector local, la actualización del JSON que consume Power BI. Con el archivo abierto, el lector respondió HTTP 503, conservó la última exportación y guardó la revisión pendiente en SQLite. Tras liberar el archivo, el reintento publicó la segunda revisión sin duplicarla. La base quedó con dos revisiones y pasó la comprobación de integridad.

En una ejecución local posterior pasó el recorrido manual con n8n 2.50.7. Una consulta DAX tras importar el JSON recién exportado confirmó tres revisiones con la misma fecha, número, recuentos y huella que el servicio y SQLite. La programación del flujo sigue desactivada. El ejemplo público enlazado arriba es autónomo y conserva su alcance de demostración.

El ensayo de ajuste de inventario y despacho se documenta en el [piloto supervisado de pedidos e inventario](PILOTO_OPERATIVO_SUPERVISADO.md).
