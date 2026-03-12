# Guía de Diseño Responsive: Vanilla CSS vs. Tailwind

Este documento es una guía práctica orientada al diseño adaptativo (Responsive Design). Cada concepto se explica primero en CSS puro y luego se muestra su equivalente en Tailwind CSS.

---

## 📑 Tabla de Contenidos
1. [Filosofía Mobile-First y Viewport](#1-filosofía-mobile-first-y-viewport)
2. [Media Queries y Breakpoints](#2-media-queries-y-breakpoints)
3. [Layouts Flexibles (Flexbox)](#3-layouts-flexibles-flexbox)
4. [Sistemas de Rejilla (CSS Grid)](#4-sistemas-de-rejilla-css-grid)
5. [Tipografía y Unidades Relativas](#5-tipografía-y-unidades-relativas)
6. [Contenedores y Anchos Máximos](#6-contenedores-y-anchos-máximos)
7. [Galería de Patrones Responsivos (Comparativa Final)](#7-galería-de-patrones-responsivos-comparativa-final)

---

## 1. Filosofía Mobile-First y Viewport

### El Concepto (Vanilla CSS)
El diseño **Mobile-First** consiste en diseñar primero para la pantalla más pequeña y luego ir añadiendo estilos para pantallas más grandes. Para que esto funcione, es vital la etiqueta `meta viewport` en el HTML:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```
*   **Ventaja**: El código base es más ligero porque los móviles reciben los estilos por defecto sin procesar media queries pesadas inicialmente.

### Implementación en Tailwind
Tailwind aplica **Mobile-First por defecto**. Cualquier clase que añadas sin prefijo (ej: `text-center`) se aplica a todos los tamaños. Solo usas prefijos para pantallas más grandes.
*   **Ejemplo**:
    ```html
    <!-- Texto centrado en móvil, a la izquierda en pantallas pequeñas o más -->
    <div class="text-center sm:text-left"></div>
    ```

---

## 2. Media Queries y Breakpoints

### El Concepto (Vanilla CSS)
Las `@media queries` permiten aplicar bloques de CSS solo si se cumple una condición de tamaño.
*   **Sintaxis**:
    ```css
    /* Estilo por defecto (Móvil) */
    .caja { width: 100%; }

    /* Estilo para Tablets (px min-width) */
    @media (min-width: 768px) {
        .caja { width: 50%; }
    }
    ```

### Implementación en Tailwind
Usa prefijos cortos que corresponden a breakpoints preconfigurados:
*   `sm`: 640px
*   `md`: 768px
*   `lg`: 1024px
*   `xl`: 1280px
*   `2xl`: 1536px
*   **Ejemplo**:
    ```html
    <div class="w-full md:w-1/2 lg:w-1/4">
      Esta caja cambia de ancho según la pantalla.
    </div>
    ```

---

## 3. Layouts Flexibles (Flexbox)

### El Concepto (Vanilla CSS)
Flexbox es ideal para alinear elementos en una dimensión (filas o columnas). En diseño responsive, usamos `flex-wrap` para que los elementos bajen a la siguiente línea si no caben.
*   **Variables clave**: `flex-direction`, `justify-content`, `align-items`.
    ```css
    .contenedor {
        display: flex;
        flex-wrap: wrap; /* Permite saltos de línea */
        gap: 1rem;
    }
    ```

### Implementación en Tailwind
Las utilidades de flex son inmediatas y muy potentes combinadas con breakpoints.
*   **Ejemplo de cambio de dirección**:
    ```html
    <!-- Columna en móvil, Fila en pantallas medianas -->
    <div class="flex flex-col md:flex-row gap-4">
        <div class="flex-1">Columna 1</div>
        <div class="flex-1">Columna 2</div>
    </div>
    ```

---

## 4. Sistemas de Rejilla (CSS Grid)

### El Concepto (Vanilla CSS)
Grid permite control total en 2 dimensiones. Para hacerlo responsive, redefinimos el número de columnas dentro de las media queries.
*   **Ejemplo**:
    ```css
    .grid-layout {
        display: grid;
        grid-template-columns: 1fr; /* 1 columna en móvil */
        gap: 20px;
    }

    @media (min-width: 1024px) {
        .grid-layout {
            grid-template-columns: repeat(3, 1fr); /* 3 columnas en desktop */
        }
    }
    ```

### Implementación en Tailwind
Se controla mediante la clase `grid-cols-{n}`.
*   **Ejemplo adaptativo**:
    ```html
    <!-- 1 columna móvil, 2 columnas tablet, 4 columnas desktop -->
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
        <div>Item 1</div>
        <div>Item 2</div>
        <div>Item 3</div>
        <div>Item 4</div>
    </div>
    ```

---

## 5. Tipografía y Unidades Relativas

### El Concepto (Vanilla CSS)
Evita usar `px` para tipografía. Usa `rem` (relativo al tamaño de fuente del <html>) para que el diseño escale correctamente.
*   **Fluidez**: Puedes usar media queries para aumentar el tamaño del texto en pantallas grandes.
    ```css
    body { font-size: 1rem; }
    @media (min-width: 1200px) {
        body { font-size: 1.125rem; }
    }
    ```

### Implementación en Tailwind
Tailwind usa `rem` por defecto en sus escalas de texto (`text-sm`, `text-lg`, etc.).
*   **Ejemplo**:
    ```html
    <h1 class="text-xl md:text-3xl lg:text-5xl font-bold">
        Título que crece con la pantalla
    </h1>
    ```

---

## 6. Contenedores y Anchos Máximos

### El Concepto (Vanilla CSS)
Para evitar que el contenido "estalle" en pantallas muy anchas (monitores ultra-wide), usamos un contenedor con `max-width` y `margin: auto`.
```css
.main-container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

### Implementación en Tailwind
Tailwind ofrece la clase `.container`, que se ajusta a los breakpoints, pero a menudo es mejor usar `max-w-screen-{bp}` y `mx-auto`.
*   **Ejemplo**:
    ```html
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        Contenido centrado y con padding lateral responsivo
    </div>
    ```

---

## 7. Galería de Patrones Responsivos (Comparativa Final)

Aquí tienes ejemplos completos comparando cómo se resuelve el mismo problema en ambos sistemas.

### A. El "Card" Adaptativo
Caja que es vertical en móvil y horizontal en desktop.

#### Vanilla CSS
```css
.card {
    display: flex;
    flex-direction: column;
}
@media (min-width: 768px) {
    .card { flex-direction: row; }
}
```

#### Tailwind
```html
<div class="flex flex-col md:flex-row">
  <img src="..." class="w-full md:w-48">
  <div class="p-4">Contenido</div>
</div>
```

### B. Grid Auto-ajustable
Celdas que se ajustan solas sin media queries forzosas (usando `auto-fit`).

#### Vanilla CSS
```css
.auto-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 1rem;
}
```

#### Tailwind
```html
<!-- Tailwind usa utilidades específicas o valores arbitrarios -->
<div class="grid grid-cols-[repeat(auto-fit,minmax(250px,1fr))] gap-4">
    <div>Card 1</div>
    <div>Card 2</div>
</div>
```

### C. Navegación (Navbar) Simple
Menú que se oculta/muestra.

#### Vanilla CSS
```css
.nav-links { display: none; }
@media (min-width: 1024px) {
    .nav-links { display: flex; }
}
```

#### Tailwind
```html
<nav>
    <button class="block lg:hidden">Menu ☰</button>
    <div class="hidden lg:flex space-x-4">
        <a href="#">Inicio</a>
        <a href="#">Servicios</a>
    </div>
</nav>
```
