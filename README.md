# Tarea 2 · Aprendizaje No Supervisado — Segmentación de clientes de e-commerce

Ingeniería de Software · 7mo semestre · Docente: Isaac Torres · Autor: Alejandro Villena

**Video demostrativo:** [ver en OneDrive](https://liveespochedu-my.sharepoint.com/:v:/g/personal/neyser_villena_espoch_edu_ec/IQANEAhb5MZ7RqFz7SCqWxLvAWZv-7SgedL9QixMuh1X1O0?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=J1x7gu)

Segmentación de clientes **sin etiquetas** con K-Means y DBSCAN sobre un **dataset propio** de 440 clientes
(432 tras limpieza) generado a partir de 5 arquetipos coherentes con ruido realista.

## Contenido

| Archivo | Descripción |
|---|---|
| `Tarea2_Aprendizaje_No_Supervisado.ipynb` | Notebook completo y comentado: dataset, EDA, K-Means, PCA, DBSCAN, caracterización y preguntas técnicas |
| `data/clientes_ecommerce_raw.csv` | Dataset generado (incluye 8 errores de captura que se eliminan en el EDA) |
| `data/clientes_ecommerce_con_cluster.csv` | Dataset limpio con las columnas `cluster`, `dbscan` y `segmento` |
| `figuras/` | Todas las gráficas: boxplots, pair plot, codo + silhouette, heatmap de centroides, PCA, k-distancias, DBSCAN |
| `requirements.txt` | Dependencias |
| `informe/Informe_Tarea2_Aprendizaje_No_Supervisado.pdf` | Informe PDF de la tarea |

## Cómo ejecutarlo

**Opción A: Google Colab.** Abrir el notebook en Colab (`File → Open notebook → GitHub`) y ejecutar
`Runtime → Run all`. No necesita archivos externos: el dataset se genera dentro del notebook.

**Opción B: local**

```bash
pip install -r requirements.txt
jupyter notebook Tarea2_Aprendizaje_No_Supervisado.ipynb   # Kernel → Restart & Run All
```

## Resumen de resultados

- **k = 5**, elegido con el codo (la caída de inercia pasa de 21.8 % a 5.5 % después de k = 5) y con el
  **Silhouette máximo (0.387)**. Estabilidad por bootstrap: ARI medio 0.979.
- PCA de 2 componentes: **60.2 %** de la varianza.
- DBSCAN (`eps=1.6`, `min_samples=5`): 3 clusters densos y 35 puntos de ruido, entre ellos los 12 clientes raros
  (revendedores, abuso de devoluciones, bots).
- K-Means sin estandarizar: Silhouette 0.161 medido en el espacio estandarizado (vs. 0.387) y ARI con los arquetipos 0.468 (vs. 0.904).

| Cluster | Segmento | % clientes |
|---|---|---|
| 0 | Cazadores de Ofertas | 24.1 % |
| 1 | Cliente Premium Exclusivo | 19.0 % |
| 2 | Clientes Leales Frecuentes | 21.3 % |
| 3 | Compradores Impulsivos con Devoluciones | 17.4 % |
| 4 | Clientes Dormidos en Riesgo | 18.3 % |
