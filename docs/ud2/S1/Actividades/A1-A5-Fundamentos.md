---
layout: default
---


# Actividades A1-A5. CSS

## Enlace

El código fuente se encuentra en el directorio [`exercises/ud2/S1/A1-A5/`](https://github.com/monicaiml/Desarrollo-de-Interfaces-Web/tree/main/exercises/ud2/S1/A1-A5).

## A1. Sintaxis CSS

En este primer ejercicio he practicado la sintaxis básica de CSS y he aprendido cómo se organizan las reglas para aplicar estilos a una página web.

Una regla CSS está formada por un selector y un bloque de declaraciones. Cada declaración indica qué propiedad queremos modificar y qué valor queremos darle.

Por ejemplo:

```css
p {
    color: green;
    font-size: 18px;
}
```

En este caso, el selector `p` selecciona todos los párrafos. Las declaraciones cambian el color del texto a verde y el tamaño de letra a 18 píxeles.

También he utilizado una regla `@media` para cambiar el tamaño de letra cuando la pantalla tiene un ancho máximo de 600 píxeles.

### Tabla de sintaxis CSS

Según la sintaxis CSS, he completado la tabla con los siguientes ejemplos:

| Sintaxis CSS | Ejemplo |
|---|---|
| Declaración | `color: green;` |
| Conjunto de reglas | `p { color: green; font-size: 18px; }` |
| Selector | `p` |
| At-rule | `@media (max-width: 600px) { p { font-size: 16px; } }` |

Con estos ejemplos he identificado los cuatro elementos principales:

- **Selector:** indica a qué elementos se aplica el estilo.
- **Declaración:** está formada por una propiedad y un valor.
- **Conjunto de reglas:** incluye el selector y todas sus declaraciones.
- **At-rule:** permite establecer condiciones o instrucciones especiales, como `@media`.

### Captura del ejercicio

<img src="../../../../exercises/ud2/S1/A1-A5/A1/A1.png" alt="Resultado del ejercicio A1 sobre la sintaxis CSS" width="600">

---

## A2. Formas de aplicar CSS

En este ejercicio he trabajado las tres formas principales de aplicar CSS a una página HTML: en línea, interno y externo. He comprobado cómo se aplican los estilos cuando varias reglas afectan al mismo elemento.

### Ejercicio 1. Tabla de las tres formas de aplicar CSS

He completado la tabla indicando las tres formas de aplicar CSS y cuál tiene mayor prioridad en cada comparación.

| Las 3 formas de aplicar CSS son… | Mayor prioridad entre... | Resultado |
|---|---|---|
| 1. CSS en línea | 1 vs. 2 | 1. CSS en línea |
| 2. CSS interno | 1 vs. 3 | 1. CSS en línea |
| 3. CSS externo | 2 vs. 3 | Depende del orden en el documento |

El CSS en línea tiene prioridad sobre las hojas de estilo internas y externas cuando las declaraciones son normales. Entre las hojas internas y externas, si las reglas tienen la misma importancia y especificidad, se aplica la que aparece después en el documento.

### Ejercicio 2. Ejemplo práctico

Para comprobar lo anterior he utilizado un ejemplo con las tres formas de aplicar CSS sobre un mismo párrafo.

En el archivo CSS externo he establecido el color azul:

```css
p {
    color: blue;
}
```

En la hoja de estilo interna he establecido el color verde:

```css
p {
    color: green;
}
```

Por último, en el propio párrafo he añadido un estilo en línea con el color rojo:

```html
<p style="color: red;">Ejemplo de prioridad CSS</p>
```

Al visualizar la página en el navegador, el párrafo aparece en rojo porque el estilo en línea tiene prioridad sobre las otras dos declaraciones normales.

Con este ejercicio he podido comprobar cómo funcionan las distintas formas de aplicar CSS y cómo influye el orden de las reglas en el resultado final.

### Captura del ejercicio

<img src="../../../../exercises/ud2/S1/A1-A5/A2/A2.png" alt="Resultado del ejercicio A2 sobre las formas de aplicar CSS" width="600">

---

## A3. Herencia CSS

### Ejercicio 1. Propiedades heredadas

En este ejercicio he trabajado la herencia en CSS.

La herencia permite que algunas propiedades de un elemento padre se transmitan a sus elementos hijos.

He consultado la documentación de MDN para comprobar estas propiedades:

- `font-size`: es una propiedad heredable.
- `border-color`: no es una propiedad heredable.

**Fuentes consultadas:**

- [MDN - font-size](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/font-size)
- [MDN - border-color](https://developer.mozilla.org/es/docs/Web/CSS/Reference/Properties/border-color)

**Capturas de la documentación de MDN:**

**Comprobación de la propiedad font-size:**

<img src="../../../../exercises/ud2/S1/A1-A5/A3/font-size.png" alt="Documentación de MDN sobre la herencia de font-size" width="600">

**Comprobación de la propiedad border-color:**

<img src="../../../../exercises/ud2/S1/A1-A5/A3/border-color.png" alt="Documentación de MDN sobre la herencia de border-color" width="600">

### Ejercicio 2. Ejemplo práctico de herencia

Para comprobarlo, he creado un ejemplo con un contenedor que tiene un tamaño de letra de 24 píxeles y un borde verde. Dentro he añadido elementos hijos para observar cómo se comportan las propiedades.

He comprobado que el tamaño de letra se hereda en los párrafos que están dentro del contenedor, pero el borde no se hereda. Esto demuestra la diferencia entre una propiedad heredada y otra que no lo es.

**Resultado del ejemplo en el navegador:**

<img src="../../../../exercises/ud2/S1/A1-A5/A3/ejemplo-herencia.png" alt="Ejemplo práctico de herencia CSS con el tamaño de letra y el borde verde" width="600">

---

## A4. Selectores CSS

En este ejercicio he practicado diferentes tipos de selectores y he comprobado cómo permiten seleccionar elementos concretos de una página.

### Ejercicio 1. Selector de atributo

He utilizado un selector de atributo para seleccionar los elementos de la lista cuyo identificador empieza por `a200` y el elemento con identificador `a2010`.

```css
li[id^="a200"],
li[id="a2010"] {
    text-decoration: underline;
}
```

El símbolo `^=` permite seleccionar los atributos cuyo valor comienza por el texto indicado.

La propiedad `text-decoration: underline` muestra el texto subrayado.

### Ejercicio 2. Pseudoclase :hover

He utilizado la pseudoclase `:hover` para cambiar el fondo de los títulos `h2` cuando paso el ratón por encima.

```css
h2:hover {
    background-color: chartreuse;
}
```

De esta manera, el fondo cambia a verde mientras el cursor está encima del título.

### Ejercicio 3. Pseudoelemento ::after

Por último, he utilizado el pseudoelemento `::after` para añadir al final de cada elemento de la lista el valor de su atributo `class`.

```css
li::after {
    content: " (" attr(class) ")";
}
```

La función `attr(class)` permite mostrar el valor del atributo `class` del elemento.

### Capturas del ejercicio

**Lista cronológica con los años subrayados y las clases añadidas:**

<img src="../../../../exercises/ud2/S1/A1-A5/A4/selectores-lista.png" alt="Lista cronológica con los años subrayados y los continentes al final de cada nombre" width="600">

**Efecto de la pseudoclase hover en el título:**

<img src="../../../../exercises/ud2/S1/A1-A5/A4/hover-h2.png" alt="Título Lista cronológica con el fondo verde al pasar el ratón" width="600">

---

## A5. Prueba tus conocimientos

En esta última actividad he repasado los conceptos de prioridad, selectores y especificidad CSS mediante varias preguntas teóricas.

### E1. Prioridad CSS

**Respuesta correcta: d) Verde porque la hoja de estilo interna tiene la regla de color con !important.**

El párrafo tiene una declaración en línea de color rojo, pero la regla interna establece el color verde con `!important`.

Las declaraciones con `!important` tienen prioridad sobre las declaraciones normales, incluso cuando estas últimas están escritas en línea.

### E2. Selectores CSS 

**Respuesta correcta: a) `* { background-color: red; }`.**

El selector universal `*` selecciona todos los elementos HTML, incluido el elemento `<em>`.

Las demás reglas no coinciden con la estructura del documento, porque el párrafo está dentro de un `div` y el elemento `em` está dentro del párrafo.

### E3. Especificidad CSS

Los colores de fondo de los tres párrafos son:

- **Primer párrafo:** darkmagenta. Tiene el identificador `i1`, y el selector por ID tiene mayor especificidad.
- **Segundo párrafo:** amarillo. Tiene la clase `c1`, que tiene mayor especificidad que los selectores por elemento.
- **Tercer párrafo:** verde. Se aplica `body p`, que es más específico que el selector `p`.

### E4. Prioridad CSS, selectores y especificidad

**Respuesta correcta: a) Verde.**

La regla interna establece `color: green !important`, mientras que el estilo en línea del párrafo establece `color: red` sin `!important`.

Por tanto, gana la declaración verde. El estilo azul del título no afecta al párrafo.

### E5. Prioridad CSS, selectores y especificidad

**Respuesta: a) Verde**, teniendo en cuenta las reglas CSS que aparecen en el enunciado y suponiendo que los archivos externos no contienen otras declaraciones que modifiquen el color del párrafo.

El contenedor tiene el color salmón, pero esa propiedad se heredaría. La regla interna `p { color: green; }` se aplica directamente al párrafo, por lo que prevalece sobre el color heredado.

No se han proporcionado los tres archivos CSS externos del enunciado, por lo que no es posible comprobar si contienen otras reglas que puedan cambiar el resultado.
