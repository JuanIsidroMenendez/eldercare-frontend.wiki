## Descripción general
Gestión de habitaciones. Permite visualizar las habitaciones del centro con su información y ocupación.

## Ruta
- Ruta: `/rooms`
- Nombre de ruta: `rooms`
- Componente: `src/views/rooms/RoomsView.vue`
- Protección: requiere autenticación (`meta.requiresAuth: true`)
- Accesible desde: menú lateral y navegación móvil en AdminLayout

## Vista de listado (`RoomsView.vue`)

### Funcionalidades
- Listado de habitaciones en grid (2 columnas en tablet, 3 en desktop)
- Muestra tarjetas de habitación con información relevante
- Estados de carga y error

### Estados
- Cargando habitaciones
- Error al cargar
- Sin habitaciones registradas

### Servicios utilizados
- `getRooms()` desde `src/services/roomService.js`

## Componente
- `src/components/RoomCard.vue` - Tarjeta para mostrar información de cada habitación

## Gestión de asignación (desde ResidentDetail)
Las habitaciones se gestionan también desde el detalle del residente:
- `assignResident(roomId, residentId)` - Asigna un residente a una habitación
- `removeResident(roomId, residentId)` - Desasigna un residente de una habitación
- `getRoom(id)` - Obtiene información de una habitación específica

## API endpoints relacionados
- `GET /rooms` - Listar todas las habitaciones
- `GET /rooms/:id` - Obtener habitación específica
- `POST /rooms/:roomId/residents/:residentId` - Asignar residente
- `DELETE /rooms/:roomId/residents/:residentId` - Desasignar residente
