# 🏔️ Ritmo Andino — Plataforma Web de Turismo para la Gestión y Reserva de Tours

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.6-brightgreen?logo=spring)
![MySQL](https://img.shields.io/badge/MySQL-9.x-blue?logo=mysql)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.x-005F0F?logo=thymeleaf)

---

## Descripción General

**Ritmo Andino** es una aplicación web de turismo construida bajo el patrón arquitectónico **MVC (Modelo-Vista-Controlador)** usando **Spring Boot 4.0.6** y **Java 21**. La plataforma ofrece a los visitantes la posibilidad de explorar destinos turísticos representativos del Perú, consultar detalles de tours de aventura y trekking, y gestionar reservas mediante un simulador de pasarela de pago seguro.

El portal integra además una burbuja de chat asistido por Inteligencia Artificial en el lado del cliente conectada a la API de **Groq** (usando el modelo `llama-3.3-70b-versatile`) para resolver consultas sobre el catálogo de tours activos y las reservas del usuario en tiempo real. 

Para los administradores, cuenta con un panel completo de gestión (`/admin`) que monitoriza KPIs de ingresos y reservas, administra destinos (CRUD completo), administra tours (CRUD con control dinámico de cupos), gestiona galerías fotográficas por tour, y procesa pagos para la confirmación formal de reservas. Soporta la generación de vouchers de viaje en PDF y la exportación de reportes consolidados a Excel y PDF.

---

## Stack Tecnológico

| Componente | Tecnología | Versión | Rol en el Proyecto |
|---|---|---|---|
| **Lenguaje** | Java | `21` | Lenguaje de desarrollo de backend |
| **Framework Base** | Spring Boot | `4.0.6` | Motor de la aplicación web y contenedor IoC |
| **Seguridad** | Spring Security | `6.x (gestionada)` | Control de accesos y encriptación de contraseñas |
| **Vistas** | Thymeleaf | `3.x (gestionada)` | Motor de plantillas HTML renderizadas en servidor |
| **Persistencia** | Spring Data JPA | `4.0.6 (gestionada)` | Capa ORM basada en Hibernate |
| **Base de Datos** | MySQL | `9.x (Driver 8.x)` | Motor relacional para almacenamiento permanente |
| **Hojas de Cálculo** | Apache POI | `5.3.0` | Exportación de informes y reportes a Excel (`.xlsx`) |
| **Generación PDF** | iText | `5.5.13.4` | Creación de vouchers y reportes PDF |
| **Utilidad JSON** | Jackson Databind | `gestionada` | Serialización y parseo de DTOs y respuestas JSON |
| **Productividad** | Lombok | `gestionada` | Generación automática de getters, setters y constructores |
| **Estilos UI** | Bootstrap | `5.3.3` | Maquetación responsiva e interfaces del portal |
| **Chatbot IA** | Groq API | `Llama 3.3` | Procesamiento del lenguaje para el asistente virtual |

---

## Arquitectura del Proyecto (MVC)

El código fuente en `src/main/java/com/turismo/turismo/` sigue una estructura de capas:

```
src/main/java/com/turismo/turismo/
├── TurismoApplication.java             ← Clase de arranque Spring Boot
│
├── config/                             ← Configuraciones del sistema
│   ├── GlobalExceptionHandler.java     ← Capturador global de errores del servidor
│   ├── RolBasedAuthenticationSuccessHandler.java ← Redirección de login según Rol (ADMIN/PASAJERO)
│   └── SecurityConfig.java             ← Configuración de accesos y seguridad Spring Security
│
├── controller/                         ← Capa de Controladores Web
│   ├── AdminController.java            ← Visualización de KPIs y panel administrador
│   ├── DestinoAdminController.java     ← CRUD administrativo de Destinos
│   ├── ExportController.java           ← Descargas de reportes XLSX/PDF
│   ├── GlobalControllerAdvice.java      ← Carga transversal de datos de sesión en las vistas
│   ├── ImagenTourAdminController.java  ← Gestión de fotos secundarias de los tours
│   ├── LoginController.java            ← Control de sesiones de acceso (login/logout)
│   ├── MisReservasController.java      ← Historial y comprobantes para el usuario final
│   ├── PagoAdminController.java        ← Aprobación de pagos y control de reservas
│   ├── PerfilController.java           ← Visualización y edición de la cuenta del usuario
│   ├── RecuperarPasswordController.java ← Recuperación de accesos vía pregunta de seguridad
│   ├── RegistroController.java          ← Registro de nuevos usuarios pasajeros
│   ├── SugerenciaAdminController.java  ← Revisión y marcas de sugerencias recibidas
│   ├── SugerenciaController.java       ← Guardado de quejas/sugerencias desde cliente
│   ├── TourAdminController.java        ← CRUD administrativo de Tours
│   │
│   ├── publico/                        ← Controladores sin restricciones
│   │   ├── DestinoPublicoController.java ← Detalle de tours asociados a una región
│   │   ├── MainController.java         ← Vistas informativas y accesos directos
│   │   └── TourController.java         ← Listado público y catálogo con filtros
│   │
│   └── reserva/                        ← Módulo de reservas
│       └── ReservaController.java      ← Envío y guardado de nuevas reservas
│
├── dto/                                ← Objetos de Transferencia de Datos
│   ├── CambiarContrasenaDTO.java       ← Formulario de cambio de password
│   ├── ChatMensajeDTO.java             ← Formato de entrada para mensajes del bot (obsoleto/interno)
│   ├── ChatRespuestaDTO.java           ← Formato de salida para respuestas del bot (obsoleto/interno)
│   ├── DashboardStatsDTO.java          ← Métricas y números del panel administrativo
│   ├── DestinoAdminDTO.java            ← Validación de inserción de destinos
│   ├── ImagenTourUploadDTO.java        ← Carga de archivos de imágenes
│   ├── PerfilFormDTO.java              ← Actualización de datos del perfil
│   ├── RecuperarPasoDosDTO.java        ← Contraseñas nuevas y respuestas de seguridad
│   ├── RecuperarPasoUnoDTO.java        ← Correo para verificar en paso 1 de recuperación
│   ├── RegistroDTO.java                ← Registro de nuevos usuarios
│   ├── ReservaFormDTO.java             ← Envío de datos de reserva y tarjeta
│   ├── SimulacionPagoDTO.java          ← Simulación interna de flujos de pago
│   ├── SugerenciaFormDTO.java          ← Envío de mensajes del libro de reclamaciones
│   ├── TourAdminDTO.java               ← Gestión de datos de tours
│   └── TourFiltroDTO.java              ← Filtros aplicados en catálogo de tours
│
├── model/                              ← Entidades JPA y Modelos Relacionales
│   ├── Destino.java
│   ├── ImagenTour.java
│   ├── Pago.java
│   ├── Resena.java
│   ├── Reserva.java
│   ├── Sugerencia.java
│   ├── Tour.java
│   ├── Usuario.java
│   │
│   └── enums/                          ← Enumeradores de control
│       ├── CategoriaTour.java          ← AVENTURA, FULL_DAY, RELAJACION, TREKKING
│       ├── EstadoDestino.java          ← ACTIVO, INACTIVO
│       ├── EstadoPago.java             ← PAGADO, PENDIENTE, REEMBOLSADO
│       ├── EstadoReserva.java          ← CANCELADA, CONFIRMADA, PENDIENTE
│       ├── EstadoSugerencia.java       ← PENDIENTE, REVISADA
│       ├── EstadoTour.java             ← ACTIVO, AGOTADO, INACTIVO
│       ├── MetodoPago.java             ← TARJETA, YAPE, PLIN, TRANSFERENCIA
│       └── RolUsuario.java             ← ADMIN, PASAJERO
│
└── repository/                         ← Interfaces de Persistencia (Spring Data JPA)
    ├── DestinoRepository.java          ← Consultas de estado y región
    ├── ImagenTourRepository.java       ← Consultas de orden por tour
    ├── PagoRepository.java             ← Fórmulas de agregación de ingresos
    ├── ResenaRepository.java
    ├── ReservaRepository.java          ← Fórmulas de KPIs de reservas y top tours
    ├── SugerenciaRepository.java       ← Filtro por orden cronológico y estado
    ├── TourRepository.java             ← Consultas de tours activos y destinos
    ├── TourSpecification.java          ← Filtrado dinámico multi-criterio de tours
    └── UsuarioRepository.java          ← Búsqueda por correo único
```

---

## Modelo de Base de Datos

### Estructura de Tablas y Atributos

#### 1. Tabla `USUARIOS`
Almacena las cuentas registradas en el sistema (clientes y administradores).
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`nombre`** (`VARCHAR(100)`): Obligatorio, longitud entre 3 y 100 caracteres.
* **`correo`** (`VARCHAR(100)`): Obligatorio, único.
* **`contrasena`** (`VARCHAR(255)`): Obligatorio, cifrada con BCrypt.
* **`rol`** (`VARCHAR(20)`): Obligatorio (ADMIN, PASAJERO).
* **`pregunta_seguridad`** (`VARCHAR(255)`): Opcional.
* **`respuesta_seguridad`** (`VARCHAR(255)`): Opcional, cifrada.

#### 2. Tabla `DESTINOS`
Regiones geográficas configuradas para las operaciones.
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`nombre`** (`VARCHAR(100)`): Obligatorio, máximo 100 caracteres.
* **`region`** (`VARCHAR(100)`): Obligatorio, único (lógica de negocio).
* **`descripcion`** (`TEXT`): Obligatorio.
* **`estado`** (`VARCHAR(20)`): Obligatorio (ACTIVO, INACTIVO).

#### 3. Tabla `TOURS`
Catálogo de tours ofertados vinculados a un destino.
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`nombre`** (`VARCHAR(150)`): Obligatorio.
* **`descripcion`** (`TEXT`): Obligatorio.
* **`precio`** (`DECIMAL(10,2)`): Obligatorio, monto mínimo de `0.01`.
* **`categoria`** (`VARCHAR(20)`): Obligatorio (AVENTURA, FULL_DAY, RELAJACION, TREKKING).
* **`cupo_maximo`** (`INT`): Obligatorio, capacidad disponible de pasajeros.
* **`estado`** (`VARCHAR(20)`): Obligatorio (ACTIVO, AGOTADO, INACTIVO).
* **`imagen_url`** (`VARCHAR(500)`): Opcional, ruta del archivo de banner.
* **`destino_id`** (`BIGINT`): Clave Foránea (FK) obligatoria hacia `DESTINOS`.

#### 4. Tabla `IMAGENES_TOUR`
Galería de imágenes adicionales de apoyo para un tour.
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`url`** (`VARCHAR(500)`): Obligatorio.
* **`orden`** (`INT`): Obligatorio, determina la secuencia en sliders.
* **`tour_id`** (`BIGINT`): Clave Foránea (FK) hacia `TOURS`.

#### 5. Tabla `RESERVAS`
Contratos de viajes solicitados por los usuarios.
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`fecha_viaje`** (`DATE`): Obligatorio, fecha futura o presente.
* **`cantidad_pasajeros`** (`INT`): Obligatorio, mínimo 1.
* **`nombre_titular`** (`VARCHAR(100)`): Obligatorio.
* **`telefono`** (`VARCHAR(20)`): Obligatorio.
* **`precio_unitario`** (`DECIMAL(10,2)`): Obligatorio.
* **`total_pagar`** (`DECIMAL(10,2)`): Obligatorio, calculado al guardar.
* **`fecha_reserva`** (`DATETIME`): Obligatorio, guarda el momento exacto.
* **`estado`** (`VARCHAR(20)`): Obligatorio (CANCELADA, CONFIRMADA, PENDIENTE).
* **`usuario_id`** (`BIGINT`): Clave Foránea (FK) hacia `USUARIOS`.
* **`tour_id`** (`BIGINT`): Clave Foránea (FK) hacia `TOURS`.

#### 6. Tabla `PAGOS`
Transacción financiera adjunta a una reserva.
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`monto`** (`DECIMAL(10,2)`): Obligatorio.
* **`metodo_pago`** (`VARCHAR(50)`): Opcional (TARJETA, YAPE, PLIN, TRANSFERENCIA).
* **`ultimos_digitos_tarjeta`** (`VARCHAR(4)`): Opcional, guarda solo los últimos 4 números.
* **`estado_pago`** (`VARCHAR(20)`): Obligatorio (PAGADO, PENDIENTE, REEMBOLSADO).
* **`fecha_pago`** (`DATETIME`): Obligatorio.
* **`reserva_id`** (`BIGINT`): Clave Foránea (FK) única hacia `RESERVAS` (Relación 1:1).

#### 7. Tabla `RESENAS` (Lógica pendiente en UI)
Calificaciones dadas a los tours realizados.
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`calificacion`** (`INT`): Calificación de 1 a 5 estrellas.
* **`comentario`** (`TEXT`): Opcional.
* **`fecha`** (`DATETIME`): Obligatorio.
* **`usuario_id`** (`BIGINT`): Clave Foránea (FK) hacia `USUARIOS`.
* **`tour_id`** (`BIGINT`): Clave Foránea (FK) hacia `TOURS`.

#### 8. Tabla `SUGERENCIAS`
Mensajes y reclamaciones depositados en el libro de sugerencias.
* **`id`** (`BIGINT`): Clave Primaria (PK), Autoincrementable.
* **`nombre`** (`VARCHAR(100)`): Obligatorio.
* **`correo`** (`VARCHAR(100)`): Obligatorio, formato de correo válido.
* **`mensaje`** (`TEXT`): Obligatorio.
* **`fecha`** (`DATETIME`): Obligatorio.
* **`estado`** (`VARCHAR(20)`): Obligatorio (PENDIENTE, REVISADA).
* **`usuario_id`** (`BIGINT`): Clave Foránea (FK, nullable) hacia `USUARIOS`.

---

### Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    USUARIOS {
        Long id PK
        String nombre
        String correo
        String contrasena
        String rol
        String pregunta_seguridad
        String respuesta_seguridad
    }
    DESTINOS {
        Long id PK
        String nombre
        String region
        String descripcion
        String estado
    }
    TOURS {
        Long id PK
        String nombre
        String descripcion
        BigDecimal precio
        String categoria
        int cupo_maximo
        String estado
        String imagen_url
        Long destino_id FK
    }
    IMAGENES_TOUR {
        Long id PK
        String url
        int orden
        Long tour_id FK
    }
    RESERVAS {
        Long id PK
        LocalDate fecha_viaje
        int cantidad_pasajeros
        String nombre_titular
        String telefono
        BigDecimal precio_unitario
        BigDecimal total_pagar
        LocalDateTime fecha_reserva
        String estado
        Long usuario_id FK
        Long tour_id FK
    }
    PAGOS {
        Long id PK
        BigDecimal monto
        String metodo_pago
        String ultimos_digitos_tarjeta
        String estado_pago
        LocalDateTime fecha_pago
        Long reserva_id FK
    }
    RESENAS {
        Long id PK
        int calificacion
        String comentario
        LocalDateTime fecha
        Long usuario_id FK
        Long tour_id FK
    }
    SUGERENCIAS {
        Long id PK
        String nombre
        String correo
        String mensaje
        LocalDateTime fecha
        String estado
        Long usuario_id FK
    }

    DESTINOS ||--o{ TOURS : "tiene"
    TOURS ||--o{ IMAGENES_TOUR : "tiene"
    USUARIOS ||--o{ RESERVAS : "crea"
    TOURS ||--o{ RESERVAS : "incluye"
    RESERVAS ||--|| PAGOS : "tiene"
    USUARIOS ||--o{ RESENAS : "escribe"
    TOURS ||--o{ RESENAS : "recibe"
    USUARIOS ||--o{ SUGERENCIAS : "propone"
```

---

## Rutas y Endpoints

### 🌐 Controladores Públicos (Acceso Libre)

#### `MainController`
Mapea las secciones informativas y de redireccionamiento de las regiones.
* **GET** `/` - Carga destinos activos. Retorna `index`.
* **GET** `/libro-sugerencias` o `/sugerencias` - Carga el formulario de sugerencias. Retorna `LibSugerencias`.
* **GET** `/nosotros` - Carga información corporativa. Retorna `Nosotros`.
* **GET** `/arequipa` - Redirecciona a `/destinos/arequipa`.
* **GET** `/cajamarca` - Redirecciona a `/destinos/cajamarca`.
* **GET** `/huaraz` - Redirecciona a `/destinos/huaraz`.
* **GET** `/ica` - Redirecciona a `/destinos/ica`.

#### `DestinoPublicoController`
* **GET** `/destinos/{region}` - Carga el detalle del destino y sus tours activos. Retorna `destinos/detalle` *(Nota: La plantilla física de esta vista está mapeada como destinos/detalle, pero no existe físicamente en las carpetas. Ver Limitaciones).*

#### `TourController`
* **GET** `/tours` - Catálogo público de tours con soporte de filtros. Retorna `tours/lista`.
* **GET** `/tours/{id}` - Detalles de un tour específico, galería de fotos y formulario de reserva. Retorna `tours/detalle`.

#### `LoginController`
* **GET** `/acceder` - Formulario de ingreso. Retorna `acceder`.
* **GET** `/salir` - Destruye la sesión del usuario. Redirecciona a `/acceder?salir`.

#### `RegistroController`
* **GET** `/registro` - Formulario de registro. Retorna `registro`.
* **POST** `/registro` - Procesa y valida el registro de un usuario. Redirecciona a `/acceder` (o retorna `registro` si hay errores).

#### `RecuperarPasswordController`
* **GET** `/recuperar` - Ingreso de correo para iniciar recuperación. Retorna `recuperar`.
* **POST** `/recuperar/verificar-correo` - Valida existencia del correo y retorna pregunta de seguridad. Retorna `recuperar`.
* **POST** `/recuperar/restablecer` - Compara la respuesta a la pregunta (con BCrypt) y actualiza la contraseña. Redirecciona a `/acceder`.

#### `SugerenciaController`
* **POST** `/sugerencias/guardar` - Guarda una sugerencia enviada por el formulario público. Redirecciona a la URL de origen.

---

### 👤 Controladores Privados de Pasajeros (Requieren Autenticación)

#### `PerfilController`
* **GET** `/perfil` - Formulario de actualización de la cuenta del usuario. Retorna `perfil`.
* **POST** `/perfil/actualizar` - Guarda modificaciones de nombre o correo del perfil. Redirecciona a `/perfil`.
* **POST** `/perfil/cambiar-contrasena` - Modifica la contraseña tras validar la contraseña actual. Redirecciona a `/perfil`.

#### `ReservaController`
* **POST** `/reserva/guardar` - Procesa la creación de reservas y cupos. Redirecciona a `/mis-reservas` (o retorna `tours/detalle` si falla).

#### `MisReservasController`
* **GET** `/mis-reservas` - Lista de reservas del usuario en sesión. Retorna `mis-reservas`.
* **GET** `/mis-reservas/voucher/{reservaId}` - Genera y descarga el voucher PDF de una reserva propia. Transmisión directa de PDF (`attachment`).

---

### 🛠️ Controladores de Administración (Rol ADMIN)

#### `AdminController`
* **GET** `/admin` - Carga el dashboard principal y KPIs estadísticos del negocio. Retorna `admin-panel`.

#### `DestinoAdminController`
* **GET** `/admin/destinos` - Lista de destinos y cantidad de tours enlazados. Retorna `admin-destinos-lista`.
* **GET** `/admin/destinos/nuevo` - Formulario para un nuevo destino. Retorna `admin-destinos-form`.
* **POST** `/admin/destinos/guardar` - Guarda o actualiza un destino. Redirecciona a `/admin/destinos` (o retorna `admin-destinos-form`).
* **GET** `/admin/destinos/editar/{id}` - Carga datos de edición de un destino. Retorna `admin-destinos-form`.
* **POST** `/admin/destinos/eliminar/{id}` - Elimina destino físicamente o lo inactiva de haber tours. Redirecciona a `/admin/destinos`.
* **POST** `/admin/destinos/estado/{id}` - Cambia el estado del destino (Activo/Inactivo). Redirecciona a `/admin/destinos`.

#### `TourAdminController`
* **GET** `/admin/tours` - Listado total de tours en el sistema. Retorna `admin-tours-lista`.
* **GET** `/admin/tours/nuevo` - Formulario de creación de un tour. Retorna `admin-tours-form`.
* **POST** `/admin/tours/guardar` - Inserta o actualiza un tour en la base de datos. Redirecciona a `/admin/tours` (o retorna `admin-tours-form`).
* **GET** `/admin/tours/editar/{id}` - Carga datos de edición de un tour. Retorna `admin-tours-form`.
* **POST** `/admin/tours/eliminar/{id}` - Borrado físico o lógico de un tour según reservas previas. Redirecciona a `/admin/tours`.
* **POST** `/admin/tours/estado/{id}` - Cambia el estado del tour. Redirecciona a `/admin/tours`.

#### `ImagenTourAdminController`
* **GET** `/admin/tours/{tourId}/imagenes` - Visualiza la galería de imágenes secundarias de un tour. Retorna `admin-tour-galeria`.
* **POST** `/admin/tours/{tourId}/imagenes/subir` - Sube una imagen para la galería del tour. Redirecciona a `/admin/tours/{tourId}/imagenes`.
* **POST** `/admin/tours/{tourId}/imagenes/eliminar/{imagenId}` - Elimina una foto específica de la galería. Redirecciona a `/admin/tours/{tourId}/imagenes`.

#### `PagoAdminController`
* **GET** `/admin/reservas` - Visualizador de todas las reservas y estados de pago. Retorna `admin-reservas-lista`.
* **POST** `/admin/reservas/confirmar-pago/{pagoId}` - Valida y aprueba el pago, confirmando la reserva. Redirecciona a `/admin/reservas`.
* **GET** `/admin/reservas/voucher/{reservaId}` - Descarga el voucher de cualquier reserva en el sistema. Transmisión PDF.

#### `ExportController`
* **GET** `/admin/reservas/exportar/excel` - Exporta las reservas completas a formato XLSX. Transmisión Excel.
* **GET** `/admin/reservas/exportar/pdf` - Exporta las reservas a reporte en formato PDF. Transmisión PDF.

#### `SugerenciaAdminController`
* **GET** `/admin/sugerencias` - Muestra la lista de mensajes del buzón públicos. Retorna `admin-sugerencias-lista`.
* **POST** `/admin/sugerencias/revisar/{id}` - Marca un reclamo o sugerencia como revisada. Redirecciona a `/admin/sugerencias`.

---

## Funcionalidades Implementadas

### 🌐 Portal Público
- [x] **Página de Inicio**: Carrusel responsive, presentación de destinos, enlaces directos a las 4 regiones.
- [x] **Catálogo con Filtros**: Filtros combinados de destino, precio (min/max) y categorías mediante JpaSpecification.
- [x] **Chatbot Integrado**: Burbuja flotante presente en todas las páginas públicas con comunicación AJAX directa a la API de **Groq** usando JavaScript de forma asíncrona, consumiendo los contextos dinámicos de la web.
- [x] **Buzón de Sugerencias**: Formulario público con persistencia segura y link opcional a cuenta de sesión activa.
- [x] **Vistas de Región**: Contenido independiente para las ciudades principales (`Arequipa`, `Cajamarca`, `Huaraz`, `Ica`).

### 🔐 Seguridad y Autenticación
- [x] **Políticas de Seguridad**: Control completo de Spring Security que restringe URLs `/admin/**` exclusivamente al rol ADMIN, y `/mis-reservas/**` o `/perfil/**` a usuarios registrados.
- [x] **Encriptación**: Hashing seguro con BCrypt de contraseñas de cuentas y respuestas de preguntas de seguridad.
- [x] **Recuperación**: Flujo de restablecimiento de contraseña validando la pregunta secreta seleccionada en el registro.
- [x] **Perfil**: Actualización de información personal y clave con validación de clave actual en sesión.

### 📋 Módulo de Reservas
- [x] **Flujo Completo de Reserva**: Selección de pasajeros, fecha de viaje, y simulación de datos de pago bancario.
- [x] **Ajuste de Cupos**: Mecanismo que reserva cupos al crear una reserva y los devuelve si la reserva se cancela.
- [x] **Notificaciones por Correo**: Despacho automático de correos con formato HTML al registrarse (bienvenida) o al crear una reserva (confirmación del registro y espera de validación de pago).

### 📊 Módulo Administrativo
- [x] **Cuadro de Mando de Control (Dashboard)**: Estadísticas en tiempo real de ingresos totales, mensuales, reservas activas, solicitudes pendientes de aprobación, y ranking top 5.
- [x] **CRUD de Destinos y Tours**: Gestión total de registros y estados.
- [x] **Galería de Fotos**: Carga en caliente de imágenes secundarias de tours almacenadas en el directorio de cargas.
- [x] **Aprobación de Transacciones**: Auditoría administrativa de pagos para confirmar y activar la reserva en base de datos.
- [x] **Descarga de Reportes**: Exportación a Excel mediante POI y PDF mediante iText de todas las transacciones históricas.

---

## Limitaciones Conocidas y Tareas Pendientes

1. **Ruta del Detalle del Destino no disponible**: El endpoint `/destinos/{region}` de `DestinoPublicoController` retorna la plantilla `"destinos/detalle"`, la cual no existe físicamente en las carpetas del proyecto. Actualmente, la navegación pública se realiza de forma estática en las vistas independientes de cada región.
2. **Controlador de Cancelación no expuesto**: El servicio `ReservaService` expone el método `cancelarReserva()`, pero no existe ningún controlador web ni botón HTML en el panel de usuario que permita desencadenar esta funcionalidad, debiendo hacerse directamente en base de datos.
3. **Mapeo de Reseñas incompleto**: La entidad `Resena` e interface `ResenaRepository` se encuentran implementadas en el backend, pero no existen interfaces gráficas de Thymeleaf ni controladores para que los pasajeros escriban comentarios sobre los tours finalizados.
4. **Endpoints Locales de Apoyo del Chatbot**: La lógica del Chatbot de Groq realiza consultas fetch en el navegador a `/api/tours/publico` y `/api/mis-reservas/json` para contextualizar las respuestas de los tours y reservas del usuario. No obstante, estos dos endpoints no están mapeados en ningún `@RestController` de Spring Boot en el repositorio, por lo que estas dos peticiones AJAX devolverán error `404 Not Found` en consola.

---

## Configuración y Conectividad

El archivo [application.properties](file:///c:/Users/WinterOS/Desktop/TurismoPage/src/main/resources/application.properties) contiene los siguientes parámetros locales:

```properties
server.port=8080

# Configuración de Base de Datos MySQL
spring.datasource.url=jdbc:mysql://localhost:3306/bd_transporte?useSSL=false&serverTimezone=America/Lima&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=1234
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA e Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.properties.hibernate.format_sql=true
spring.devtools.restart.enabled=false

# Límites de carga de archivos (Imágenes de tours)
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=10MB

# Servidor SMTP de Correo (Gmail)
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=ejemplo_correo@gmail.com
spring.mail.password=clave_aplicacion_gmail
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
spring.mail.properties.mail.smtp.starttls.required=true
spring.mail.default-encoding=UTF-8
```

---

## Cómo Ejecutar el Proyecto

### Requisitos Mínimos
* **Java JDK 21** o superior instalado en las variables de entorno.
* **MySQL Server 8.0 / 9.x** instalado y ejecutándose localmente.

### Procedimiento de Instalación

1. **Crear Base de Datos**:
   Abra una consola MySQL y cree la base de datos vacía requerida:
   ```sql
   CREATE DATABASE IF NOT EXISTS bd_transporte 
   CHARACTER SET utf8mb4 
   COLLATE utf8mb4_unicode_ci;
   ```

2. **Ajustar Credenciales**:
   En el archivo [application.properties](file:///c:/Users/WinterOS/Desktop/TurismoPage/src/main/resources/application.properties), reemplace los valores de usuario, contraseña y SMTP de Gmail si son distintos de los valores locales por defecto.

3. **Compilar el Proyecto**:
   Use el Maven Wrapper integrado en la raíz del proyecto para limpiar y compilar:
   ```bash
   # En Windows (PowerShell/CMD):
   .\mvnw clean compile

   # En Linux / macOS:
   chmod +x mvnw
   ./mvnw clean compile
   ```

4. **Arrancar el Servidor**:
   Levante el servidor web local:
   ```bash
   # En Windows:
   .\mvnw spring-boot:run

   # En Linux / macOS:
   ./mvnw spring-boot:run
   ```

5. **Navegación**:
   Una vez que aparezca el log `Started TurismoApplication`, ingrese a su navegador a la dirección:
   ```
   http://localhost:8080
   ```

---

## Diagrama de Flujo del Proceso de Reserva y Pago

El siguiente flujograma describe el comportamiento transaccional implementado en el método `crearReserva` de `ReservaService`:

```mermaid
flowchart TD
    Start([Cliente inicia reserva en formulario /tours/{id}]) --> Form[Ingresa pasajeros, fecha y método de pago]
    Form --> Action[Llamada POST a /reserva/guardar]
    Action --> Session{¿Usuario está autenticado?}
    
    Session -- No --> Acceder[Redirecciona a /acceder con mensaje de error]
    Session -- Sí --> Fetch{¿Existe el Tour en la BD?}
    
    Fetch -- No --> ErrTour[Redirecciona a catálogo /tours con error]
    Fetch -- Sí --> State{¿El Tour está en estado ACTIVO?}
    
    State -- No --> ErrState[Muestra mensaje de error en ficha de detalle]
    State -- Sí --> Capacity{¿Cupo Máximo >= Pasajeros solicitados?}
    
    Capacity -- No --> ErrCap[Lanza IllegalStateException: Cupos insuficientes]
    Capacity -- Sí --> Deduct[Resta pasajeros de cupo_maximo y guarda Tour]
    
    Deduct --> Formula[Calcula total_pagar = precio * pasajeros]
    Formula --> Card{¿Método de Pago es TARJETA?}
    
    Card -- Sí --> CardVal{¿Número, fecha, titular y CVV válidos?}
    CardVal -- No --> ErrCard[Lanza error de formato y regresa a detalle]
    CardVal -- Sí --> SaveRes[Guarda entidad Reserva en estado PENDIENTE]
    
    Card -- No --> SaveRes
    
    SaveRes --> SavePay[Guarda Pago en estado PENDIENTE con últimos 4 dígitos]
    SavePay --> Mail[Envía correo de confirmación de reserva pendiente]
    Mail --> End([Reserva y Pago creados en estado PENDIENTE])
```

---

## Roadmap Recomendado

1. **Exponer Endpoints del Chatbot**: Implementar un `@RestController` (`ChatbotDataController` o similar) que exponga los endpoints `/api/tours/publico` y `/api/mis-reservas/json` devolviendo listas DTO limpias y serializables para que el Chatbot tenga contexto de negocio dinámico y evite errores 404 en consola.
2. **Navegación Dinámica de Destinos**: Reemplazar los menús y carruseles hardcodeados de regiones del navbar y el pie de página mediante llamadas dinámicas a `DestinoService.listarTodosActivos()`.
3. **Exposición del Flujo de Cancelación**: Agregar un endpoint `/reservas/cancelar/{id}` en un controlador web para que los pasajeros o el administrador puedan disparar la cancelación de reservas directamente desde el panel de usuario sin acceder a la base de datos.
4. **Pasarela de Pagos Externa**: Sustituir el simulador manual de tarjetas por una pasarela real como Stripe, Culqi o PayPal para operar transacciones verdaderas y emitir comprobantes validados bancariamente.
5. **Completar Módulo de Valoraciones**: Diseñar los formularios en la ficha de tours detallados para permitir a los clientes logueados escribir reseñas de 1 a 5 estrellas una vez concluido su viaje.
