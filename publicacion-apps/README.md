# Infografía interactiva: publicación de apps

Sitio web estático e interactivo que explica el proceso para publicar una aplicación móvil en Google Play Store y Apple App Store. Incluye rutas paso a paso, progreso persistente, cuestionario, comparación y recursos oficiales.

## Tecnologías

- HTML5
- CSS3 responsive
- JavaScript puro (Vanilla JS) y `localStorage`

## Estructura

```text
publicacion-apps/
├── index.html
├── css/styles.css
├── js/app.js
├── assets/icons/
├── assets/images/
└── README.md
```

## Ejecutar localmente

No se requieren dependencias, servidor ni comandos npm. Abre `index.html` directamente en un navegador moderno. El progreso se conserva en el almacenamiento local del navegador.

## Publicar en GitHub Pages

1. Sube la carpeta `publicacion-apps` a tu repositorio (o úsala como raíz del repositorio).
2. En GitHub abre **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**.
4. Elige la rama y la carpeta que contiene `index.html` (`/root` si la carpeta es la raíz; `/publicacion-apps` si GitHub Pages se configuró para esa carpeta mediante flujo compatible).
5. Guarda y espera a que GitHub genere el enlace público.

Todos los recursos usan rutas relativas; el proyecto es compatible con GitHub Pages y no depende de `localhost` ni de backend.

**Enlace de publicación:** _pendiente de completar_
