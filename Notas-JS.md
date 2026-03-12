# Guía JavaScript Vanilla

Este documento es una referencia detallada de JavaScript, organizada para maximizar la legibilidad sin perder la profundidad técnica.

---

## 📑 Tabla de Contenidos
- [Guía JavaScript Vanilla](#guía-javascript-vanilla)
  - [📑 Tabla de Contenidos](#-tabla-de-contenidos)
  - [1. Strings (Cadenas de Texto)](#1-strings-cadenas-de-texto)
  - [2. Números y Matemáticas](#2-números-y-matemáticas)
  - [3. Objetos y Estructuras](#3-objetos-y-estructuras)
  - [4. Arrays y Arreglos](#4-arrays-y-arreglos)
  - [5. JS DOM](#5-js-dom)
  - [6. Clases, Sets y Maps](#6-clases-sets-y-maps)
  - [7. Deep Dive: Funciones](#7-deep-dive-funciones)
  - [8. Programación Asíncrona](#8-programación-asíncrona)
  - [9. Conceptos de Programación Funcional](#9-conceptos-de-programación-funcional)
  - [10. Alcance (Scope)](#10-alcance-scope)

---

## 1. Strings (Cadenas de Texto)
Propiedades y métodos para manipular texto.

*   **Propiedad Principal**
    *   `.length` > **Propiedad** (no lleva paréntesis) que devuelve el número de caracteres (incluyendo espacios). No confundirlo con funciones.
*   **Búsqueda e Información**
    *   `.includes(string)` > Comprueba si el string contiene el texto pasado. Devuelve un booleano (`true`/`false`).
    *   `.charAt(posicion)` > Devuelve el carácter en esa posición específica (el primer carácter es la posición 0).
*   **Modificación y Formateo**
    *   `.toUpperCase()` > Devuelve el string con todas las letras en mayúsculas.
    *   `.toLowerCase()` > Devuelve el string con todas las letras en minúsculas.
    *   `.trim()` > Elimina los espacios en blanco de ambos extremos del string.
    *   `.trimStart() / .trimEnd()` > Elimina los espacios solo al comienzo o al final respectivamente.
    *   `.replace('viejo', 'nuevo')` > Reemplaza la primera coincidencia del texto seleccionado por otro nuevo.
    *   `.repeat(n)` > Devuelve el string repetido las veces indicadas.
*   **Segmentación y Unión**
    *   `.slice(inicio, fin)` > Divide el string desde la posición `inicio` hasta `fin` (sin incluir el final). Permite valores negativos para contar desde el final.
    *   `.substring(inicio, fin)` > Funciona de manera similar al slice, pero no acepta índices negativos.
    *   `.split(separador)` > Divide el string usando el separador indicado y devuelve un **array**.
    *   `.concat(str1, str2...)` > Une el string con otros strings pasados por parámetro. También se puede usar el operador `+`.
*   **Template Strings**
    *   Uso de comillas invertidas (`` ` ``) para interpolar variables con `${variable}` y permitir cadenas multilínea.

---

## 2. Números y Matemáticas
Manejo de valores numéricos y el potente objeto global `Math`.

*   **Objeto Math** (Métodos estáticos)
    *   `Math.PI` > Constante matemática Pi (~3.14159).
    *   `Math.round(n)` > Redondea el número al entero más cercano (0.5 sube, 0.4 baja).
    *   `Math.ceil(n)` > Redondea siempre hacia arriba (hacia el entero superior).
    *   `Math.floor(n)` > Redondea siempre hacia abajo (hacia el entero inferior).
    *   `Math.sqrt(n)` > Devuelve la raíz cuadrada de un número.
    *   `Math.abs(n)` > Devuelve el valor absoluto (convierte números negativos en positivos).
    *   `Math.pow(base, exponente)` > Eleva el primer número a la potencia del segundo.
    *   `Math.min(...n) / Math.max(...n)` > Devuelve el número más bajo o el más alto de una lista de números.
    *   `Math.random()` > Genera un número decimal aleatorio entre 0 y 1.
*   **Conversión y Validación**
    *   `Number.parseInt(string)` > Convierte un string en un número entero.
    *   `Number.parseFloat(string)` > Convierte un string en un número decimal (flotante).
    *   `Number.isInteger(n)` > Comprueba si el valor es un número entero y devuelve `true`/`false`.
    *   `isNaN(valor)` > Verifica si el valor "no es un número" (Not a Number).

---

## 3. Objetos y Estructuras
Definición, manipulación y seguridad en objetos literales.

*   **Manipulación de Propiedades**
    *   **Añadir**: Simplemente asigna un valor: `objeto.nuevaPropiedad = valor`.
    *   **Borrar**: Usa el operador `delete objeto.propiedad`.
    *   **Acceso interno**: `.this` se refiere al propio objeto para acceder a sus miembros desde sus métodos.
*   **Seguridad y Estado**
    *   `Object.freeze(objeto)` > **Congela** el objeto. No permite añadir, borrar ni modificar NADA.
    *   `Object.seal(objeto)` > **Sella** el objeto. Permite modificar valores existentes, pero no añadir ni borrar propiedades.
    *   `Object.isSealed(objeto) / Object.isFrozen(objeto)` > Comprueba si el objeto está sellado o congelado.
*   **Utilidades del Objeto Global**
    *   `Object.assign(objetivo, fuente1, fuente2)` > Une varios objetos en uno solo (el objetivo).
    *   `Object.keys(objeto)` > Devuelve un array con los nombres de las propiedades.
    *   `Object.values(objeto)` > Devuelve un array con los valores de las propiedades.
    *   `Object.entries(objeto)` > Devuelve un array de arrays, donde cada subarray es un par `[propiedad, valor]`.

**Ejemplo Práctico de Objetos:**
```js
const producto = {
    nombre: "Monitor",
    precio: 300,
    disponible: true
}

const { nombre, precio } = producto; // Destructuring
const nuevoProducto = { ...producto, stock: 10 }; // Spread para crear copia modificada
Object.freeze(producto); // No permite cambios en producto
```

---

## 4. Arrays y Arreglos
Colecciones de datos y métodos de iteración avanzados.

*   **Mutación (Modifican el original)**
    *   `.push(item)` > Añade un nuevo elemento al FINAL del array.
    *   `.pop()` > Elimina el último elemento y lo devuelve.
    *   `.unshift(item)` > Añade un nuevo elemento al COMIENZO del array.
    *   `.shift()` > Elimina el primer elemento y lo devuelve.
    *   `.splice(inicio, cantidad)` > Elimina (o añade) elementos en las posiciones indicadas.
*   **Iteración y Búsqueda**
    *   `.forEach(callback)` > Itera sobre el array ejecutando una función para cada elemento.
    *   `.includes(item)` > Comprueba si un elemento está en el array (devuelve boolean).
    *   `.indexOf(item)` > Busca el primer índice de un elemento. Devuelve -1 si no existe.
    *   `.findIndex(callback)` > Encuentra el índice del primer elemento que cumpla una condición.
*   **Transformación de Datos**
    *   `.map(callback)` > Crea un NUEVO array con los resultados de aplicar la función a cada elemento. Muy usado para transformar datos.
    *   `.filter(callback)` > Devuelve un nuevo array con todos los elementos que cumplan una condición.
    *   `.reduce(acumulador, valorActual)` > Reduce el array a un único valor (ej: sumar todos los elementos).
    *   `.find(callback)` > Devuelve el PRIMER elemento que coincida con la condición.
    *   `.every(callback)` > Devuelve `true` solo si TODOS los elementos cumplen la condición.
    *   `.some(callback)` > Devuelve `true` si AL MENOS uno de los elementos cumple la condición.
*   **Utilidades**
    *   `.concat(array2)` > Une dos arrays en uno solo (devuelve uno nuevo).
    *   `.from(iterable)` > Crea un array a partir de un objeto iterable (ej: un Set o un string).
    *   `...` (**Spread Operator**) > Representa todos los elementos de un array de forma individual (muy útil para copias e inserciones).

**Ejemplo Práctico de Arrays:**
```js
const numeros = [10, 20, 30, 40, 50];

const nuevosNumeros = numeros.map(n => n * 2); // [20, 40, 60, 80, 100]
const filtrados = numeros.filter(n => n > 25); // [30, 40, 50]
const total = numeros.reduce((acc, curr) => acc + curr, 0); // 150
```

---

## 5. JS DOM
El Document Object Model permite interactuar con el HTML desde JavaScript usando el objeto **`document`**.

*   **Selectores**
    *   `.getElementById('id')` > Selecciona el elemento por su ID único.
    *   `.getElemetByClassName('clase')` > Selecciona todos los elementos con esa clase (devuelve un HTMLCollection).
    *   `.querySelector('.selector')` > Devuelve el **primer** elemento que coincida con un selector CSS especificado.
    *   `.querySelectorAll('.selector')` > Devuelve **todos** los elementos que coincidan (devuelve una NodeList).
*   **Interacción**
    *   `.addEventListener('evento', callback)` > Detecta cuando se produce un evento (click, mouseover, etc.) y ejecuta la función.

**Ejemplo de DOM:**
```js
const boton = document.querySelector('#btn-accion');
const input = document.querySelector('.input-name');

boton.addEventListener('click', () => {
    console.log(`Hola ${input.value}`);
    boton.classList.add('active'); // Modificar clases CSS
});
```

---

## 6. Clases, Sets y Maps
Nuevas estructuras y sintaxis moderna de ES6+.

*   **Clases**
    *   Son una mejora sintáctica sobre los prototipos. Se declaran con `class`.
    *   `constructor(...)` > Método especial para inicializar el objeto.
    *   `#variablePrivada` > El símbolo `#` antes del nombre indica que la propiedad solo es accesible desde dentro de la clase.

**Ejemplo de Clase:**
```js
class Cliente {
    #nombre; // Campo privado
    constructor(nombre, saldo) {
        this.#nombre = nombre;
        this.saldo = saldo;
    }
    mostrarInformacion() {
        return `Cliente: ${this.#nombre}, Saldo: ${this.saldo}`;
    }
}
const juan = new Cliente("Juan", 500);
console.log(juan.mostrarInformacion());
```

*   **Sets**
    *   Colecciones de **valores únicos**. No permiten duplicados.
    *   `new Set()` para declarar. `.add(val)` para añadir.
    *   `.has(val)` > Comprueba si el valor existe.
    *   `.delete(val)` / `.clear()` > Para borrar un valor o vaciar el set.

**Ejemplo de Set:**
```js
const carrito = new Set();
carrito.add("Camisa");
carrito.add("Pantalon");
carrito.add("Camisa"); // Duplicado, se ignora
console.log(carrito.size); // 2
```

*   **Maps**
    *   Estructuras de parejas clave-valor donde las llaves pueden ser cualquier tipo de dato.
    *   `new Map()` para declarar. `.set(key, val)` para añadir o modificar.
    *   `.get(key)` > Obtiene el valor.
    *   `.size` > Propiedad que devuelve el número de parejas.

**Ejemplo de Map:**
```js
const usuario = new Map();
usuario.set("id", 1);
usuario.set("nombre", "Ana");
console.log(usuario.get("nombre")); // Ana
```

---

## 7. Deep Dive: Funciones
Las funciones son "ciudadanos de primera clase" en JS.

*   **Tipos de Funciones**
    *   **Function Declaration**: `function nombre() {}`. Tienen **Hoisting** (se cargan al principio, puedes llamarlas antes de declararlas).
    *   **Function Expression**: `const nombre = function() {}`. No tienen hoisting.
    *   **Arrow Functions**: `const nombre = () => {}`. Sintaxis corta, no tienen su propio `this` (heredan el contexto externo).
*   **Parámetros**
    *   **Por defecto**: `function f(a = 10) {}`.
    *   **Rest Parameters**: `function f(...args) {}`. Agrupa argumentos infinitos en un array.
*   **Conceptos Avanzados**
    *   **Closures (Cerraduras)**: Una función que "recuerda" y accede al scope de su función padre incluso después de que esta haya terminado. Útil para variables privadas.
    *   **IIFE**: Funciones que se ejecutan inmediatamente al definirse. `(function() { ... })();`.
    *   **Manipulación de Contexto**
        *   `.call(objetivo, ...args)`: Llama a la función forzando el valor de `this`.
        *   `.apply(objetivo, [args])`: Igual que call pero pasa los argumentos en un array.
        *   `.bind(objetivo)`: Crea una **nueva** función con el `this` fijado permanentemente.

**Ejemplo de Funciones y Contexto:**
```js
const persona = {
    nombre: "Juan",
    saludar: function(frase) {
        return `${frase}, mi nombre es ${this.nombre}`;
    }
}

const otraPersona = { nombre: "Ana" };
console.log(persona.saludar.call(otraPersona, "Hola")); // Hola, mi nombre es Ana

const saludoAna = persona.saludar.bind(otraPersona);
console.log(saludoAna("Qué tal")); // Qué tal, mi nombre es Ana
```

**Ejemplo de Closure:**
```js
function crearCuenta() {
    let saldo = 0;
    return {
        depositar: function(cantidad) { saldo += cantidad; },
        verSaldo: function() { return saldo; }
    }
}
const cuenta = crearCuenta();
cuenta.depositar(100);
console.log(cuenta.verSaldo()); // 100 (saldo es inaccesible desde fuera)
```

---

## 8. Programación Asíncrona
Manejo de tareas en segundo plano.

*   **Callbacks**: Funciones que se pasan como argumentos para ejecutarse después de una tarea.
*   **Promises**: Objetos que representan un valor futuro.
    *   **Estados**: `pending` (pendiente), `fulfilled` (completada), `rejected` (error).
    *   Consumo: `.then()` para el éxito y `.catch()` para el error.
*   **Async / Await**
    *   `async`: Marca una función como asíncrona (siempre devuelve una promesa).
    *   `await`: Pausa la ejecución dentro de una función async hasta que la promesa se resuelva.

**Ejemplo Asíncrono Completo:**
```js
// Definición de Promesa
const descargarDatos = () => new Promise((resolve, reject) => {
    const error = false;
    setTimeout(() => {
        if(!error) resolve("Datos descargados con éxito");
        else reject("Error en la descarga");
    }, 2000);
});

// Consumo con Async/Await
async function ejecutar() {
    try {
        console.log("Iniciando...");
        const resultado = await descargarDatos();
        console.log(resultado);
    } catch (e) {
        console.log(e);
    }
}
ejecutar();
```

---

## 9. Conceptos de Programación Funcional
Principios para escribir código más limpio y predecible.

*   **Inmutabilidad**: Los datos no se modifican, se crean nuevas versiones de ellos.
*   **Separación de datos y lógica**: Las funciones procesan datos sin modificarlos internamente.
*   **Pure Functions**: Funciones que dado el mismo input siempre dan el mismo output y no tienen "efectos secundarios".
*   **Partials**: Técnica para pre-rellenar argumentos de una función.
*   **Composiciones**: Práctica de crear objetos complejos uniendo funciones pequeñas en lugar de usar herencia pesada.

**Ejemplo de Programación Funcional:**
```js
const sueldo = 1000;
const conBono = s => s + 200;
const conImpuesto = s => s * 0.8;

// Composición manual
const sueldoFinal = conImpuesto(conBono(sueldo)); // 960
```

---

## 10. Alcance (Scope)
Determina la visibilidad de las variables.

*   **Global**: Accesible desde cualquier lugar del script.
*   **Function Scope**: Variables dentro de una función (con `var`).
*   **Block Scope**: Variables limitadas a un bloque `{ }` (usando `let` y `const`).

**Ejemplo de Scope:**
```js
let global = "Soy global";

function prueba() {
    let local = "Soy local";
    if(true) {
        let bloque = "Solo existo en este IF";
        var noBloque = "Existo en toda la función (var)";
    }
}
```
