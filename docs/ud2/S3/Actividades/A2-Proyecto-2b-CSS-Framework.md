

# 🎨 A2. Proyecto 2b - CSS Framework

## 0. Enlaces del proyecto

**Repositorio de implementación:**

[Ver código fuente del proyecto 2b en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s3-a2)

**Proyecto publicado:**

[Ver proyecto 2b en GitHub Pages](https://iesgrao-daw-2627.github.io/isamarlop2-ud2-s3-a2/)

**Tutorial seguido:**

[Proyecto guiado - CSS Framework](https://diw.dawfp.com/ud2-s3/projects/guided-project.html)

## 1. Objetivo 

En esta actividad he vuelto a maquetar una interfaz web utilizando el framework CSS que desarrollé en la actividad A1.

El objetivo ha sido reutilizar sus clases para distribuir los elementos mediante Flexbox y una cuadrícula de 12 columnas, en lugar de escribir toda la maquetación desde cero.

## 2. Estructura del proyecto

He organizado el proyecto separando los archivos según su función:

- `index.html`: contiene la estructura HTML de la página.
- `css/framework.css`: contiene las clases del framework CSS creado en A1.
- `css/checker.css`: contiene los estilos del Checker.
- `css/main.css`: contiene los estilos personalizados de esta página.
- `js/checker.js`: permite activar y desactivar el Checker.
- `img/`: contiene las imágenes utilizadas.

He mantenido `framework.css` sin modificar y he añadido los estilos específicos en `main.css`.

## 3. Maquetación con el framework CSS

Para construir la interfaz he utilizado las clases del framework de A1.

El framework utiliza **Flexbox** para distribuir los elementos y una cuadrícula de **12 columnas** para organizar el contenido.

Por ejemplo:

- `row`: crea una fila y permite distribuir sus elementos.
- `col-12`: ocupa las 12 columnas disponibles.
- `col-10`: ocupa 10 columnas.
- `col-2`: ocupa 2 columnas.
- `col-4`: ocupa 4 columnas.

En la cabecera he combinado `col-2` y `col-10` para colocar el logotipo y el título. En la sección Featured Work he utilizado tres columnas `col-4`, que ocupan las 12 columnas de la cuadrícula.

## 4. Personalización de estilos

En `main.css` he personalizado los colores, los tamaños de letra, los márgenes, la tipografía y la presentación de las imágenes.

También he utilizado Google Fonts para incorporar la fuente Lato.

He separado estos estilos de los del framework para poder reutilizar la estructura sin modificar sus reglas generales.

## 5. Comprobación con Checker Button

He utilizado Checker Button para visualizar los contenedores y comprobar cómo se distribuyen los elementos de la interfaz.

Al activarlo aparecen los contornos que permiten identificar las diferentes zonas de la maquetación. Al desactivarlo vuelvo a visualizar el diseño normal.

### Checker desactivado

<img src="./img/05-Checker-OFF.png" alt="Proyecto 2b con Checker desactivado" width="800">

### Checker activado

<img src="./img/06-Checker-ON.png" alt="Proyecto 2b con Checker activado" width="800">

Las dos capturas se han realizado con el mismo tamaño de ventana para poder comparar la interfaz.



## 6. Conceptos importantes

- **Flexbox:** permite distribuir y alinear elementos dentro de un contenedor.
- **Grid de 12 columnas:** permite dividir la interfaz en columnas para organizar el contenido.
- **Clases del framework:** permiten reutilizar reglas de maquetación sin repetir código CSS.
- **Separación de estilos:** mantengo el framework independiente de los estilos específicos de cada página.
- **Checker Button:** ayuda a comprobar visualmente la estructura y distribución de los elementos.


