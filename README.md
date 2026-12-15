# Detective de datos: patrones ocultos en un supermercado

Proyecto final de la materia **Inteligencia Artificial y su Ética** (Maestría en Inteligencia Artificial, TecNM, semestre 2-2026).
Actividad 24, Tema 4.5 Minería de datos.

El cuaderno resuelve las tres misiones de la actividad con datos simulados de un supermercado:

1. **Análisis de canasta de compra:** Apriori vs FP-Growth (soporte, confianza y lift).
2. **Segmentación de clientes:** K-Means vs DBSCAN (silueta, Davies-Bouldin, Calinski-Harabasz y ARI).
3. **Detección de anomalías:** Isolation Forest vs Local Outlier Factor (precisión, recall, F1, ROC-AUC y AP).

## Archivos

| Archivo | Qué es |
|---|---|
| `Actividad24_Detective_de_datos.ipynb` | Cuaderno con todo el código, explicado paso a paso y con los resultados |
| `requirements.txt` | Bibliotecas necesarias |
| `datos/transacciones_supermercado.csv` | Copia de los datos que genera el cuaderno |
| `figuras/` | Gráficas que guarda el cuaderno (cinco de ellas están en el reporte) |

## Bibliotecas necesarias

Python 3.10 o más reciente con:

- numpy
- pandas
- matplotlib
- scikit-learn
- mlxtend (para Apriori, FP-Growth y las reglas de asociación)
- jupyter (para abrir el cuaderno)

Se probó con Python 3.13 (numpy 2.5, pandas 3.0, scikit-learn 1.9, mlxtend 0.25), con Python 3.11 (numpy 1.26, pandas 2.2, scikit-learn 1.5, mlxtend 0.23) y en Google Colab (Python 3.13 con mlxtend 0.23.1). En los tres casos se obtienen los mismos resultados; solo cambian los tiempos de Apriori y FP-Growth.

## Cómo ejecutarlo

**En tu computadora:**

```bash
pip install -r requirements.txt
jupyter notebook Actividad24_Detective_de_datos.ipynb
```

Luego *Kernel > Restart Kernel and Run All Cells*. Tarda menos de un minuto. También se puede abrir en VS Code con la extensión de Jupyter.

**En Google Colab:** subir el archivo `.ipynb` (*Archivo > Subir cuaderno*) y elegir *Entorno de ejecución > Ejecutar todas*. En Colab, la primera celda instala mlxtend 0.23.1, porque en las versiones 0.23.2 a 0.23.4 FP-Growth es muy lento y la celda que compara los tiempos tardaría muchos minutos.

## De dónde salen los datos

No se usaron datos reales de clientes. Los datos se **generan dentro del cuaderno** (sección 2), siguiendo el código base de la actividad: 5,000 transacciones con semilla 42, así que siempre salen iguales. Incluyen:

- 20 productos con precio aproximado y 500 clientes con tarjeta de puntos de cuatro tipos (familias, botaneros, saludables y ocasionales), más compras sin tarjeta.
- Los tres patrones del código base: {Pan, Leche} → Mantequilla, {Cerveza, Papas} → Dulces y {Carne, Verduras} → Salsa.
- 75 transacciones sospechosas: ticket inflado, compra fuera de horario, descuento excesivo y ráfaga de compras.
- Errores a propósito para practicar la limpieza: 40 registros duplicados, 15 tickets vacíos y nombres de productos mal escritos.

El cuaderno guarda una copia en `datos/transacciones_supermercado.csv`. Columnas:

| Columna | Descripción |
|---|---|
| `id_transaccion` | Identificador del ticket |
| `id_cliente` | Tarjeta de puntos (vacío si la compra fue sin tarjeta) |
| `tipo_real` | Tipo de cliente que se usó para simular (solo para evaluar) |
| `fecha_hora` | Fecha y hora de la compra (agosto a octubre de 2026) |
| `productos` | Productos de la compra, separados por `;` |
| `unidades` | Unidades de cada producto, en el mismo orden, separadas por `;` |
| `descuento_pct` | Descuento aplicado (%) |
| `sospechosa` | 1 si es una de las transacciones sospechosas simuladas (solo para evaluar) |
| `tipo_anomalia` | Tipo de transacción sospechosa (solo para evaluar) |
| `total` | Total pagado (pesos) |

## Resultados principales

- Apriori y FP-Growth encuentran los mismos 643 conjuntos frecuentes, y los tres patrones del código base aparecen entre las reglas con mayor lift (2.88 a 3.67).
- K-Means con 4 grupos (silueta 0.457, ARI 0.932) separa a todos los clientes en familias, botaneros, saludables y ocasionales. DBSCAN deja como ruido al 22.6% de los clientes (105 de 464), la mayoría ocasionales.
- LOF con 35 vecinos detecta 71 de las 75 transacciones sospechosas (F1 0.947). Isolation Forest detecta 51 (F1 0.680) y no encuentra ninguna compra fuera de horario.
