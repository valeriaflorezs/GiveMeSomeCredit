# Give Me Some Credit: EDA y clasificación de riesgo crediticio

[English](README.md) · **Español**

Primera fase de un proyecto de clasificación de riesgo crediticio sobre el conjunto público [Give Me Some Credit](https://www.kaggle.com/c/GiveMeSomeCredit) (Kaggle; 150.000 clientes, 11 variables financieras y de comportamiento): ETL, análisis exploratorio a fondo, un primer modelo de regresión logística y un reporte con formato de artículo científico. Universidad del Norte (Barranquilla, Colombia).

## Resultados

- **Limpieza:** imputación por mediana de dos variables con faltantes y eliminación de un registro con edad inválida; quedan 149.999 filas sin nulos.
- **Hallazgos del EDA:** fuerte desbalance de clases (93,32 % sin morosidad grave frente a 6,68 %), asimetría positiva en la mayoría de variables numéricas, un código especial (96/98) en las tres variables de conteo de atrasos que no es un conteo real y una anomalía en `DebtRatio` explicada por los registros sin ingreso reportado.
- **Enfoque estadístico:** con N ≈ 150.000 se evitaron las pruebas formales de normalidad (exceso de potencia); se usaron diagnósticos de forma, la prueba U de Mann–Whitney con tamaño de efecto corregido por empates (r de Rosenthal) y AUC univariado para ocho variables numéricas.
- **Primer modelo:** regresión logística, dividiendo entrenamiento y prueba antes de imputar y escalar para evitar fuga de información. Accuracy ≈ 93,6 % y AUC-ROC ≈ 0,821, pero solo 16 % de recall en los clientes con morosidad grave: el umbral por defecto no aprovecha la capacidad de discriminación del modelo con datos tan desbalanceados.

**Próximos pasos:** cerrar la brecha de recall (pesos de clase, remuestreo o ajuste de umbral) y reescalar `RevolvingUtilizationOfUnsecuredLines` como se hizo con `DebtRatio`.

## Contenido

| Ruta | Contenido |
|---|---|
| `docs/intro.md` | Portada del libro y resumen |
| `docs/analisis_exploratorio.ipynb` | EDA completo y regresión logística, paso a paso |
| `docs/paper.md`, `docs/paper.pdf` | Reporte de avance (plantilla Springer Nature) |
| `docs/Tarea1.ipynb` | Ejercicio del curso con datos de Lending Club: EDA, preprocesamiento y modelos en scikit-learn y PySpark, con un caso real de fuga de datos (`loan_status` entre las predictoras) |
| `paper/` | Fuente LaTeX y figuras |

## Tecnologías

Python · pandas · NumPy · SciPy · statsmodels · scikit-learn · SHAP · PySpark · Matplotlib · Seaborn · Plotly · Jupyter Book · LaTeX

## Cómo ejecutarlo

```bash
pip install -r docs/requirements.txt
jupyter-book build docs/
```

O abre `docs/analisis_exploratorio.ipynb` en Jupyter.

## Proyecto relacionado

[GiveMeSomeCredit_R](https://github.com/valeriaflorezs/GiveMeSomeCredit_R): el mismo EDA en R como libro Bookdown, con un Random Forest explicado con SHAP.

## Autoras

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López
