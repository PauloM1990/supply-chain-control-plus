# Supply Chain Control+ | Compras, inventario, ventas y despachos

Supply Chain Control+ es un proyecto demostrativo terminado de arquitectura de datos y analítica de la cadena de suministro para el caso del Vivero Rincón Verde. Incluye un tablero de Power BI de seis páginas con datos sintéticos, tres libros de Excel y un caso de decisión de abastecimiento que se puede ejecutar en Python.

El caso OC-009 muestra cómo usar el stock disponible, las reservas y las fechas de las órdenes de compra para decidir si se puede comprometer una entrega.

**[Explorar el tablero de seis páginas (ZIP)](Power_BI/Control_Tower_Power_BI.zip)** · **[Probar la decisión OC-009](AI_Agents/README.md#probar-la-decisión-oc-009)**

## Prueba el piloto en cinco minutos

**[Descargar el ZIP de práctica](https://github.com/PauloM1990/supply-chain-control-plus/raw/refs/heads/main/Releases/Piloto-Supply-Chain-Control-v2.0.0.zip)** · [Ver el recorrido y los resultados](Docs/PILOTO_OPERATIVO_SUPERVISADO.md)

Extrae el ZIP y abre `EMPIEZA-AQUI.md`. Cambia un dato en el Excel sintético, ejecuta `Leer-agentes.cmd` y actualiza Power BI para comprobar el antes y el después. Requiere Windows, Excel y Power BI Desktop, además de Python 3.10 o posterior. La primera ejecución instala una dependencia desde PyPI.

## Archivos del caso demostrativo

| Qué quieres revisar | Acceso directo |
|---|---|
| Tableros de Power BI | [Control Tower de seis páginas (ZIP)](Power_BI/Control_Tower_Power_BI.zip) · [Inventario de apertura (ZIP)](Power_BI/Inventario_de_Apertura.zip) · [Vista previa de apertura](Power_BI/Inventario_Apertura.png) · [Guía](Power_BI/README.md) |
| Libros de Excel | [Modelo de datos · 17 hojas](Excel/Modelo_de_Datos_Aprobado_v1.5.xlsx) · [Reconstrucción de inventario · 34 hojas](Excel/Supply_Chain_Control_Plus_INV-002_Reconstruccion_Inventario_v1.7.xlsx) · [Saldo de apertura · 19 hojas](Excel/Supply_Chain_Control_Plus_INV-003_Saldo_de_Apertura_v2.2_ACTUALIZADO.xlsx) |
| Arquitectura | [Diagrama de relaciones](Data_Model/02_Entity_Relationship_Diagram.md) · [Modelo y reglas de negocio](Data_Model/01_Data_Architecture_Business_Logic.md) · [Especificación de inventario y valorización](Documentation/DM-INV-001_v1.2.docx) |
| Decisión OC-009 en Python | [Ejemplo e instrucciones](AI_Agents/README.md) · [Código de la demo](AI_Agents/demo_publica.py) · [Prueba automática](AI_Agents/test_oc009.py) |
| Datos, pruebas y automatización | [Ocho tablas del tablero](Data/README.md) · [Flujo WEB-005](Automations/WEB-005-ciclo-de-despacho.md) · [Agente de inventario](AI_Agents/INV-AGENT-001/README.md) · [Evidencia de verificación](Evidence/Verificacion_entrega.json) · [Descargas verificadas](Releases/README.md) |
| Documentación del proyecto | [Plan Maestro v2.0](Documentation/Plan_Maestro_v2.0.docx) · [Adenda v2.1](Documentation/Continuidad_v2.1.docx) · [Adenda v2.2](Documentation/Continuidad_v2.2.docx) · [Framework de agentes](AI_Agents/Framework_v0.1.docx) · [Registro de transición](Documentation/Registro_Transicion_v1.0.docx) |

Para descargar el proyecto completo, abre **Code → Download ZIP**. El archivo incluye ambos tableros, los tres Excel y los documentos.

[Recorrer el caso en cinco minutos](Documentation/Guia-del-caso.md) · [Continuidad del proyecto](00_Master_Plan.md)

## Qué puedes probar

**Power BI.** Extrae todo el ZIP, abre el archivo PBIP en Power BI Desktop y pulsa **Actualizar**. El modelo incorpora sus datos de ejemplo. [Guía de apertura y navegación](Power_BI/README.md).

| Página | Qué permite revisar |
|---|---|
| Compras | Órdenes emitidas, pendientes de recibir y vencidas, con fecha prometida y saldo por proveedor. |
| Despachos web | Pedidos ingresados, despachados y por despachar, con su situación de entrega. |
| Inventario al 30 de noviembre | Existencias por SKU y ubicación, posiciones y valor físico en pesos por estado. |
| Alertas de stock | SKU sin stock o con saldo crítico, con desglose por categoría. |
| Ventas de tienda | Tickets, venta neta del período y del día anterior, y ventas por categoría. |
| Exactitud de inventario | Conteos, porcentaje de exactitud y posiciones por recontar, con detalle de lote y ubicación. |

**Python · OC-009.** Ante un pedido de 120 L y una disponibilidad de 115,52 L, el evaluador calcula un faltante de 4,48 L. Recomienda priorizar el recuento y revisar una entrega parcial o alternativa antes de comprometer el despacho. Inventario aporta el saldo, Distribución revisa los compromisos y Compras evalúa la orden vencida. La decisión final corresponde al supervisor. [Ver los cuatro escenarios](AI_Agents/OC-009-decision-conjunta.md) · [Abrir la prueba pública](AI_Agents/test_oc009.py).

## Qué se entregó y cómo se verificó

| Entrega | Verificación |
|---|---|
| **Excel y Power Query.** Modelo de datos v1.5, reconstrucción de inventario v1.7 y saldo de apertura v2.2. | Se compararon las 70 hojas publicadas con las fuentes del proyecto (17, 34 y 19 por libro). [Inventario de hojas](Evidence/Verificacion_entrega.json) |
| **Power BI.** Tablero de seis páginas con datos de ejemplo incorporados e informe complementario de apertura (PBI-004). | Se comprobaron las seis páginas del ZIP público. Para PBI-004 se conciliaron los indicadores con INV-003 v2.2 y se revisó el diseño en Power BI Desktop. [Guía de ambos informes](Power_BI/README.md) |
| **Agentes de decisión.** Agente de inventario de solo lectura y evaluador público OC-009. La integración de Compras, Inventario y Distribución se probó localmente. | Pasaron las 46 pruebas del agente de inventario y la prueba pública de OC-009. [Código y pruebas](AI_Agents/README.md) |
| **Valorización CPPM.** Piloto local con tratamiento de costos faltantes y recálculo sujeto a aprobación. | Se comprobó que la revisión conservaba la valorización anterior y los saldos físicos. [Adenda de continuidad v2.2](Documentation/Continuidad_v2.2.docx) |
| **n8n.** Dos flujos manuales de apertura y valorización probados localmente. | Se verificaron el registro de la decisión, la repetición de una ejecución y la recuperación del historial. [Evidencia del piloto](Documentation/Continuidad_v2.2.docx) |

### Power BI · Historial de cierres web

Captura reciente del piloto local con datos sintéticos. Para el 7 de diciembre, la revisión vigente suma un pedido tardío y conserva visible el cierre anterior.

[![Historial de cierres web en Power BI con revisiones anterior y vigente](Power_BI/Cierres-web-Power-BI.png)](Power_BI/Cierres-web-Power-BI.png)

### Inventario de apertura

El informe complementario de apertura reconstruye 120 movimientos de 100 SKU y concilia 118 posiciones. [Descargar inventario de apertura (una página)](Power_BI/Inventario_de_Apertura.zip).

[![Inventario de apertura con 118 posiciones, 100 SKU y 100 lotes](Power_BI/Inventario_Apertura.png)](Power_BI/Inventario_Apertura.png)

**Avances del piloto.** Revisa la demostración de cierres diarios, el historial de pedidos web en Power BI y el flujo manual de n8n. [Ver el piloto y su estado de validación](Docs/PILOTO_CIERRES_POWER_BI_N8N.md).

**Demostración supervisada.** Sigue un ajuste de inventario y un despacho sintético desde Excel hasta el reporte de los agentes y Power BI, con acuse y verificación del reintento. [Ver el recorrido y los resultados](Docs/PILOTO_OPERATIVO_SUPERVISADO.md).

[Ver el diagrama del modelo de datos](Data_Model/02_Entity_Relationship_Diagram.md)

Para actualizar las consultas del informe complementario de apertura en otro equipo, configura las rutas de los Excel indicados en la [guía](Power_BI/README.md).

## Data Architecture & Business Logic

El modelo de datos es uno de los activos centrales del proyecto. La línea base aprobada v1.5 define el catálogo comercial a nivel de SKU/presentación, la separación entre productos y atributos botánicos, categorías jerárquicas, unidades de medida, lotes, movimientos, estados, ubicaciones, incidencias y responsables.

El trabajo incluye claves, relaciones, granularidad, diccionario de datos, reglas de negocio, casos de prueba y revisión del modelo. Excel fue la primera materialización estructurada de esa arquitectura, no una simple planilla plana.

**Documento técnico:** [Data Architecture & Business Logic](Data_Model/01_Data_Architecture_Business_Logic.md).

## Alcance de inventario y valorización

INV-003 consolida 100 SKU, 100 lotes técnicos, 120 movimientos fuente y 118 posiciones de apertura. Las cantidades y valorizaciones corresponden exclusivamente a un escenario sintético de demostración; los importes de los tres libros publicados corresponden al caso sintético.

La apertura representa el inventario al corte del 17 de noviembre de 2026. El piloto de valorización cubre los escenarios documentados con datos sintéticos. La recuperabilidad del IVA y la incorporación de costos indirectos quedan fuera de su alcance.

## Historial y copias de la entrega

- [Descargas y huellas SHA-256](Releases/README.md)
- [Documentación y registros de continuidad](Documentation/README.md)
- [Metodología de trabajo](01_Metodologia_Trabajo.md) · [Registro de decisiones](02_Registro_Decisiones.md) · [Registro de sesiones](03_Registro_Sesiones.md)

## Principios de control

1. Distinguir diseñado, implementado, probado, validado, aprobado y desplegado.
2. Preservar líneas base aprobadas; desarrollar en ramas y revisar mediante pull request.
3. Los agentes leen los datos, los analizan y emiten recomendaciones. Los cambios productivos requieren aprobación humana.
4. Los indicadores deben mostrar definición, granularidad, filtros, unidad y limitaciones.
5. No presentar datos sintéticos como resultados reales.

## Política de publicación

Este repositorio es público. Solo deben publicarse documentación técnica depurada, código sin secretos y datasets sintéticos preparados para demostración. No publicar libros maestros internos, costos unitarios, detalle CPPM, valor total de inventario, datos personales, información de proveedores/clientes, credenciales, tokens, claves API, conexiones ni evidencias que los expongan. La documentación pública debe limitarse a resultados agregados no sensibles y a datos sintéticos depurados.

Los tres libros y el proyecto de Power BI enlazados arriba cuentan con autorización específica para publicar sus datos sintéticos. Para otros archivos, la capa pública de datos debe excluir costos unitarios, CPPM y valor total de inventario. Los archivos de trabajo completos se conservan fuera del repositorio público. Antes de cada publicación se debe revisar el contenido y el historial Git; borrar un archivo en un commit posterior no elimina su exposición histórica.

## Licencia y uso

No se concede una licencia de reutilización específica mediante este README. Los terceros deben respetar los derechos aplicables hasta que se incorpore una licencia expresa.
