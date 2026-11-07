---
layout: default
---

Enlace 

El código fuente se encuentra en el directorio [`exercises/ud2/S2/A1/`](../../../../exercises/ud2/S2/A1/).

A1. Box Model


El modelo de cajas establece que cada elemento HTML está formado por cuatro partes: content, padding, border y margin.

<img src="./img/1.png" alt="Captura 1: ejemplo de content con dimensiones de 300 × 100 píxeles y elementos block e inline" width="1000">

1. Content

Primero he trabajado la propiedad content, que representa el contenido interior de un elemento HTML. Puede contener texto, imágenes u otros elementos.

Para comprobar su funcionamiento he creado una caja con un ancho de 300 píxeles y una altura de 100 píxeles, utilizando un fondo azul claro para visualizarla mejor.

También he añadido ejemplos con elementos div y span para observar las diferencias entre los elementos de bloque (block) y los elementos en línea (inline).

<img src="./img/2.png" alt="Captura 2: ejemplos de padding con diferentes valores" width="1000">

2. Padding 

Después he trabajado la propiedad padding, que sirve para establecer un espacio interior entre el contenido y el borde de un elemento.

He creado varios ejemplos para comprobar cómo cambia el espacio interior dependiendo del número de valores que utilicemos.

He probado las cuatro posibilidades:

Un valor para los cuatro lados.
Dos valores para vertical y horizontal.
Tres valores para superior, horizontal e inferior.
Cuatro valores para superior, derecho, inferior e izquierdo.

De esta manera he podido observar cómo se distribuye el espacio interior de cada caja.



<img src="./img/3.png" alt="Captura 3: distribución del espacio interior mediante padding" width="1000">

3. Border

A continuación he trabajado la propiedad border, que permite establecer un borde alrededor del contenido y del padding.

He probado diferentes estilos de borde para comprobar sus diferencias visuales:

solid: línea continua.
dashed: línea discontinua.
dotted: línea de puntos.
double: línea doble.

También he utilizado diferentes colores y grosores para distinguir mejor cada ejemplo.

<img src="./img/4.png" alt="Captura 4: ejemplos de bordes con diferentes estilos" width="1000">



4. Margin

En este apartado he trabajado la propiedad margin, que permite establecer un espacio exterior entre los elementos.

He creado dos cajas para comprobar cómo funciona la separación entre ellas utilizando un margen de 20 píxeles.

Centrado horizontal

También he realizado un ejemplo utilizando margin: 0 auto para centrar horizontalmente una caja que tiene un ancho definido.

Esta propiedad permite distribuir automáticamente el espacio disponible entre los márgenes izquierdo y derecho.

Colapso de márgenes

Por último, he comprobado el colapso de márgenes verticales entre dos elementos de bloque consecutivos.

Para ello he utilizado un margen inferior de 30 píxeles en la primera caja y un margen superior de 20 píxeles en la segunda.

El resultado es una separación de 30 píxeles, ya que ambos márgenes colapsan y no se suman.

<img src="./img/5.png" alt="Captura 5: configuración de bordes individuales y sus colores" width="1000">
<br><br>
<img src="./img/7.png" alt="Captura 7: centrado horizontal y colapso de márgenes" width="1000">

5. Ejemplo práctico completo

Para terminar he creado un ejemplo en el que he combinado las cuatro partes del Box Model en una misma caja.

He utilizado las siguientes propiedades:

width: 300px para establecer el ancho del contenido.
padding: 20px para añadir espacio interior.
border: 5px solid black para establecer el borde.
margin: 15px para separar la caja de otros elementos.
background-color: lightblue para aplicar un fondo azul claro.

Con este ejemplo he podido comprobar que el ancho total de la caja es de 350 píxeles, sin contar los márgenes.

Ancho total sin márgenes:

300 + 20 + 20 + 5 + 5 = 350 píxeles.

Ancho total incluyendo los márgenes:

350 + 15 + 15 = 380 píxeles.

Esto demuestra que el ancho total de un elemento puede ser superior al valor establecido mediante la propiedad width.

<img src="./img/6.png" alt="Captura 6: ejemplos de márgenes y separación entre cajas" width="1000">

6. Comprobación con DevTools

Para comprobar los resultados he utilizado las herramientas de desarrollo del navegador (DevTools).

Pulsando F12 he podido seleccionar los elementos HTML y consultar sus dimensiones en el apartado Computed.

De esta manera he podido observar los valores de content, padding, border y margin, y comprobar cómo afectan al tamaño final de cada elemento.


<img src="./img/8.png" alt="Captura 8: ejemplo práctico completo del Box Model con content, padding, border y margin" width="1000">
<br><br>
<img src="./img/9.png" alt="Captura 9: comprobación de las dimensiones del Box Model mediante DevTools, apartado Computed" width="1000">



