# 00_Master_Plan — Supply Chain Control+ | Data Architecture, Intelligence & Automation

- **Caso demostrativo:** Smart Nursery Digital Supply Chain
- **Versión:** 1.5
- **Fecha de actualización:** 04-12-2026
- **Estado:** Modelo de datos aprobado. Apertura simulada completada y Control Tower de apertura, CPPM-MVP y automatización n8n verificados en el piloto local.
- **Línea base:** Modelo de Datos aprobado v1.5; especificación DM-INV-001 v1.2.

## 1. Propósito, identidad y alcance

Supply Chain Control+ es un proyecto de arquitectura y transformación de la cadena de suministro para Rincón Verde. Smart Nursery Digital Supply Chain es el caso demostrativo utilizado para diseñar y validar la solución en un contexto de vivero y tienda de jardinería.

El proyecto integra seis pilares:
1. Data Architecture & Business Logic.
2. Excel Data Model.
3. Inventory & Valuation.
4. Power BI Control Tower.
5. Automation & AI Agents.
6. Engineering & Governance.

Todos los datos del escenario Vivero Rincón Verde son sintéticos. Ninguna métrica, valorización o recomendación debe presentarse como resultado real de una empresa.

## 2. Data Architecture & Business Logic

El modelo de datos es un entregable central, no un soporte secundario del inventario. La línea base aprobada v1.5 contiene 17 hojas, 100 SKU iniciales, diccionario de datos, 15 relaciones explícitas y 23 reglas de negocio (RN-001 a RN-023) y casos de prueba/revisión del diseño.

El libro Excel aprobado materializa el trabajo de modelado mediante tablas estructuradas, claves, referencias, dominios controlados, diccionario, relaciones y reglas. No es una planilla plana.

### 2.1 Entidades principales

- Productos: presentación comercial vendible, identificada por ProductoID y SKU único.
- ProductosPlantas: atributos descriptivos de especie/tipo botánico, separados de los datos comerciales.
- Categorias: jerarquía de familias y subcategorías.
- UnidadesMedida: catálogo normalizado de unidades y dimensiones.
- Lotes: identidad y referencias de lote/recepción.
- MovimientosInventario: libro transaccional de entradas, salidas y movimientos lógicos.
- TiposMovimiento: naturaleza y efecto de cada movimiento.
- EstadosInventario: condición de inventario y aptitud comercial.
- Ubicaciones: localización física y habilitación de disponibilidad.
- IncidenciasInventario: seguimiento de condiciones que requieren revisión.
- Responsables: catálogo normalizado de actores.

### 2.2 Decisiones de modelado

- Cada presentación comercial vendible constituye un SKU.
- ProductoID es clave interna estable; SKU es clave única de negocio.
- Productos y ProductosPlantas se mantienen separados; una planta puede relacionarse con varios SKU.
- Cada SKU pertenece a una categoría específica dentro de una jerarquía.
- Cada SKU define su unidad de inventario; conversiones de compra/venta se diseñan por SKU en módulos posteriores.
- MovimientosInventario es la fuente transaccional de verdad; los saldos se reconstruyen por movimientos y fecha de corte.
- Cantidades positivas; el efecto físico se deriva del tipo de movimiento.
- Transferencias y reclasificaciones se representan con pares salida/entrada relacionados.
- La disponibilidad depende tanto del estado vendible como de la ubicación habilitada.
- Las escrituras de agentes requieren permisos, validaciones, auditoría y reversión diseñados previamente.

La documentación pública de detalle se encuentra en `Data_Model/01_Data_Architecture_Business_Logic.md`. El libro Excel maestro no se publica.

## 3. Arquitectura tecnológica

1. Excel como primera materialización estructurada del modelo.
2. Power Query para reconstrucción, trazabilidad y controles.
3. Power BI para modelo semántico, DAX y visualización.
4. Python para generación/validación cuando aporte valor.
5. n8n para orquestar manualmente la ejecución y el recálculo del piloto sintético.
6. Agentes IA especializados coordinados por un Orchestrator, con permisos y autonomía explícitos.
7. GitHub como memoria técnica, versionamiento, pruebas y cambios revisables.

## 4. Líneas base y entregables de inventario

### Modelo de Datos v1.5

Línea base aprobada. Los cambios estructurales deben versionarse y no introducirse retroactivamente en entregables ya aprobados.

### DM-INV-001 v1.2

Especificación funcional/técnica vigente para inventario y valorización. CPPM se define por SKU + LoteID; la cantidad física se reconstruye desde movimientos y los costos deben tener trazabilidad y validación. La política tributaria y otros componentes de costo mantienen decisiones pendientes.

### INV-002 v1.7 — Reconstrucción de inventario

Validación funcional reportada: cuatro consultas originales, qControlIncidencias y tres auxiliares. TC-INV-018 verifica rechazo manual y detección analítica de responsable inexistente. Trazabilidad y conciliación temporal verificadas en sesión; limpieza final del libro pendiente de confirmar. Idempotencia preventiva y bloqueo transaccional diferidos con aprobación humana para el MVP. Se preservan las 17 pruebas históricas.

### INV-003 v2.2 — Saldo de apertura y valorización

Completado para una fotografía de apertura simulada al **17-11-2026 23:59:59**:
- 100 SKU y 100 lotes técnicos.
- 120 movimientos fuente consolidados en 118 posiciones.
- Los libros sintéticos publicados tienen una autorización específica. El detalle CPPM fuera de esa entrega se conserva en el entorno local.
- Diferencia de conciliación física vs económica: 0; controles de integridad y conciliación registrados OK.

**Limitaciones:** INV-003 cubre la apertura MOV-011. El CPPM-MVP posterior usa una secuencia sintética acotada. Los costos indirectos y el tratamiento tributario del IVA permanecen pendientes. La evidencia corresponde a un escenario demostrativo.

### INV-004 v1.0 — Conciliación de apertura

Reconstrucción independiente reportada sin diferencias contra la referencia de apertura. Conciliar la salida del agente por SKU, lote, estado, ubicación y unidad; no sumar unidades heterogéneas. Ejecución del agente pendiente. INV-005 será el escenario cronológico sintético, separado de las pruebas históricas.

## 5. Power BI / Control Tower

- **PBI-001:** completado según seguimiento del proyecto.
- **PBI-002:** relaciones del modelo completadas y validadas.
- **PBI-003:** seis medidas DAX completadas y conciliadas contra INV-003: 118 posiciones, 100 SKU, 100 lotes, stock físico y stock disponible. La medida económica detallada se mantiene fuera de la documentación pública.
- **PBI-004:** completado para la apertura sintética. Se conciliaron los KPI contra INV-003 v2.2 y se verificó el rediseño en Power BI Desktop. El detalle usa el lote de apertura. El resumen de stock físico y disponible y los gráficos distinguen UN, kg y L. Las tablas tienen desactivado el total general de cantidades.
- **PBI-AUTO-001:** verificación local de la estructura PBIP, el modelo semántico y los visuales, con una línea base para comparar cambios. Las referencias del modelo a las fuentes requieren control de versiones antes de cambiar su conexión.

## 6. Agentes y automatización

La arquitectura multiagente está formalizada como objetivo, no como despliegue existente. Se contempla Orchestrator, Inventory Agent, Valuation Agent, Power BI/Control Tower Agent, Data Quality Agent y Documentation/GitHub Agent. Agentes adicionales de procurement, pedidos, experiencia cliente y logística podrán incorporarse posteriormente.

Niveles de autonomía:
- Lectura y análisis en fuentes autorizadas.
- Desarrollo controlado en ramas y entornos versionados.
- Cambios productivos, publicación de reportes y automatizaciones con efectos externos: aprobación humana previa.

- **Inventory Agent v0.4.0:** rama `feature/INV-AGENT-001-initial-framework`, apertura MOV-011 en solo lectura. El intercambio se probó con archivos sintéticos. La conciliación independiente contra INV-004 sobre la línea base aprobada sigue como control separado.
- **CPPM-MVP y Valuation Agent:** prototipo local probado con recepción, venta, devolución, transferencia y merma sintéticas. Conserva la trazabilidad por SKU y lote. Un costo faltante queda pendiente. El criterio de asignación de diferencias de redondeo del piloto requiere aprobación para su uso operativo.
- **N8N-001 a N8N-005:** verificación local de la apertura, revisión humana simulada, recálculo versionado y reintento sin duplicados. Los dos flujos se probaron en una sola base. El recálculo se bloquea sin una aprobación registrada y conserva las cantidades físicas.
- **N8N-006:** respaldo y restauración local de la base sintética y de las definiciones de los dos flujos. Se verificaron las huellas SHA-256, los vínculos entre registros y la reutilización de la revisión recuperada.

El [resumen de automatización](Automations/README.md) detalla el alcance del piloto. La implementación operativa requiere revisar permisos, políticas y controles de aceptación.

## 7. GitHub y publicación

GitHub es el repositorio común de documentación, código, pruebas, decisiones y evidencias. Los cambios se preparan en ramas y se integran mediante revisión. No sobrescribir líneas base aprobadas.

El repositorio público solo puede contener documentación depurada, código sin secretos y datasets sintéticos especialmente preparados. No publicar costos unitarios, CPPM, valor total de inventario, datos personales, información confidencial de proveedores/clientes, credenciales, tokens, claves API ni archivos internos maestros. La capa pública de datos debe excluir costos unitarios, CPPM y valor total de inventario.

## 8. Criterios de calidad

- Granularidad, claves y relaciones documentadas.
- Movimientos y saldos conciliables.
- Controles visibles; no convertir faltantes o errores en cero.
- KPI con definición, unidad, filtros y limitaciones.
- Recomendaciones IA trazables a evidencia.
- Separación entre datos sintéticos y reales.
- Cambios versionados y revisables.
- Aprobación humana para acciones productivas.

## 9. Próxima secuencia

1. Validar Inventory Agent localmente contra INV-004.
2. Diseñar INV-005 y ampliar cobertura cronológica de agentes.
3. Consolidar pruebas de aceptación y regresión de PBIP y Control Tower antes de cambiar fuentes o publicar el informe.
4. Revisar la política de redondeo y los criterios de resolución de costos antes de ampliar el CPPM-MVP.
5. Preparar una ampliación controlada de n8n, con identidad del aprobador, permisos y criterios de operación.

PR #1 GITHUB-001 fusionado el 02-12-2026. La evidencia N8N-006 corresponde al historial local del piloto. TEST-OPS-001 de Dropbox se sigue como control separado.

## 10. Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0 | Noviembre 2026 | Plan inicial y alcance del prototipo |
| 1.1 | 01-12-2026 | Sincronización con Modelo v1.5, DM-INV-001 v1.2, INV-002 v1.4, INV-003 v2.0 y estado PBI-004; política de publicación pública |
| 1.2 | 01-12-2026 | Identidad principal Supply Chain Control+; Smart Nursery como caso demostrativo; incorporación explícita de Data Architecture & Business Logic |
| 1.3 | 02-12-2026 | Corrección de los conteos del modelo v1.5 según las hojas Relaciones y ReglasNegocio; sincronización de fecha de actualización |
| 1.4 | 04-12-2026 | Continuidad INV-002/003/004, agentes y automatización Power BI |
| 1.5 | 04-12-2026 | Cierre PBI-004, verificación PBIP, CPPM-MVP y piloto n8n con recuperación local |

## Actualización del 5 de diciembre de 2026

La actualización posterior a esta línea base incorpora seis vistas operativas de Power BI, un piloto manual de n8n y una prueba de decisión conjunta sobre la OC-009. [Ver prueba, resultados y alcance](AI_Agents/OC-009-decision-conjunta.md).
