Admin Dashboard

## Descripción general
Layout principal de administración (`AdminLayout`). Proporciona la estructura común con cabecera, menú de navegación lateral/móvil y área de contenido donde se renderizan las vistas hijas.

## Ruta / Layout
- Layout: `src/layouts/AdminLayout.vue`
- Se aplica a todas las rutas hijas bajo `/` (excepto `/login`)
- Renderiza: `<RouterView />` en el área principal

## Elementos del layout

### Cabecera
- Logo "ElderCare" que enlaza a ruta `residents`
- Menú hamburguesa (visible en móvil)
- Información de usuario: "Carlos" / "Director" con avatar "C"
- Botón de cierre de sesión

### Navegación lateral (desktop)
- Residentes (ruta: `residents`)
- Habitaciones (ruta: `rooms`)

### Navegación móvil
- Menú desplegable lateral
- Barra de navegación inferior fija

## Funcionalidades
- Navegación entre secciones
- Cierre de sesión: limpia token con `clearToken()` y redirige a `login`
- Adaptación responsive (desktop/tablet/móvil)

## Navegación
Items definidos en `navItems`:
```js
[
  { name: "residents", label: "Residentes", icon: "..." },
  { name: "rooms", label: "Habitaciones", icon: "..." },
]
```

## Servicios utilizados
- `clearToken()` desde `src/utils/authStorage.js`


