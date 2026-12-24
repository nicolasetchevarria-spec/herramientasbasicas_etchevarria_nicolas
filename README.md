# Análisis Histórico de Precios y Volatilidad del S&P 500 (2014–2017)

**Curso:** Herramientas Básicas para el Análisis de Datos – UTN BA  
**Integrante:** Nicolás Etchevarría

*Nota: Se actualizó el nombre del archivo principal del notebook para reflejar la entrega individual tras la disolución del grupo original.*
## Objetivo y Pregunta Principal
El objetivo de este proyecto es analizar el comportamiento bursátil de las empresas que integran el índice **S&P 500** entre 2014 y 2017. Nuestra pregunta principal es: **¿Cómo evolucionaron los precios de cierre, el volumen negociado y la volatilidad diaria de las principales acciones del S&P 500 durante este período?**

## Dataset Utilizado
Se utilizó el conjunto de datos público **S&P 500 Stock Prices (2014–2017)** provisto por [Maven Analytics Data Playground](https://mavenanalytics.io). El archivo original contiene **497.472 registros diarios** y **7 columnas** (`symbol`, `date`, `open`, `high`, `low`, `close`, `volume`) correspondientes a 505 empresas cotizantes.

## Pasos Realizados y Herramientas
1. **Limpieza y Auditoría en Python (`pandas`):** Se inspeccionaron los tipos de datos, se convirtieron las fechas a formato `datetime`, se verificó la ausencia de duplicados por acción y fecha, y se detectaron y eliminaron registros con precios faltantes o inconsistencias lógicas (`low > high`), generando además la métrica `volatilidad_diaria` (`high - low`).
2. **Análisis Exploratorio y Visualización (`matplotlib` / `seaborn`):** Se calcularon métricas de volumen acumulado, comportamiento por día de la semana, amplitud diaria y retorno porcentual acumulado, acompañadas de visualizaciones descriptivas.
3. **Dashboard Interactivo en Power BI:** Se diseñó un tablero ejecutivo con tarjetas de KPI (Volumen Total Operado, Precio Promedio de Cierre y Volatilidad Diaria Máxima), gráficos comparativos de evolución y dispersión por acción, y un segmentador dinámico por empresa (`symbol`).

## Principales Hallazgos
* La actividad bursátil presenta fuertes picos de volumen en fechas específicas y una marcada variación según el día de la semana.
* Las compañías líderes del sector tecnológico (como `AMZN`, `AAPL`, `MSFT` y `GOOGL`) lideran tanto en volumen operado como en retorno acumulado entre 2014 y 2017.

## Archivos del Repositorio
* [Dataset Crudo (`S&P 500 Stock Prices 2014-2017.csv`)](./S%26P%20500%20Stock%20Prices%202014-2017.csv)
* [Dataset Limpio Procesado (`SP500_limpio_propio.zip`)](./SP500_limpio_propio.zip)
* [Notebook de Análisis en Python (`/notebooks/`)](./notebooks/)
* [Dashboard Power BI (`dashboard_sp500.pbix`)](./dashboard_sp500.pbix)
* [Captura del Dashboard (`dashboard_sp500.PNG.png`)](./dashboard_sp500.PNG.png)
* [Dashboard Interactivo Actualizado (2 Hojas)](./dashboard_sp500_completo.pbix)
* [Captura del Dashboard - Resumen General Actualizado](./dashboard_sp500_color.PNG.png)
* [Captura del Dashboard - Dispersión y Riesgo](./dashboard_dispersion.PNG.png)
