# 📊 Marketing Analytics Dashboard 2024

Dashboard de análisis de campañas digitales con inteligencia artificial integrada, construido para un e-commerce de indumentaria con presencia en Meta Ads y Google Ads.

🔗 **[Ver dashboard interactivo en Looker Studio →](#)** *https://datastudio.google.com/reporting/4de58bc8-cce6-42e3-923f-57af5645a4ee*

---

## 🎯 Problema de negocio

Una empresa de e-commerce invierte mensualmente en campañas de Meta Ads y Google Ads sin visibilidad clara sobre qué canal, qué tipo de campaña y qué período del año genera mejor retorno. Las decisiones de presupuesto se tomaban sin datos consolidados ni análisis sistemático.

**Preguntas que este proyecto responde:**
- ¿Dónde convierte mejor el presupuesto: Meta o Google?
- ¿Qué campañas tienen el CPA más bajo?
- ¿Cuándo concentrar inversión a lo largo del año?
- ¿Cómo redistribuir presupuesto para maximizar ROAS?

---

## 🛠️ Stack tecnológico

| Herramienta | Uso |
|---|---|
| Google Sheets | Base de datos central y capa de transformación |
| Looker Studio | Dashboard interactivo y visualización |
| Claude AI (Anthropic) | Generación de análisis ejecutivo automático |
| Make (Integromat) | Automatización del flujo de datos |

> **Nota:** El análisis de IA de este proyecto fue generado con Claude API. El flujo de automatización con Make está documentado en la sección de arquitectura más abajo.

---

## 📁 Estructura del proyecto

```
marketing-analytics-dashboard/
│
├── data/
│   └── campanas_marketing_2024.csv     # Dataset simulado (384 registros, 12 meses)
│
├── docs/
│   └── arquitectura_flujo.png          # Diagrama del flujo de automatización
│
├── output/
│   └── analisis_ejecutivo_ia.md        # Análisis generado por Claude AI
│
└── README.md
```

---

## 📈 Resultados del análisis

| Métrica | Valor |
|---|---|
| Inversión total | $36.3M ARS |
| Ingresos generados | $1.032M ARS |
| ROAS global | 28.5x |
| Conversiones totales | 60.811 |
| Mejor campaña (ROAS) | Meta Retargeting — 74x |
| Campaña con menor CPA | Meta Retargeting — $241 ARS |

---

## 🔍 Hallazgos principales

**1. El retargeting es el motor real del negocio**
Meta Retargeting de compradores previos obtuvo ROAS de 74x con CPA de $241 ARS. La base de clientes existente está altamente activa. Recomendación: aumentar presupuesto de retargeting 20-30% antes de cada temporada alta.

**2. Google Search Branded está subutilizado**
ROAS de 62x y CPA de $268 ARS con presupuesto significativamente menor que campañas de peor retorno. Recomendación: duplicar inversión en Search Branded.

**3. Tres momentos críticos del año**
Hot Sale (mayo) +50% sobre ROAS promedio, Black Friday (noviembre) +70%, Navidad (diciembre) +60%. La inversión adicional en estos períodos tiene retorno garantizado.

**4. Oportunidad de redistribución presupuestaria**
Mover 25% del presupuesto de Awareness y Display hacia Retargeting y Search proyecta ROAS global de 28.5x → ~35x con el mismo gasto total.

---

## ⚙️ Arquitectura del flujo automatizado

```
Google Sheets (datos)
        ↓
    Make / n8n
    (trigger semanal)
        ↓
  Claude API
  (análisis ejecutivo)
        ↓
Google Sheets (output_ia)
        ↓
   Looker Studio
   (dashboard live)
```

**Flujo detallado:**
1. Make lee las métricas consolidadas de la pestaña `metricas_resumen` del Sheet
2. Construye un prompt estructurado con los KPIs del período
3. Llama a Claude API (`claude-sonnet-4-20250514`) con el contexto de negocio
4. Claude devuelve análisis en lenguaje ejecutivo con hallazgos y recomendaciones
5. Make escribe el output en la pestaña `output_ia` del Sheet
6. Looker Studio refleja el análisis actualizado en tiempo real

---

## 📊 Dataset

El dataset contiene 384 registros semanales simulados con datos realistas de campañas digitales:

- **Período:** Enero – Diciembre 2024
- **Campañas:** 8 campañas (Meta Ads y Google Ads)
- **Variables:** 20 columnas (gasto, ingresos, conversiones, clicks, impresiones, ROAS, CPA, CTR, CVR, CPM, temporada, región, canal, tipo)
- **Estacionalidad:** Hot Sale, Liquidación de Julio, Black Friday, Navidad

---

## 🚀 Cómo replicar este proyecto

1. Descargá el CSV de `/data/campanas_marketing_2024.csv`
2. Importalo a Google Sheets
3. Conectá Looker Studio al Sheet (fuente: `datos_crudos`)
4. Creá los campos calculados: `ROAS = SUM(ingresos_ars)/SUM(gasto_ars)` y `CPA = SUM(gasto_ars)/SUM(conversiones)`
5. Para el flujo de IA: configurá Make con HTTP module → Anthropic API → Google Sheets module

---

## 👤 Autor

**Enzo Estevez**
Analista de datos | Business Analytics | Marketing Analytics

[www.linkedin.com/in/enzoestevez](#) · [https://enzoestevez.com/](#) · [mailto:enzoestevez6@gmail.com](#)