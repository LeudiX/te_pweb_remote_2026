# 💼 Tarea Extraclase de Técnicas de Programación Web

Facultad de Tecnologías Interactivas
Gestión de un Sistema de Entregas (Delivery Management System)
Duración: 15 semanas
Modalidad: Desarrollo por equipos – Proyecto Django funcional

## 🏢 Contexto General

El proyecto "DeliveryTrack" es un sistema de gestión de entregas a pequeña escala diseñado para conectar a `clientes/negocios` con repartidores independientes. El sistema debe permitir a los usuarios solicitar pedidos y a los repartidores aceptar y gestionar las entregas. Los objetivos principales son:

- Registrar y gestionar pedidos de entrega.
- Permitir a los repartidores aceptar y actualizar el estado de las entregas.
- Visualizar y gestionar el historial de pedidos y asignaciones.
- Facilitar el seguimiento y la comunicación entre clientes y repartidores (simulado con campos de estado y notas internas).

## El sistema debe manejar las siguientes categorías de pedidos

🍔 Comida y Restaurantes
🛒 Supermercado y Despensas
💊 Farmacia y Salud
📦 Paquetería y Documentos
🛍️ Retail y Electrónica

## 🔐 Seguridad y Roles

El sistema debe tener un mecanismo de autenticación con dos roles:

🛒 Usuario Cliente/Negocio (quien solicita el pedido)

- Crea y gestiona sus pedidos de entrega.
- Visualiza el estado y seguimiento de sus entregas.
- Puede dejar notas o calificar la entrega una vez finalizada (simulado con un campo de reseña).

🚚 Usuario Repartidor (quien realiza la entrega)

- Visualiza y busca los pedidos disponibles para aceptar.
- Acepta pedidos y actualiza su estado en tiempo real.
- Visualiza su historial de entregas y métricas básicas.

Reglas del negocio:

- Una asignación de entrega debe estar asociada a un repartidor y a un pedido.
- Un cliente/negocio solo puede ver los detalles y estados de sus propios pedidos.
- El sistema debe evitar que un repartidor acepte el mismo pedido más de una vez.

## 🛠️ Requisitos Funcionales

a) 📦 Gestión de Pedidos y Entregas

- `Registrar pedido:` nombre de artículo, descripción de artículos, categoría, cliente/negocio, dirección de recogida, dirección de entrega, fecha de solicitud, hora estimada de entrega/calculo automático aproximado basado en distancia (depende del medio de transporte).
- `Administrar entregas:` repartidor, pedido, fecha de asignación, estado (pendiente, en preparación, en camino, entregado, cancelado).
- Notificar al cliente sobre el estado de su entrega (ej. cambios de estado visibles o notificaciones internas).

Reglas del negocio:

- Al aceptar un pedido, el sistema debe registrar el repartidor, el pedido y la fecha/hora de asignación.
- El repartidor puede cambiar el estado de la entrega a `en camino`, `entregado` o `cancelado`.
- Los repartidores solo pueden aceptar pedidos que estén en estado `pendiente`.

b) 📊 Consultas Funcionales

- Mostrar la cantidad de pedidos activos por categoría.
- Listar los 5 pedidos más recientes solicitados.
- Calcular la cantidad de entregas completadas por un repartidor específico.
- Listar todos los pedidos de un cliente, ordenados por fecha de solicitud.
- Obtener los pedidos con hora de entrega estimada en las próximas 2 horas.

💻 Componentes de Interfaz (Requeridos)

- Navbar Bootstrap con enlaces a cada sección (Inicio, Pedidos Disponibles, Mis Entregas, Nuevo Pedido, Perfil).
- Login y Logout con formularios estilizados.
- Uso de tarjetas (card components) de Bootstrap para mostrar los pedidos.
- Tablas Bootstrap para listar entregas y su estado actual.
- Formularios responsivos con Bootstrap 5.

⚙️ Tecnologías a Usar

- Frontend: HTML5, CSS3, Bootstrap 5, JS Vanilla
- Backend: Django, Django Forms, Django ORM, Vistas FBV o CBV
- Base de datos: SQLite o Postgres SQL

📁 Entregable Esperado

- Proyecto Django funcional con base de datos inicial.
- CRUD funcionales de pedidos y asignaciones de entrega.
- Interfaz limpia y navegable.
- Validaciones requeridas.
- Empleo de formularios en Django.
- Mensajes de acción (e.g., "Pedido creado con éxito").
- Funciones de consulta implementadas en views.

💡 Recomendaciones

- Prioriza la funcionalidad sobre el diseño.
- Usa relaciones entre modelos (`ForeignKey`, `ManyToMany` si es necesario).
- Apóyate en la documentación oficial (`https://devdocs.io/django~6.0/`) y tus apuntes de laboratorio.
¡Mucho éxito! 🚚📦