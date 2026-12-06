---
layout: default
---
# Proyecto 1. Islas Huau-Pei

## 0. Enlace al código fuente 

**Enlace:**

El código fuente de mi proyecto se encuentra en el directorio [`exercises/ud2/S2/project01/`](../../../../exercises/ud2/S2/project01/).

**Mockup original:** ![Mockup original del profesor](./img/mockup-project01.png)

## 1. Preparación del proyecto

Para comenzar, creé la carpeta `project01` dentro de la carpeta de ejercicios de la UD2.

Dentro preparé los siguientes archivos y directorios:

- `index.html`: contiene la estructura HTML de la página.
- `style01.css`: contiene los estilos CSS.
- `img/`: contiene la imagen utilizada en el proyecto.

También preparé la imagen que aparece en el diseño original y la incorporé a la carpeta `img`.

## 2. Boxifying

Primero realicé el proceso de **Boxifying**, que consiste en observar el diseño original y dividirlo mentalmente en diferentes cajas o bloques.

Identifiqué los siguientes elementos:

- `container`: contenedor principal.
- `title`: banda donde aparece el título.
- `content`: contenedor del contenido.
- `image`: bloque de la imagen.
- `description`: bloque del texto.

Este paso me permitió entender cómo estaba organizado el diseño antes de empezar a escribir el código.

## 3. Box2div

Después realicé el proceso de **Box2div**, trasladando las cajas identificadas a la estructura HTML mediante elementos `div` y clases CSS.

Añadí el título, la imagen y un texto de ejemplo generado con Emmet utilizando `lorem100`.

De esta forma preparé la estructura necesaria para comenzar a trabajar con los estilos.

## 4. Box Checker

Durante el proceso utilicé temporalmente Box Checker para visualizar los límites de los diferentes elementos HTML.

Para ello añadí esta regla en CSS:

```css
* {
    outline: 1px solid red !important;
}
```

La propiedad `outline` permite visualizar el contorno de los elementos sin modificar sus dimensiones.

Una vez comprobada la estructura, eliminé esta regla para continuar con la maquetación.

## 5. Maquetación con Flexbox

Para colocar la imagen a la izquierda y el texto a la derecha, utilicé inicialmente Flexbox.

Apliqué las siguientes propiedades:

```css
.content {
    display: flex;
    gap: 20px;
    align-items: flex-start;
}

.image {
    flex: 1;
}

.description {
    flex: 2;
}
```

Con `display: flex` activé el modelo de diseño Flexbox.

También utilicé:

- `gap`: para establecer el espacio entre la imagen y el texto.
- `align-items: flex-start`: para alinear los elementos al principio del eje transversal.
- `flex: 1` y `flex: 2`: para repartir el espacio disponible, dando aproximadamente un tercio a la imagen y dos tercios al texto.

Esta fue la primera técnica que utilicé para conseguir la distribución del mockup.

## 6. Estilos y formato del diseño

Una vez preparada la distribución, fui añadiendo los estilos necesarios para aproximarme al diseño original.

**Márgenes y centrado**

Utilicé `margin` para establecer los márgenes exteriores y `margin: 0 auto` para centrar horizontalmente el contenedor.

**Título**

Añadí un fondo azul, texto blanco, fuente Georgia, tamaño de 24 px y negrita. También ajusté el espaciado para colocar el título en la posición adecuada.

**Texto**

Utilicé Arial, una fuente sans-serif, con un tamaño de 16 px, color azul grisáceo y una altura de línea de 1.6.

**Espacios**

- Utilicé `margin-bottom: 20px` para separar el título del contenido.
- Utilicé `gap: 20px` para separar la imagen del texto.

**Imagen**

Apliqué `width: 100%` para que la imagen ocupara todo el ancho disponible de su contenedor.

## 7. Prueba de maquetación con Float

Después de trabajar con Flexbox, probé otra forma de colocar la imagen a la izquierda y el texto a la derecha sin utilizar `display: flex`.

Para ello utilicé la propiedad `float`:

```css
.content {
    display: block;
}

.image {
    float: left;
    width: 30%;
    margin-right: 20px;
}

.description {
    overflow: hidden;
}
```

Con `float: left` conseguí que la imagen se situara a la izquierda y que el texto apareciera a su derecha.

También utilicé `margin-right` para dejar espacio entre ambos elementos y `overflow: hidden` para controlar el comportamiento del bloque del texto.

El resultado fue una distribución visual similar a la conseguida con Flexbox.

<img src="./img/75.png" alt="Captura 75: prueba de maquetación con Float" width="800">


## 8. Prueba de maquetación con Inline-block

A continuación, probé otra alternativa utilizando `display: inline-block`.

Para ello utilicé el siguiente código:

```css
.image {
    display: inline-block;
    vertical-align: top;
    width: 30%;
    margin-right: 2%;
}

.description {
    display: inline-block;
    vertical-align: top;
    width: 60%;
}
```

Con `display: inline-block` conseguí colocar los dos bloques uno al lado del otro, manteniendo propiedades propias de los elementos de bloque.

También utilicé `vertical-align: top` para alinear la imagen y el texto por la parte superior.

Esta técnica me permitió conseguir nuevamente una distribución similar a la del diseño original.

<img src="./img/76.png" alt="Captura 76: prueba de maquetación con Inline-block" width="800">

## 9. Resultado final con Flexbox

Después de probar las tres técnicas, recuperé Flexbox como método definitivo para la maquetación del proyecto.

Finalmente conseguí colocar la imagen a la izquierda y el texto a la derecha, manteniendo los márgenes, los colores y los espacios del diseño.

<img src="./img/74.png" alt="Captura 74: resultado final del proyecto con Flexbox" width="800">

## Importante

Aunque las tres técnicas permiten conseguir un resultado visual parecido, he podido comprobar que cada una utiliza propiedades y formas de funcionamiento diferentes.