# RappiPlus: de datos a decisiones de negocio · Proyecto final

**Herramientas:** Python (pandas, SciPy) · SQL (PostgreSQL) · Power BI (DAX, drill-through)
**Tipo de proyecto:** proyecto final del programa de Análisis de Datos de TripleTen (datos ficticios con fines educativos)

## Problema de negocio
Evaluar el desempeño del servicio de suscripción **RappiPlus** de punta a punta: ¿los datos son confiables?, ¿el negocio es rentable?, ¿dónde se pierden los usuarios?, ¿vuelven? y ¿un cambio en el checkout mejora la conversión?

## Qué hice
1. **Calidad de datos (Python):** eliminé 100 pedidos duplicados, unifiqué países y categorías, reconstruí el canal de marketing desde `id_campaña`, filtré cantidades negativas y valores extremos, y validé que `monto_total = cantidad × precio − descuento`. Exporté los datasets limpios.
2. **Rentabilidad (Python):** uní pedidos con el catálogo de costos y calculé revenue, costo, gasto de marketing y profit.
3. **Funnel de conversión (SQL):** usuarios únicos por etapa con `COUNT(DISTINCT CASE WHEN …)` y conversión entre etapas.
4. **Retención por cohortes (SQL):** cohortes por mes de registro y retención a 7, 14 y 21 días.
5. **Test A/B (Python):** prueba chi-cuadrado (`chi2_contingency`) sobre la conversión de control vs. tratamiento.
6. **Dashboard (Power BI):** Overview ejecutivo y vista de detalle con drill-through por producto, `dim_fecha`, medidas con `TOTALYTD` y `PREVIOUSMONTH`.

## Hallazgos principales
| Indicador | Resultado |
|---|---|
| Revenue (ene–jun 2025) | $9,61 M |
| Costo de producto | $3,83 M → margen bruto 60,2 % |
| Gasto en marketing | $2,87 M (29,9 % del revenue) |
| Profit | **$2,91 M → margen neto 30,3 %** |
| Ticket promedio | $385,85 |
| Conversión total del funnel | 80,0 % |
| Retención semana 1 a 3 | estable entre 40 % y 44 % |
| Test A/B checkout (p-valor) | 0,43 → sin diferencia significativa |

- El negocio **es rentable**; el marketing es el segundo mayor costo.
- La mayor fuga del funnel está **entre iniciar checkout y agregar el pago** (86,7 %: 958 usuarios abandonan).
- La retención es pareja entre cohortes: ningún mes muestra un problema puntual.
- El nuevo diseño de checkout (16,29 % vs. 15,69 %) **no mejora la conversión de forma significativa**.
- El drill-through por producto muestra que **Laptop-Gaming-16GB pierde dinero**: vende $1,08 M con un costo de $1,18 M (profit bruto −$93,6 mil), con pedidos vendidos muy por debajo del costo.

## Recomendaciones
1. Simplificar el paso de pago y revisar los métodos disponibles.
2. No implementar el nuevo checkout solo por conversión; extender el experimento si se espera un efecto pequeño.
3. Revisar el tracking: hay más usuarios en "carrito" que en "selección de producto".
4. Revisar precio y descuentos de Laptop-Gaming-16GB, el único producto con profit bruto negativo.

## Archivos
| Archivo | Contenido |
|---|---|
| `notebook_rappiplus.ipynb` | Limpieza, KPIs, SQL de funnel y cohortes, test A/B |
| `dashboard_rappiplus.pbix` | Dashboard en Power BI (abrir con Power BI Desktop) |
| `datos/` | Datasets limpios: `orders_clean`, `catalog_clean`, `marketing_clean` |

> Las credenciales de la base de datos del curso se ocultaron en esta versión pública.

## Vista del dashboard
**Overview ejecutivo:** KPIs, evolución mensual, revenue YTD y revenue vs. profit bruto por categoría.

![Overview ejecutivo](imagenes/overview.png)

**Detalle:** unidades por producto y tabla de pedidos con profit en semáforo, con filtros de fecha y categoría.

![Detalle por producto](imagenes/detalle.png)

**Drill-through por producto:** al seleccionar un producto se ven todos sus pedidos.

![Drill-through Laptop-Gaming-16GB](imagenes/drillthrough_producto.png)
