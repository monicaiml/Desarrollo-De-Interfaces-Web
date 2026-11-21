---
layout: default
---

# A3. Dimensiones

## 0. Enlace

**Enlace:** 

El código fuente se encuentra en el directorio [`exercises/ud2/S2/A3/`](../../../../exercises/ud2/S2/A3/).

## 1. width y height

### 1.1. Dimensiones definidas

En este ejercicio he establecido un ancho de 300 px y una altura de 150 px. He utilizado `box-sizing: border-box` para incluir el padding y el borde dentro de las dimensiones indicadas.

Con DevTools he comprobado que la caja tiene unas dimensiones exteriores de 300 × 150 px.

**Para recordar:** `width` establece el ancho y `height` la altura de un elemento.

<img src="./img/18.png" alt="Captura 18: dimensiones definidas en DevTools" width="1000">

### 1.2. El valor auto

He utilizado `height: auto` para comprobar cómo se adapta la altura de una caja a su contenido. Al añadir más texto, la caja aumenta su altura automáticamente.

**Para recordar:** `auto` permite que la altura se ajuste al contenido.

<img src="./img/19.png" alt="Captura 19: caja con contenido breve" width="1000">

<img src="./img/20.png" alt="Captura 20: caja con más contenido" width="1000">

## 2. max-width y max-height

### 2.1. Ancho máximo

He utilizado `max-width: 600px` para establecer un límite al ancho de la caja. Al cambiar el tamaño del viewport, he comprobado que la caja se adapta al espacio disponible sin superar los 600 px.

**Para recordar:** `max-width` establece el ancho máximo que puede alcanzar un elemento.

<img src="./img/21.png" alt="Captura 21: ancho máximo en un viewport amplio" width="1000">

<img src="./img/22.png" alt="Captura 22: ancho máximo en un viewport estrecho" width="1000">

### 2.2. Altura máxima y desbordamiento

He establecido `max-height: 150px` y añadido varios párrafos para comprobar qué sucede cuando el contenido supera la altura disponible.

Con `overflow: auto` aparece un desplazamiento para consultar el contenido. Con `overflow: visible`, el contenido se muestra fuera de los límites de la caja.

**Para recordar:** `max-height` limita la altura y `overflow` controla cómo se muestra el contenido que sobresale.

<img src="./img/23.png" alt="Captura 23: max-height con overflow auto" width="1000">

<img src="./img/24.png" alt="Captura 24: max-height con overflow visible" width="1000">

## 3. min-width y min-height

### 3.1. Ancho mínimo

He utilizado `width: 50%` junto con `min-width: 250px`. Al reducir el espacio disponible, he comprobado que la caja deja de reducirse cuando alcanza los 250 px.

**Para recordar:** `min-width` establece el ancho mínimo de un elemento.

<img src="./img/25.png" alt="Captura 25: comprobación del ancho mínimo" width="1000">

### 3.2. Altura mínima

He utilizado `min-height: 150px` para establecer una altura mínima. Primero he comprobado la caja con poco contenido y después he añadido más texto para observar cómo aumenta su altura.

**Para recordar:** `min-height` establece una altura mínima, pero permite que el elemento crezca si necesita más espacio.

<img src="./img/26.png" alt="Captura 26: caja con contenido breve" width="1000">

<img src="./img/27.png" alt="Captura 27: caja con más contenido" width="1000">

## 4. Combinación de dimensiones mínimas y máximas

He creado una card utilizando `width: 80%`, `min-width: 250px` y `max-width: 600px`.

Al modificar el viewport he comprobado los tres comportamientos: ancho mínimo, ancho proporcional y ancho máximo.

**Para recordar:** `min-width` establece un límite inferior y `max-width` un límite superior. El ancho puede adaptarse al espacio disponible dentro de esos límites.

<img src="./img/28.png" alt="Captura 28: card con ancho mínimo de 250 px" width="1000">

<img src="./img/29.png" alt="Captura 29: card con ancho proporcional del 80 por ciento" width="1000">

<img src="./img/30.png" alt="Captura 30: card con ancho máximo de 600 px" width="1000">

## 5. Unidades de medida CSS

### 5.1. Dimensiones expresadas en porcentajes

He creado un contenedor de 600 px y una caja interior con `width: 50%`. Después he reducido el contenedor a 400 px para comprobar cómo cambia el ancho de la caja.

Los resultados han sido 300 px y 200 px, respectivamente.

**Para recordar:** los porcentajes calculan las dimensiones tomando como referencia el tamaño del contenedor.

<img src="./img/31.png" alt="Captura 31: caja al 50 por ciento con contenedor de 600 px" width="1000">

<img src="./img/32.png" alt="Captura 32: caja al 50 por ciento con contenedor de 400 px" width="1000">

### 5.2. Comparación entre em y rem

He creado dos cajas para comparar las unidades `em` y `rem`, utilizando un tamaño de letra de 20 px en el contenedor y 16 px en el elemento raíz.

Inicialmente, la caja con `10em` tiene 200 px de ancho de contenido y la caja con `10rem` tiene 160 px.

Después he cambiado el tamaño de letra del contenedor a 24 px. La caja con `em` ha aumentado a 240 px, mientras que la caja con `rem` ha mantenido los 160 px.

**Para recordar:**
- `em` depende del tamaño de letra del elemento de referencia.
- `rem` depende del tamaño de letra del elemento raíz (`html`).

<img src="./img/33.png" alt="Captura 33: ancho de la caja con rem" width="1000">

<img src="./img/34.png" alt="Captura 34: ancho inicial de la caja con em" width="1000">

<img src="./img/35.png" alt="Captura 35: caja con em después del cambio de tamaño de letra" width="1000">

<img src="./img/36.png" alt="Captura 36: caja con rem después del cambio de tamaño de letra" width="1000">

### 5.3. Dimensiones relativas al viewport

He utilizado `50vw` para el ancho y `30vh` para la altura de una caja. Primero he configurado el viewport a 1200 × 800 px y después a 800 × 600 px.

En el primer caso, la caja mide 600 × 240 px y, en el segundo, 400 × 180 px.

**Para recordar:**
- `vw` representa el 1 % del ancho del viewport.
- `vh` representa el 1 % de la altura del viewport.

<img src="./img/37.png" alt="Captura 37: dimensiones relativas al viewport de 1200 por 800 px" width="1000">

<img src="./img/38.png" alt="Captura 38: dimensiones relativas al viewport de 800 por 600 px" width="1000">

<img src="./img/39.png" alt="Captura 39: propiedades CSS de las dimensiones relativas al viewport" width="1000">

