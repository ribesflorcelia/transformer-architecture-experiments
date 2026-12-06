# Arquitecturas de Atención en Transformers

Implementación y experimentación con mecanismos de atención en modelos de lenguaje basados en Transformers, centrándose en **Sliding Window Attention (SWA)** y **Grouped-Query Attention (GQA)**.

El proyecto estudia cómo estas arquitecturas afectan al rendimiento de los modelos de lenguaje, la recuperación de información, el consumo de memoria y el coste computacional.

## Contenido

### 1. Sliding Window Attention (SWA)

Implementación de mecanismos de atención local que limitan la atención de cada token a una ventana determinada de tokens anteriores.

Los experimentos incluyen:

- Comparación de configuraciones de atención local con la atención global estándar.
- Evaluación de diferentes tamaños de ventana y combinaciones de capas de atención local y global.
- Comprobación del correcto funcionamiento de la implementación, incluyendo las máscaras causales y los límites de las ventanas.
- Análisis del impacto en el rendimiento del modelo de lenguaje y en la perplejidad.
- Estudio de la recuperación de información a larga distancia mediante tareas sintéticas.
- Comparación del consumo de memoria y del tiempo de ejecución.

### 2. Grouped-Query Attention (GQA)

Implementación y evaluación de **Grouped-Query Attention**, un mecanismo que reduce el número de cabezas de Key y Value (K/V), manteniendo constante el número de cabezas de Query (Q).

Los experimentos incluyen:

- Comparación de configuraciones con diferentes números de cabezas K/V.
- Verificación de las dimensiones de salida y del comportamiento causal de la atención.
- Evaluación del rendimiento del modelo de lenguaje y de la perplejidad en validación.
- Medición del tiempo de entrenamiento y del consumo de memoria de la GPU.
- Análisis de las implicaciones de reducir el número de cabezas K/V.

## Resultados y observaciones

### Sliding Window Attention

Los experimentos muestran que las configuraciones híbridas que combinan atención local y global pueden obtener resultados competitivos en modelado del lenguaje frente a la atención global estándar.

Sin embargo, limitar la ventana de atención afecta a la capacidad del modelo para recuperar información situada a grandes distancias. Los experimentos de recuperación sintética muestran esta limitación, mientras que las configuraciones híbridas permiten cierta propagación de información entre capas.

Aunque la atención local puede reducir el consumo de memoria en secuencias largas, la implementación mediante procesamiento por bloques introduce una sobrecarga computacional. Por tanto, reducir el uso de memoria no implica necesariamente una ejecución más rápida.

### Grouped-Query Attention

Los experimentos con GQA analizan el equilibrio entre la reducción del número de cabezas K/V y el mantenimiento del rendimiento del modelo de lenguaje, midiendo también el coste computacional y el consumo de memoria.

## Tecnologías utilizadas

- Python
- PyTorch
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- tiktoken

## Estructura del repositorio

```text
.
└── LM_ampliacion.ipynb    # Implementación y experimentos con SWA y GQA
```

## Cómo ejecutar el proyecto

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/TU_USUARIO/transformer-attention-architectures.git
   ```

2. Instalar las dependencias necesarias.

3. Abrir el notebook:

   ```bash
   jupyter notebook LM_ampliacion.ipynb
   ```

4. Ejecutar las celdas del notebook para reproducir las implementaciones y los experimentos.

## Contexto del proyecto

Proyecto académico centrado en la implementación y el análisis experimental de mecanismos de atención en modelos de lenguaje basados en arquitecturas Transformer.
