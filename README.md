#  Asistente Virtual Open Source para Turismo y Comercios Locales 🤖

Un asistente virtual conversacional de **código abierto (Open Source)**, integrable como burbuja flotante en cualquier sitio web, diseñado específicamente para pequeñas y medianas empresas (PyMEs) del sector **turístico, agencias de tours y venta de artesanías o productos locales**.

Su arquitectura desacoplada permite que cualquier dueño de negocio integre y actualice el conocimiento de su tienda (precios, horarios, catálogo y preguntas frecuentes) desde **Google Sheets** o **HTML**, sin necesidad de programar ni configurar plataformas de Inteligencia Artificial.

---

##  Características Principales

* **100% Código Abierto y Reutilizable:** Incluye la plantilla de configuración lista para importar en cualquier instancia de **Dify (Community Edition)**.
* **Cero Fricción para el Dueño del Negocio:** El administrador de la tienda no necesita acceder al panel de IA; actualiza los datos de su negocio editando una hoja de cálculo de **Google Sheets** o un bloque de texto en su web.
* **Control Estricto de Respuestas (Anti-Alucinaciones):** Configurado mediante *Prompt Engineering* para responder únicamente con la información oficial del comercio y derivar a atención humana (WhatsApp) cuando desconoce un dato.
* **Base Estándar de 15 Preguntas + Catálogo:** Estructura recomendada para cubrir las dudas más frecuentes de turistas y compradores locales.
* **Modelo Escalable de Bajo Costo:** Diseñado para operar con inversión \$0 en su etapa inicial (Fase 1) y escalar a miles de mensajes mensuales con costos operativos mínimos (Fase 2).

---

## 🛠️ Stack Tecnológico

* **Motor de Orquestación IA:** [Dify.ai](https://dify.ai) (Open Source Community Edition).
* **Modelos de Lenguaje (LLM):** Compatible con Google Gemini Flash / Groq (Llama) / OpenAI.
* **Inyección Dinámica de Datos:** JavaScript (`Fetch API`) + Variables ocultas (`inputs`).
* **Base de Conocimiento Dinámica:** Google Sheets (publicado en formato `.csv`) o almacenamiento vectorial nativo (RAG).
* **Widget Frontend:** Burbuja embebible en HTML5 / JS (`embed.min.js`).

---

## 📂 Estructura del Repositorio

```text
├── asistente-turismo-artesanias.ifpkg   # Paquete exportado de Dify con el flujo y prompts listos
├── ejemplo-tienda/
│   └── index.html                       # Página web de demostración con la burbuja integrada
└── README.md                            # Documentación técnica y guía de despliegue
```

---

##  Guía de Implementación para Comercios (Usuario Final)

Para integrar esta burbuja en cualquier sitio web (HTML, WordPress, Shopify o Wix) sin tocar la configuración de IA, sigue estos **3 pasos**:

### Paso 1: Preparar la Base de Conocimiento en Google Sheets
1. Crea una hoja de cálculo en **Google Sheets** con dos columnas: `Pregunta / Producto` y `Respuesta / Detalles`.
2. Incluye las **15 preguntas base recomendadas**:
   * *1. Nombre del negocio y giro*
   * *2. Ubicación exacta*
   * *3. Horarios de atención*
   * *4. Métodos de pago aceptados*
   * *5. Cobertura de envíos (nacionales/internacionales)*
   * *6. Costos y tiempos estimados de entrega*
   * *7. Garantías y políticas de devolución*
   * *8. Facturación*
   * *9. Requisitos para reservar tours o pedidos especiales*
   * *10. Idiomas disponibles*
   * *11. Políticas de cancelación*
   * *12. Precios o descuentos de mayoreo*
   * *13. Estacionamiento o accesibilidad*
   * *14. Redes sociales oficiales*
   * *15. Contacto directo (WhatsApp / Teléfono)*
3. Añade debajo tu catálogo de productos o tours con sus precios y descripciones.
4. Ve a **Archivo → Compartir → Publicar en la web**, selecciona el formato **Valores separados por comas (.csv)**, haz clic en **Publicar** y copia el enlace generado.

### Paso 2: Insertar el Código en tu Sitio Web
Pega el siguiente fragmento de código antes del cierre de la etiqueta `</body>` de tu página web, reemplazando tu enlace `.csv` y el `token` del asistente:

```html
<script>
  // 1. Pega aquí el enlace publicado (.csv) de tu Google Sheets
  const urlGoogleSheets = 'PEGAR_AQUI_ENLACE_CSV_DE_GOOGLE_SHEETS';

  // 2. Descarga los datos de la hoja de cálculo e inicia la burbuja automáticamente
  fetch(urlGoogleSheets)
    .then(respuesta => respuesta.text())
    .then(textoTabla => {
      window.difyChatbotConfig = {
        token: 'PEGAR_AQUI_TOKEN_DEL_ASISTENTE',
        inputs: {
          datos_negocio: textoTabla
        }
      };

      const scriptDify = document.createElement('script');
      scriptDify.src = 'https://udify.app';
      scriptDify.id = 'PEGAR_AQUI_TOKEN_DEL_ASISTENTE';
      scriptDify.defer = true;
      document.body.appendChild(scriptDify);
    });
</script>
```

### Paso 3: Actualización Continua
Cada vez que el negocio cambie precios, horarios o agregue nuevas artesanías o tours en su **Google Sheets**, el asistente actualizará sus respuestas automáticamente en tiempo real.

---

## ⚙️ Despliegue para Desarrolladores (Auto-Alojamiento Open Source)

Si deseas alojar tu propia instancia independiente de este asistente sin depender de servidores externos:

1. Despliega **Dify Community Edition** mediante Docker en un servidor local o en la nube (VPS).
2. Ve a **Estudio → Importar archivo DSL/Paquete** y selecciona el archivo `asistente-turismo-artesanias.ifpkg` de este repositorio.
3. Configura tu proveedor de modelos en **Integraciones → Proveedores de Modelos** (se recomienda Google Gemini Flash por su velocidad y bajo costo).
4. Haz clic en **Publicar → Incrustar en sitio** para obtener tu nuevo `token`.

---

## 📊 Escalabilidad, Capacidad e Inversión (Fase 1 vs. Fase 2)

El proyecto está diseñado para acompañar el crecimiento financiero de las PyMEs:

| Característica | Fase 1: Gratuita (Validación) | Fase 2: Producción Comercial (Escalamiento) |
| :--- | :--- | :--- |
| **Infraestructura** | Dify Cloud Sandbox / Servidor gratuito | VPS Dedicado (Docker) + API Pay-as-you-go |
| **Capacidad de Respuestas** | 200 mensajes iniciales (Sandbox) o hasta ~1,500/día con API gratuita de Google AI Studio. | **Ilimitadas** (soporta +1,000 peticiones por minuto y cientos de miles de mensajes/mes). |
| **Limitantes** | Cuota diaria restringida y posibles tiempos de espera (*cold start*) en servidores gratuitos. | Requiere mantenimiento básico de servidor VPS. |
| **Costo Estimado Mensual** | **$0.00 USD / mes** | **$8.50 a $18.00 USD / mes** (Hosting VPS ~$7-$15 USD + Consumo API Gemini Flash ~$1.50-$3 USD por cada 50,000 mensajes). |

> **Ventaja Competitiva:** En Fase 2, el costo operativo por negocio es inferior a **$2.00 USD mensuales** (en un esquema compartido de 10 comercios), resultando hasta un **90% más económico** que plataformas comerciales tradicionales (ManyChat, Tidio o Botpress).

---

## 📄 Licencia

Este proyecto se distribuye bajo licencia de código abierto para fines académicos y comerciales, permitiendo su libre modificación y adaptación para el impulso del comercio local.
