---
title: "Introducción — Entrenamiento de Atención Selectiva"
author: "Equipo de desarrollo / 2233034594Diana"
date: "2026-02-26"
output: html_document
---

## Resumen ejecutivo

Este documento presenta la introducción de una aplicación de juego diseñada como un sistema de entrenamiento cognitivo de vanguardia, cuyo objetivo principal es entrenar la atención selectiva del usuario. La aplicación materializa teorías clásicas de la atención en un entorno digital dinámico y adaptativo, combinando rigor científico con mecánicas lúdicas para maximizar la adherencia y la generalización al mundo real.

## Objetivos

- Diseñar una experiencia de juego que ejercite, evalúe y potencie la atención selectiva.
- Traducir principios teóricos clásicos de la atención (filtros, foco, integración de características, carga atencional) en tareas digitales controladas.
- Incorporar adaptación en tiempo real para mantener el desafío en la “zona de entrenamiento” óptima.
- Capturar métricas relevantes (precisión, tiempos de reacción, señales de sesgo, medidas de carga) para evaluación longitudinal.

## Fundamentación teórica

La intervención se apoya en modelos y hallazgos clave de la investigación en atención:

- Teoría del filtro (Broadbent, 1958): la selección temprana de estímulos según características relevantes.
- Teoría de la atenuación (Treisman, 1964): la selección por relevancia que permite procesamiento parcial de distractores.
- Spotlight y zoom de atención (Posner, 1980): la atención como un foco espacial que puede moverse y cambiar de tamaño.
- Feature Integration Theory (Treisman & Gelade, 1980): unión de características mediante atención para reconocer objetos complejos.
- Load Theory (Lavie, 1995): la relación entre carga perceptiva/cognitiva y la susceptibilidad a distracciones.

Estas teorías guían el diseño de tareas (búsqueda visual, flanker, cueing, tareas duales) que manipulan variables críticas como densidad de estímulos, similitud entre objetivos y distractores, señales espaciales y carga cognitiva.

## Diseño del juego — mapeo teoría → mecánica

- Búsqueda visual (Feature vs. Conjunction):
  - Mecánica: encontrar un objetivo entre distractores que varían en número y similitud.
  - Teoría: analiza si la búsqueda es paralela (por rasgo) o serial (por conjunción), entrenando la eficiencia perceptiva.

- Flanker y Stroop-like:
  - Mecánica: responder a estímulos objetivo mientras aparecen flanqueadores congruentes/incongruentes.
  - Teoría: evalúa control inhibitorio y selección de la señal focal frente a interferencias.

- Cueing espacial (Posner-like):
  - Mecánica: indicios válidos/ inválidos que condicionan la anticipación espacial.
  - Teoría: mide la orientación atencional y la capacidad de reorientación.

- Tareas de carga dual/adaptativa:
  - Mecánica: combinar una tarea perceptiva con una tarea de memoria o decisión para manipular carga.
  - Teoría: pone a prueba la Load Theory y la distribución de recursos atencionales.

## Adaptación y personalización

- Algoritmo adaptativo por desempeño: ajuste dinámico de dificultad (densidad, tiempo límite, similitud distractora) para mantener tasas de acierto y RT en la “zona óptima de aprendizaje”.
- Perfiles individuales: generación de perfiles cognitivos por usuario (puntos fuertes, vulnerabilidades) y rutas de entrenamiento personalizadas.
- Schedule de entrenamiento: recomendaciones de sesiones (duración, frecuencia) basadas en evidencia sobre consolidación y plasticidad cognitiva.

## Métricas y análisis

- Medidas primarias:
  - Precisión por condición
  - Tiempo de reacción (RT) mediana y distribución
  - Sensibilidad (d') cuando hay decisiones de señal/ruido
- Medidas secundarias:
  - Índices de velocidad-precisión
  - Efectos de cueing (beneficio/coste)
  - Interferencia por distractores (flanker effect)
- Analítica longitudinal:
  - Curvas de aprendizaje por sesión
  - Transferencia a tareas no entrenadas y medidas funcionales (si se recogen)
  - Estimadores de retención y decay (follow-up)

## Experiencia de usuario y diseño ético

- Gamificación respetuosa: objetivos claros, feedback inmediato, progresión visible y recompensas no manipulativas.
- Accesibilidad: ajustes visuales, opciones de contraste, tiempos ampliables, control de velocidad.
- Privacidad y consentimiento: almacenado seguro de datos, consentimiento informado claro, posibilidad de exportar/borrar datos.
- Consideraciones clínicas: advertencias si se detectan patrones que sugieran evaluación clínica (no reemplaza diagnóstico profesional).

## Implementación y validación

- Fases:
  1. Prototipo alfa con tareas básicas y registro de métricas.
  2. Piloto controlado con muestras pequeñas para calibrar parámetros adaptativos y métricas.
  3. Estudio de validación con medidas externas (tests estándar de atención) y análisis de fiabilidad y validez.
- Validación cruzada: correlación con tests neuropsicológicos (p. ej., CPT, visual search labs) y evaluación de sensibilidad a cambios tras intervención.

## Ejemplo mínimo (placeholder de código para registro de sesión)

```{r}
# Código de ejemplo: iniciar registro de sesión (placeholder)
library(jsonlite)
session <- list(user_id = "usuario_123", start_time = Sys.time(), task = "visual_search")
write_json(session, path = "logs/session_usuario_123.json")
```

## Referencias sugeridas (selección)
- Broadbent, D. E. (1958). Perception and Communication.
- Treisman, A. (1964). Selective attention in man.
- Posner, M. I. (1980). Orienting of attention.
- Treisman, A., & Gelade, G. (1980). A feature-integration theory of attention.
- Lavie, N. (1995). Perceptual load as a necessary condition for selective attention.

---

Notas finales: este borrador está pensado como introducción técnica y accesible para stakeholders científicos y de producto. Puedo generar también:
- Una versión corta (pitch) o una versión divulgativa para usuarios.
- Insertar ejemplos reales de datos y gráficos R (ggplot) para la sección de análisis.
- Añadir metadatos YAML para integración en sitepkg / pkgdown o GitHub Pages.
