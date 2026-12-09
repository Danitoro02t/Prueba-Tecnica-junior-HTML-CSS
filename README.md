# Vallhalla Software — Landing Page

Landing page informativa para **Vallhalla Software**, una plataforma enfocada en auditoría de código, detección temprana de vulnerabilidades y acompañamiento técnico para lanzar software confiable en toda Latinoamérica.

## Características y secciones implementadas

El sitio está desarrollado únicamente con HTML5 semántico, CSS3 y Tailwind CSS v4 (vía CDN), sin dependencias de JavaScript:

* **Cabecera y navegación responsive:** Barra superior con la identidad de la marca y menú de navegación (`Inicio`, `Nosotros`, `Servicios`, `Preguntas`, `Testimonios`, `Precios`). En dispositivos móviles funciona mediante un menú hamburguesa controlado con *checkbox* (`peer` de Tailwind).
* **Inicio (`#home`):** Sección principal (*Hero*) con propuesta de valor y formulario de suscripción por correo electrónico.
* **Nosotros (`#about`):** Presentación del servicio de auditoría de software (revisión humana y automatizada), llamado a la acción hacia los servicios e imagen ilustrativa[cite: 1].
* **Servicios (`#services`):** Cuadrícula informativa con tarjetas descriptivas sobre las tres líneas principales de trabajo: **Publicación**, **Analítica** y **Acompañamiento**[cite: 1].
* **Preguntas frecuentes (`#faq`):** Acordeón interactivo construido de forma nativa con etiquetas `<details>` y `<summary>`, con indicadores visuales (`+` / `−`) según su estado abierto o cerrado[cite: 1].
* **Pie de página (`footer`):** Créditos de **Vallhalla Studios** (© 2026) y botón de acceso rápido para volver al inicio de la página[cite: 1].

## Arquitectura de estilos y recursos

* **Hojas de estilo (`css/styles.css`):**
  * Organización explícita mediante capas de CSS (`@layer theme, base, components`)[cite: 1].
  * Paleta de colores oscura definida con variables nativas en `:root` (`--fondo: #0D121C`, `--superficie: #1C2333`, `--secundario: #8A93A6`, `--acento: #D6F98A`, `--texto: #ffffff`, `--footer: #1E293B`, `--error: #FF6B6B`)[cite: 1].
  * Tipografía **Inter** importada desde Google Fonts y desplazamiento suave (`scroll-behavior: smooth`)[cite: 1].
  * Componentes personalizados reutilizables para navegación (`.nav-link`), campos de formulario (`.input`), botones (`.btn`, `.btn-outline`) y acordeones (`.faq-summary`)[cite: 1].
* **Recursos multimedia (`assets/`):**
  * `assets/icons/startup-svgrepo-com.svg`: Icono vectorial utilizado como *favicon* del sitio[cite: 1].
  * `assets/img/images.jpeg`: Fotografía ilustrativa de equipo de trabajo utilizada en la sección *Nosotros*[cite: 1].

## Estructura del proyecto

```text
Prueba-Tecnica-junior-HTML-CSS/
├── index.html
├── README.md
├── PROMPTS.md
├── css/
│   └── styles.css
└── assets/
    ├── icons/
    │   └── startup-svgrepo-com.svg
    └── img/
        └── images.jpeg