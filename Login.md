# 1. Login

## Descripción general
Pantalla de inicio de sesión de ElderCare. Permite autenticar al usuario con email y contraseña, guardar el token si se selecciona "Recordar sesión" y redirige al listado de residentes tras un login correcto.

## Ruta
- Ruta: `/login`
- Nombre de ruta: `login`
- Componente: `src/views/auth/LoginView.vue`
- Protección: sin autenticación requerida (ruta pública)

## Funcionalidades
- Formulario con correo electrónico y contraseña
- Mostrar/ocultar contraseña
- Opción "Recordar sesión"
- Redirección a `/residents` tras login exitoso
- Gestión de errores:
  - 401: "El correo o la contraseña no son correctos."
  - Otros errores: "No se ha podido iniciar sesión. Inténtalo de nuevo."
- Estado de envío (`submitting`) para deshabilitar el botón

## Servicios utilizados
- `loginUser(email, password)` desde `src/services/authService.js` - Llama a `POST /login` con autenticación HTTP Basic
- `saveToken(token, rememberMe)` desde `src/utils/authStorage.js` - Almacena el token (según "Recordar sesión")

## Flujo de navegación
1. Usuario accede a `/login` 
2. Completa formulario y pulsa "Iniciar sesión"
3. Si es correcto: guarda token y navega a `{ name: 'residents' }`
4. Si es incorrecto: muestra mensaje de error

## Detalles UI
- Fondo con patrón de puntos
- Logo de ElderCare
- Campos con iconos
- Botón "Iniciar sesión" (deshabilitado durante envío)
- Footer con copyright

