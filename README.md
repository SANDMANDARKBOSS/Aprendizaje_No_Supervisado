# Aprendizaje No Supervisado · Segmentación de clientes de e-commerce

Tarea Complementaria de **Base de Conocimiento** · Ingeniería de Software, 7mo semestre · ESPOCH

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SANDMANDARKBOSS/Aprendizaje_No_Supervisado/blob/main/Tarea2_Segmentacion_Clientes.ipynb)

- **Video de la presentación:** [ver en OneDrive](https://liveespochedu-my.sharepoint.com/:v:/g/personal/sebastian_yambay_espoch_edu_ec/IQDTS3Epu1BeR6e3H8k4I2d2Aco6Q8zT5JTtpoOW-G9AMp0?e=EEgpeT)
- **Notebook:** [`Tarea2_Segmentacion_Clientes.ipynb`](Tarea2_Segmentacion_Clientes.ipynb) (se ejecuta completo sin errores: *Entorno de ejecución → Ejecutar todo*)
- **Dataset propio:** [`dataset_clientes_ecommerce.csv`](dataset_clientes_ecommerce.csv) (lo regenera el mismo notebook con semilla 42)
- **Gráficos:** carpeta [`figuras/`](figuras)

## Contenido del notebook

1. **Creación del dataset:** 1 200 clientes generados a partir de 5 arquetipos (cazador de ofertas, cliente premium, comprador frecuente leal, explorador indeciso y cliente dormido). El 12 % son clientes híbridos y hay 24 clientes anómalos (revendedores, devoluciones masivas y bots).
2. **EDA:** detección de atípicos (IQR frente a un criterio multivariante de distancia a los vecinos), pair plot y justificación de la estandarización.
3. **K-Means:** codo y Silhouette para k = 2…12 (se eligió k = 5, Silhouette 0.425), heatmap de centroides en escala original y PCA a 2 componentes (56.9 % de la varianza).
4. **DBSCAN:** 5 combinaciones de `eps` y `min_samples`. La mejor (1.35, 15) marca como ruido a los 24 clientes anómalos.
5. **Caracterización de segmentos:** tabla de medias, nombres de negocio y una estrategia de marketing para cada segmento.
6. **Evidencia para las preguntas técnicas:** K-Means con y sin estandarizar (Silhouette de 0.42 frente a 0.09), varianza del PCA y estabilidad de k.

## Ejecutar en local

```bash
pip install -r requirements.txt
jupyter notebook Tarea2_Segmentacion_Clientes.ipynb
```
