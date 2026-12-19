---
layout: default
---

# A1. Creación de un framework CSS

## 0. Enlaces del proyecto

**Repositorio de implementación:**

[Ver código fuente del framework CSS en GitHub](https://github.com/iesgrao-daw-2627/isamarlop2-ud2-s3-a1)

**Proyecto publicado:**

[Ver framework CSS en GitHub Pages](https://iesgrao-daw-2627.github.io/isamarlop2-ud2-s3-a1/)

**Tutorial seguido:**

[Homemade CSS Framework](https://diw.dawfp.com/ud2-s3/projects/homemade-css-framework.html)

## 1. Objetivo

El objetivo de esta práctica es crear un framework CSS propio basado en Flexbox. Para ello, he desarrollado un sistema de cuadrícula (*grid*) de 12 columnas que permite organizar los elementos de una página web mediante filas y columnas.

Un framework CSS es un conjunto de reglas y clases reutilizables que facilita la maquetación de páginas web.

El sistema utiliza porcentajes para adaptar el ancho de las columnas al espacio disponible, pero no incorpora breakpoints ni cambia automáticamente la distribución en función del tamaño de la pantalla.

## 2. Preparación del proyecto

He utilizado como punto de partida la plantilla Template 1.2.

Los pasos realizados han sido:

- Descargar y descomprimir Template 1.2.
- Renombrar la carpeta como `my-framework-template`.
- Crear el archivo `framework.css` dentro de la carpeta `css`.
- Preparar `index.html` para probar las diferentes combinaciones de columnas.

La estructura principal del proyecto es:

```text
my-framework-template/
├── css/
│   ├── framework.css
│   └── ...
├── js/
│   └── checker.js
├── img/
└── index.html
```

## 3. Implementación del framework

### 3.1. Sistema de cuadrícula de 12 columnas

El núcleo del framework es un sistema de 12 columnas basado en Flexbox.

He utilizado dos tipos de clases:

- `.row`: convierte un elemento en un contenedor Flexbox y ocupa todo el ancho disponible.
- `.col-1` a `.col-12`: establecen el ancho inicial de cada columna mediante porcentajes.

Por ejemplo:

- `.col-3` representa el 25 % del ancho.
- `.col-6` representa el 50 %.
- `.col-12` representa el 100 %.

Las columnas se pueden combinar dentro de una fila siempre que sus anchos sumen 12.

**¿Qué es Flexbox?**

Es un sistema de CSS que permite distribuir y alinear elementos dentro de un contenedor. En este caso, `display: flex` coloca las columnas de una fila una al lado de otra.

**Ancho inicial y ancho efectivo**

Los porcentajes de `width` indican el ancho inicial de las columnas. Sin embargo, Flexbox puede reducir su tamaño cuando falta espacio.

Esto ocurre porque `flex-shrink` tiene el valor `1` por defecto, lo que permite que los elementos se encojan para intentar caber en la misma fila.

### 3.2. Contenedor principal

He creado la clase `.main-container` para limitar el ancho del contenido y centrarlo horizontalmente.

- `max-width: 960px`: establece un ancho máximo de 960 píxeles.
- `margin: auto`: centra el contenedor cuando hay espacio disponible a ambos lados.

El contenedor se adapta a ventanas más estrechas, pero alcanzar los 960 píxeles no provoca un cambio en la distribución de las columnas.

**Importante:** `max-width` no es un breakpoint. Los breakpoints se utilizan junto con media queries para aplicar diferentes estilos según el tamaño de la pantalla.

### 3.3. Padding y box-sizing

He aplicado un espacio interior general de `0.5rem` mediante el selector universal `*`.

Al principio, utilizar únicamente `padding` puede provocar que los elementos ocupen más espacio del previsto.

Esto ocurre porque el valor predeterminado de `box-sizing` es `content-box`: el padding y el borde se añaden al ancho del contenido.

Para evitarlo, he utilizado `box-sizing: border-box`, que incluye el padding y el borde dentro del ancho establecido.

Por ejemplo, si un elemento tiene un ancho de 300 píxeles y 8 píxeles de padding a cada lado:

- Con `content-box`, su ancho exterior sería de 316 píxeles.
- Con `border-box`, su ancho exterior seguiría siendo de 300 píxeles.

Así se controlan mejor las dimensiones de las columnas.

### 3.4. Separación entre columnas (gutters)

Los *gutters* son los espacios que separan las columnas de una cuadrícula.

En el tutorial se prueban diferentes soluciones. Primero se utilizan márgenes horizontales en todas las columnas, pero esto provoca que el espacio en los extremos de las filas no sea uniforme.

Después se plantea eliminar los márgenes exteriores mediante las pseudoclases `:first-child` y `:last-child`.

Finalmente, se utiliza una solución más sencilla mediante el combinador de hermanos adyacentes `+`:

```css
[class|="col"] + [class|="col"] {
    margin-left: 0.5rem;
}
```

Este selector aplica un margen izquierdo de `0.5rem` a una columna cuando está inmediatamente precedida por otra columna.

De esta forma, la primera columna no recibe ese margen y se mantiene una separación uniforme entre columnas.

**¿Qué significa el selector `[class|="col"]`?**

Selecciona elementos cuyo atributo `class` es `col` o comienza por `col-`. Por eso, las clases `.col-1` hasta `.col-12` coinciden con él.

Hay que tener en cuenta que depende del comienzo del atributo `class`. Por ejemplo, `class="product col-4"` no coincide con este selector.

**Importante:** el margen no se incluye dentro del ancho definido por `width`, por lo que Flexbox puede reducir ligeramente el ancho efectivo de las columnas para acomodar los espacios.

### 3.5. Imágenes adaptables

He utilizado la siguiente regla:

```css
img {
    max-width: 100%;
}
```

Esto permite que las imágenes reduzcan su ancho cuando su contenedor es más estrecho.

La diferencia con `width: 100%` es que `max-width: 100%` no obliga a ampliar las imágenes pequeñas para ocupar todo el ancho disponible.

El tutorial mantiene únicamente `max-width: 100%` en el framework final.

### 3.6. Checker Button

He incorporado el Checker Button de la plantilla para visualizar los límites de los elementos HTML.

Permite activar y desactivar los contornos y comprobar cómo se distribuyen las filas y columnas.

La herramienta utiliza la propiedad CSS `outline`.

A diferencia de `border`, `outline` no ocupa espacio dentro del modelo de cajas ni modifica las dimensiones de los elementos. Por eso permite revisar la maquetación sin alterar la distribución.

## 4. Comprobación del framework

He preparado diferentes combinaciones de columnas en `index.html` para comprobar el funcionamiento del sistema de cuadrícula.

| Fila | Distribución | Total |
|---|---|---|
| 1 | 2 + 10 | 12 |
| 2 | 3 + 9 | 12 |
| 3 | 12 | 12 |
| 4 | 4 + 4 + 4 | 12 |
| 5 | 3 + 6 + 3 | 12 |

En todas las filas la suma es 12, por lo que se ocupa la cuadrícula completa.

**Distribución de las columnas**

Nuestro framework no incorpora `flex-wrap: wrap`. Por tanto, si las columnas no caben en una fila, Flexbox intentará reducir su ancho en lugar de pasarlas automáticamente a otra línea.

Esto significa que el framework tiene un diseño fluido, pero no una distribución responsive con cambios de columnas mediante breakpoints.

### 4.1. Cuadrícula con Checker activado

He activado el Checker para visualizar los contornos de los elementos y comprobar la distribución de las columnas.

<img src="./img/01-grid-checker-on.png" alt="Cuadrícula con Checker activado" width="800">

### 4.2. Cuadrícula con Checker desactivado

He desactivado el Checker para comprobar el aspecto de la página sin los contornos.

<img src="./img/02-grid-checker-off.png" alt="Cuadrícula con Checker desactivado" width="800">

### 4.3. Comprobación del contenedor al cambiar el tamaño de la ventana

He reducido el tamaño de la ventana del navegador para comprobar que el contenedor se adapta al espacio disponible.

<img src="./img/03-contenedor-responsive.png" alt="Contenedor al reducir el tamaño de la ventana" width="800">

### 4.4. Comprobación de las imágenes adaptables

He probado una imagen dentro de una columna y he reducido el tamaño de la ventana. La imagen se adapta al ancho disponible gracias a `max-width: 100%`.

<img src="./img/04-imagen-responsive.png" alt="Imagen adaptándose al ancho disponible" width="800">

## 5. Código final de framework.css

Este es el código completo del framework desarrollado:

```css
/* General styles */
* {
    padding: 0.5rem;
    box-sizing: border-box;
}

/* Main container */
.main-container {
    margin: auto;
    max-width: 960px;
}

/* Grid system */
.row {
    width: 100%;
    display: flex;
}

.col-1 { width: 8.33%; }
.col-2 { width: 16.66%; }
.col-3 { width: 25%; }
.col-4 { width: 33.33%; }
.col-5 { width: 41.66%; }
.col-6 { width: 50%; }
.col-7 { width: 58.33%; }
.col-8 { width: 66.66%; }
.col-9 { width: 75%; }
.col-10 { width: 83.33%; }
.col-11 { width: 91.66%; }
.col-12 { width: 100%; }

/* Gutters */
[class|="col"] + [class|="col"] {
    margin-left: 0.5rem;
}

/* Responsive images */
img {
    max-width: 100%;
}
```

## 6. Publicación con GitHub Pages

He publicado el proyecto utilizando GitHub Pages. Esto permite acceder al framework desde Internet sin necesidad de ejecutarlo en local.

[Acceder al framework CSS publicado](https://iesgrao-daw-2627.github.io/isamarlop2-ud2-s3-a1/)

He comprobado que se visualizan las diferentes combinaciones de columnas y que el Checker Button funciona.

## 7. Reutilización del framework

El framework desarrollado en esta actividad se utilizará también en las actividades A2 y A3 de esta sección.

La ventaja de crear estas clases reutilizables es que puedo incorporarlas a otros proyectos sin tener que volver a escribir todas las reglas CSS.

## 8. Limitaciones y posibles mejoras

Este framework tiene una finalidad didáctica y permite comprender cómo funcionan los sistemas de cuadrícula basados en Flexbox.

Sus principales limitaciones y posibles mejoras son:

| Característica | Implementación actual | Posible mejora |
|---|---|---|
| Cuadrícula | 12 columnas con porcentajes | Cálculo más preciso de dimensiones |
| Diseño responsive | Distribución fluida | Breakpoints con media queries |
| Filas | No utiliza `flex-wrap` | Permitir que las columnas pasen a otra línea |
| Padding | Se aplica a todos los elementos | Aplicarlo solo donde sea necesario |
| Gutters | Márgenes entre columnas | Utilizar `gap` |
| Columnas | Selector dependiente del orden de las clases | Crear una clase común para todas las columnas |
| Imágenes | `max-width: 100%` | Añadir `height: auto` |

Estas mejoras permitirían construir un framework más completo, aunque no forman parte de la implementación final solicitada en esta actividad.



