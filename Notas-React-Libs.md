# Guía Librerías en React

Esta guía detalla el uso profesional de las dependencias más críticas en el ecosistema de React: Axios, TanStack Query, Zustand y Formik.

---

## 📑 Tabla de Contenidos
- [Guía Librerías en React](#guía-librerías-en-react)
  - [📑 Tabla de Contenidos](#-tabla-de-contenidos)
  - [1. Axios: El Cliente HTTP Profesional](#1-axios-el-cliente-http-profesional)
    - [Instancias Personalizadas (Instance)](#instancias-personalizadas-instance)
    - [Interceptores: El "Filtro" Global](#interceptores-el-filtro-global)
  - [2. TanStack Query: Gestión de Estado del Servidor](#2-tanstack-query-gestión-de-estado-del-servidor)
    - [El Ciclo de Vida del Dato](#el-ciclo-de-vida-del-dato)
    - [useQuery: Obtención de Datos](#usequery-obtención-de-datos)
    - [useMutation: Modificación de Datos](#usemutation-modificación-de-datos)
  - [3. Zustand: El Gestor de Estado Global Moderno](#3-zustand-el-gestor-de-estado-global-moderno)
    - [Creación del Store (Almacén)](#creación-del-store-almacén)
    - [Selectores y Re-renders](#selectores-y-re-renders)
  - [4. Formik: Maestría en Formularios y Validación](#4-formik-maestría-en-formularios-y-validación)
    - [hook `useFormik`](#hook-useformik)
    - [Componentes de Utilidad](#componentes-de-utilidad)

---

## 1. Axios: El Cliente HTTP Profesional

Axios es superior a `fetch` por su capacidad de configuración global, interceptores y manejo automático de JSON.

### Instancias Personalizadas (Instance)
En lugar de repetir la URL base en cada petición, creamos una instancia configurada.
```javascript
// src/api/axios.js
import axios from 'axios';

const api = axios.create({
    baseURL: 'https://api.tuproyecto.com/v1',
    timeout: 5000,
    headers: { 'Content-Type': 'application/json' }
});

export default api;
```

### Interceptores: El "Filtro" Global
Los interceptores permiten ejecutar código antes de que una petición se envíe o antes de que una respuesta llegue al componente.

*   **Petición (Request)**: Ideal para inyectar un token JWT automáticamente.
```javascript
api.interceptors.request.use(config => {
    const token = localStorage.getItem('token');
    if (token) {
        config.headers.Authorization = `Bearer ${token}`;
    }
    return config;
});
```

*   **Respuesta (Response)**: Ideal para manejar errores 401 (Expira sesión) o transformar datos.
```javascript
api.interceptors.response.use(
    response => response,
    error => {
        if (error.response.status === 401) {
            // Lógica para cerrar sesión o refrescar token
        }
        return Promise.reject(error);
    }
);
```

---

## 2. TanStack Query: Gestión de Estado del Servidor

Esta librería no es para "hacer peticiones", sino para **manejar la respuesta** (caché, estados de carga, reintentos).

### El Ciclo de Vida del Dato
*   **Fresh**: El dato está actualizado.
*   **Stale**: El dato está "viejo". React Query volverá a pedirlo en el próximo re-render o foco de ventana.
*   **Inactive**: El componente que lo usaba ya no está en pantalla.

### useQuery: Obtención de Datos
```javascript
const { data, isLoading, error, refetch } = useQuery({
    queryKey: ['productos'], // Identificador único para el caché
    queryFn: getProductos,    // Función que devuelve una promesa (ej: Axios)
    staleTime: 60000,         // El dato se considera "fresco" durante 1 min
});
```

### useMutation: Modificación de Datos
Ideal para POST, PUT, DELETE. Permite reaccionar al resultado.
```javascript
const mutation = useMutation({
    mutationFn: (nuevoProducto) => api.post('/productos', nuevoProducto),
    onSuccess: () => {
        // Invalida el caché para que se vuelva a pedir la lista actualizada
        queryClient.invalidateQueries({ queryKey: ['productos'] });
    },
    onError: (error) => {
        console.error("Hubo un error al guardar", error);
    }
});
```

---

## 3. Zustand: El Gestor de Estado Global Moderno

Zustand es una alternativa a Redux mucho más ligera y sin necesidad de *Providers* que envuelvan toda la app.

### Creación del Store (Almacén)
```javascript
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

export const useUserStore = create(
    persist(
        (set) => ({
            user: null,
            isLoggedIn: false,
            // Acciones para modificar el estado
            login: (userData) => set({ user: userData, isLoggedIn: true }),
            logout: () => set({ user: null, isLoggedIn: false }),
        }),
        { name: 'user-storage' } // Nombre para el LocalStorage automático
    )
);
```

### Selectores y Re-renders
Para evitar que un componente se re-renderice innecesariamente, pide solo la parte del estado que necesitas.
```javascript
// ✅ Bien: Solo se re-renderiza si cambia 'isLoggedIn'
const isLoggedIn = useUserStore((state) => state.isLoggedIn);

// ❌ Mal: Se re-renderiza con CUALQUIER cambio en el store
const state = useUserStore();
```

---

## 4. Formik: Maestría en Formularios y Validación

Formik facilita el manejo de valores, errores y el envío (submit) de formularios complejos.

### hook `useFormik`
Permite tener control total sobre el formulario sin usar componentes envolventes.
```javascript
const formik = useFormik({
    initialValues: { email: '', password: '' },
    validationSchema: Yup.object({
        email: Yup.string().email('Email inválido').required('Requerido'),
        password: Yup.string().min(6, 'Mínimo 6 caracteres').required('Requerido'),
    }),
    onSubmit: (values) => {
        enviarAlServidor(values);
    },
});
```

### Componentes de Utilidad
Si prefieres un estilo más declarativo, Formik ofrece componentes que automatizan el cableado:
*   `<Formik>`: El proveedor del contexto.
*   `<Field>`: Reemplaza al `<input>`. Se conecta automáticamente.
*   `<ErrorMessage>`: Muestra el error solo si el campo ha sido tocado (touched).

```javascript
<Formik initialValues={{...}} onSubmit={...}>
    <Form>
        <Field name="email" type="email" />
        <ErrorMessage name="email" component="div" />
        <button type="submit">Enviar</button>
    </Form>
</Formik>
```
