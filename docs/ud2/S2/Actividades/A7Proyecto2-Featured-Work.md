---
layout: default
---
# A7. Proyecto 2 - Featured Work
## 0. Enlace al código fuente

**Enlace:**
[Ver código fuente del Proyecto 2 en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a7)

**Repositorio en GitHub:**

[isamarlop2-ud2-s2-a7](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a7)

## Proyecto publicado

[Ver proyecto publicado en GitHub Pages](https://iesgrao-daw-2627.github.io/isamarlop2-ud2-s2-a7/)

**Mockup original del profesor:**

![Mockup original del profesor](./img/80.png)

## 1. Boxifying

Primero he analizado el mockup y he identificado los principales contenedores de la página. He marcado cuatro cajas rojas para representar la estructura:

- Cabecera: contiene el logotipo y el título.
- Imagen principal: ocupa el espacio central.
- Zona de Featured Work: contiene el título de la sección y los tres proyectos.

No es necesario dividir todos los elementos en cajas. Lo importante es identificar los contenedores que permiten organizar el diseño.

<img src="./img/77.png" alt="Captura 1: Boxifying con los contenedores principales marcados en rojo" width="800">

## 2. Estructura HTML y etiquetas semánticas

Después he trasladado las cajas del mockup a HTML utilizando contenedores y clases CSS.

He sustituido los contenedores genéricos por etiquetas semánticas cuando correspondía:

- `<header>` para la cabecera.
- `<main>` para el contenido principal.
- `<section>` para agrupar las secciones.
- `<article>` para cada proyecto.
- `<h1>`, `<h2>` y `<h3>` para organizar los títulos.
- `<img>` para las imágenes y `<a>` para los enlaces.

Las etiquetas semánticas ayudan a que el código tenga una estructura más clara y fácil de entender.

## 3. Maquetación con CSS y Flexbox

He utilizado CSS para dar forma a la página y Flexbox para organizar los elementos.

En la cabecera he colocado el logotipo y el título en una misma fila. También he utilizado Flexbox para distribuir los tres proyectos destacados horizontalmente.

La propiedad `display: flex` permite organizar los elementos de un contenedor. Con `justify-content` puedo controlar cómo se distribuye el espacio entre ellos.

<img src="./img/78.png" alt="Captura 2: resultado final de la página en escritorio" width="800">

## 4. Tipografía y espaciado

He incorporado las fuentes Lato mediante `@font-face`:

- Lato Thin para el título principal.
- Lato Light para el texto general.

También he ajustado colores, tamaños, márgenes y rellenos para conseguir una presentación ordenada.

He utilizado un pequeño reset CSS para eliminar los márgenes y rellenos predeterminados del navegador:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

La propiedad `box-sizing: border-box` hace que el padding y el borde se incluyan dentro del ancho y alto definidos para un elemento.

## 5. Diseño responsive

He adaptado la página a pantallas pequeñas mediante una media query:

```css
@media screen and (max-width: 400px) {
    .items-container {
        flex-direction: column;
    }
}
```

En escritorio, los tres proyectos aparecen en una fila. En móvil, se colocan en columna para facilitar su visualización.

También he ajustado el tamaño del logotipo y los títulos para evitar que se corten.

<img src="./img/79.png" alt="Captura 3: resultado final de la página en móvil" width="800">

