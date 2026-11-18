# EventHub — Sistema de Reservaciones

**Materia:** Infraestructura para el Desarrollo Continuo  
**Institución:** ITESO, Universidad Jesuita de Guadalajara  
**Integrantes:** Miguel Angel Franco Diaz, Diego Rosales, Renata Caballero Velazquez  
**Profesor:** Luis Eduardo Estrada Rodriguez  

---

## 1. Descripción del Proyecto

**EventHub** es una plataforma web de gestión y reservación de eventos diseñada bajo una arquitectura moderna basada en contenedores, integración continua y despliegue continuo (CI/CD). El sistema contempla dos roles principales con permisos diferenciados:

* **Cliente (`CLIENT`):** Puede explorar el catálogo de eventos disponibles, consultar la disponibilidad de lugares en tiempo real, realizar nuevas reservaciones recibiendo un código único de confirmación y cancelar sus reservaciones vigentes obteniendo un código de cancelación.
* **Administrador (`ADMIN`):** Cuenta con privilegios para crear, modificar y eliminar eventos, así como auditar el listado global de reservaciones realizadas por todos los clientes.

### Flujos Principales del Sistema

1. **Flujo de Reservación (Cliente):**
   `Usuario` ➔ `Consultar eventos` ➔ `Seleccionar evento` ➔ `Indicar cantidad de lugares` ➔ `Confirmar reservación` ➔ `Recibir código de confirmación`
2. **Flujo de Cancelación (Cliente):**
   `Usuario` ➔ `Consultar mis reservaciones` ➔ `Seleccionar reservación` ➔ `Cancelar reservación` ➔ `Liberar lugares y recibir código de cancelación`
3. **Flujo de Gestión (Administrador):**
   `Administrador` ➔ `Crear / Modificar / Eliminar evento` y `Consultar reservaciones de usuarios`

---

## 2. Componentes y Diagrama de Clases

El modelo de dominio del sistema se estructura en cuatro entidades/componentes principales (`User`, `Client`, `Administrator`, `Event` y `Reservation`) con sus respectivos atributos y métodos:
<img width="845" height="596" alt="Diagrama infra proyecto" src="https://github.com/user-attachments/assets/55ebeb02-d44c-4dfe-88cc-e3810f4cfa43" />


User (Clase Base): Gestiona el ciclo de vida de la cuenta (register(), login(), updateProfile()).

Client (Hereda de User): Ejecuta las operaciones de consulta (viewEvents(), viewMyReservations()) y transacciones de lugares (makeReservation(), cancelReservation()).

Administrator (Hereda de User): Controla el catálogo (createEvent(), updateEvent(), deleteEvent()) y la auditoría global (viewAllReservations()).

Event: Administra la información del evento y el cálculo dinámico de disponibilidad (getAvailability()).

Reservation: Gestiona el estado (CONFIRMED / CANCELLED), valida la disponibilidad y genera los folios (confirmationCode / cancellationCode).

Stack tecnologico

| Interfaz |
React 19, TypeScript 5.9, HTML y CSS: Presenta el catálogo de eventos, los formularios de registro e inicio de sesión y la sección **Mis reservaciones**. Los componentes muestran estados de carga, errores y disponibilidad.

| Desarrollo y compilación |
Vite 7 y npm: Vite sirve el frontend durante el desarrollo y genera los archivos estáticos para producción. En local, reenvía las solicitudes `/api` al backend. npm instala las dependencias y ejecuta los comandos de desarrollo y compilación.

| API |
Node.js 24, Express 5 y TypeScript 5.9: Recibe solicitudes HTTP y responde en JSON. Expone rutas para consultar eventos, registrar usuarios, iniciar y cerrar sesión, listar reservaciones propias, reservar y cancelar.

| Persistencia |
PostgreSQL 17, SQL: Guarda eventos, usuarios, sesiones y reservaciones. `pg` administra las conexiones desde Node.js y ejecuta consultas parametrizadas. Los scripts SQL crean el esquema y cargan eventos de demostración.

| Autenticación |
`node:crypto`, `scrypt` y sesiones en PostgreSQL: Las contraseñas se guardan como hashes con *salt*. Después del inicio de sesión, la API emite un token de sesión de ocho horas y guarda su hash en PostgreSQL. La API verifica la sesión y la identidad del cliente antes de consultar o modificar sus reservaciones. Actualmente, recargar la página requiere volver a iniciar sesión.

| Control de cupo |
Operaciones atómicas y restricciones de PostgreSQL: Al reservar, la base comprueba la disponibilidad y descuenta los lugares en la misma operación que crea la reservación. Al cancelar, registra el código, devuelve los lugares y conserva el historial. Un índice único parcial limita a una reservación activa por cliente y evento.

| Entorno local y versiones |
Docker, Git y GitHub: Docker ejecuta PostgreSQL en desarrollo. Git y GitHub gestionan el repositorio. La revisión encontró el código nuevo en el directorio de trabajo local, pendiente de integrarse mediante un PR. 

Recursos que se van a crear:
- 1 instancia EC2 con Linux: Es el servidor donde se ejecuta EventHub. Docker Compose levanta los tres contenedores.

- 1 volumen EBS de la instancia: Es el disco de EC2. Ahí se guardan los datos de PostgreSQL mediante un volumen persistente de Docker, para que se conserven cuando actualicen o vuelvan a crear el contenedor. El disco que viene con la instancia basta para la demo.

- 1 grupo de seguridad: Controla el acceso de red a EC2. Con Cloudflare Tunnel, la aplicación se publica mediante una conexión saliente. Los puertos de Express y PostgreSQL quedan internos. Si usan SSH para administrar la instancia, limítenlo a la IP del encargado.

<img width="960" height="2678" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/7b00f4e1-1de5-4554-bc34-ba39ecafc13a" />
