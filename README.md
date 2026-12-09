# Vallhalla Software — Landing Page

Sitio web aterrizaje (landing page) en desarrollo para **Vallhalla Software**, enfocado en auditoría de código, detección temprana de riesgos y acompañamiento para lanzar software confiable.

## Estado actual del proyecto

Actualmente el proyecto cuenta con la estructura base del HTML y la hoja de estilos principal:

- **Cabecera y navegación responsive:** Enlace de marca, menú hamburguesa móvil controlado con un *checkbox* (`peer` de Tailwind) sin necesidad de JavaScript y enlaces de navegación (`Inicio`, `Nosotros`, `Servicios`, `Preguntas`, `Testimonios`, `Precios`).
- **Sección principal (`#home`):** Titulares, propuesta de valor y formulario de captura de correo electrónico para suscripción.
- **Sección "Nosotros" (`#about`):** Descripción del servicio de auditoría de software, botón de llamado a la acción hacia `#services` e imagen ilustrativa.
- **Estilos y diseño (`css/styles.css`):** Uso de capas de CSS (`@layer theme, base, components`), variables CSS (`:root`) para paleta oscura y acento verde oliva, tipografía **Inter** desde Google Fonts, desplazamiento suave (`scroll-behavior: smooth`) y clases utilitarias para botones (`.btn`, `.btn-outline`) y campos (`.input`).
- **Favicon:** Configurado en formato SVG (`/assets/icons/startup-svgrepo-com.svg`).

## Estructura de carpetas (en progreso)

```text
/
├── index.html
├── css/
│   └── styles.css
└── assets/
    ├── icons/
    │   └── startup-svgrepo-com.svg
    └── img/
        └── images.jpeg