---
layout: default
---

# A8. Proyecto 3. Growilla

## 0. Enlaces del proyecto

**Proyecto anterior (A8):**

[Ver código fuente del Proyecto 2 en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a8)

**Repositorio de implementación (A8):**

[isamarlop2-ud2-s2-a8](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s2-a8)

**Proyecto publicado:**

[Ver Growilla en GitHub Pages](https://iesgrao-daw-2627.github.io/isamarlop2-ud2-s2-a8/)

## 1. Boxifying

Antes de empezar a escribir el código, he identificado los contenedores principales del mockup y su estructura jerárquica.

El *boxifying* me permite dividir visualmente la página en cajas y organizar después su estructura mediante elementos HTML.

<img src="./img/81.png" alt="Captura 1: Boxifying con los contenedores principales identificados" width="800">

## 2. Sección HOME

He creado la primera sección con una cabecera que contiene el logo y el nombre de Growilla, un menú de navegación y un contenido principal con título, descripción y botón.

He utilizado Flexbox para colocar horizontalmente el logo y el título, y para distribuir los elementos del menú.

También he aplicado `text-align: center` al contenido principal. Esta propiedad centra el texto y los elementos en línea, pero no centra por sí sola los elementos de bloque. Por eso, los títulos y párrafos siguen ocupando el ancho disponible de su contenedor, mientras que el botón queda centrado.

Para controlar los espacios he utilizado `padding`, y para adaptar las imágenes he aplicado `max-width: 100%`.

## 3. Sección SERVICES

He añadido cuatro servicios: Super fast, Retina ready, No coding y Mobile ready, cada uno con su imagen, título y descripción.

He utilizado Flexbox en el contenedor `.services__content` para colocar los cuatro servicios en una misma fila.

### 3.1. Dimensiones de las imágenes

He comprobado las dimensiones originales de los cuatro iconos mediante las herramientas de desarrollador del navegador.

Las cuatro imágenes tienen unas dimensiones de **520 × 520 píxeles**. Tienen formato cuadrado y todas parten del mismo tamaño original porque así están proporcionados los archivos de imagen.

Estas dimensiones corresponden a los archivos originales, no al tamaño con el que aparecen en la página. Para mostrarlas a un tamaño más adecuado he establecido un ancho de `64px` mediante CSS, manteniendo su proporción.

<img src="./img/82.png" alt="Captura adicional: dimensiones originales de los cuatro iconos" width="800">

También he utilizado `max-width: 100%` para evitar que una imagen supere el ancho disponible de su contenedor. De esta forma, puede reducirse cuando el espacio disponible es menor.

### 3.2. Diferencia entre width y max-width

He comprobado con DevTools la diferencia entre `width: 100%` y `max-width: 100%`.

En la prueba, la imagen tenía un ancho inicial de 64px y su contenedor medía 188px. Al aplicar temporalmente `width: 100%`, la imagen pasó a ocupar los 188px del contenedor.

<img src="./img/83.png" alt="Captura adicional: comparación entre el ancho actual y width 100%" width="800">

La diferencia es que `width: 100%` hace que el elemento ocupe todo el ancho disponible de su contenedor, mientras que `max-width: 100%` establece un límite máximo, pero no obliga a ocupar todo el espacio.

En nuestro caso he mantenido `width: 64px` junto con `max-width: 100%`, para que los iconos tengan un tamaño uniforme y no se salgan de su contenedor.

### 3.3. Distribución de los servicios con Flexbox

Antes de aplicar `flex: 1`, los cuatro elementos podían tener diferentes anchos porque Flexbox utiliza inicialmente el tamaño del contenido como referencia para calcular el espacio de cada elemento.

Como los textos de los servicios tienen distintas longitudes, sus contenidos podían dejar de estar alineados al reducir el ancho disponible.

Para solucionar esto he utilizado `flex: 1` en los elementos `.services__item`. Así, los cuatro servicios reparten por igual el espacio disponible y mantienen el mismo ancho.

También he utilizado `min-width: 0` para permitir que los elementos flexibles puedan reducir su tamaño cuando sea necesario.

En la versión móvil cambio la dirección de Flexbox mediante `flex-direction: column` y utilizo `flex: none` para colocar los servicios uno debajo de otro.

## 4. Diseño responsive

He utilizado una Media Query para adaptar la página a pantallas de menor tamaño.

En escritorio, los cuatro servicios aparecen en una fila. En móvil, cambio su distribución a una columna para facilitar su visualización.

También he permitido que el menú se reorganice para evitar que se salga de la pantalla.

He comprobado el resultado tanto en escritorio como en la vista móvil, y después he verificado que ambas versiones funcionan correctamente en GitHub Pages.

## 5. Resultado final

### Desktop layout

<img src="./img/84.png" alt="Captura 2: Resultado final de Growilla en escritorio" width="800">

### Mobile layout

<img src="./img/85.png" alt="Captura 3: Resultado final de Growilla en móvil" width="800">

## 6. Modificaciones y mejoras

He integrado las secciones HOME y SERVICES en un único documento HTML y una única hoja de estilos CSS, comprobando que las reglas de ambas secciones no interfieran entre sí.

He utilizado etiquetas semánticas para organizar mejor el contenido y he aplicado un reset CSS con `box-sizing: border-box` para controlar las dimensiones de los elementos.

También he establecido un ancho máximo de `1200px` para la página y he utilizado `margin: auto` para centrarla horizontalmente.

He añadido ajustes de espaciado, tamaños y colores para mejorar la presentación. Para distribuir los servicios he utilizado Flexbox y he establecido una Media Query para adaptar la página a dispositivos móviles.

He organizado las clases siguiendo la nomenclatura BEM, diferenciando bloques, elementos y modificadores. Por ejemplo, utilizo `home` como bloque, `home__title` como elemento y `home__content-item--title` como modificador.

Por último, he utilizado rutas relativas para enlazar las imágenes y la hoja de estilos, lo que permite que los recursos se carguen correctamente al publicar el proyecto.

## 7. Conceptos importantes

- **Boxifying:** identificar y organizar los contenedores de una página antes de escribir el HTML.
- **HTML semántico:** utilizar etiquetas que describen la función del contenido.
- **Box Model:** cada elemento está formado por contenido, padding, borde y margen.
- **Box Sizing:** con `box-sizing: border-box`, el padding y el borde se incluyen en el ancho y alto definidos.
- **Flexbox:** permite distribuir y alinear elementos dentro de un contenedor flexible.
- **`flex: 1`:** permite repartir el espacio disponible entre los elementos flexibles.
- **`text-align: center`:** centra el contenido en línea, como el texto.
- **`margin: auto`:** permite centrar horizontalmente elementos de bloque cuando tienen un ancho inferior al de su contenedor.
- **`width: 100%`:** hace que un elemento ocupe todo el ancho disponible.
- **`max-width: 100%`:** evita que un elemento supere el ancho de su contenedor.
- **BEM:** metodología para organizar los nombres de las clases CSS mediante bloques, elementos y modificadores.
- **Media Queries:** permiten aplicar estilos diferentes según las características de la pantalla.
- **Responsive Design:** adapta la página para que se visualice correctamente en distintos dispositivos.