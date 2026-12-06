# IA-en-el-flujo-del-proyecto

# RetailPro | Análisis de datos de ventas

## Descripción del proyecto

RetailPro es un proyecto de análisis de datos orientado al estudio del comportamiento de las ventas de una empresa del sector retail.

El objetivo es transformar los datos comerciales en información útil para identificar tendencias, analizar el rendimiento de los canales de venta y comprender qué categorías y territorios tienen mayor participación en la facturación.

A través de SQL Server y Power BI, se desarrolla un proceso de análisis que permite organizar, consultar y visualizar información para facilitar la toma de decisiones de negocio.

## Objetivo del análisis

Responder la siguiente pregunta de negocio:

**¿Qué factores explican las diferencias de ventas entre canales, y qué categorías contribuyen a esa brecha?**

Para responderla, se analizan indicadores comerciales como:

- Facturación total.
- Unidades vendidas.
- Cantidad de pedidos.
- Ticket promedio.
- Precio promedio.
- Clientes activos.
- Unidades por pedido.
- Participación de ventas por canal y categoría.
- Comportamiento de las ventas por territorio.

## Estructura de la base de datos

La base de datos `RetailPro` está compuesta por cinco tablas principales:

| Tabla | Descripción |
|---|---|
| `ventas` | Contiene la información de las transacciones comerciales. |
| `clientes` | Almacena los datos de los clientes. |
| `productos` | Contiene información de los productos comercializados. |
| `categorias` | Permite clasificar los productos por categoría. |
| `territorios` | Contiene información geográfica para analizar la distribución de las ventas. |

Estas tablas permiten relacionar la información comercial y realizar consultas mediante operaciones JOIN para obtener una visión integral del negocio.

## Herramientas utilizadas

- **SQL Server:** creación y gestión de la base de datos, consultas SQL, relaciones entre tablas y análisis de información.
- **Power BI:** transformación, modelado y visualización de datos mediante indicadores, gráficos y medidas DAX.
- **GitHub:** almacenamiento, organización y documentación del proyecto, permitiendo compartir el código y los avances realizados.

## Cómo ejecutar los scripts SQL

Para reproducir el proyecto, se recomienda seguir este orden:

1. **Crear la base de datos:** ejecutar el script de creación de `RetailPro`.
2. **Seleccionar la base de datos:** verificar que la conexión de SQL Server esté utilizando `RetailPro` antes de ejecutar los siguientes scripts.
3. **Crear las tablas:** ejecutar las instrucciones SQL correspondientes a `clientes`, `productos`, `categorias`, `territorios` y `ventas`, respetando las dependencias entre tablas y las relaciones establecidas mediante claves foráneas.
4. **Cargar los datos:** ejecutar los scripts de inserción de registros una vez creadas las tablas.
5. **Realizar las consultas:** ejecutar los scripts de análisis y validación una vez finalizada la carga de información.
6. **Conectar con Power BI:** utilizar la base de datos `RetailPro` como origen de datos para desarrollar el modelo y las visualizaciones.

Los scripts deben ejecutarse en orden y sobre una conexión activa a SQL Server. Es importante verificar que la base de datos y las tablas se hayan creado correctamente antes de avanzar con las consultas.

## Conclusión

RetailPro integra herramientas de análisis de datos para transformar información comercial en indicadores e insights de negocio.

El proyecto permite aplicar conocimientos de SQL Server, modelado de datos, DAX y visualización en Power BI, desarrollando una mirada analítica orientada a la toma de decisiones.

