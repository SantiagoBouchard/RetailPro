# RetailPro | Análisis de Ventas y Business Intelligence

## Descripción del proyecto
RetailPro es un proyecto de análisis de datos orientado al estudio del comportamiento comercial de una empresa de retail tecnológico (`ventas_tech_db`). El objetivo es transformar datos transaccionales en información útil para la toma de decisiones, identificando tendencias de facturación, evolución mensual, desempeño por producto y oportunidades comerciales.

A través de **SQL**, **Power Query** y **Power BI**, se desarrolló un flujo completo de extracción, transformación, modelado y visualización (ETL + BI) para construir indicadores clave de rendimiento (KPIs).

## Objetivos del proyecto
* Analizar la evolución mensual e interanual de la facturación.
* Identificar los productos con mayor volumen de unidades vendidas y mayor ingreso generado.
* Evaluar el ticket promedio y el rendimiento por canal de venta (Online vs. presencial).
* Construir un modelo dimensional y medidas DAX para el seguimiento comercial.

## Tecnologías y herramientas utilizadas
* **SQL (`ventas_tech_db`):** Creación de base de datos, tablas, carga de registros, consultas analíticas y optimización.
* **Power Query:** Limpieza, transformación y preparación de tablas.
* **Power BI:** Modelado en estrella (relaciones 1:N), tabla calendario, medidas DAX y reportes de validación.
* **Git / GitHub:** Control de versiones y documentación del repositorio.

## Estructura del modelo de datos
El proyecto implementa un modelo dimensional compuesto por una tabla de hechos central y sus tablas dimensionales asociadas:

1. **`Hechos_Ventas` (Tabla de hechos):** Registros transaccionales con fecha de venta, ID de cliente, ID de producto, canal, cantidad, descuento y monto total.
2. **`Dim_Productos` (Dimensión):** Catálogo descriptivo de productos, costos, precios y categorías.
3. **`Dim_Clientes` (Dimensión):** Información de clientes, segmento y ubicación geográfica.
4. **`Dim_Categoria` (Dimensión):** Agrupación comercial de los productos.
5. **`Dim_Fechas` (Tabla calendario):** Dimensión temporal incorporada en Power BI para cálculos de inteligencia de tiempo (YTD, LY y crecimiento interanual).

## Estructura del repositorio
```text
RetailPro/
│
├── README.md
├── SQL/                     # Scripts de creación de base, tablas, carga y consultas analíticas
└── PowerBI/                 # Archivos .pbix con el pipeline ETL, modelo estrella y medidas DAX
