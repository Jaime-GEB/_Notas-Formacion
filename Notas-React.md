# Guía React: Hooks y React Router

Esta guía se enfoca en los conceptos más abstractos y avanzados de React, con un énfasis especial en el "por qué" de cada hook y el manejo de la navegación moderna.

---

## 📑 Tabla de Contenidos
- [Guía React: Hooks y React Router](#guía-react-hooks-y-react-router)
  - [📑 Tabla de Contenidos](#-tabla-de-contenidos)
  - [1. State Management (useState \& useReducer)](#1-state-management-usestate--usereducer)
    - [useState: La Memoria del Componente](#usestate-la-memoria-del-componente)
    - [useReducer: El Manager de Estados Complejos](#usereducer-el-manager-de-estados-complejos)
  - [2. Sincronización y Efectos (useEffect)](#2-sincronización-y-efectos-useeffect)
    - [El Mental Model: La Tarea "Post-it"](#el-mental-model-la-tarea-post-it)
    - [El Array de Dependencias: El "Solo si..."](#el-array-de-dependencias-el-solo-si)
    - [useCallback: "Guarda la Referencia de la Función"](#usecallback-guarda-la-referencia-de-la-función)
  - [4. Referencias y Contexto (useRef \& useContext)](#4-referencias-y-contexto-useref--usecontext)
    - [useRef: La Caja Fuera del Ciclo](#useref-la-caja-fuera-del-ciclo)
    - [useContext: El Teletransporte de Datos](#usecontext-el-teletransporte-de-datos)
  - [5. React 19: El Futuro (use, Optimistic, Actions)](#5-react-19-el-futuro-use-optimistic-actions)
    - [hook `use()`](#hook-use)
    - [`useOptimistic`](#useoptimistic)
    - [`useActionState` (Antes useFormState)](#useactionstate-antes-useformstate)
  - [6. React Router v6+](#6-react-router-v6)
    - [Conceptos Clave](#conceptos-clave)
    - [Hooks de Navegación](#hooks-de-navegación)
  - [7. Custom Hooks: Crea tu propia lógica](#7-custom-hooks-crea-tu-propia-lógica)

---

## 1. State Management (useState & useReducer)

### useState: La Memoria del Componente
Es el hook más básico. Permite que un componente "recuerde" información entre renders.
*   **Mental Model**: Imagina una caja donde guardas un valor. Cada vez que cambias ese valor, React vuelve a pintar el componente para mostrar el cambio.
```javascript
const [nombre, setNombre] = useState("Invitado");
```
*   **Caso de Uso**: Formularios (capturar lo que escribe el usuario), Modales (abierto/cerrado), Contadores.

### useReducer: El Manager de Estados Complejos
Cuando tienes muchos estados relacionados o lógica que depende del estado anterior, `useReducer` es mejor que múltiples `useState`.
*   **Analogy**: Es como un **Director de Orquesta** (Dispatcher). Él no toca los instrumentos, pero decide qué músico toca cuando recibe una partitura (Action).
```javascript
const [state, dispatch] = useReducer(reducer, { count: 0 });

// Dispatch envía una "orden"
dispatch({ type: 'incrementar' });
```
*   **Caso de Uso**: Carritos de compra (añadir, eliminar, vaciar), Formularios grandes con validaciones cruzadas.

---

## 2. Sincronización y Efectos (useEffect)

Este es el hook que más confusión genera. Su propósito NO es el ciclo de vida (aunque se parezca), sino la **Sincronización con sistemas externos** (APIs, DOM manual, WebSockets).

### El Mental Model: La Tarea "Post-it"
Imagina que renderizar el componente es como limpiar tu habitación. **useEffect** es un Post-it que pegas en la puerta que dice: *"Cuando termines de limpiar, llama a la abuela"*. 
No llamas a la abuela *mientras* limpias, lo haces *después*.

### El Array de Dependencias: El "Solo si..."
*   `[]` (Vacío): Hazlo solo una vez (cuando naces).
*   `[valor]`: Hazlo cada vez que `valor` cambie.
*   `Sin array`: Hazlo en cada render (¡Peligro de bucle infinito!).

```javascript
useEffect(() => {
  const suscripcion = abrirConexion();
  
  // CLEANUP: El "después de terminar" mejorado
  return () => {
    suscripcion.cerrar(); // Limpia antes de morir o de volver a ejecutarse
  };
}, [url]); 
```
*   **Caso de Uso**: Llamadas a APIs (fetch data), Suscripciones a WebSockets, Temporizadores (`setInterval`), Manipulación manual del DOM (`document.title`).
```

---

## 3. Optimización (useMemo & useCallback)

Ambos sirven para evitar cálculos innecesarios o renders accidentales, pero tienen una diferencia clave.

### useMemo: "Guarda el Resultado"
Úsalo cuando tienes una operación que tarda mucho (filtrar miles de datos).
*   **Analogy**: Es como una calculadora que guarda el último resultado. Si le pides `2+2`, te dice `4`. Si se lo pides otra vez, no suma, simplemente te lee el `4` que guardó.
```javascript
const listaPesada = useMemo(() => filtrarGrande(datos), [datos]);
```
*   **Caso de Uso**: Cálculos matemáticos pesados, Filtrado/Ordenación de listas grandes, Evitar recrear objetos pesados que pasan como props a hijos memoizados.

### useCallback: "Guarda la Referencia de la Función"
En JS, las funciones se crean de nuevo en cada render. Esto hace que sus hijos piensen que la función es "nueva" y se vuelvan a pintar.
*   **Analogy**: Es como dar a alguien tu número de teléfono en una tarjeta. Si cada vez que le ves le das una tarjeta nueva con el mismo número, él pensará que algo cambió. `useCallback` hace que le des siempre la misma tarjeta física.
```javascript
const handleSave = useCallback(() => {
  guardar(id);
}, [id]); // Solo cambia si el ID cambia
```
*   **Caso de Uso**: Pasar funciones a hijos optimizados con `React.memo`, Evitar que un `useEffect` se dispare infinitamente si depende de una función.

---

## 4. Referencias y Contexto (useRef & useContext)

### useRef: La Caja Fuera del Ciclo
Permite guardar un valor que persiste, pero **NO provoca un nuevo render** cuando cambia.
*   **Analogy**: Es como un bolsillo secreto. Puedes meter y sacar cosas, pero el resto de la gente (el render) no se entera de que te estás moviendo.
*   **Uso común**: Acceder directamente al DOM (enfocar un input).
```javascript
const inputRef = useRef();
const focusInput = () => inputRef.current.focus();
```
*   **Caso de Uso**: Acceso a elementos del DOM (focus, scroll), Almacenar el ID de un `setInterval`, Guardar el valor "previo" de un prop o estado sin re-renderizar.

### useContext: El Teletransporte de Datos
Evita el "Prop Drilling" (pasar props por 5 niveles de padres a hijos).
*   **Analogy**: Es como una antena de radio. El componente padre emite (`Provider`) y cualquier hijo en cualquier profundidad puede sintonizarla (`useContext`).
*   **Caso de Uso**: Temas (Oscuro/Claro), Autenticación (Usuario logueado), Preferencias de idioma.

---

## 5. React 19: El Futuro (use, Optimistic, Actions)

React 19 introduce formas mucho más directas de manejar datos asíncronos.

### hook `use()`
Es el primer hook que se puede usar dentro de condicionales o bucles. Sirve para leer Promesas o Contextos.
```javascript
// Leer una promesa directamente en el render
const datos = use(promesaDeApi);
```
*   **Caso de Uso**: Cargar datos asíncronos sin necesidad de `useEffect` y `useState` manuales, Consumir contexto de forma condicional.

### `useOptimistic`
Permite mostrar el resultado de una acción antes de que el servidor responda.
*   **Caso de uso**: Cuando das "Like" a un post, el corazón se pone rojo al instante, aunque la petición a la base de datos tarde 1 segundo. Enviar un mensaje en un chat (aparece como enviado antes de confirmarse).

### `useActionState` (Antes useFormState)
Maneja el estado de un formulario de forma automática, incluyendo el estado de carga y los errores devueltos por la acción.
*   **Caso de Uso**: Formularios de registro o login con validación en servidor, Acciones que modifican datos y devuelven feedback de éxito/error.

---

## 6. React Router v6+

El estándar para manejar la navegación en Aplicaciones de una sola página (SPA).

### Conceptos Clave
*   **Routes/Route**: El mapa de tu aplicación.
*   **Link/NavLink**: Las puertas para moverse (sin recargar la página).
*   **Outlet**: El "hueco" donde se pintan los hijos de una ruta (Layouts).

### Hooks de Navegación
1.  `useNavigate`: Para moverte por código (ej: después de un login exitoso).
    ```javascript
    const navigate = useNavigate();
    navigate('/dashboard');
    ```
2.  `useParams`: Para leer variables de la URL.
    ```javascript
    // Ruta: /perfil/:id
    const { id } = useParams();
    ```
3.  `useSearchParams`: Para manejar filtros en la URL (`?color=rojo`).

---

## 7. Custom Hooks: Crea tu propia lógica

Un Custom Hook es simplemente una función que usa otros hooks de React. Sirven para extraer lógica repetitiva.
*   **Regla de oro**: Siempre deben empezar con la palabra `use` (ej: `useFetch`, `useAuth`).

```javascript
function useWindowSize() {
  const [size, setSize] = useState(window.innerWidth);
  useEffect(() => {
    const handleResize = () => setSize(window.innerWidth);
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  return size;
}
```
