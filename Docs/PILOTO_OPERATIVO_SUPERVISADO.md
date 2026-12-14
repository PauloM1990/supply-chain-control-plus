# Piloto supervisado de pedidos e inventario

El escenario local permite que un operador registre un ajuste de inventario y un despacho de prueba. El reporte operativo y Power BI Desktop consultan la misma copia de Excel. Los agentes comunican el estado del pedido, las cantidades de la posición y las órdenes de compra vencidas. El panel se actualiza después de guardar el libro.

## Recorrido verificado

| Paso | Físico | Disponible | Reserva del pedido | Salida web |
| --- | ---: | ---: | ---: | ---: |
| Pedido pendiente en una posición sintética | 21 UN | 20 UN | 1 UN | 0 UN |
| Ajuste positivo de 2 UN en esa posición | 23 UN | 22 UN | 1 UN | 0 UN |
| Despacho de 1 UN y liberación de la reserva | 22 UN | 22 UN | 0 UN | 1 UN |

1. Guardar la copia de trabajo y ejecutar una lectura del reporte. Distribución muestra el pedido pendiente. Inventario presenta físico, disponible y reserva.
2. Registrar el ajuste positivo con un identificador propio, en la misma combinación de SKU, lote, ubicación, estado y unidad. Guardar y actualizar el informe.
3. Tomar el aviso como supervisor. Registrar fecha de despacho y guía. El pedido genera una sola salida física y libera la reserva. Volver a ejecutar el flujo y actualizar **Despachos web** e **Inventario al cierre**.
4. Repetir la lectura sobre el mismo estado. El despacho conserva su evidencia y el reintento no emite un evento nuevo.

La verificación local en n8n 2.50.7 registró el paso de **Pendiente** a **Despacho confirmado** con acuse y cero eventos duplicados. En Power BI Desktop, una consulta DAX cotejó los saldos iniciales y finales de la posición. Esta demostración usa transacciones simuladas, ejecución manual y una copia local del libro. Los archivos de trabajo y las bases de la prueba se conservan localmente.

## Siguiente etapa

El ejercicio de despacho es distinto de los cinco cierres supervisados. Para evaluar la ventana de corte se necesitan dos marcas automáticas por pedido, la creación en el origen y la primera llegada al sistema de cierre. La ventana propuesta compara 00:30 y 01:00 en `America/Santiago`. El criterio de aceptación incluye cinco fechas verificadas, cobertura por horario y un fallo controlado recuperado sin duplicados. Los tiempos de un canal comercial aún no se han medido.

El ejemplo descargable de los cierres diarios usa datos incorporados al modelo y tiene sus propias instrucciones. [Demostración de cierres con Power BI y n8n](PILOTO_CIERRES_POWER_BI_N8N.md) · [Caso WEB-005](../Automations/WEB-005-ciclo-de-despacho.md)
