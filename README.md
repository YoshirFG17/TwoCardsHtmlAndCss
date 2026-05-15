# README - Proyecto Cards2

## Descripción

Este proyecto consiste en una página web diseñada con **HTML5** y **CSS3** que muestra tarjetas informativas de pilotos de Fórmula 1.
Cada tarjeta contiene:

* Imagen del piloto.
* Nombre.
* Descripción breve.

El diseño utiliza **Flexbox** para organizar el contenido de manera ordenada y moderna.

---

## Tecnologías utilizadas

* HTML5
* CSS3
* Flexbox

---

## Estructura del proyecto

```plaintext
Cards2/
│
├── index.html
├── Css/
│   └── styles.css
│
└── Images/
    ├── images1.png
    └── image2.png
```

---

## Características

* Diseño moderno y limpio.
* Uso de Flexbox para la distribución del contenido.
* Tarjetas con bordes redondeados.
* Imágenes ajustadas con `object-fit: cover`.
* Separación entre tarjetas mediante `gap`.
* Diseño adaptable y organizado.

---

## Explicación del HTML

### Contenedor principal

```html
<div class="conteiner">
```

Agrupa todas las tarjetas de pilotos.

---

### Tarjetas (`slot`)

```html
<div class="slot">
```

Cada tarjeta contiene:

* Una sección izquierda con imagen.
* Una sección derecha con información.

---

### Sección izquierda

```html
<div class="izquierda">
    <img src="Images/images1.png" alt="">
</div>
```

Muestra la imagen del piloto.

---

### Sección derecha

```html
<div class="derecha">
```

Contiene:

* Título (`h2`)
* Descripción (`p`)

---

## Explicación del CSS

### Reset general

```css
*{
    margin: 0;
    padding:0;
    box-sizing: border-box;
}
```

Elimina márgenes y espacios predeterminados.

---

### Contenedor principal

```css
.conteiner{
    display: flex;
    flex-direction: column;
    align-items: center;
}
```

Organiza las tarjetas en columna y centradas.

---

### Tarjetas

```css
.slot{
    display: flex;
}
```

Permite colocar imagen e información una al lado de la otra.

---

### Imagen

```css
object-fit: cover;
```

Hace que la imagen se adapte correctamente sin deformarse.

---

## Pilotos incluidos

### Max Verstappen

Piloto neerlandés de Fórmula 1 y campeón mundial.

### Sebastian Vettel

Piloto alemán reconocido por sus múltiples campeonatos mundiales.

---

## Cómo ejecutar el proyecto

1. Descargar o clonar el proyecto.
2. Abrir la carpeta del proyecto.
3. Ejecutar el archivo:

```plaintext
index.html
```

en cualquier navegador web.

---

## Resultado esperado

El sitio mostrará dos tarjetas horizontales con:

* Imagen del piloto.
* Nombre.
* Descripción.
* Diseño con fondo gris y bordes redondeados.

---

## Autor

Proyecto desarrollado como práctica de diseño web utilizando HTML y CSS.
