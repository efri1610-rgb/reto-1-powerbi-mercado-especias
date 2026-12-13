# 🌶️ Reto 1: Dashboard de Operaciones y Rentabilidad | Mercado de las Especias (Power BI)

![Estado](https://shields.io)
![Herramienta](https://shields.io)
![Área](https://shields.io)


> **Proyecto desarrollado por Eva Plana Obispo como Reto 1 del programa de especialización en BI y Big Data - Nivel 3 (Odisea Data / Fundae).**

---

## 📊 Vista Previa del Dashboard

### Vista General de Operaciones y Rentabilidad
![Dashboard Mercado de las Especias](assets/dashboard_principal.png)

### Panel Interactivo de Guía y Conclusiones
![Guía y Conclusiones](assets/dashboard_guia.png)

*(Nota: Para explorar el informe de forma interactiva en tu equipo, descarga el archivo `.pbix` desde la carpeta [`/powerbi`](powerbi/) y ábrelo con Power BI Desktop).*

---

## 🎯 Contexto y Objetivo del Reto
El objetivo de este reto fue diseñar una solución de Business Intelligence para optimizar la toma de decisiones estratégicas en el **Mercado de las Especias** (isla ficticia de *Dataclysm*). El panel permite a las familias comerciantes analizar tres décadas de operaciones (**1993–2023**) para identificar productos rentables, controlar costos y visualizar rutas clave de exportación.

---

## 🛠️ Proceso Técnico Realizado

1. **Extracción y Limpieza (Power Query):**
   * Importación de datos históricos de comercio y producción agrícola (1993–2023).
   * Normalización de tipos de datos, limpieza de valores nulos y estandarización de nombres de productos y áreas geográficas.
2. **Modelado y Métricas (DAX):**
   * `Ingresos Totales` = **$104,67 mil M**
   * `Costos Totales` = **$69,19 mil M**
   * `Margen de Beneficio` = `Ingresos Totales - Costos Totales` (**$35,49 mil M** | ~33,9% de rentabilidad)
   * `Toneladas Exportadas` = **149,74 millones**
3. **Visualización y UX (Power BI Desktop):**
   * **Tarjetas KPI ejecutivas** en cabecera para lectura rápida.
   * **Gráfico de barras comparativo** (*Ingresos vs. Margen por Especia*).
   * **Evolución temporal** (*Ingresos vs. Costos por Año*).
   * **Mapa geográfico proporcional** para analizar el volumen de exportación por región.
   * **Panel interactivo de ayuda (`Guía del Dashboard y Conclusiones`)** creado mediante marcadores (*Bookmarks*).

---

## 💡 Hallazgos Clave y Conclusiones

* **Productos Estrella:** Los chiles y pimientos verdes (*Chillies and peppers, green*) lideran ampliamente tanto en ingresos como en margen neto, seguidos por la pimienta (*Pepper*) y el jengibre (*Ginger*).
* **Tendencia Histórica:** Entre 1993 y 2023 se observa un crecimiento sostenido de la facturación, alcanzando su pico máximo entre 2020 y 2021 antes de estabilizarse.
* **Mercados Estratégicos:** Europa, América del Norte y el sur/sudeste asiático concentran la mayor parte de los 149,74 millones de toneladas exportadas, consolidándose como los socios comerciales prioritarios.

---

## 📁 Estructura del Repositorio

* [`/powerbi`](powerbi/): Archivo original de Power BI Desktop (`.pbix`).
* [`/docs`](docs/): Documentación técnica del proceso (PDF) y presentación ejecutiva (PPTX/PDF).
* [`/data`](data/): Conjunto de datos utilizado para el modelado.
* [`/assets`](assets/): Capturas en alta resolución del informe.
