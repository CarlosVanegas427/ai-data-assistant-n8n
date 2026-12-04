# 📊 DataPulse AI — Agente Conversacional de Inteligencia de Negocios & Orquestación n8n

Interfaz web interactiva conectada a flujos de automatización en **n8n** y **Agentes de Inteligencia Artificial** para consultar bases de datos empresariales mediante lenguaje natural (texto o voz), renderizar análisis en Markdown y exportar resultados tabulares directamente a **Excel (`.xlsx`)** o **texto plano (`.txt`)**.

## 🚀 Demo Interactivo en Vivo
👉 **[Abrir Interfaz Web DataPulse AI (GitHub Pages)](https://carlosvanegas427.github.io/ai-data-assistant-n8n/)**

---

## 🏗️ Arquitectura de la Solución

~~~mermaid
flowchart LR
    U[Usuario / Analista] -->|Texto o Voz Web Speech API| UI[Frontend HTML + Tailwind + JS]
    UI -->|POST JSON Payload| WH[Webhook Trigger n8n]
    WH --> AG[Agente IA / LLM + Memoria]
    AG -->|Generación SQL / Herramientas| DB[(Data Warehouse / PostgreSQL / Redshift)]
    DB -->|Resultados Tabulares| AG
    AG -->|Texto Markdown + Audio Base64| UI
    UI -->|SheetJS| XLS[Exportación Excel .xlsx / .txt]
~~~

---

## 👨‍💻 Autor

**Carlos Fernando Vanegas Alfonso**  
*Ingeniero de Datos & Especialista en Automatización e Inteligencia Artificial*  
[LinkedIn](https://www.linkedin.com/in/carlos-vanegas-0a2897218/) | [GitHub](https://github.com/CarlosVanegas427)
