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
  <h2>Instrumentación Electrónica Avanzada</h2>
  <p><strong>Unidad 3 — Tarea 2: Sensores de posición</strong></p>
  <p><strong>Alumnos:</strong> González Alvarado Víctor Manuel, Rojas Rodríguez José de Jesús, González Vázquez José María, Zamorano Salamanca Axl Shinji</p>
  <p><strong>Docente:</strong> Dr. Enrique Rafael García Hernández</p>
  <p><strong>Periodo:</strong> Otoño 2026</p>
</div>

## Introducción

En los sistemas electrónicos modernos, los sensores constituyen la fuente primaria de adquisición de datos al convertir magnitudes físicas del entorno en señales interpretables mediante etapas de acondicionamiento y control. El presente documento describe las características técnicas, parámetros metrológicos y aplicaciones industriales de dos sensores de posición y proximidad ampliamente comerciales.

---

## Sensores de Posición

Existen dos tipos de sensores comerciales muy comunes para detectar objetos o medir distancias sin contacto físico: el **sensor ultrasónico** y el **sensor óptico reflectivo**. Ambos comparten el mismo principio: cuentan con un emisor que lanza una señal al entorno y un receptor que espera su rebote. Mientras el sensor óptico emite un haz de luz infrarroja, el sensor ultrasónico emite ondas de sonido de alta frecuencia para medir distancias mayores y detectar obstáculos.

### Funcionamiento

El Sensor Ultrasónico (HC-SR04) funciona por medio de un eco acústico. Al recibir una señal de disparo (*Trigger*), su cápsula emisora envía 8 pulsos de ultrasonido a una frecuencia de 40 kHz (inaudible). Cuando estas ondas chocan contra un objeto, rebotan y regresan a la cápsula receptora el sensor mide el tiempo total de ida y vuelta de la onda; sabiendo que el sonido viaja en el aire a aproximadamente 340 m/s, se calcula la distancia exacta dividiendo ese recorrido entre dos.

Por otro lado, el sensor Óptico Reflectivo (TCRT5000) funciona mediante reflexión de luz infrarroja. Integra en un mismo encapsulado un diodo emisor infrarrojo (a 950 nm de longitud de onda) y un fototransistor receptor. Cuando una superficie se coloca frente al sensor, la luz infrarroja rebota hacia el fototransistor, permitiendo que circule una corriente eléctrica proporcional a la cantidad de luz reflejada (las superficies claras o brillantes reflejan mucha luz, mientras que las oscuras la absorben).

### Tipo de Sensor

Ambos se clasifican como **sensores electrónicos sin contacto**, ya que no poseen piezas mecánicas móviles que sufran desgaste al operar. De forma más específica, el HC-SR04 es un sensor **electroacústico** (convierte señales eléctricas en ondas sonoras y viceversa mediante cristales piezoeléctricos) y el TCRT5000 es un sensor **optoelectrónico** (utiliza semiconductores que emiten y detectan luz).

### Hoja de Datos

Para esta guía se toman como referencia las hojas de datos (*datasheets*) oficiales de los dos modelos comerciales estándar: el módulo de medición ultrasónica **HC-SR04** y el sensor óptico reflectivo **TCRT5000** fabricado por Vishay Semiconductors.

![Diagrama HCSR05](main/imagen-sensor-ultra.png)
<p class="pie-imagen">Figura 1. Esquema físico y distribución de pines del HC-SR04.</p>

![Diagrama TCRT5000](main/imagen-sensor-optico.png)
<p class="pie-imagen">Figura 2. Esquema físico y distribución de pines del sensor óptico TCRT5000.</p>

### Rango

* **HC-SR04:** Mide distancias desde 2 cm hasta 400 cm, dentro de un cono o ángulo de detección menor a 15°.
* **TCRT5000:** Detecta objetos en un intervalo corto de 0.2 mm a 15 mm, alcanzando su punto máximo de respuesta a una distancia de 2.5 mm.

### Sensibilidad

* **HC-SR04:** Ofrece una resolución de hasta (3 mm). En su señal de salida, cada 58 microsegundos (µs) de duración del pulso equivale aproximadamente a 1 cm de distancia hacia el objeto.
* **TCRT5000:** Genera una corriente típica de 1 mA en su terminal de salida (colector del fototransistor) cuando el emisor se alimenta con 10 mA y se coloca una superficie blanca estándar a 2.5 mm de distancia. Además, incorpora un filtro óptico que bloquea gran parte de la luz visible ambiental.

### Error

* **HC-SR04:** Presenta un margen de error típico de ±3 mm en condiciones ambientales estándar (alrededor de 25 °C). Su exactitud puede verse afectada si hay cambios bruscos de temperatura en el aire o si la superficie del objeto es muy blanda (como tela o espuma) o está muy inclinada.
* **TCRT5000:** Su margen de variación depende principalmente del color y la textura del material detectado, así como de la alineación mecánica (tolerancia de montaje cercana a ±0.5 mm). En total oscuridad presenta una corriente residual mínima (corriente oscura) menor o igual a 100 nA a 25 °C.

### Tipo de Alimentación

* **HC-SR04:** Opera con 5 V DC. Consume alrededor de 15 mA durante el envío de pulsos y menos de 2 mA en estado de reposo.
* **TCRT5000:** Opera con VDC. El LED emisor infrarrojo tiene una caída de voltaje típica de 1.25 V y trabaja de forma recomendada entre 10 mA y 20 mA (conectado habitualmente a una fuente de 5 V CC mediante una resistencia limitadora), mientras que el fototransistor se polariza normalmente a 3.3 V o 5 V CC

### Señal de Salida

* **HC-SR04:** Entrega una señal digital por ancho de pulso a través del pin *Echo*, cuya duración en estado alto es proporcional al tiempo que tardó el sonido en ir y volver.
* **TCRT5000:** Entrega de una señal analógica* (una corriente variable en el fototransistor que, al pasar por una resistencia de carga, se convierte en un voltaje continuo entre 0 y 5 V) Cuando se adquiere montado en placas viene con un comparador (como el LM393) y también proporciona una salida digital de encendido/apagado (ON/OFF).

### Ejemplos de Aplicaciones en la Industria

* **Automatización y bandas transportadoras:** Conteo de piezas, detección de presencia de botellas o cajas y verificación de paso de objetos sin detener la línea de producción (HC-SR04 y TCRT5000).
* **Robótica móvil y vehículos guiados (AGV):** Navegación autónoma en almacenes mediante seguimiento de líneas guía en el piso (TCRT5000) y sistemas anticolisión para esquivar obstáculos en tiempo real (HC-SR04).
* **Control de nivel y maquinaria de oficina:** Monitoreo sin contacto del nivel de líquidos o granos en contenedores (HC-SR04) y detección de paso de hojas o billetes en impresoras, escáneres y cajeros automáticos (TCRT5000).

---

## Bibliografía


* ElecFreaks. (2013). *Ultrasonic Ranging Module HC-SR04* [Hoja de datos]. https://grobotronics.com/images/companies/1/HC-SR04Users_Manual.pdf
* Vishay Semiconductors. (2012). *TCRT5000, TCRT5000L Reflective Optical Sensor with Transistor Output* (Documento núm. 83760) [Hoja de datos]. https://www.vishay.com/docs/83760/tcrt5000.pdf
