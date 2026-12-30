# Predicción del precio semanal de la gasolina 95 en España

Durante mis prácticas desarrollé un modelo para estimar **cuánto subiría o bajaría el precio medio de la gasolina 95 en España en las dos semanas siguientes**. Trabajé con el precio de venta al público (PVP), en euros por litro y con impuestos incluidos.

En la última ejecución que guardé, el precio de partida era de **1,582 €/L** el 20 de julio de 2026. El modelo estimó 1,619 €/L para el 27 de julio y 1,633 €/L para el 3 de agosto. Son las predicciones que se pueden ver en el [cuaderno final](02_datos_y_modelos/02_modelo_final.ipynb).

## Por qué cambié la frecuencia de los datos

Al principio trabajé con datos diarios. Al representar las predicciones vi que el modelo solía reaccionar cuando el precio ya había cambiado. Volví a preparar los datos y mantuve la frecuencia semanal del [boletín de precios de la Comisión Europea](https://energy.ec.europa.eu/data-and-analysis/weekly-oil-bulletin_en). Para cada semana calculé medias, cierres y variaciones a partir de las cotizaciones diarias de Yahoo Finance.

Después probé a predecir la variación semanal y sumarla al último PVP conocido. Para ello utilicé tres señales: el cambio en la cotización del Brent, la variación de los futuros de gasolina y el último cambio observado en el surtidor.

## Qué modelo elegí

Tras probar varios algoritmos, entre ellos Random Forest y SVR, comparé tres regresores manteniendo las mismas reglas para las subidas y bajadas bruscas del Brent. Entrené con el primer 80 % de los datos y evalué sobre el 20 % más reciente.

| Regresor | Error absoluto medio (céntimos/litro) |
| --- | ---: |
| Ridge | 1,25 |
| Bayesian Ridge | 1,07 |
| Gradient Boosting | **1,04** |

Me quedé con Gradient Boosting por su menor error medio. En esta comparación partí del precio real de la semana anterior en cada paso. **No evalué por separado el error a una y a dos semanas.**

En las semanas anteriores al desarrollo del modelo, tuvo lugar un cambio importante que propició un mayor error en las predicciones: el fin de la rebaja del IVA, del 21 al 10%, que se aplicó en España. Aunque esta variable era conocida, decidí comprobar cómo respondía el modelo sin introducirla. Una mejora para el proyecto podría incluir una variable dummie o una función condicional, que represente qué porcentaje de IVA se debe aplicar en cada periodo.

## Informe de Power BI

Cargué los resultados en PostgreSQL y conecté Power BI para comparar los modelos por periodo y consultar las predicciones. En la captura está seleccionado Bayesian Ridge.

![Comparación del precio real de la gasolina 95 con las estimaciones de Bayesian Ridge](04_power_bi/capturas/04_modelos.png)

[Ver las ocho capturas](04_power_bi/capturas/) · [Consultar el diseño del informe](04_power_bi/informe.Report/)

## Cómo recorrer el proyecto

1. [Investigación inicial](01_investigacion/investigacion.docx). Mis notas sobre los componentes del precio y las fuentes de datos. Se conserva en su formato original como documento de trabajo, sin haber sido elaborado como una memoria formal de resultados.
2. [ETL y experimentos](02_datos_y_modelos/01_ETL.ipynb). Preparación de las series y pruebas de modelos. La comparativa está en el apartado 4.
3. [Modelo final](02_datos_y_modelos/02_modelo_final.ipynb). Predicción a dos semanas, preparación de los datos para Power BI y carga en PostgreSQL.
4. [Esquema SQL](03_sql/base_de_datos.sql). Tablas y vista que une los precios históricos con las predicciones.

Los cuadernos conservan las salidas de las prácticas. Para repetir las pruebas, abre Jupyter en `02_datos_y_modelos`, junto al Excel del boletín. Las cotizaciones se descargan con `yfinance` al ejecutar el código, por lo que los resultados pueden cambiar.

La carga en PostgreSQL requiere un `config.json` local, que no se incluye. Antes de cargar los datos hay que comprobar que los nombres de las tablas y columnas coincidan con el esquema. **El script SQL empieza eliminando tablas.** Utiliza una base de pruebas vacía.

La carpeta de Power BI incluye las capturas y el diseño del informe. Para usarlo de forma interactiva hace falta el modelo de datos original, que queda fuera del repositorio junto con la conexión al servidor.
