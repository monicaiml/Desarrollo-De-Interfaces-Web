---
layout: default
---

# A2. box-sizing

## 1. Enlace

Enlace 

El código fuente se encuentra en el directorio [`exercises/ud2/S2/A2/`](../../../../exercises/ud2/S2/A2/).

## 2. Desarrollo de la actividad

### 2.1. Modelo content-box

Se crea un elemento con un ancho de 200 px, un alto de 100 px, un padding de 20 px y un borde de 5 px.

Con `box-sizing: content-box`, el ancho y el alto hacen referencia únicamente al contenido. El padding y el borde se suman a esas dimensiones.

Por tanto, el tamaño exterior del elemento es de **250 × 150 px**.

<img src="./img/10.png" alt="Captura 10: modelo content-box y dimensiones en DevTools" width="1000">

### 2.2. Modelo border-box

Se repite el ejemplo anterior utilizando `box-sizing: border-box`.

En este modelo, el ancho y el alto declarados incluyen el contenido, el padding y el borde. Por eso, el tamaño exterior se mantiene en **200 × 100 px**, y el contenido ocupa 150 × 50 px.

<img src="./img/11.png" alt="Captura 11: modelo border-box y dimensiones en DevTools" width="1000">

### 2.3. Comparación de ambos modelos

Se muestran los dos elementos juntos para observar la diferencia entre ambos modelos.

Aunque tienen las mismas dimensiones declaradas, `content-box` ocupa más espacio exterior que `border-box`.

<img src="./img/12.png" alt="Captura 12: comparación visual de content-box y border-box" width="1000">

### 2.4. Aplicación de border-box a una card

Se crea una tarjeta con un ancho de 300 px, un padding de 20 px y un borde de 1 px.

Al utilizar `box-sizing: border-box`, el tamaño exterior de la tarjeta es de 300 px.

Después, se cambia temporalmente a `content-box` desde DevTools. En este caso, el tamaño exterior aumenta a **342 px**, porque el padding y el borde se suman al ancho declarado.

Finalmente, se restaura `border-box` y la tarjeta vuelve a tener un ancho exterior de 300 px.

<img src="./img/13.png" alt="Captura 13: tarjeta con border-box restaurado" width="1000">

### 2.5. Box-sizing en pseudoelementos

Se crea un pseudoelemento `::before` con un ancho de 50 px, un padding de 10 px y un borde de 5 px.

Primero se aplica el selector universal:

```css
* {
    box-sizing: border-box;
}
```

Sin embargo, el selector `*` no incluye directamente los pseudoelementos. Por eso, `::before` sigue utilizando `content-box` y su ancho exterior es de **80 px**.

<img src="./img/14.png" alt="Captura 14: pseudoelemento con un ancho exterior de 80 píxeles" width="1000">

A continuación, se modifica el selector para incluir también los pseudoelementos:

```css
*, *::before, *::after {
    box-sizing: border-box;
}
```

Ahora `::before` también utiliza `border-box`, por lo que su ancho exterior pasa a ser de **50 px**.

<img src="./img/15.png" alt="Captura 15: pseudoelemento con border-box y ancho exterior de 50 píxeles" width="1000">

### 2.6. Herencia de box-sizing

Por último, se comprueba cómo funciona la herencia de esta propiedad mediante `box-sizing: inherit`.

Se establece `border-box` en el elemento `html` y se utiliza el siguiente código:

```css
html {
    box-sizing: border-box;
}

*, *::before, *::after {
    box-sizing: inherit;
}
```

De esta manera, los elementos heredan el valor de `box-sizing` de su elemento padre.

Al inspeccionar el elemento hijo en DevTools, se comprueba que su valor calculado es `border-box`.

<img src="./img/16.png" alt="Captura 16: el elemento hijo hereda border-box" width="1000">

Después, se cambia temporalmente el valor del elemento padre a `content-box`. Al inspeccionar de nuevo el hijo, se comprueba que también hereda ese valor.

Finalmente, se restaura la configuración inicial.

<img src="./img/17.png" alt="Captura 17: el elemento hijo hereda content-box" width="1000">





