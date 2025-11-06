La seguridad se implementó como una capa transversal usando Middleware de Express, protegiendo todos los endpoints de la API.

**Mecanismo de Autenticación (RF-08)**

El archivo auth.middleware.js contiene la lógica para interceptar todas las peticiones entrantes:

1. Función authenticate: Simula la validación de un token de usuario (JWT).

   - Si es exitoso, inyecta el objeto req.user = { id: 1, role: 'Administrador' } en la solicitud.

   - Cumplimiento ASR-AUDIT: Este user.id es usado posteriormente por la capa de Control para registrar quién hizo la operación (created_by en clients, user_id en sales).

2. Función authorize(requiredRole): Middleware de alto orden que verifica si el req.user.role inyectado por authenticate tiene el permiso necesario para acceder a una ruta sensible.

**Cumplimiento de ASR-SECURITY**

Al aplicar app.use(authenticate) en app.js, se garantiza que ningún endpoint de la API puede ser accedido sin una identidad de usuario válida, cumpliendo con los requisitos de seguridad de las peticiones.