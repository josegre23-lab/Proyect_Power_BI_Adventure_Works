# AdventureWorks Ventas y Operaciones — Portafolio en Power BI

> **[Read this documentation in English (README.md)](README.md)**

Reporte interactivo de **Inteligencia de Negocios (BI)** desarrollado en **Power BI Desktop** sobre el conjunto de datos **AdventureWorks**. Este proyecto demuestra modelado de datos en esquema estrella, medidas en DAX, parámetros dinámicos (*what-if*), navegación *drillthrough*, tooltips personalizados y visualización geoespacial con **Azure Maps**.

---

## Vista previa del proyecto

### Dashboard Ejecutivo
![](assets/01_exec_dashboard.png)

### Distribución Geográfica (Azure Maps)
![](assets/02_map.png)

### Detalle de Producto (Drillthrough & Price Simulation)
![](assets/03_product_detail.png)

### Detalle de Cliente
![](assets/04_customer_detail.png)

### Modelo de Datos (Esquema Estrella)
![](assets/05_data_model.png)

---

## Objetivos y preguntas de negocio

- ¿Cómo evolucionan los **ingresos, órdenes y devoluciones** en el tiempo y por categoría?
- ¿Qué **países y regiones** (`Europe`, `North America`, `Pacific`) concentran el mayor volumen de órdenes?
- ¿Cuáles son los **productos más vendidos** y cuáles presentan **más devoluciones**?
- ¿Cuál sería el impacto en los resultados ante un **ajuste dinámico de precio**?
- ¿Quiénes son los **Top 100 clientes** y cómo se distribuyen las órdenes según **nivel de ingreso** y **ocupación**?

---

## Estructura del reporte (6 páginas)

| Página | Tipo | Visuales y funciones clave |
| :--- | :--- | :--- |
| **Exec Dashboard** | Resumen ejecutivo | KPIs de ingresos mensuales, órdenes por categoría, matriz Top 10 productos, producto más pedido y más devuelto, tendencia de ingresos |
| **Map** | Geoespacial | **Azure Maps** (`Grayscale Dark`), burbujas por país según `Total Orders`, segmentador de continente (`Europe`, `North America`, `Pacific`) |
| **Product Detail** | Drillthrough | Velocímetros de órdenes e ingresos mensuales vs. meta, parámetro *what-if* (`Price Adjustment`), selector dinámico de métricas |
| **Customer Detail** | Segmentación | Cliente principal por ingresos, tabla Top 100 clientes, gráficos de anillo por nivel de ingreso y ocupación, tendencia |
| **Decomposition Tree** | Exploración | Árbol de descomposición interactivo para análisis de causa raíz |
| **Category Tooltip** | Tooltip oculto | Gráfico de área de órdenes semanales y tarjeta resumen al pasar el cursor |

---

## Modelo de datos y arquitectura

Diseñado bajo un **esquema estrella (Star Schema)** con **12 tablas**:

- **Tablas de hechos:** `Sales Data`, `Returns Data`
- **Tablas de dimensiones:** `Product Lookup`, `Product Categories Lookup`, `Product Subcategories Lookup`, `Customer Lookup`, `Territory Lookup`, `Calendar Lookup`
- **Medidas y parámetros:** `Measure Table` (medidas DAX centralizadas), `Price Adjustment` (simulador *what-if*) y selectores dinámicos de métricas



---

## Interactividad y experiencia de usuario (UX)

- **Barra de navegación lateral personalizada** entre las páginas principales.
- **6 marcadores (*bookmarks*):**
  - Barra de filtros colapsable (`Show Filter Bar` / `Hide Filter Bar`)
  - Botones para limpiar filtros por página (`Clear Exec Filters`, `Clear Filter Map`, `Clear Filters Products Details`, `Clear Filters Customers Details`)
- **Tooltips personalizados en tema oscuro** con valores resaltados en azul (`#118DFF`) para máxima legibilidad.
- **Migración a Azure Maps:** actualización desde el visual retirado de Bing Maps hacia **Azure Maps**, conservando estilo oscuro, etiquetas limpias, marcadores y filtrado cruzado.

---

## Hallazgos clave

- **Desempeño general:** AdventureWorks generó **$24.9M en ingresos** y **$10.5M en ganancias** en **25.2K órdenes**, manteniendo una **tasa de devolución del 2.17%**.
- **Cierre mensual y operaciones:** El último mes registrado alcanzó **$1.83M en ingresos**, **2,146 órdenes** y **166 devoluciones**. `Tires and Tubes` lidera como el tipo de producto más pedido, mientras que `Shorts` concentra la mayor cantidad de devoluciones.
- **Base de clientes y valor:** El negocio atiende a **18.1K clientes** con un ingreso promedio de **$1,371 por cliente**.
- **Análisis geográfico y de producto:** `United States` lidera el volumen de órdenes en el mapa de **Azure Maps** (`Product Detail`) evalúa metas individuales y simulación de precios — por ejemplo, `Sport-100 Helmet, Blue` con **219 órdenes mensuales**, **$7,368 en ingresos** y **$4,734 en ganancias**.

---

## Herramientas y habilidades aplicadas

- **Power BI Desktop** (Azure Maps, Drillthrough, Tooltips personalizados, Bookmarks)
- **Power Query** (limpieza y transformación ETL)
- **DAX** (tabla de medidas, KPIs, comparativos vs. meta, parámetros *what-if*)
- **Modelado de datos** (Esquema Estrella)

---

## Cómo abrir este proyecto

1. Descarga **`AdventureWorks_Sales_BI_Dashboard.pbix`** desde este repositorio.
2. Ábrelo en **Power BI Desktop** (descarga gratuita desde Microsoft).
3. Navega con el menú lateral, prueba el segmentador de continentes, la barra de filtros, el *drillthrough* en `Product Detail` y el árbol de descomposición.

---

## Autor

**José Gregorio Contreras Buitrago**
Data Analysis Student — Politécnico Internacional (Medellín, Colombia)  
- LinkedIn: [José Gregorio Contreras](https://www.linkedin.com/in/josé-contreras-buitrago-06863b423)
- Portfolio / GitHub: [github.com/josegre23-lab](https://github.com/josegre23-lab)