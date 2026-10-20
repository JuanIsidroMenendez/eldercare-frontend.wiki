## Descripción general
Gestión de residentes. Permite listar, buscar, filtrar por grado de dependencia, crear nuevos residentes, ver detalles y editar.

## Rutas
| Ruta | Nombre | Componente | Descripción |
|---|---|---|---|
| `/residents` | `residents` | `src/views/residents/ResidentsView.vue` | Listado de residentes |
| `/residents/new` | `resident-new` | `src/views/residents/ResidentFormView.vue` | Crear nuevo residente |
| `/residents/:id` | `resident-detail` | `src/views/residents/ResidentDetailView.vue` | Detalle del residente |
| `/residents/:id/edit` | `resident-edit` | `src/views/residents/ResidentFormView.vue` | Editar residente |

Todas requieren autenticación (`meta.requiresAuth: true`).

## Vista de listado (`ResidentsView.vue`)

### Funcionalidades
- Listado en grid (2 columnas en tablet, 3 en desktop)
- Búsqueda por nombre/apellido
- Filtro por grado de dependencia: Todos, Grado I, Grado II, Grado III, Sin grado
- Botón "+ Nuevo residente" que navega a `resident-new`
- Click en tarjeta navega a detalle del residente

### Estados
- Cargando
- Error al cargar
- Sin resultados tras filtrar

### Servicios utilizados
- `getResidents()` desde `src/services/residentService.js`

## Vista de detalle (`ResidentDetailView.vue`)
Permite ver información completa del residente, gestionar asignación a habitación, eliminar residente, acceder a informes y editar.

### Funcionalidades destacadas
- Visualización de datos personales, contacto, familiar de contacto, grado de dependencia, observaciones
- Gestión de habitación: asignar/desasignar residente a habitación
- Acceso a informes del residente
- Editar residente
- Eliminar residente (con confirmación)

### Servicios utilizados
- `getResident(id)`, `deleteResident(id)` desde `src/services/residentService.js`
- `getRooms()`, `assignResident(roomId, residentId)`, `removeResident(roomId, residentId)` desde `src/services/roomService.js`
- `getResidentReports(residentId)` desde `src/services/reportService.js`

## Componente
- `src/components/ResidentCard.vue` - Tarjeta para mostrar resumen del residente en el listado

## API endpoints relacionados
- `GET /residents` - Listar todos
- `GET /residents/:id` - Obtener uno
- `POST /residents` - Crear
- `PUT /residents/:id` - Actualizar
- `DELETE /residents/:id` - Eliminar
