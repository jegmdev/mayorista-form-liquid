# 📝 mayorista-form.liquid (Formulario Multi-Paso para Mayoristas)

Este componente es una sección dinámica de Shopify (Liquid) que implementa un **formulario de registro paso a paso**. Su objetivo es simplificar la recolección de datos de posibles mayoristas o distribuidores, mejorando la experiencia del usuario y asegurando la captura de información clave como datos de contacto, tipo de negocio y capacidad de inversión.

El formulario está configurado en **3 pasos** lógicos para guiar al usuario.

---

## ✨ Características Clave

* **Formulario Multi-Paso (3 Pasos):** La navegación es gestionada completamente con **JavaScript**, mostrando una pregunta a la vez.
* **Barra de Progreso:** Muestra visualmente el avance del usuario a través del formulario.
* **Validación de Campos:** Deshabilita el botón "Siguiente" hasta que los campos requeridos del paso actual hayan sido completados.
* **Finalización con "Enviar":** El botón "Siguiente" se transforma en **"Enviar Solicitud"** automáticamente en el último paso para confirmar el registro.
* **Campos Dinámicos:** El rango de inversión se configura mediante un `select` cuyas opciones son editables desde el editor de temas de Shopify (Schema).
* **Responsive:** Mantiene el diseño centrado y adaptable a dispositivos móviles y escritorio.

---

## 🚀 Estructura y Funcionamiento

El código combina **Liquid** (para la estructura, estilos y ajustes dinámicos) y **JavaScript** (para la lógica interactiva paso a paso).

### 1. Liquid (HTML y Schema)

* **Estructura de Pasos:** El formulario principal (`<form id="multi-step-form">`) contiene tres contenedores (`<div class="onix-form-step" data-step="X">`), que son gestionados por el JavaScript.
* **Ajustes Dinámicos (`{% schema %}`):**
    * `title` y `subtitle`: Permiten personalizar los encabezados.
    * `background_image` / `background_image_mobile`: Permiten configurar las imágenes de fondo para diferentes dispositivos.
    * `investment_options`: Campo de texto donde el administrador define las opciones del *dropdown* de inversión, separadas por comas.
* **Campos Enviados (Contact Form):** Todos los campos usan la nomenclatura `name="contact[Campo Personalizado]"` para ser capturados por el sistema de formularios de contacto de Shopify.

### 2. JavaScript (Lógica `multi-step-form`)

La funcionalidad de pasos se basa en varias funciones clave:

| Función | Descripción |
| :--- | :--- |
| `updateFormVisibility()` | Controla qué paso (`data-step`) tiene la clase `active`. Transiciona el botón `nextBtn` a `type="submit"` y cambia su texto a "Enviar Solicitud" cuando `currentStep` es igual a `totalSteps` (3). |
| `checkFieldsValidity()` | Itera sobre los campos definidos en `requiredFields[currentStep]` y deshabilita el botón `nextBtn` si encuentra un campo vacío o sin seleccionar (en el caso de los `select`). |
| `updateProgressBar()` | Calcula el porcentaje de avance basándose en la posición actual (`currentStep`) y lo aplica a la barra de progreso. |
| **Manejo de Clics** | Cuando se hace clic en `nextBtn` en un paso intermedio (`type="button"`), se ejecuta la validación y el avance. En el último paso (`type="submit"`), el evento click envía el formulario, no el JavaScript. |

---

## ⚙️ Pasos del Formulario

El formulario solicita la siguiente información, distribuida en 3 pasos:

| Paso | Preguntas | Tipo de Campo |
| :--- | :--- | :--- |
| **1 (Contacto)** | Nombre, Correo Electrónico, Celular, Ciudad. | `text`, `email`, `tel` |
| **2 (Marca)** | ¿Conoces la marca? | `select` |
| **3 (Negocio e Inversión)** | Tipo de Negocio, ¿De qué es tu negocio?, Capacidad de Inversión. | `select`, `text`, `select` |

---

## ⚠️ Instalación y Recomendaciones

### 1. Ubicación del Archivo

1.  Copia el contenido del Liquid.
2.  Crea un nuevo archivo en la carpeta **`sections/`** de tu tema, llamado `mayorista-form.liquid`.
3.  Pega el contenido del código en este nuevo archivo.

### 2. Integración en la Plantilla

Para mostrar esta sección, puedes integrarla en cualquier plantilla de página (ej: `templates/page.mayoristas.liquid`) o directamente en un archivo como `templates/page.liquid`:

```liquid
{% section 'mayorista-form' %}