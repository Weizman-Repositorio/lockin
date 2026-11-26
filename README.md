🎯 Lockin — Personalized Study Plan Generator
Lockin es una aplicación web interactiva diseñada para ayudar a estudiantes a descubrir su flujo de estudio ideal. A través de un cuestionario diagnóstico rápido, la aplicación analiza tus hábitos de memoria, enfoque y organización para recomendarte técnicas de estudio basadas en evidencia científica, creando un plan de acción semanal listo para ejecutar.
---
✨ Características Principales
🧠 Diagnóstico de Perfil de Aprendizaje: Cuestionario dinámico de 10 preguntas con barra de progreso que evalúa estilo cognitivo, retención, nivel de atención y manejo del tiempo.
📚 Motor de Recomendación Inteligente: Algoritmo que filtra entre 15 técnicas de estudio (Active Recall, Spaced Repetition, Feynman Technique, Cornell Notes, Dual Coding, entre otras) para asignar las 3 a 5 más efectivas para tu perfil.
📅 Plan de Acción Semanal Interactivo: Rutina personalizada de lunes a domingo con checklist interactivo para dar seguimiento a tus hábitos.
⏱️ Temporizador Pomodoro Integrado: Reloj de enfoque de 25 minutos con alertas de descanso para sesiones de estudio profundo.
📝 Blurting Sandbox: Espacio de escritura activa para aplicar el método Blurting (escribir todo lo que recuerdas sin mirar apuntes) con opción de descargar tus notas en formato `.txt`.
🎧 Focus Audio Widget: Reproductor flotante persistente con música ambiental Lo-Fi para mantener la concentración sin salir de la app.
🎨 Interfaz Moderna: Diseño limpio basado en Glassmorphism, animaciones fluidas y totalmente responsivo.
---
🛠️ Tecnologías Utilizadas
HTML5 — Estructura semántica.
CSS3 — Variables nativas, Flexbox, animaciones `@keyframes` y efectos Glassmorphism.
JavaScript (ES6+) — Arquitectura modular orientada a objetos (Vanilla JS, sin dependencias ni frameworks externos).
---
📂 Estructura del Proyecto
```text
lockin/
├── index.html          # Punto de entrada y contenedor principal
├── style.css           # Estilos globales, paleta de colores y componentes UI
└── src/
    ├── data.js         # Base de datos de métodos de estudio y preguntas
    ├── logic.js        # Algoritmo de evaluación y generador de rutinas
    ├── ui.js           # Renderizado dinámico del DOM y gestión de vistas
    └── app.js          # Controlador principal, Pomodoro y lógica de estado
