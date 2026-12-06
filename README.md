# Caso 3: Análisis exploratorio de ventas y beneficio

**Universidad de Costa Rica**\
**Facultad de Ciencias Agroalimentarias**\
**Escuela de Economía Agrícola y Agronegocios**\
**Curso:** AE-0163 --- Gestión y Visualización de Datos\
**Sede:** Rodrigo Facio\
**Periodo:** II Ciclo 2026\
**Autor:** Brayan Arrieta Coto

------------------------------------------------------------------------

## Descripción del proyecto

Este repositorio contiene el desarrollo del Caso 3 del curso Gestión y
Visualización de Datos. El trabajo busca identificar cuáles variables
presentan mayor correlación lineal con el beneficio total mediante un
análisis exploratorio de registros de venta y una propuesta de dashboard
interactivo en Power BI.

El análisis de correlación se realiza por línea de pedido. En cambio, el
beneficio total se presenta como la suma de los registros seleccionados.
Esta distinción es importante al interpretar los resultados: los
coeficientes de correlación describen asociaciones lineales entre
variables a nivel de registro y no representan aportes monetarios.

## Pregunta de análisis

¿Qué relación lineal presentan las ventas y la cantidad vendida con el
beneficio, y cómo varía la distribución del beneficio entre las
categorías de productos?

## Objetivos

-   Explorar los registros de venta mediante las variables `Sales`,
    `Quantity` y `Profit`.
-   Calcular y comparar las correlaciones de Pearson entre ventas,
    cantidad y beneficio.
-   Examinar la relación entre ventas y beneficio por línea de pedido
    mediante un gráfico de dispersión con regresión lineal.
-   Comparar la distribución del beneficio entre categorías mediante
    diagramas de caja.
-   Proponer un dashboard interactivo en Power BI que permita filtrar y
    explorar los resultados.

## Preparación de los datos

Para preparar los datos se revisó la base utilizada y se realizaron las
siguientes tareas, según el informe del caso:

-   Se eliminó la columna `Country` por considerarse innecesaria para el
    análisis planteado.
-   Se verificó el formato de las columnas numéricas.
-   Se revisó la presencia de errores y valores vacíos.
-   Se seleccionaron las variables `Sales`, `Quantity`, `Profit`,
    `Category`, `Region` y `Segment`.
-   Las variables categóricas `Category`, `Region` y `Segment` se
    utilizan como filtros para explorar subconjuntos de información.

En los cálculos de correlación y en las visualizaciones de Python se
convierten las variables numéricas al tipo correspondiente y se excluyen
los registros incompletos de las variables utilizadas en cada gráfico.

## Dashboard propuesto en Power BI

El dashboard utiliza tarjetas, filtros y visualizaciones estadísticas
para ofrecer contexto antes de examinar las relaciones entre variables.

### Indicadores (tarjetas)

Se proponen tres tarjetas con la suma de:

-   **Ventas:** suma de `Sales`.
-   **Beneficio:** suma de `Profit`.
-   **Cantidad:** suma de `Quantity`.

Estas tarjetas presentan los totales del subconjunto de datos
seleccionado mediante los filtros.

### Filtros

-   **Región** (`Region`).
-   **Categoría** (`Category`).
-   **Segmento** (`Segment`).

Los filtros permiten comparar los resultados entre distintos
subconjuntos de registros.

### Visualizaciones

  -----------------------------------------------------------------------
  Visualización           Variables               Propósito
  ----------------------- ----------------------- -----------------------
  Mapa de calor de        `Sales`, `Quantity`,    Comparar dirección e
  correlación de Pearson  `Profit`                intensidad de las
                                                  relaciones lineales en
                                                  una escala de -1 a +1.

  Dispersión con          `Sales` en X y `Profit` Observar la relación
  regresión lineal        en Y                    entre ventas y
                                                  beneficio por línea de
                                                  pedido; la línea resume
                                                  la tendencia lineal.

  Diagrama de cajas por   `Category` y `Profit`   Comparar medianas y
  categoría                                       dispersión central del
                                                  beneficio entre
                                                  categorías.

  Gráfico de barras por   `Category` y suma de    Mostrar el aporte
  categoría               `Profit`                económico de cada
                                                  categoría al beneficio
                                                  total.
  -----------------------------------------------------------------------

La línea horizontal en cero del gráfico de dispersión y del diagrama de
cajas facilita distinguir registros con beneficio positivo y negativo.
En el diagrama de cajas se ocultan los valores atípicos en la
representación, según la configuración del código presentado en el
informe; esto no significa que dichos registros se hayan eliminado del
conjunto de datos.

## Análisis de correlación: Python

El mapa de calor utiliza el coeficiente de correlación de Pearson para
comparar las relaciones lineales entre ventas, cantidad y beneficio. Los
coeficientes reportados en el informe son:

  Variables                Correlación de Pearson
  ---------------------- ------------------------
  Ventas / Beneficio                       0,5858
  Cantidad / Beneficio                     0,0748
  Ventas / Cantidad                        0,1915

La relación lineal positiva más alta con el beneficio corresponde a las
ventas (0,5858). La asociación entre cantidad y beneficio es muy débil
(0,0748). La relación entre ventas y cantidad es positiva y baja
(0,1915).

## Relación entre ventas y beneficio

La dispersión con regresión lineal presenta cada línea de pedido según
sus ventas y beneficio. La transparencia de los puntos reduce el efecto
visual de la superposición. La recta resume la tendencia lineal y la
referencia horizontal en cero permite distinguir beneficios positivos y
negativos.

El informe señala expresamente que esta visualización no se utiliza para
realizar pronósticos ni para demostrar una relación causal.

## Distribución del beneficio por categoría

El diagrama de cajas permite comparar la mediana y la dispersión central
del beneficio entre las categorías Muebles, Oficina y Tecnología.

Las medianas reportadas en el informe son:

  Categoría      Mediana del beneficio
  ------------ -----------------------
  Tecnología                     22,50
  Muebles                         7,37
  Oficina                         6,94

En la visualización se ocultan los valores atípicos (`showfliers=False`)
para facilitar la lectura de la distribución central. La línea
horizontal en cero funciona como referencia para distinguir beneficios
positivos y negativos.

## Hallazgos principales

Los resultados consignados en el informe permiten destacar lo siguiente:

1.  **Ventas y beneficio:** presentan una correlación de Pearson
    positiva de `0,5858`, la más alta entre las dos variables
    comerciales evaluadas frente al beneficio.
2.  **Cantidad y beneficio:** presentan una correlación de `0,0748`, lo
    que representa una asociación lineal muy débil. Por tanto, una mayor
    cantidad vendida no necesariamente se traduce en un mayor beneficio.
3.  **Ventas y cantidad:** presentan una correlación positiva de
    `0,1915`.
4.  **Beneficio por categoría:** Tecnología registra la mediana más
    alta, con `22,50`, seguida de Muebles (`7,37`) y Oficina (`6,94`).
5.  **Aporte al beneficio total:** Tecnología representa aproximadamente
    el `51,6 %` del beneficio total.

El beneficio total reportado por categoría es:

  Categoría                  Beneficio total
  ------------------------ -----------------
  Tecnología                       90 458,25
  Suministros de oficina           74 797,85
  Muebles                           9 978,34

Los aportes al beneficio total son sumas por categoría y no deben
confundirse con coeficientes de correlación.

## Interpretación y limitaciones

Las ventas presentan la mayor correlación lineal positiva con el
beneficio entre las variables evaluadas. La cantidad vendida presenta
una asociación lineal muy débil con el beneficio. Estos resultados
describen asociaciones estadísticas y no demuestran causalidad.

La correlación no controla otros factores que pueden influir en el
beneficio, como los costos o los márgenes. Asimismo, el análisis se
realiza por línea de pedido, mientras que los indicadores de beneficio
total se calculan mediante la suma de registros seleccionados. Por ello,
los resultados deben interpretarse de acuerdo con el nivel de agregación
correspondiente.

## Herramientas utilizadas

-   **Microsoft Power BI Desktop:** elaboración del dashboard
    interactivo, tarjetas y filtros.
-   **Python:** preparación de datos y elaboración de las
    visualizaciones estadísticas.
-   **Pandas:** selección, conversión y depuración de variables.
-   **Matplotlib:** composición y presentación de gráficos.
-   **Seaborn:** mapa de calor, regresión lineal y diagramas de caja.

------------------------------------------------------------------------

**Proyecto académico --- Caso 3, AE-0163 Gestión y Visualización de
Datos, II Ciclo 2026.**
