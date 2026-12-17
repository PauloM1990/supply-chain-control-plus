# Supply Chain Control+ | Una decisión de abastecimiento que puedes probar

**¿Cómo le respondemos a un cliente si ya confirmamos su pedido, el stock disponible no alcanza para despacharlo completo y la reposición lleva varios días de atraso?** Este piloto conecta compras, inventario, ventas y despachos para que la persona a cargo pueda verificar las existencias, revisar la fecha de reposición y decidir si corresponde proponerle al cliente una entrega parcial. El flujo de trabajo se basa en decisiones de la operación de Rincón Verde. Para proteger la información comercial, la versión pública utiliza identificadores de SKU y valores de ejemplo para costos, precios, ventas y compras. Las cantidades y transacciones del caso se prepararon para probar las reglas del sistema. Los resultados que se muestran corresponden a pruebas ejecutadas sobre esos datos.

## Qué ve el usuario

En Power BI, el encargado identifica stock crítico, ubicación por lote, OC pendientes y pedidos web por despachar. Los especialistas reúnen información para decidir qué hacer. Inventario comprueba disponibilidad y conteos; Distribución revisa reservas y promesas; Compras evalúa cobertura y fechas. Una bandeja local conserva el aviso, el responsable que lo toma y la evidencia que permite cerrarlo.

## Una decisión explicada

En el caso OC-009, el sistema registra 115,52 L disponibles en dos ubicaciones. El stock de seguridad es 15 L. Para este SKU el libro carece de un conteo físico registrado. Una OC vencida no suma unidades disponibles. Si llega una solicitud de 120 L, faltan 4,48 L. En checkout, el piloto recomienda bloquear la confirmación hasta validar cobertura. Si el pedido ya fue confirmado excepcionalmente, el supervisor indicó verificar el saldo y acordar una entrega parcial con el cliente.

## Probar la regla pública

Necesitas Python 3 y el paquete openpyxl, importado por el evaluador compartido. Desde un entorno Python y una carpeta de trabajo:

```sh
git clone https://github.com/PauloM1990/smart-nursery-digital-supply-chain.git
cd smart-nursery-digital-supply-chain
python -m pip install openpyxl
python AI_Agents/demo_publica.py --pedido 120
python AI_Agents/test_oc009.py
```

El primer comando de Python que ejecuta la demo devuelve un saldo proyectado de −4,48 L, un faltante de 4,48 L y una recomendación para revisión. La prueba automática cubre cuatro escenarios. El evaluador funciona sin cuenta de Power BI, sin claves de IA y sin descargar el libro interno.

Prueba `python AI_Agents/demo_publica.py --pedido 110`. Quedan 5,52 L y la prioridad cambia porque se cruza el mínimo. Con `--pedido 1` quedan 114,52 L y corresponde un seguimiento ordinario. Para explorar otro negocio cambia también `--disponible` y `--seguridad`. Mantén todos los valores en la misma unidad.

## Tecnología y alcance

| Componente | Función | Evidencia disponible |
|---|---|---|
| Excel y Power Query | Registro de pedidos, movimientos, reservas y conteos | [Tres libros sintéticos descargables](../Excel/README.md); libros de operación en el entorno local |
| Power BI y DAX | Seis vistas operativas y comparación de dos cortes | [Proyecto de seis páginas descargable](../Power_BI/README.md) y prueba local de cuatro a tres pedidos pendientes tras un despacho |
| Python y SQLite | Especialistas por reglas, intercambio de evidencia y memoria de revisión | Evaluador y prueba pública de OC-009; memoria y especialistas completos probados localmente |
| n8n | Orquestación manual, deduplicación y seguimiento | [Prueba de atención WEB-005](../Testing/WEB-005-ciclo-de-despacho.md) |

## Cómo se definió el criterio

La IA apoyó el desarrollo. La lógica operativa proviene de decisiones del supervisor convertidas en reglas y casos de aceptación. Por ejemplo: reservar al confirmar una venta web; descontar físico al despachar; alertar desde el primer día de atraso; conservar una corrección con su contexto; exigir guía, salida física y liberación de reserva para cerrar el despacho. La memoria conserva decisiones explícitas. Los especialistas actuales ejecutan reglas deterministas.

## Cómo llevar el enfoque a otro proceso

1. Elegir una decisión concreta, quién responde por ella y el plazo.
2. Identificar qué datos la justifican, su unidad, su fecha de corte y qué evidencia podría faltar.
3. Definir la acción permitida al sistema y qué decisión requiere una persona.
4. Probar tres casos: operación normal, cruce de umbral y excepción. Repetir el mismo evento para verificar que no genere avisos duplicados.
5. Elegir la evidencia de cierre. Un despacho se verifica con su salida; una entrega al cliente necesita una confirmación posterior.

[Detalle de la prueba de compras](../AI_Agents/OC-009-decision-conjunta.md) · [Prueba unitaria](../AI_Agents/test_oc009.py) · [Política de publicación y uso](../README.md#licencia-y-uso)

## Seguridad y permisos

La prueba descargable calcula recomendaciones con los datos de ejemplo en el equipo de quien la ejecuta. No requiere credenciales ni conexión al vivero. Una copia se puede editar. Los cambios en esa copia no se trasladan al proyecto de origen. La redistribución y el uso de marca se rigen por la política del repositorio.

| Situación | Control del piloto o condición para operar |
|---|---|
| Compartir el caso | El ejemplo público contiene reglas y cantidades de prueba. Los libros maestros, historiales de decisiones, credenciales y rutas de trabajo quedan fuera del ejemplo. Un archivo de Power BI puede contener datos importados incluso si están ocultos en pantalla. |
| Un agente recomienda una compra o un cambio de promesa | El supervisor acepta, corrige o descarta la recomendación. Registrar su nombre en una prueba permite seguir la decisión. Para operar con varias personas hace falta verificar su identidad y autorizar el rol que puede aprobar. |
| Llega una planilla o un pedido externo | Para integrarlo en producción, validar campos, tipos, cantidades e identificadores, tratar notas como datos y bloquear fórmulas inesperadas. Un comentario de un pedido nunca concede permiso para contactar clientes o modificar stock. |
| Conectar n8n a una red | El servicio de prueba está pensado para uso local. Antes de exponerlo, exigir autenticación, conexión cifrada, permisos mínimos por integración y protección de credenciales. Mantener separadas las cuentas que consultan de las que pueden registrar movimientos. |
| Se reintenta un despacho | La prueba WEB-005 verifica el reintento sin avisos duplicados y exige evidencia para el cierre. En operación conviene además respaldar y probar la recuperación del registro de decisiones, con acceso limitado y un plazo de conservación. |
