# agente-celulares-n8n
## 0. Descripción del Proceso a Automatizar

El proceso automatizado corresponde a la **atención comercial inicial, soporte técnico de primer nivel y triage de tickets** de una empresa de venta y reparación de celulares.

### Situación actual (sin automatización)
* Los clientes escriben por distintos canales (consultas web/mensajería vía **Webhook** y formularios/planillas de **Google Sheets**).
* Un operador humano debe leer cada mensaje, buscar manualmente en archivos internos si hay stock de repuestos o equipos, revisar precios (muchas veces sujetos a la cotización diaria del dólar), verificar políticas de garantía y redactar la respuesta caso por caso.
* Esto genera demoras en los tiempos de respuesta, trabajo repetitivo en consultas frecuentes (*"¿tienen batería para Samsung A54?"*, *"¿cuál es el plazo de entrega?"*) y riesgo de brindar información desactualizada o incompleta.

### Situación objetivo (con n8n + AI Agent + RAG)
* Un único flujo en **n8n** unifica todas las entradas (`Webhook`, `Google Sheets` y actualizaciones periódicas de cotización vía `HTTP Request`), consulta la base de conocimiento del negocio (`base_celulares.txt` en Vector Store), clasifica el ticket y decide automáticamente si puede responderse al instante (`[LISTO]`) o si requiere intervención humana (`[REVISAR]`).

---

## 0.1. Cálculo del ROI Estimado (Tiempo Ahorrado vs. Costo de Implementación)

Los valores están expresados como una **estimación conservadora** para una pyme de celulares con un volumen moderado de consultas:

### Parámetros base
* **Volumen de consultas:** 40 consultas/día × 22 días hábiles = **880 consultas/mes**.
* **Tiempo manual promedio por consulta** (leer, buscar en listas/políticas, redactar y registrar): **4 minutos**.
  * Tiempo manual mensual total: $880 \times 4\text{ min} = 3.520\text{ min} \approx \mathbf{58,7\text{ horas/mes}}$.
* **Tasa de automatización conservadora (RAG):** **70%** de las consultas son frecuentes y se resuelven con `[LISTO]`; el **30%** restante (equipos mojados, garantías legales o casos ambiguos) se deriva con `[REVISAR]`, pero ya clasificado y resumido, reduciendo su gestión de 4 min a **1,5 min**.
  * Tiempo con automatización:
    * 616 consultas automáticas (`[LISTO]`): $0\text{ min}$ humanos.
    * 264 consultas derivadas (`[REVISAR]`): $264 \times 1,5\text{ min} = 396\text{ min} \approx \mathbf{6,6\text{ horas/mes}}$.
* **Tiempo neto ahorrado:** $58,7 - 6,6 = \mathbf{52,1\text{ horas/mes}}$ (~13 horas semanales liberadas).

### Valor económico del ahorro vs. Costos
| Concepto | Estimación mensual (USD) | Notas |
| :--- | :--- | :--- |
| **Ahorro en horas operativas** | **$260,50** | 52,1 h/mes valorizadas a un costo hora operativo de **$5 USD/h**. |
| **Costo de API de IA (Gemini Flash + Embeddings)** | **-$3,00 a -$8,00** | Consumo estimado bajo en capa de pago por uso (o $0 en tier gratuito para pruebas). |
| **Costo de infraestructura (n8n + Google Workspace)** | **-$0,00 a -$20,00** | $0 si se corre autoalojado en PC/servidor existente; ~$20/mes si se usa n8n Cloud Starter. |
| **Beneficio neto mensual estimado** | **~$232,50 a $257,50** | Una vez amortizada la implementación. |

### Retorno sobre la Inversión (ROI) y Periodo de Recupero
* **Costo de implementación inicial (única vez):** 12 horas de diseño, configuración de n8n, carga de `base_celulares.txt` y pruebas × $10 USD/h = **$120 USD**.
* **Periodo de recupero (*Payback*):** $\frac{\$120}{\$232,50} \approx \mathbf{0,52\text{ meses}}$ (**~16 días de operación**).
* **ROI estimado a 12 meses:**
  $$\text{ROI} = \frac{(\$232,50 \times 12) - \$120}{\$120} \times 100 = \mathbf{2.225\%}$$

---

## 0.2. ¿Por qué este proceso es un buen candidato para RAG?

No todos los procesos justifican una arquitectura **RAG (Retrieval-Augmented Generation)**. Este caso de atención y soporte técnico de una empresa de celulares es un candidato ideal por cuatro motivos concretos:

1. **Información cambiante y propia del negocio:** Un modelo de IA genérico no conoce el stock real, los precios de reparación de cada modelo, las demoras de entrega ni las políticas de garantía particulares de la empresa. Con RAG, el agente consulta `base_celulares.txt` en la Vector Store cada vez que recibe una pregunta; si cambia un precio o una condición, solo se actualiza el documento sin reentrenar el modelo.
2. **Alto volumen de consultas repetitivas con respuestas verificables:** Gran parte de las consultas (precios de baterías/pantallas, horarios, plazos de garantía, requisitos de recepción) ya está escrita en documentos operativos. RAG permite recuperar el fragmento exacto y responder con consistencia.
3. **Reducción crítica de alucinaciones:** En soporte comercial y técnico, inventar un precio o prometer una cobertura de garantía inexistente genera pérdidas económicas y reclamos. Anclar las respuestas a los fragmentos recuperados por la Vector Store, sumado al guardrail `[REVISAR]` del *System Prompt*, asegura que el agente solo afirme lo que está respaldado por la documentación.
4. **Escalabilidad y mantenimiento simple:** Incorporar nuevos modelos de celulares, promociones o preguntas frecuentes consiste simplemente en agregar texto a la base documental y reindexar la Vector Store, sin tocar la lógica del flujo ni las reglas del enrutador en n8n.
