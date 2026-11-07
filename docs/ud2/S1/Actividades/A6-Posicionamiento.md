---
layout: default

---

# A6. Posicionamiento CSS

## 1. Enlace


El código fuente se encuentra en el directorio [`exercises/ud2/S1/A6/`](../../../../exercises/ud2/S1/A6/).

---

## 2. Flujo normal y posicionamiento relativo

Primero he comprobado cómo se colocan las tres cajas siguiendo el flujo normal del documento. Después, he aplicado `position: relative` a la segunda caja y la he desplazado 30 píxeles hacia abajo y 40 píxeles hacia la derecha.

Al modificar su posición, la segunda caja se desplaza visualmente, pero las demás mantienen su posición original. También he cambiado los valores de desplazamiento para conseguir que las cajas se superpongan.

### Resultado

La segunda caja conserva el espacio que ocupaba inicialmente, aunque visualmente aparezca desplazada. La tercera caja no cambia de posición.

<img src="img/A6-01.png" alt="Resultado del posicionamiento relativo con la segunda caja desplazada" width="700">

### Respuestas

**1. ¿La segunda caja conserva su espacio original?**

Sí. Aunque se desplaza visualmente, mantiene reservado el espacio que ocupaba antes.

**2. ¿La tercera caja cambia de posición?**

No. La tercera caja permanece en su posición original porque la segunda sigue conservando su espacio en el flujo normal.

**3. ¿Qué ocurre cuando dos cajas se superponen?**

Una de las cajas aparece por encima de la otra. El resultado depende del orden de apilamiento y de los valores de `z-index`, cuando se aplican.

**4. ¿Qué diferencia observas entre la posición visual de la segunda caja y el espacio que ocupa en el flujo normal?**

La posición visual cambia, pero el espacio original sigue reservado. Por eso, las demás cajas no se recolocan.

---

## 3. Posicionamiento absoluto

He creado un contenedor de 500 píxeles de ancho y 300 píxeles de alto, con tres cajas posicionadas mediante `position: absolute`.

El contenedor tiene `position: relative`, por lo que sirve como referencia para colocar las cajas. Después, he eliminado temporalmente esta propiedad para comprobar qué sucedía.

### Resultado

Con `position: relative`, las tres cajas permanecen dentro del contenedor. Al quitarlo, las cajas dejan de utilizar ese contenedor como referencia y pueden aparecer fuera de él.

**Contenedor con `position: relative`:**

<img src="img/A6-02a.png" alt="Tres cajas posicionadas absolutamente dentro del contenedor" width="700">

**Contenedor sin `position: relative`:**

<img src="img/A6-02b.png" alt="Caja verde fuera del contenedor al eliminar position relative" width="700">

### Respuestas

**1. ¿Por qué se utiliza `position: relative` en el contenedor?**

Porque permite que el contenedor sea la referencia para posicionar las cajas con `position: absolute`.

**2. ¿Qué sucede cuando se elimina?**

Las cajas dejan de tomar ese contenedor como referencia y pasan a utilizar otro elemento posicionado que encuentren o, si no existe, el bloque inicial de referencia.

**3. ¿Las cajas posicionadas absolutamente ocupan espacio en el flujo normal?**

No. Las cajas con `position: absolute` salen del flujo normal y no reservan espacio.

---

## 4. Posicionamiento fijo y sticky

En este apartado he creado una barra de navegación y un botón situado en la esquina inferior derecha de la ventana.

He aplicado `position: sticky` y `top: 0` a la barra de navegación. Al botón le he aplicado `position: fixed`, con una separación de 20 píxeles respecto a los bordes inferior y derecho.

También he probado a eliminar temporalmente `top: 0` para observar cómo cambiaba el comportamiento de la barra.

### Resultado

La barra de navegación se queda pegada a la parte superior al desplazarse por la página, mientras que el botón permanece fijo en la esquina inferior derecha de la ventana.

<img src="img/A6-03.png" alt="Funcionamiento de la barra sticky y del botón fixed" width="700">

### Respuestas

**1. ¿Qué diferencia existe entre el comportamiento de fixed y sticky?**

`Fixed` mantiene el elemento fijo respecto a la ventana del navegador. En cambio, `sticky` se comporta inicialmente como un elemento normal y se queda pegado cuando alcanza el límite indicado.

**2. ¿Qué ocurre si eliminas `top: 0` de la barra de navegación?**

La barra deja de tener el punto a partir del cual debe quedarse pegada y se desplaza con el contenido de la página.

**3. ¿Qué diferencia existe entre ambos valores respecto al flujo normal del documento?**

`Fixed` sale del flujo normal y no reserva su espacio original. `Sticky` sí conserva su espacio dentro del documento.

**4. ¿Qué ocurre con la barra de navegación cuando termina el contenedor en el que se encuentra?**

La barra deja de quedarse pegada y se desplaza con el contenedor, ya que `sticky` está limitado por el espacio de su elemento padre.

---

## 5. Superposición y z-index

He creado tres cajas de 150 píxeles de lado y las he colocado de forma que se superpongan parcialmente.

Primero he utilizado los valores de `z-index` indicados en el ejercicio: 1 para la primera caja, 3 para la segunda y 2 para la tercera. Después, he cambiado el valor de la primera caja a 4 para conseguir que apareciera por encima de las demás.

### Resultado

**Valores iniciales:**

<img src="img/A6-05b.png" alt="Superposición inicial de las tres cajas con z-index 1, 3 y 2" width="700">

**Primera caja por encima de las demás:**

<img src="img/A6-05a.png" alt="Primera caja roja por encima de las demás con z-index 4" width="700">

### Respuestas

**1. ¿Qué relación existe entre z-index y el orden de superposición?**

`z-index` permite controlar qué elemento aparece por encima de otro. Dentro del mismo contexto de apilamiento, el elemento con un valor mayor se muestra por delante.

**2. ¿Es necesario utilizar valores muy elevados de z-index?**

No. Es suficiente con utilizar valores pequeños y ordenados para establecer qué elementos deben aparecer por encima de los demás.

### Contextos de apilamiento

Un contexto de apilamiento es un grupo de elementos que el navegador organiza como una unidad en el orden de superposición. Los valores de `z-index` de los elementos hijos se comparan dentro de su propio contexto.

Para comprobarlo, he creado dos contenedores hermanos. El primero tiene `z-index: 1` y contiene una caja con `z-index: 9999`. El segundo tiene `z-index: 2` y contiene otra caja con `z-index: 10`.

### Resultado

Aunque la primera caja tiene un valor de `z-index` mucho mayor, aparece por debajo de la caja del segundo contenedor.

<img src="img/A6-04.png" alt="Ejemplo de dos contenedores con diferentes contextos de apilamiento" width="700">

### Respuestas

**1. ¿Por qué la caja con z-index: 9999 puede aparecer por debajo de la caja con z-index: 10?**

Porque el valor de `z-index` de una caja hija no puede superar el contexto de apilamiento de su contenedor. El segundo contenedor tiene un valor superior y aparece por delante del primero.

**2. ¿Qué relación existe entre los contextos de apilamiento de los contenedores y los valores de z-index de sus descendientes?**

Los contenedores establecen el orden de apilamiento de sus elementos hijos. Por eso, aunque una caja hija tenga un valor muy elevado, sigue estando limitada por el contexto de su contenedor.

---

## 6. Float y clear

En este apartado he utilizado una imagen de una mascota y dos párrafos de texto para comprobar cómo funciona la propiedad `float`.

Primero he aplicado `float: left` a la imagen y un margen derecho de 15 píxeles. Después, he cambiado el valor a `float: right` para observar la diferencia.

Por último, he utilizado `clear: both` en el bloque final para conseguir que aparezca debajo de la imagen flotante.

### Resultados

**Imagen con `float: left` y bloque final con `clear: both`:**

<img src="img/A6-05.png" alt="Imagen flotada a la izquierda con el texto alrededor y el bloque final debajo" width="700">

**Imagen con `float: right`:**

<img src="img/A6-06a.png" alt="Imagen flotada a la derecha con el texto a su izquierda" width="700">

### Respuestas

**1. ¿Qué efecto produce float sobre el texto?**

Permite colocar una imagen a la izquierda o a la derecha, haciendo que el texto fluya a su alrededor.

**2. ¿Para qué sirve clear: both?**

Sirve para evitar que un elemento se coloque junto a elementos flotantes, tanto a la izquierda como a la derecha.

**3. ¿Qué diferencia observas en la posición del bloque final antes y después de aplicar clear: both?**

Antes de aplicar `clear`, el bloque final puede colocarse junto a la imagen si queda espacio disponible. Después de aplicar `clear: both`, aparece debajo de los elementos flotantes.

**4. ¿Por qué actualmente no se recomienda utilizar float para construir la estructura general de una página web?**

Porque existen herramientas más adecuadas, como Flexbox y Grid, que permiten organizar los elementos de una página de forma más sencilla y flexible. `Float` se utiliza principalmente para hacer que el texto rodee imágenes u otros elementos.

---

## 7. Comparación de los métodos de posicionamiento

En la siguiente tabla comparo los cinco valores principales de la propiedad `position`, teniendo en cuenta si conservan su espacio en el flujo normal, su referencia, su comportamiento al desplazarse por la página y sus usos habituales.

| Posicionamiento | ¿Conserva su espacio en el flujo normal? | Referencia | ¿Permanece visible al desplazarse? | Ejemplo de utilización |
|---|---|---|---|---|
| `static` | Sí | Flujo normal del documento | No, se desplaza con la página | Posición predeterminada de los elementos |
| `relative` | Sí | Su posición original | No, se desplaza con la página | Ajustar ligeramente un elemento |
| `absolute` | No | Ancestro posicionado más cercano | No, se desplaza con la página | Colocar elementos en posiciones concretas |
| `fixed` | No | Ventana del navegador | Sí, permanece fijo | Botón flotante de acceso rápido |
| `sticky` | Sí | Contenedor de desplazamiento | Sí, mientras se cumplen sus límites | Barra de navegación |


<img src="img/A6-06.png" alt="Tabla comparativa de los cinco métodos de posicionamiento CSS" width="700">
