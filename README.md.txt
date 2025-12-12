# Nous Digital BI Portfolio

Este proyecto contiene un portafolio de Business Intelligence para Nous Digital, centrado en los clientes principales Awita de Chale y Tranvías Guanajuato durante los años 2024-2025. Incluye datos de clientes, proyectos, transacciones y costos, preparados para análisis en Power BI.

## Estructura de carpetas

/data
clients.csv
projects.csv
transactions.csv
costs.csv
/dashboards
NousDigital.pbix
/notebooks
nous_digital_etl.ipynb
README.md

## Descripción de los archivos

- `clients.csv`: Información de los clientes, incluyendo nombre, industria, ciudad y fecha de registro.
- `projects.csv`: Detalles de los proyectos realizados para cada cliente, con fechas, tipo de proyecto y estado.
- `transactions.csv`: Transacciones asociadas a cada proyecto, incluyendo monto y descripción.
- `costs.csv`: Costos asociados a cada proyecto, incluyendo tipo de gasto y monto.
- `nous_digital_etl.ipynb`: Notebook para cargar los CSV, preparar datos y calcular KPIs por proyecto y cliente.
- `NousDigital.pbix`: Dashboard de Power BI con relaciones, medidas DAX y visualizaciones preparadas.

## Relaciones entre tablas en Power BI

Clients.client_id → Projects.client_id
Projects.project_id → Transactions.project_id
Projects.project_id → Costs.project_id

Todas las relaciones son de tipo 1 a muchos y de dirección única.

## Medidas DAX recomendadas

- Total Revenue: `Total Revenue = SUM(Transactions[amount])`
- Total Costs: `Total Costs = SUM(Costs[amount])`
- Profit: `Profit = [Total Revenue] - [Total Costs]`
- ROI: `ROI = DIVIDE([Total Revenue], [Total Costs], 0)`

## Instrucciones para usar el dashboard

1. Abrir Power BI Desktop.
2. Cargar los CSV ubicados en la carpeta `data`.
3. Verificar tipos de datos: fechas como Date/Datetime, montos como Decimal.
4. Configurar relaciones como se indica arriba.
5. Crear medidas DAX si se desea calcular KPIs adicionales.
6. Explorar dashboards en las distintas páginas:
    - Página 1: Panorama General por cliente.
    - Página 2: Detalle de proyectos y tipo de proyecto.
    - Página 3: Transacciones y costos con tendencias.
7. Para actualizar datos, reemplazar los CSV en la carpeta `data` y refrescar Power BI.

## Notas

- Los datos incluidos son simulados pero reflejan un flujo realista de proyectos, transacciones y costos.
- Este portafolio sirve como ejemplo para presentar capacidades de BI en proyectos reales.
