# Proyectos Propuestos — Evaluación Complementaria

## Administración de Servicios Web

**Modalidad:** Práctica individual en Máquina Virtual Ubuntu  
**Stack tecnológico:** Node.js + Express + PostgreSQL + NGINX

---

## Requisitos Técnicos Comunes (Aplicables a Todos los Proyectos)

| Componente | Requisito |
|------------|----------|
| **Backend** | Node.js con ES Modules (`"type": "module"` en `package.json`) |
| **Framework** | Express.js |
| **Driver de BD** | `pg` (node-postgres) |
| **Base de datos** | PostgreSQL con al menos 3 tablas relacionadas |
| **Proxy inverso** | NGINX con HTTPS (certificados OpenSSL autofirmados) |
| **Puerto de API** | Puerto 3000 (o cualquier puerto disponible) |
| **Dominio local** | `proyecto.local` (configurable) |

### Requisitos de Instalación desde Repositorios Oficiales

> **Importante:** Todos los servicios deben instalarse desde sus repositorios oficiales para garantizar las versiones más recientes.

#### NGINX
- Instalar desde el repositorio oficial **nginx.org**
- Referencia: `nginx/simulador.html`
- Verificación: `nginx -v` ≥ 1.30.x

#### PostgreSQL
- Instalar desde el repositorio oficial **PGDG** (PostgreSQL Global Development Group)
- Referencia: `postgres/postgresql.html`
- Verificación: `psql --version` ≥ 18

### Requisitos de Acceso a la Base de Datos

- **PostgreSQL debe estar configurado paraacceptar conexiones solo desde localhost** (`127.0.0.1:5432`)
- **No exponer el puerto 5432 a redes externas** por seguridad
- Los estudiantes acceden a la base de datos desde el **equipo host (Windows)** mediante **SSH** al servidor Ubuntu
- La máquina virtual debe estar configurada en VirtualBox con modo **"Adaptador Puente" (Bridge Adapter)** para obtener una IP en la red local
- Desde la terminal SSH, ejecutar `psql` para interactuar con la base de datos

### Flujo de Trabajo

```
[Windows Host] --SSH--> [Ubuntu VM (VirtualBox - Bridge Adapter)]
                        |
                        +-- psql (conexión local a PostgreSQL)
                        |
                        +-- API Node.js (puerto 3000)
                        |
                        +-- NGINX (puertos 80/443)
```

### Esquema de Arquitectura

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              EQUIPO HOST (Windows)                            │
│  ┌──────────────────────────────────────────────────────────────────────┐   │
│  │                   Terminal SSH (Putty / PowerShell)                    │   │
│  │                                                              │   │
│  │    $ ssh estudiante@192.168.1.xxx                               │   │
│  │    $ psql -h localhost -U nombre -d nombre_proyecto_db           │   │
│  │                                                              │   │
│  │    $ curl http://localhost:3000/api/...                         │   │
│  │    $ curl -k https://proyecto.local/api/...                   │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     │ SSH / HTTP / HTTPS
                                     │ (Red Local - Bridge Adapter)
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      MÁQUINA VIRTUAL UBUNTU                               │
│  ┌─────────────────────────────────────────────────────────────┐           │
│  │                      NGINX (Proxy Inverso)                  │           │
│  │  ┌──────────────────┐    ┌──────────────────┐          │           │
│  │  │  Puerto 80      │    │  Puerto 443     │          │           │
│  │  │  (HTTP)        │    │  (HTTPS/SSL)   │          │           │
│  │  │  Redirect 301  │───▶│  Proxy to      │          │           │
│  │  │  → 443       │    │  :3000        │          │           │
│  │  └──────────────────┘    └──────────────────┘          │           │
│  │         config: /etc/nginx/conf.d/proyecto.conf         │           │
│  │         ssl certs: /etc/nginx/ssl/                     │           │
│  └─────────────────────────────────────────────────────────────┘           │
│                                     │                                   │
│                                     ▼                                   │
│  ┌─────────────────────────────────────────────────────────────┐           │
│  │              API Node.js (Express + ES Modules)             │           │
│  │  Puerto: 3000 (o configurable)                            │           │
│  │                                                          │           │
│  │  Endpoints REST:                                          │           │
│  │  - GET    /recurso                                       │           │
│  │  - POST   /recurso                                       │           │
│  │  - PUT    /recurso/:id                                   │           │
│  │  - DELETE /recurso/:id                                     │           │
│  │                                                          │           │
│  │  Conexión: pg (node-postgres) → localhost:5432            │           │
│  └─────────────────────────────────────────────────────────────┘           │
│                                     │                                   │
│                                     ▼ (localhost:5432)                    │
│  ┌─────────────────────────────────────────────────────────────┐           │
│  │              PostgreSQL (Base de Datos)                        │           │
│  │  Puerto: 5432 (solo localhost / 127.0.0.1)            │           │
│  │                                                          │           │
│  │  Base de datos: nombre_proyecto_db                        │           │
│  │  Usuario: nombre_estudiante                            │           │
│  │                                                          │           │
│  │  Tablas:                                               │           │
│  │  - usuarios    (datos de usuarios)                    │           │
│  │  - productos   (información del proyecto)            │           │
│  │  - registros   (operaciones/transacciones)            │           │
│  └─────────────────────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Componentes y Puertos

| Componente | Puerto | Protocolo | Acceso |
|------------|--------|-----------|--------|
| **NGINX** | 80 | HTTP | Red local (Bridge) |
| **NGINX** | 443 | HTTPS | Red local (Bridge) |
| **Node.js API** | 3000 | HTTP | localhost → NGINX |
| **PostgreSQL** | 5432 | TCP | solo localhost |

### Comandos de Verificación

```bash
# En la máquina virtual Ubuntu (vía SSH desde Windows)

# 1. Ver servicios activos
sudo systemctl status nginx
sudo systemctl status postgresql

# 2. Ver puertos escuchando
sudo ss -tulpn | grep -E '(80|443|3000|5432)'

# 3. Verificar NGINX
nginx -v
sudo nginx -t

# 4. Verificar PostgreSQL
psql --version
sudo ss -tulpn | grep 5432

# 5. Probar API localmente
curl http://localhost:3000/

# 6. Probar con HTTPS (certificado autofirmado)
curl -k https://proyecto.local/
```

---

## Base de Datos Común

Cada proyecto debe utilizar un usuario PostgreSQL personalizado (nombre del estudiante) y una base de datos propia con el formato `{nombre_proyecto}_db`.

### Estructura de Conexión Requerida

```javascript
// config/database.js
import pg from 'pg';
const { Pool } = pg;

const pool = new Pool({
  host: 'localhost',
  port: 5432,
  database: 'nombre_proyecto_db',
  user: 'nombre_estudiante',
  password: 'nombre.123',
});

export default pool;
```

---

## Estructura del Informe Entregable

Cada estudiante debe entregar un informe técnico que contemple las siguientes secciones:

### 1. Arquitectura del Sistema
- Diagrama de arquitectura (cliente → NGINX → API Node.js → PostgreSQL)
- Descripción de componentes y flujo de datos
- Tecnologías utilizadas con versiones

### 2. Implementación
- Scripts de creación de base de datos
- Estructura de tablas y relaciones (diagrama ER)
- Código fuente de la API REST
- Endpoints implementados con ejemplos de petición/respuesta

### 3. Seguridad
- Configuración de NGINX (proxy inverso, server blocks)
- Certificados SSL (generación con OpenSSL)
- Medidas de seguridad implementadas

### 4. Pruebas y Verificación
- Pruebas de conexión a la base de datos
- Pruebas de endpoints API
- Verificación de HTTPS

### 5. Conclusiones y Lecciones Aprendidas
- Problemas encontrados y soluciones
- Mejoras propuestas

## Criterios de Evaluación del Informe

| N° | Criterio | Puntaje |
|----|----------|---------|
| 1 | Arquitectura del sistema bien explicada | 15 pts |
| 2 | Implementación de base de datos | 15 pts |
| 3 | API REST funcional | 20 pts |
| 4 | NGINX configurado correctamente | 15 pts |
| 5 | HTTPS implementado | 10 pts |
| 6 | Claridad y presentación del informe | 15 pts |
| **Total** | | **90 pts** |

**Nota:** Los 10 puntos restantes corresponden a la presentación y defensa oral del proyecto.

---

# Proyectos

---

## Proyecto 1 — Sistema de Gestión de Tareas (Task Manager)

### Descripción

Aplicación para gestionar tareas personales o de equipo con funcionalidades de creación, asignación de prioridades, estados y fechas de vencimiento. Los usuarios pueden crear listas de tareas y marcar el progreso.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `usuarios` | id (PK), nombre, email (único), password, fecha_registro |
| `tareas` | id (PK), usuario_id (FK), titulo, descripcion, prioridad (baja/media/alta), estado (pendiente/en_progreso/completada), fecha_vencimiento, fecha_creacion |
| `categorias` | id (PK), nombre, color, usuario_id (FK) |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/usuarios` | Listar todos los usuarios |
| POST | `/usuarios` | Crear nuevo usuario |
| GET | `/tareas` | Listar todas las tareas del usuario |
| POST | `/tareas` | Crear nueva tarea |
| PUT | `/tareas/:id` | Actualizar tarea |
| DELETE | `/tareas/:id` | Eliminar tarea |
| GET | `/tareas/:usuario_id` | Listar tareas por usuario |
| GET | `/categorias` | Listar categorías |

---

## Proyecto 2 — Tienda Virtual (E-Commerce)

### Descripción

Plataforma de comercio electrónico con catálogo de productos, carrito de compras, gestión de pedidos y control de inventario.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `usuarios` | id (PK), nombre, email (único), password, direccion, telefono |
| `productos` | id (PK), nombre, descripcion, precio, stock, categoria_id (FK), imagen_url |
| `categorias` | id (PK), nombre, descripcion |
| `pedidos` | id (PK), usuario_id (FK), total, estado (pendiente/enviado/entregado), fecha_pedido |
| `detalles_pedido` | id (PK), pedido_id (FK), producto_id (FK), cantidad, precio_unitario |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/productos` | Listar productos disponibles |
| GET | `/productos/:id` | Ver detalle de producto |
| POST | `/productos` | Agregar producto (admin) |
| PUT | `/productos/:id` | Actualizar stock |
| GET | `/categorias` | Listar categorías |
| POST | `/pedidos` | Crear nuevo pedido |
| GET | `/pedidos/:usuario_id` | Ver pedidos del usuario |
| GET | `/pedidos/:id/detalles` | Ver detalles del pedido |

---

## Proyecto 3 — Sistema de Blog con Comentarios

### Descripción

Plataforma de blogging donde los usuarios pueden publicar artículos, categorizeizarlos y permitir comentarios de otros usuarios.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `usuarios` | id (PK), nombre, email (único), password, biografia, avatar_url |
| `articulos` | id (PK), usuario_id (FK), titulo, contenido, categoria_id (FK), etiquetas, fecha_publicacion, visitas |
| `categorias` | id (PK), nombre, descripcion |
| `comentarios` | id (PK), articulo_id (FK), usuario_id (FK), contenido, fecha_comentario, padre_id (FK, nullable) |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/articulos` | Listar artículos recientes |
| GET | `/articulos/:id` | Ver artículo completo |
| POST | `/articulos` | Publicar artículo |
| PUT | `/articulos/:id` | Editar artículo |
| DELETE | `/articulos/:id` | Eliminar artículo |
| GET | `/articulos/categoria/:categoria` | Artículos por categoría |
| POST | `/comentarios` | Agregar comentario |
| GET | `/comentarios/:articulo_id` | Comentarios de artículo |

---

## Proyecto 4 — Gestión de Biblioteca

### Descripción

Sistema para gestionar préstamos de libros, reservas, inventario bibliotecario y control de usuarios.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `usuarios` | id (PK), nombre, email (único), password, telefono, membresia_activa |
| `libros` | id (PK), titulo, isbn (único), autor, editorial, anio_publicacion, stock, disponible |
| `autores` | id (PK), nombre, nacionalidad, biografia |
| `prestamos` | id (PK), libro_id (FK), usuario_id (FK), fecha_prestamo, fecha_devolucion, fecha_devuelta, estado (activo/devuelto/atrasado) |
| `reservas` | id (PK), libro_id (FK), usuario_id (FK), fecha_reserva, fecha_vencimiento, estado (activa/cumplida/cancelada) |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/libros` | Listar libros disponibles |
| GET | `/libros/:id` | Ver detalle del libro |
| POST | `/libros` | Agregar libro |
| POST | `/prestamos` | Registrar préstamo |
| GET | `/prestamos/:usuario_id` | Historial de préstamos |
| POST | `/reservas` | Crear reserva |
| GET | `/reservas/:usuario_id` | Ver reservas activas |
| PUT | `/prestamos/:id/devolver` | Registrar devolución |

---

## Proyecto 5 — Sistema de Reservas de Hoteles

### Descripción

Plataforma para gestionar reservas de habitaciones de hotel, check-in/check-out y facturación.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `huespedes` | id (PK), nombre, email, telefono, documento, tipo_documento |
| `habitaciones` | id (PK), numero, tipo (individual/doble/suite), precio_noche, capacidad, piso, estado (disponible/ocupada/mantenimiento) |
| `reservas` | id (PK), huesped_id (FK), habitacion_id (FK), fecha_entrada, fecha_salida, precio_total, estado (confirmada/pendiente/cancelada), fecha_reserva |
| `facturas` | id (PK), reserva_id (FK), monto,iva,total, fecha_emision, estado (pagada/pendiente) |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/habitaciones` | Listar habitaciones disponibles |
| GET | `/habitaciones/disponibles?fecha_inicio=...&fecha_fin=...` | Habitaciones libres en rango de fechas |
| POST | `/reservas` | Crear reserva |
| GET | `/reservas/:id` | Ver detalles de reserva |
| PUT | `/reservas/:id/cancelar` | Cancelar reserva |
| POST | `/facturas` | Generar factura |
| GET | `/facturas/:reserva_id` | Ver factura de reserva |

---

## Proyecto 6 — Gestión de Empleados (HR)

### Descripción

Sistema de recursos humanos para gestionar empleados, departamentos, puestos, nóminas y reportes laborales.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `empleados` | id (PK), nombre, email (único), cedula, telefono, direccion, fecha_contratacion, departamento_id (FK), puesto_id (FK), estado (activo/inactivo) |
| `departamentos` | id (PK), nombre, descripcion, presupuesto |
| `puestos` | id (PK), nombre, salario_min, salario_max, departamento_id (FK), descripcion |
| `nomina` | id (PK), empleado_id (FK), mes, ano, dias_trabajados, bono, deducciones, salario_neto, fecha_pago |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/empleados` | Listar empleados activos |
| POST | `/empleados` | Agregar empleado |
| GET | `/empleados/:id` | Ver detalles del empleado |
| PUT | `/empleados/:id` | Actualizar información |
| GET | `/departamentos` | Listar departamentos |
| POST | `/departamentos` | Crear departamento |
| GET | `/puestos` | Listar puestos |
| GET | `/nomina/:empleado_id` | Ver nómina del empleado |
| GET | `/nomina/mes/:mes/:ano` | Nómina del mes |

---

## Proyecto 7 — Sistema de Inventario

### Descripción

Control de inventario de productos con categorías, alertas de stock mínimo, movimientos y generación de reportes.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `productos` | id (PK), nombre, sku (único), descripcion, categoria_id (FK), stock_actual, stock_minimo, precio_unitario, ubicacion |
| `categorias` | id (PK), nombre, descripcion |
| `movimientos` | id (PK), producto_id (FK), tipo (entrada/salida), cantidad, motivo, fecha_movimiento, usuario_id (FK) |
| `usuarios` | id (PK), nombre, email, password, rol |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/productos` | Listar productos |
| GET | `/productos/:id` | Ver producto |
| POST | `/productos` | Agregar producto |
| PUT | `/productos/:id` | Actualizar producto |
| GET | `/productos/stock-bajo` | Productos con stock bajo mínimo |
| POST | `/movimientos` | Registrar movimiento (entrada/salida) |
| GET | `/movimientos/:producto_id` | Historial de movimientos |
| GET | `/categorias` | Listar categorías |

---

## Proyecto 8 — Pedidos de Restaurante

### Descripción

Sistema de pedidos para restaurantes con menú digital, gestión de mesas, estado de pedidos en cocina y facturación.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `mesas` | id (PK), numero, capacidad, estado (disponible/ocupada) |
| `menu` | id (PK), nombre, descripcion, precio, categoria (entrante/plato/postre/bebida), disponible |
| `pedidos` | id (PK), mesa_id (FK), estado (pendiente/en_preparacion/listo/entregado), total, fecha_pedido |
| `detalles_pedido` | id (PK), pedido_id (FK), menu_id (FK), cantidad, precio_unitario, notas |
| `cuentas` | id (PK), pedido_id (FK), monto, propina, total, fecha_pago, metodo_pago (efectivo/tarjeta) |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/menu` | Ver menú completo |
| GET | `/menu/:categoria` | Menú por categoría |
| POST | `/pedidos` | Crear pedido |
| GET | `/pedidos/:mesa_id` | Pedidos de mesa |
| PUT | `/pedidos/:id/estado` | Actualizar estado del pedido |
| PUT | `/pedidos/:id/cerrar` | Cerrar cuenta |
| GET | `/mesas` | Estado de mesas |
| POST | `/mesas/:id/ocupar` | Ocupar mesa |

---

## Proyecto 9 — Sistema de Citas Médicas

### Descripción

Plataforma de gestión de citas médicas con doctores, especialidades, pacientes y historial médico.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `pacientes` | id (PK), nombre, email, telefono, fecha_nacimiento, sangre, alergias, estado |
| `doctores` | id (PK), nombre, especialidad_id (FK), telefono, email, horario_atencion |
| `especialidades` | id (PK), nombre, descripcion |
| `citas` | id (PK), paciente_id (FK), doctor_id (FK), fecha_cita, hora, motivo, estado (pendiente/confirmada/cancelada/atendida), notes |
| `historial` | id (PK), paciente_id (FK), doctor_id (FK), diagnostico, tratamiento, fecha_atencion |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/doctores` | Listar doctores |
| GET | `/doctores/:especialidad` | Doctores por especialidad |
| POST | `/citas` | Agendar cita |
| GET | `/citas/:paciente_id` | Citas del paciente |
| GET | `/citas/:doctor_id` | Citas del doctor |
| PUT | `/citas/:id/cancelar` | Cancelar cita |
| PUT | `/citas/:id/atender` | Atender cita |
| POST | `/historial` | Agregar al historial |

---

## Proyecto 10 — Plataforma de Cursos Online

### Descripción

Sistema de gestión de cursos online con inscripciones, lecciones, progreso de estudiantes y evaluaciones.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `estudiantes` | id (PK), nombre, email, password, fecha_registro |
| `cursos` | id (PK), titulo, descripcion, instructor, duracion_horas, nivel (basico/intermedio/avanzado), precio, publicado |
| `lecciones` | id (PK), curso_id (FK), titulo, contenido, orden, video_url |
| `inscripciones` | id (PK), estudiante_id (FK), curso_id (FK), fecha_inscripcion, progreso, completado |
| `evaluaciones` | id (PK), curso_id (FK), titulo, preguntas_json, puntaje_maximo |
| `intentos` | id (PK), evaluacion_id (FK), estudiante_id (FK), respuestas_json, puntaje, fecha_intento |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/cursos` | Listar cursos disponibles |
| GET | `/cursos/:id` | Ver detalles del curso |
| GET | `/cursos/:id/lecciones` | Lecciones del curso |
| POST | `/inscripciones` | Inscribir estudiante |
| GET | `/inscripciones/:estudiante_id` | Cursos del estudiante |
| PUT | `/inscripciones/:id/progreso` | Actualizar progreso |
| POST | `/evaluaciones` | Presentar evaluación |
| GET | `/intentos/:estudiante_id/evaluacion/:evaluacion_id` | Ver intentos |

---

## Proyecto 11 — Gestión de Eventos

### Descripción

Plataforma para crear eventos, gestionar inscripciones, vender entradas y controlar asistencia.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `usuarios` | id (PK), nombre, email, password |
| `eventos` | id (PK), titulo, descripcion, fecha_evento, hora, lugar, capacidad, precio_entrada, estado (activo/cancelado/finalizado) |
| `entradas` | id (PK), evento_id (FK), usuario_id (FK), codigo_entrada, precio_pagado, fecha_compra, estado (valida/usada/cancelada) |
| `asistencia` | id (PK), entrada_id (FK), hora_entrada, verificada |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/eventos` | Listar eventos activos |
| GET | `/eventos/:id` | Ver detalles del evento |
| POST | `/eventos` | Crear evento |
| POST | `/entradas` | Comprar entrada |
| GET | `/entradas/:usuario_id` | Entradas compradas |
| POST | `/asistencia/registrar` | Registrar asistencia |
| GET | `/asistencia/:evento_id` | Lista de asistencia |
| GET | `/eventos/:id/disponibles` | Entradas disponibles |

---

## Proyecto 12 — Sistema de Encuestas

### Descripción

Plataforma para crear encuestas, definir preguntas, recoger respuestas anónimas y generar reportes estadísticos.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `encuestas` | id (PK), titulo, descripcion, fecha_creacion, fecha_cierre, estado (activa/cerrada), publica |
| `preguntas` | id (PK), encuesta_id (FK), texto, tipo (multiple/abierta/escala), opciones_json, obligatorio |
| `respuestas` | id (PK), pregunta_id (FK), respuesta_texto, respuesta_opcion, fecha_respuesta |
| `estadisticas` | id (PK), pregunta_id (FK), tipo_respuesta, cantidad |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/encuestas` | Listar encuestas activas |
| GET | `/encuestas/:id` | Ver encuesta con preguntas |
| POST | `/encuestas` | Crear encuesta |
| POST | `/preguntas` | Agregar pregunta |
| POST | `/respuestas` | Enviar respuesta |
| GET | `/respuestas/:encuesta_id` | Ver respuestas de encuesta |
| GET | `/estadisticas/:encuesta_id` | Estadísticas de la encuesta |
| GET | `/estadisticas/:pregunta_id` | Stats por pregunta |

---

## Proyecto 13 — Red Social Básica

### Descripción

Red social simplificada con perfiles de usuario, publicaciones, sistema de amigos y comentarios.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `usuarios` | id (PK), nombre, email, password, biografia, avatar_url, fecha_registro |
| `publicaciones` | id (PK), usuario_id (FK), contenido, imagen_url, likes_count, fecha_publicacion |
| `amigos` | id (PK), usuario_id (FK), amigo_id (FK), estado (pendiente/aceptado), fecha_solicitud |
| `comentarios` | id (PK), publicacion_id (FK), usuario_id (FK), contenido, fecha_comentario |
| `likes` | id (PK), publicacion_id (FK), usuario_id (FK), fecha_like |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/usuarios` | Listar usuarios |
| GET | `/usuarios/:id` | Ver perfil |
| POST | `/publicaciones` | Crear publicación |
| GET | `/publicaciones` | Ver timeline |
| GET | `/publicaciones/usuario/:usuario_id` | Publicaciones del usuario |
| POST | `/comentarios` | Agregar comentario |
| POST | `/amigos/solicitud` | Enviar solicitud de amistad |
| PUT | `/amigos/aceptar` | Aceptar solicitud |
| POST | `/likes` | Dar like a publicación |

---

## Proyecto 14 — Gestión de Proyectos Ágiles

### Descripción

Sistema de gestión de proyectos con metodología ágil, tableros Kanban, sprints,velocity y asignación de tareas.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `proyectos` | id (PK), nombre, descripcion, fecha_inicio, fecha_fin, estado |
| `miembros` | id (PK), proyecto_id (FK), usuario_id (FK), rol (owner/miembro) |
| `sprints` | id (PK), proyecto_id (FK), numero, nombre, objetivo, fecha_inicio, fecha_fin, estado (planificado/activo/completado) |
| `tareas` | id (PK), sprint_id (FK), titulo, descripcion, estado (todo/en_progreso/hecho), prioridad, puntos, responsable_id (FK), fecha_creacion |
| `usuarios` | id (PK), nombre, email, password, rol |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/proyectos` | Listar proyectos |
| POST | `/proyectos` | Crear proyecto |
| GET | `/proyectos/:id` | Ver proyecto |
| POST | `/sprints` | Crear sprint |
| GET | `/sprints/:proyecto_id` | Listar sprints |
| POST | `/tareas` | Crear tarea |
| PUT | `/tareas/:id` | Actualizar estado |
| GET | `/tareas/sprint/:sprint_id` | Tareas del sprint |
| GET | `/tareas/usuario/:usuario_id` | Tareas del usuario |

---

## Proyecto 15 — Portal de Vacantes

### Descripción

Plataforma de empleo donde empresas publican vacantes y candidatos pueden postulaciones.

### Requerimientos de Base de Datos

| Tabla | Campos |
|-------|--------|
| `empresas` | id (PK), nombre, rut, email, telefono, direccion, descripcion, logo_url |
| `vacantes` | id (PK), empresa_id (FK), titulo, descripcion, requisitos, ubicacion, salario, tipo_contrato, estado (activa/cerrada), fecha_publicacion |
| `postulantes` | id (PK), nombre, email, telefono, cv_url, experiencia, formacion |
| `postulaciones` | id (PK), vacante_id (FK), postulante_id (FK), fecha_postulacion, estado (pendiente/rechazado/entrevista/contratado), notas |

### Endpoints API Requeridos

| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | `/vacantes` | Listar vacantes activas |
| GET | `/vacantes/:id` | Ver detalles de vacante |
| POST | `/vacantes` | Publicar vacante |
| PUT | `/vacantes/:id/cerrar` | Cerrar vacante |
| POST | `/postulaciones` | Postular a vacante |
| GET | `/postulaciones/vacante/:vacante_id` | Postulaciones por vacante |
| GET | `/postulaciones/postulante/:postulante_id` | Mis postulaciones |
| PUT | `/postulaciones/:id/estado` | Actualizar estado |

---

## Anexos

### Requisitos de NGINX para Todos los Proyectos

Cada proyecto debe incluir:

1. **Certificado SSL autofirmado** generado con OpenSSL
2. **Server block** en `/etc/nginx/conf.d/{proyecto}.conf`
3. **Redirección HTTP (80) → HTTPS (443)**
4. **Proxy inverso** hacia el puerto de la API Node.js

### Verificación de Funcionamiento

```bash
# Verificar NGINX
sudo nginx -t

# Verificar API
curl http://localhost:3000/...

# Verificar HTTPS (con certificado autofirmado)
curl -k https://proyecto.local/...
```

---

## Entregables del Proyecto

Cada estudiante debe entregar:

1. **Informe técnico** (formato PDF o Markdown) con todas las secciones especificadas
2. **Código fuente** de la API en carpeta estructurada
3. **Scripts SQL** de base de datos
4. **Configuración NGINX** utilizada

---

*Documento elaborado para la Evaluación Complementaria de Administración de Servicios Web*