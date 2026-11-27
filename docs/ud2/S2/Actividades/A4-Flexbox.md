---
layout: default
---

# A4. Flexbox Layout

## 0. Enlace al código fuente

**Enlace:**

El código fuente se encuentra en el directorio [`exercises/ud2/S2/A4/`](../../../../exercises/ud2/S2/A4/).

## 1. De display a Flexbox

En este ejercicio se comparan los valores `block`, `inline`, `inline-block`, `flex` e `inline-flex` para observar cómo cambia la distribución de los elementos.

- `block`: ocupa todo el ancho disponible y comienza en una nueva línea.
- `inline`: ocupa solo el espacio necesario y permite que el contenido continúe en la misma línea.
- `inline-block`: se coloca en línea, pero permite definir dimensiones.
- `flex`: convierte el contenedor en flexible y organiza sus elementos.
- `inline-flex`: funciona como Flexbox, pero el propio contenedor se comporta como un elemento en línea.

<img src="./img/48.png" alt="Captura 1: comparación de los valores de display" width="1000">

## 2. Dirección y ejes: flex-direction

La propiedad `flex-direction` permite establecer la dirección en la que se colocan los elementos.

Se han probado los siguientes valores:

- `row`: coloca los elementos en una fila.
- `row-reverse`: coloca los elementos en una fila en orden inverso.
- `column`: coloca los elementos en una columna.
- `column-reverse`: coloca los elementos en una columna en orden inverso.

El eje principal cambia según la dirección elegida: es horizontal en `row` y vertical en `column`.

<img src="./img/49.png" alt="Captura 2: flex-direction column en DevTools" width="1000">

## 3. Distribución y alineación

En este ejercicio se comprueba cómo se distribuyen y alinean los elementos dentro de un contenedor flexible.

La propiedad `justify-content` distribuye los elementos a lo largo del eje principal. Se han probado valores como `flex-start`, `center`, `flex-end`, `space-between`, `space-around` y `space-evenly`.

La propiedad `align-items` permite alinearlos en el eje transversal. Se han probado `flex-start`, `center`, `flex-end` y `stretch`.

La diferencia principal es que `justify-content` actúa sobre el eje principal, mientras que `align-items` lo hace sobre el eje transversal.

**Distribución con justify-content:**

<img src="./img/50.png" alt="Captura 3: justify-content flex-start y space-between" width="1000">

<img src="./img/52.png" alt="Captura 4: justify-content flex-start en DevTools" width="1000">

<img src="./img/53.png" alt="Captura 5: justify-content space-between en DevTools" width="1000">

**Alineación con align-items:**

<img src="./img/51.png" alt="Captura 6: align-items flex-start y center" width="1000">

<img src="./img/54.png" alt="Captura 7: align-items flex-start en DevTools" width="1000">

<img src="./img/55.png" alt="Captura 8: align-items center en DevTools" width="1000">

## 4. Ajuste de líneas: flex-wrap

La propiedad `flex-wrap` controla si los elementos permanecen en una sola línea o pueden pasar a varias.

Se han probado tres valores:

- `nowrap`: mantiene todos los elementos en una sola línea.
- `wrap`: permite que los elementos pasen a la siguiente línea cuando no hay espacio.
- `wrap-reverse`: permite varias líneas, pero invierte su orden.

En el ejemplo se observa la diferencia entre `nowrap` y `wrap`.

<img src="./img/56.png" alt="Captura 9: comparación de flex-wrap nowrap y wrap" width="1000">

<img src="./img/57.png" alt="Captura 10: flex-wrap nowrap en DevTools" width="1000">

<img src="./img/58.png" alt="Captura 11: flex-wrap wrap en DevTools" width="1000">

## 5. flex-grow, flex-shrink y flex-basis

Estas tres propiedades permiten controlar el tamaño de los elementos flexibles.

- `flex-grow`: indica cuánto puede crecer un elemento para ocupar el espacio libre.
- `flex-shrink`: indica cuánto puede encogerse cuando falta espacio.
- `flex-basis`: establece el tamaño inicial del elemento antes de repartir el espacio disponible.

Se han modificado sus valores desde DevTools para comprobar cómo cambia el tamaño de los elementos.

**flex-grow:**

<img src="./img/59.png" alt="Captura 12: ejemplos de flex-grow, flex-shrink y flex-basis" width="1000">

<img src="./img/60.png" alt="Captura 13: flex-grow 1 en DevTools" width="1000">

<img src="./img/61.png" alt="Captura 14: flex-grow 2 en DevTools" width="1000">

**flex-shrink:**

<img src="./img/62.png" alt="Captura 15: flex-shrink 1 en DevTools" width="1000">

<img src="./img/63.png" alt="Captura 16: flex-shrink 2 en DevTools" width="1000">

**flex-basis:**

<img src="./img/64.png" alt="Captura 17: flex-basis 100px en DevTools" width="1000">

<img src="./img/65.png" alt="Captura 18: flex-basis 200px en DevTools" width="1000">

## 6. Alineación de varias líneas: align-content

La propiedad `align-content` permite distribuir las diferentes líneas de un contenedor Flexbox cuando hay espacio libre en el eje transversal.

Para que funcione, el contenedor debe tener varias líneas, por ejemplo, utilizando `flex-wrap: wrap`.

Se han comparado los valores `flex-start`, `center`, `flex-end`, `space-around`, `space-evenly` y `space-between`.

En el ejemplo se observa que `flex-start` agrupa las líneas al principio, mientras que `space-between` reparte el espacio entre ellas.

<img src="./img/66.png" alt="Captura 19: comparación de align-content" width="1000">

<img src="./img/67.png" alt="Captura 20: align-content flex-start en DevTools" width="1000">

<img src="./img/68.png" alt="Captura 21: align-content space-between en DevTools" width="1000">

## 7. Orden y alineación individual: order y align-self

La propiedad `order` permite cambiar el orden visual de los elementos flexibles. En el ejemplo se han utilizado los valores 2, 3 y 1, por lo que el orden visual pasa a ser 3, 1 y 2.

La propiedad `align-self` permite modificar la alineación de un elemento individual, independientemente de la alineación establecida para el resto del contenedor.

Se han probado diferentes valores de `align-self`, como `flex-start`, `center`, `flex-end` y `stretch`.

Es importante recordar que `order` modifica el orden visual, pero no cambia el orden original del HTML ni, normalmente, el orden de navegación mediante el teclado. Por ello, hay que tener en cuenta la accesibilidad.

<img src="./img/69.png" alt="Captura 22: order y align-self en DevTools" width="1000">

## 8. Layout adaptable de cards

En este último ejercicio se ha creado un diseño de cuatro tarjetas utilizando Flexbox.

El contenedor `.cards` utiliza `display: flex`, `flex-wrap: wrap` y `gap: 20px` para organizar las tarjetas y permitir que pasen a otra fila cuando no hay espacio suficiente.

Cada tarjeta utiliza `flex: 1 1 220px`, que permite que crezca y se encoja tomando 220 píxeles como tamaño inicial. También se utiliza `min-width: 0` para evitar problemas de tamaño mínimo.

Se ha comprobado el comportamiento del diseño con diferentes anchuras de ventana y modificando las propiedades desde DevTools. Así se observa cómo las tarjetas se adaptan al espacio disponible.

**Vista con ventana ancha:**

<img src="./img/70.png" alt="Captura 23: tarjetas con ventana ancha" width="1000">

**Vista con ventana estrecha:**

<img src="./img/71.png" alt="Captura 24: tarjetas con ventana estrecha" width="1000">

**Pruebas con DevTools:**

<img src="./img/72.png" alt="Captura 25: modificación de flex a 0 1 220px" width="1000">

<img src="./img/73.png" alt="Captura 26: modificación de flex a 1 1 300px" width="1000">

