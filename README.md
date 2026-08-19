# 🏋️‍♂️ Asistente Multi-Agente para Centro de Alto Rendimiento

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![OpenAI](https://img.shields.io/badge/LLM-OpenAI-green?style=flat-square&logo=openai)
![FAISS](https://img.shields.io/badge/Vector_DB-FAISS-orange?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Multi--Agent_Routing-purple?style=flat-square)

## 📖 Resumen Ejecutivo

El **Asistente Multi-Agente para Centros de Alto Rendimiento** es una solución de Inteligencia Artificial diseñada para optimizar el flujo operativo y comercial de recintos deportivos multimodales (CrossFit, HYROX, Halterofilia). 

Su objetivo principal es automatizar el *onboarding* seguro de atletas principiantes y resolver consultas técnicas de usuarios avanzados, liberando al *staff* técnico para priorizar la supervisión presencial en la tarima.

---

## 🎯 Público Objetivo y Problema que Resuelve

*   **Público Objetivo:** Atletas en fase de adaptación (que requieren guía biomecánica y de seguridad) y competidores de nivel Rx (que consultan sobre periodización y programación).
*   **Impacto Operativo:** Estandariza la atención, acelera la cualificación de prospectos y centraliza el conocimiento metodológico del centro, mitigando la desinformación.

---

## 🏗️ Arquitectura: Enrutamiento Dinámico por Agentes

El proyecto implementa **Agentic Routing**, una arquitectura donde un "Orquestador" evalúa el *prompt* del usuario y deriva la conversación de manera dinámica hacia especialistas virtuales (Coach, Comercial, Nutricionista).

### 💡 Innovación Táctica: El Pivot Biomecánico-Comercial
A diferencia de los flujos lineales rígidos, este sistema multi-agente maneja intenciones simultáneas. 
**Ejemplo de uso:** Si un usuario intenta comprar un plan pero menciona temor a agravar una hernia discal, el sistema no fuerza la venta. El Orquestador deriva la consulta al **Agente Entrenador** para recomendar adaptaciones técnicas (ej. progresiones *Top-Down* o uso de bloques), y luego devuelve el contexto al **Agente Comercial** para cerrar la inscripción de forma empática y segura.

---

## 💻 Tecnologías Utilizadas

*   **Python:** Lenguaje base para la lógica de enrutamiento y orquestación.
*   **Modelos OpenAI:** Motor cognitivo para el procesamiento de lenguaje natural de los agentes.
*   **FAISS (Vector Embeddings):** Base de datos vectorial para el almacenamiento y recuperación ágil (RAG) de guías biomecánicas, programación de WODs y planes comerciales.

---

## 🚀 Instalación y Ejecución

1. Clona este repositorio:
   ```bash
   git clone [https://github.com/tu-usuario/ia-asistente-centro-deportivo.git](https://github.com/tu-usuario/ia-asistente-centro-deportivo.git)
