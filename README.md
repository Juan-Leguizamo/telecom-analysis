# Análisis ConnectaTel

Ejercicio práctico de análisis exploratorio de datos para evaluar el comportamiento de clientes de **ConnectaTel** (empresa de telecomunicaciones en Latinoamérica) con datos registrados desde **2022** hasta **2024**, comparando los planes **Básico** y **Premium**.

## Datasets utilizados

- **`plans.csv`** (cargado como `plans`): catálogo de planes (`Basico` y `Premium`), tarifas mensuales, minutos y mensajes incluidos, y costos por excedentes.
- **`users_latam.csv`** (cargado como `users`): información de 4,000 usuarios (`user_id`, nombre, edad, ciudad, fecha de registro, plan y fecha de baja).
- **`usage.csv`** (cargado como `usage`): 40,000 registros de actividad real (`call` y `text`), con duración de llamadas y longitud de mensajes.

## Etapas del análisis

1. **Carga y exploración inicial:** importación de librerías (`pandas`, `numpy`, `matplotlib`, `seaborn`), lectura de archivos, revisión de dimensiones (`.shape`), tipos de datos (`.info()`) y primeras filas.
2. **Diagnóstico de calidad de datos:** detección de valores nulos y su proporción en `users` y `usage`, identificación de valores atípicos/sentinels (como `-999` en `age` y `?` en `city`) y revisión de fechas fuera de rango (registros con año `2026`).
3. **Limpieza y tratamiento de nulos:** imputación de `-999` en `age` con la mediana, reemplazo de `?` y fechas futuras por `pd.NA`, y verificación de que los nulos en `duration` y `length` siguen un patrón MAR según el tipo de evento (`call` o `text`).
4. **Agregación por usuario y resumen estadístico:** agrupación de `usage` por `user_id` para obtener `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`, unión con `users` (`user_profile`) y revisión de estadísticos descriptivos y distribución porcentual por plan.
5. **Visualización y detección de outliers:** histogramas segmentados por plan (`age`, `cant_mensajes`, `cant_llamadas`) y boxplot para identificar valores extremos.
