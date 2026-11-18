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
- Node
- Postgresql
- Express


Recursos que se van a crear:
- Repositorio github
- Cloudflare
- AWS services
- 