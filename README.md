# EcoMarket 🌿

<p align="left">
  <img src="https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
</p>

Bienvenido al repositorio de **EcoMarket**, un proyecto de frontend moderno enfocado en la sostenibilidad, diseñado con un enfoque "Mobile First" y construido utilizando estrictamente **HTML Semántico y CSS Puro** (cero JavaScript).

## 🚀 Tecnologías Utilizadas

- **HTML5:** Marcado semántico y accesible.
- **CSS3:** Flexbox, CSS Grid, variables (Custom Properties), calc(), clamp(), selectores avanzados y pseudo-clases.
- **Cero JavaScript:** Toda la interactividad se logró a través de técnicas puras de CSS.

## ✨ Características Principales (100% CSS)

1. **Responsividad Total:** El diseño fluye desde dispositivos móviles hasta pantallas Ultra Wide (4k) gracias al uso estratégico de CSS Grid y Media Queries.
2. **Sistema de "Modo Oscuro" nativo:** Detección automática según las preferencias del sistema operativo (`prefers-color-scheme: dark`) con overrides específicos por página para máximo contraste.
3. **Filtros Laterales Colapsables:** El catálogo usa el truco de `input[type="checkbox"]:checked` para mostrar y ocultar la barra lateral en pantallas pequeñas, sin necesidad de JS.
4. **Carrusel de Testimonios:** Scroll horizontal integrado nativamente con `scroll-snap-type` optimizado para dispositivos táctiles.
5. **Validación de Formularios:** Uso de `required` nativo junto con `:valid` e `:invalid` en CSS para dar feedback visual instantáneo (bordes verdes o rojos) al usuario.
6. **Animaciones y Microinteracciones:** Múltiples efectos visuales y `@keyframes` consolidados en `animations.css` para hover states atractivos.

## 📁 Estructura del Proyecto

```text
EcoMarket_ManuelAmado/
├── css/
│   ├── main.css          # Reset, variables, tipografía
│   ├── layout.css        # Header, Footer, Grid systems
│   ├── components.css    # Cards, Botones, Inputs
│   └── animations.css    # Keyframes y transiciones
├── img/
│   ├── products/
│   ├── icons/
│   └── hero/
├── views/
│   ├── productos.html
│   ├── sobre-nosotros.html
│   └── contacto.html
├── index.html            # Home
└── README.md             # Documentación
```

## 🛠 Instalación y Visualización

Dado que es un proyecto completamente estático, no necesitas dependencias ni procesos de compilación (NPM, Webpack, etc).

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/EcoMarket_ManuelAmado.git
   ```
2. **Abre el archivo principal:**
   Simplemente haz doble clic sobre el archivo `index.html` para abrirlo en tu navegador favorito.
3. *(Opcional)* Si usas VSCode, puedes instalar la extensión **Live Server** para tener recarga automática mientras revisas el código.

## 📱 Vistas Principales

### 1. Home
Un impacto inicial fuerte con el Hero, destacando la nueva colección y mostrando un Grid conciso de productos destacados (Best Sellers).

### 2. Catálogo (Shop)
Estructura asimétrica que, en escritorio, muestra un menú lateral robusto y en móviles lo colapsa en un scroll superior de píldoras.

### 3. Sobre Nosotros (Our Story)
Narrativa visual que utiliza fondos mixtos y layout flexible, coronado con un carrusel de testimonios "CSS-only".

### 4. Contacto (Support)
Layout enfocado a la conversión y soporte, validando entradas de usuario únicamente con selectores avanzados de CSS.

## 🌐 Despliegue

Este sitio es un candidato perfecto para ser desplegado de manera gratuita y rápida usando plataformas estáticas como:
- **GitHub Pages:** Habilitando la rama principal en los ajustes del repositorio.
- **Vercel / Netlify:** Importando el repositorio y publicándolo automáticamente.

---

*Desarrollado como parte del plan de implementación estructurado de 12 fases. Finalizado exitosamente.*