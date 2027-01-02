# A3. Maquetación mediante un framework CSS

## 0. Enlaces del proyecto

**Repositorio de implementación:**

[Ver código fuente de la actividad A3 en GitHub](https://github.com/monicaiml/Maquetacion-framework-CSS)

**Proyecto publicado:**

[Ver proyecto A3 en GitHub Pages](https://monicaiml.github.io/Maquetacion-framework-CSS/**?utm_source=chatgpt.com)

## 1. Objetivo de la actividad

En esta actividad he utilizado el framework CSS que desarrollé en la actividad A1 para maquetar una vista de mi proyecto PET-VET, realizado en la actividad A9 de la unidad UD2-S2.

He elegido la vista de detalle de cliente (`detalle.html`), porque tiene diferentes secciones y elementos que necesitaba organizar utilizando la cuadrícula de 12 columnas.

## 2. Sistema de cuadrícula de 12 columnas

He utilizado el sistema de cuadrícula de mi framework CSS para distribuir los elementos de la página.

Este sistema utiliza la clase `.row` para crear filas mediante Flexbox y las clases `.col-1` hasta `.col-12` para indicar cuánto espacio ocupa cada columna.

Por ejemplo:

- `.col-2`: ocupa 2 de las 12 columnas (16,66 %).
- `.col-6`: ocupa la mitad del ancho (50 %).
- `.col-12`: ocupa las 12 columnas (100 %).

En mi página he utilizado estas clases para organizar el menú lateral, el contenido principal y las diferentes secciones, como los datos de contacto y la información del cliente.

## 3. HTML semántico y metodología BEM

He utilizado etiquetas HTML semánticas para organizar mejor el contenido de la página:

- `<header>`: para la cabecera.
- `<aside>`: para el menú lateral.
- `<main>`: para el contenido principal.
- `<nav>`: para los enlaces de navegación.
- `<section>`: para agrupar contenidos relacionados.

También he utilizado la metodología BEM para poner nombre a las clases CSS y mantener el código organizado.

Por ejemplo:

- `detail__sidebar`: elemento correspondiente al menú lateral.
- `detail__nav-item`: elemento de navegación.
- `detail__nav-item--active`: modificador que indica que ese elemento está activo.

BEM sigue una estructura de bloque, elemento y modificador. Así puedo identificar fácilmente a qué parte de la página pertenece cada clase.

## 4. Organización de los archivos CSS

He separado los estilos del framework de los estilos propios de la página:

- `framework.css`: contiene los estilos generales y el sistema de cuadrícula de 12 columnas que desarrollé en A1.
- `main.css`: contiene los estilos que he creado para adaptar la vista de detalle de cliente al diseño original de PET-VET.

He enlazado primero `framework.css` y después `main.css`, para que los estilos propios puedan sobrescribir los del framework cuando sea necesario.

He mantenido `framework.css` sin modificar, tal como indica el enunciado.

## 5. Comprobación de la maquetación

He utilizado el Checker Button para comprobar cómo están distribuidos los elementos de la página.

Al activarlo, aparecen contornos rojos que me permiten ver mejor los límites de los diferentes elementos y revisar la estructura de la maquetación.

**Checker desactivado (OFF):**

<img src="./img/07-Checker-OFF.png" alt="Vista de detalle de cliente con Checker desactivado" width="800">

**Checker activado (ON):**

<img src="./img/08-Checker-ON.png" alt="Vista de detalle de cliente con Checker activado" width="800">

## 6. Comentarios sobre la maquetación

He organizado la página mediante filas y columnas de mi framework, intentando mantener la estructura y el aspecto del diseño original.

He utilizado Flexbox para distribuir los elementos de cada fila y las clases de la cuadrícula para controlar el ancho de las diferentes zonas.

Durante el desarrollo he tenido que ajustar los estilos propios de la página para que los elementos quedaran bien distribuidos y respetaran el diseño original.

Por último, he utilizado el Checker Button para revisar visualmente la estructura de la página.

La maquetación está realizada únicamente para escritorio, tal como pide el enunciado.
