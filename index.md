<style>
  body, .markdown-body, .main-content, article {
    font-family: Arial, Helvetica, sans-serif !important;
    font-size: 12pt !important;
    line-height: 1.5;
    color: #111111;
  }

  /* Títulos de temas: Arial 14pt negritas */
  .markdown-body h1, .markdown-body h2,
  .main-content h1, .main-content h2,
  h1, h2 {
    font-family: Arial, Helvetica, sans-serif !important;
    font-size: 14pt !important;
    font-weight: bold !important;
    margin-top: 1.4em;
    margin-bottom: 0.6em;
  }

  /* Subtemas: Arial 12pt negritas */
  .markdown-body h3, .markdown-body h4,
  .main-content h3, .main-content h4,
  h3, h4 {
    font-family: Arial, Helvetica, sans-serif !important;
    font-size: 12pt !important;
    font-weight: bold !important;
    margin-top: 1.1em;
    margin-bottom: 0.4em;
  }

  /* Texto general: Arial 12pt */
  .markdown-body p, .markdown-body li, .markdown-body td, .markdown-body th,
  .main-content p, .main-content li,
  p, li {
    font-family: Arial, Helvetica, sans-serif !important;
    font-size: 12pt !important;
    font-weight: normal !important;
  }

  /* Imagen según resolución original (sin escalar de más) */
  .markdown-body img, .main-content img, img {
    width: auto !important;
    height: auto !important;
    max-width: 100%;
    display: block;
    margin: 1em auto 0.3em auto;
  }

  /* Nombre de pie de imagen: Arial 10pt */
  .pie-imagen {
    font-family: Arial, Helvetica, sans-serif !important;
    font-size: 10pt !important;
    font-weight: normal !important;
    text-align: center;
    margin-top: 0.2em;
    margin-bottom: 1.2em;
    color: #333333;
  }

  .portada {
    text-align: center;
    padding: 1.5em 1em;
    border-bottom: 1px solid #cccccc;
    margin-bottom: 1.5em;
  }
</style>

<div class="portada">
  <h1>Benemérita Universidad Autónoma de Puebla</h1>
  <h2>Instrumentación de Sistemas Mecatrónicos</h2>
  <p><strong>Unidad 3 — Tarea 2: Desarrollo de Wiki (Tema 3.X: Nombre del Sensor)</strong></p>
  <p><strong>Desarrolladores:</strong> Nombre Completo 1, Nombre Completo 2</p>
  <p><strong>Ciclo Escolar / Periodo:</strong> Otoño 2026</p>
</div>

## Introducción o Marco Conceptual

En los sistemas mecatrónicos modernos, los sensores constituyen el elemento primario de adquisición de datos al convertir magnitudes físicas del entorno en señales interpretables por etapas de acondicionamiento y control. El presente documento describe las características técnicas, parámetros metrológicos y aplicaciones industriales del sensor seleccionado dentro de la Unidad 3.

---

## Tema 3.X: [Nombre del Sensor Seleccionado]

### Funcionamiento
El dispositivo opera mediante un principio físico específico que altera una propiedad eléctrica o mecánica proporcionalmente al estímulo medido. Esta variación es captada por el elemento transductor para generar una respuesta medible.

### Tipo de Sensor
Se clasifica como un sensor **[electrónico / mecánico / electromecánico]**, debido a la naturaleza de su elemento primario de detección y su etapa interna de conversión.

### Hoja de Datos
El análisis técnico toma como referencia el modelo comercial **[Modelo del fabricante]**, cuya hoja de datos (*datasheet*) oficial establece sus límites operativos, curvas características y condiciones nominales de prueba.

![Diagrama o fotografía del sensor](ruta/imagen-sensor.png)
<p class="pie-imagen">Figura 1. Esquema físico y distribución de pines del sensor seleccionado.</p>

### Rango
El intervalo de medición nominal abarca desde **[valor mínimo]** hasta **[valor máximo]** bajo condiciones estándar de operación.

### Sensibilidad
Presenta una relación de cambio en la salida respecto a la entrada de **[valor, ej. 10 mV/°C o mV/V]**, lo que determina su capacidad para detectar variaciones pequeñas de la variable física.

### Error
El margen de error máximo especificado por el fabricante es de **±[porcentaje o unidades]**, considerando efectos de no linealidad, histéresis y repetibilidad.

### Tipo de Alimentación
Requiere una fuente de alimentación de **[corriente continua / alterna]** con un voltaje nominal de **[ej. 5 V CC o 12–24 V CC]** y un consumo máximo de **[corriente en mA]**.

### Señal de Salida
Entrega una señal **[analógica (ej. 0–5 V, 4–20 mA) / digital (ej. PWM, I2C, SPI)]** lista para su etapa de acondicionamiento o lectura.

### Ejemplos de Aplicaciones en la Industria
* **Automatización de procesos:** Monitoreo continuo en líneas de producción y control de calidad.
* **Sistemas automotrices y robótica:** Retroalimentación en tiempo real para seguridad y posicionamiento.
* **Control ambiental e infraestructura:** Supervisión de variables críticas en plantas industriales.

---

## Bibliografía

* Apellido, A. A. (Año). *Título del libro o manual técnico* (Edición). Editorial.
* Fabricante del Sensor. (Año). *Título de la hoja de datos del modelo [Código]* [Hoja de datos]. URL
* Autor, B. B., & Autor, C. C. (Año). Título del artículo científico o técnico. *Nombre de la Revista*, *Volumen*(Número), páginas. https://doi.org/xxxx
