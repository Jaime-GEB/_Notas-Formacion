# Esquema TypeScript

Este documento resume las principales formas de declarar tipos en TypeScript y otros conceptos esenciales del lenguaje.

---

## 1. Tipos básicos
TypeScript permite anotar los tipos primitivos para evitar errores de ejecución. Un concepto clave aquí es la **inferencia**: si inicializas una variable, TS suele deducir el tipo automáticamente.

```ts
let nombre: string = "TypeScript"; 
let edad: number; 
let activo: boolean;
let nada: null;

// DIFERENCIA CLAVE:
let desconocido: unknown;  // Es el tipo "seguro". No te deja hacer nada con él hasta que compruebes qué es.
let libre: any;            // Es el "comodín". Desactiva TypeScript por completo para esta variable. EVITAR.
```

---

## 2. Tipos compuestos

### 2.1 Arrays
Dos formas equivalentes de tipar un array.
```ts
let numeros: number[] = [1, 2, 3];
let letras: Array<string> = ["a", "b"];
```

### 2.2 Tuplas
Estructuras con tamaño y tipos fijos por posición.
```ts
let tupla: [string, number] = ["edad", 25];
```

---

## 3. Alias de tipo (`type`)
Se usa para dar un nombre a cualquier tipo (primitivos, uniones, objetos, tuplas). No se pueden volver a abrir para añadir propiedades.
```ts
type ID = string | number; // Muy útil para uniones
type Usuario = {
  id: ID;
  nombre: string;
};
```

---

## 4. Interfaces
Se usan exclusivamente para definir la **forma de un objeto** o clase. Su gran ventaja es que son "extensibles".

```ts
interface Persona {
  nombre: string;
}

// Declaration Merging: Si defines la misma interfaz dos veces, TS las une.
interface Persona {
  edad: number;
}
// Ahora Persona tiene nombre y edad.
```

### ¿Cuál usar?
*   Usa **`interface`** para objetos y cuando quieras que otros puedan extender tu código.
*   Usa **`type`** cuando necesites uniones, tipos primitivos o tipos de funciones complejos.

---

## 5. Uniones (`|`) e intersecciones (`&`)

### Unión
Define un valor que puede ser uno u otro tipo.
```ts
type Resultado = "ok" | "error";
```

### Intersección
Combina múltiples tipos en uno solo.
```ts
type A = { x: number };
type B = { y: number };
type C = A & B; // { x: number; y: number }
```

---

## 6. Tipos literales
Valores exactos permitidos.
```ts
type Talla = "S" | "M" | "L";
```

---

## 7. Enums
Representan conjuntos de valores relacionados.
```ts
enum Role {
  Admin,
  User,
  Guest
}
```

---

## 8. Funciones: Análisis profundo de tipos
Las funciones son donde el tipado es más crítico. Hay tres lugares principales donde definimos tipos:

1. **Parámetros (Input):** Definen qué acepta la función.
2. **Retorno (Output):** Define qué devuelve la función.
3. **Genéricos (Parámetros de tipo):** Definen flexibilidad (se explica en la siguiente sección).

```ts
// Estructura: nombre(param: tipo): tipo_retorno
function sumar(a: number, b: number): number {
  return a + b;
}

// Arrow function con tipado
const saludar = (nombre: string): string => {
  return `Hola ${nombre}`;
};
```

### ¿Por qué la posición importa?
*   **En los parámetros**: TS valida que los argumentos que pasas coincidan.
*   **Tras los paréntesis `: tipo`**: TS valida que lo que devuelve el `return` sea de ese tipo. Si pones `: void`, indicas que la función no devuelve nada (o devuelve `undefined`).

### Parámetros opcionales, por defecto y Rest
```ts
// Opcional (?)
function enviar(msg: string, user?: string) {} 

// Por defecto (=)
function log(msg: string, nivel: number = 1) {}

// Rest parameters (...): captura múltiples argumentos en un array
function unirNombres(...nombres: string[]): string {
  return nombres.join(" ");
}
```

### Definir el "tipo" de una función
A veces quieres guardar una función en una variable. Puedes definir su "forma" (firma):
```ts
type Operacion = (x: number, y: number) => number;

const multiplicar: Operacion = (a, b) => a * b; // 'a' y 'b' se infieren como number
```

---

## 9. Genéricos: El uso del `<T>` (Diamond Operator)
Los genéricos permiten que una función o interfaz trabaje con varios tipos manteniendo la seguridad, sin recurrir a `any`.

### ¿Qué significa `<T>`?
Los ángulos `< >` declaran un **"parámetro de tipo"**. Piensa en ello como una **variable para tipos**.
*   Al definir `function f<T>(...)`, estás diciendo: "Hey TS, voy a usar un tipo `T` que se decidirá cuando alguien llame a la función".

```ts
// T es un marcador de posición que se captura del argumento
function identidad<T>(valor: T): T {
  return valor;
}

// Uso 1: Inferencia (TS detecta que T es string)
const texto = identidad("Hola"); 

// Uso 2: Explicito (Forzamos a que T sea number)
const numero = identidad<number>(100); 
```

### Diferencia de posiciones en una función con genéricos
```ts
function procesar<T>(entrada: T): T[] {
//        ^          ^         ^
//    Declaración   Uso en    Uso en el
//    del tipo      parámetro  retorno
  return [entrada];
}
```

### Genéricos en Interfaces y Clases
Permiten crear "plantillas" de objetos.
```ts
interface Respuesta<Datos> {
  status: number;
  data: Datos; // El tipo de data dependerá de la instancia
}

const res: Respuesta<string> = { status: 200, data: "ok" };
```

### Restricciones (`extends`)
Puedes limitar qué tipos puede aceptar un genérico:
```ts
// Solo acepta tipos que tengan la propiedad .length
function logLongitud<T extends { length: number }>(obj: T) {
  console.log(obj.length);
}
```

---

## 10. Type Narrowing (refinamiento)
Es el proceso por el cual TypeScript deduce un tipo más específico dentro de un bloque de código, basándose en la lógica.

### `typeof` (Para tipos primitivos)
```ts
function imprimir(x: string | number) {
  if (typeof x === "string") {
    // Aquí TS sabe que 'x' es string
    console.log(x.toUpperCase());
  } else {
    // Aquí TS sabe que 'x' es number
    console.log(x.toFixed(2));
  }
}
```

### `instanceof` (Para clases/objetos)
```ts
if (obj instanceof Date) {
  console.log(obj.getTime());
}
```

### Type guards personalizados (`is`)
Permiten crear funciones que "certifican" el tipo de una variable.
```ts
function esError(x: unknown): x is Error {
  return x instanceof Error;
}
```

---

## 11. Tipos condicionales
Permiten construir tipos basados en condiciones.

```ts
type EsString<T> = T extends string ? "sí" : "no";

type A = EsString<string>;  // "sí"
type B = EsString<number>;  // "no"
```

---

## 12. Utility Types
TypeScript incluye tipos globales que facilitan transformar un tipo en otro sin reescribirlo.

| Tipo | Descripción |
| :--- | :--- |
| `Partial<T>` | Convierte todas las propiedades en opcionales. |
| `Required<T>` | Convierte todas las propiedades en obligatorias. |
| `Readonly<T>` | Hace que todas las propiedades sean de solo lectura. |
| `Pick<T, K>` | Crea un tipo eligiendo solo algunas claves `K` de `T`. |
| `Omit<T, K>` | Crea un tipo eliminando las claves `K` de `T`. |
| `Record<K, T>`| Crea un objeto con claves de tipo `K` y valores de tipo `T`. |
| `ReturnType<F>`| Obtiene el tipo que devuelve una función `F`. |

Ejemplo:
```ts
type UsuarioParcial = Partial<Usuario>; // { id?: number; nombre?: string }
```

---

## 13. Mapped Types
Permiten iterar sobre claves de un tipo para crear uno nuevo.

```ts
type Flags<T> = {
  [K in keyof T]: boolean;
};
```

---

## 14. Index Signatures
Para objetos con claves dinámicas.

```ts
interface Diccionario {
  [key: string]: number;
}
```

---

## 15. Módulos y exports
Para organizar el código y compartir tipos/funciones.

```ts
export type Usuario = { nombre: string };
export function login() {}
```

---
