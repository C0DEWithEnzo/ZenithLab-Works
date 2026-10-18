# 📸 Portafolio de Fotografía & Filmmaking

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Yes-success?style=for-the-badge)

Un sitio web de portafolio profesional diseñado para exhibir el trabajo de un fotógrafo documental y filmmaker. El sitio combina un diseño visual inmersivo con una experiencia de usuario fluida para presentar galerías de proyectos y facilitar el contacto con clientes.

## ✨ Características Principales

*   **Diseño Inmersivo con Video de Fondo:** La sección "Hero" utiliza un video en segundo plano (con fallback para navegadores antiguos) para captar la atención del visitante de inmediato.
*   **Estilo Fotográfico Único:** La barra de navegación incluye un detalle visual de una cámara (con su lente y punto rojo de grabación) que refuerza la temática del sitio.
*   **Galerías Dinámicas:** Secciones dedicadas para diferentes especialidades (Audiovisual, Vida Cotidiana, Registros de un Bar, Exploración) con efectos *hover* que revelan información al interactuar.
*   **Diseño Totalmente Responsive:** La interfaz se adapta perfectamente a dispositivos móviles, tablets y pantallas de escritorio.
*   **Botones de Contacto Directo:** Integración con WhatsApp, Instagram y correo electrónico con botones circulares y flotantes, utilizando iconos de Font Awesome.
*   **Optimización de Recursos:** Uso de imágenes en formato `.webp` para garantizar una carga rápida y un rendimiento óptimo.

## 🛠️ Tecnologías Utilizadas

*   **Estructura:** HTML5 (semántico y accesible).
*   **Estilos:** CSS3 (Flexbox, Grid, animaciones y transiciones).
*   **Interactividad:** JavaScript (para animaciones al hacer scroll y gestión del video de fondo).
*   **Fuentes e Iconos:**
    *   [Google Fonts](https://fonts.google.com/) (Familia "Inter").
    *   [Font Awesome](https://fontawesome.com/) (Iconos de redes sociales y ubicación).

## 📂 Estructura del Proyecto

```text
Portfolio-Fotografia/
│
├── index.html               # Página principal (Hero, Sobre Mí, Galerías, Contacto)
├── css/
│   └── styles.css           # Hoja de estilos principal
├── js/
│   └── animations.js        # Lógica para animaciones de scroll y video
├── pages/                   # Páginas secundarias de las galerías
│   ├── audiovisual/
│   ├── vida/
│   ├── bar/
│   └── otros/
└── sources/                 # Recursos multimedia
    ├── hero/                # Video de fondo, ícono de página
    ├── sobre-mi/            # Imagen de perfil
    └── galerias/            # Imágenes de portada para las galerías
