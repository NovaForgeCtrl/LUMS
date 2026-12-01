# LUMS

**Gestión de actualizaciones de Linux sin ruido.**

## Introducción

LUMS gestiona centralmente las actualizaciones de Linux. Un servidor muestra clientes, software instalado y actualizaciones disponibles. Un agente en cada sistema Linux gestionado realiza acciones de paquetes aprobadas utilizando el gestor de paquetes de ese sistema. LUMS no reemplaza APT en Debian/Ubuntu ni pacman en Arch Linux.

**¿Solo usa una instalación existente de LUMS?** Abra la dirección proporcionada por su administrador e inicie sesión con su propia cuenta. Si falta una función, su cuenta puede no tener permiso para usarla. Pida ayuda a su administrador; no comparta cuentas ni use un token de cliente como contraseña web.

**¿Instala u opera LUMS?** Comience con la [guía de instalación](Instalación%20y%20actualizaciones.md), luego lea la [guía de administración](Administración%20y%20copias%20de%20seguridad.md). Si algo sale mal, use la [guía de solución de problemas](Solución%20de%20problemas.md). Estas guías técnicas detalladas se mantienen en inglés; las guías traducidas se encuentran en [`docs/README.md`](../../README.md). La cobertura de traducción puede variar, así que use la fuente en inglés cuando un procedimiento localizado esté incompleto o sea diferente.

Una ejecución de prueba o una imagen Docker construida correctamente **no** es una instalación de producción. Un despliegue de producción también necesita HTTPS, un secreto de aplicación protegido, datos persistentes, copias de seguridad verificadas y un contenedor endurecido. No copie comandos de producción hasta que haya verificado sus marcadores de posición y rutas de almacenamiento contra su propia instalación.

### Idiomas de la interfaz web

La interfaz web ofrece alemán, inglés (estadounidense y británico), francés, español, chino simplificado, japonés, polaco, sueco, noruego bokmål y finlandés. Elija un idioma en la esquina superior derecha de la página de inicio de sesión. Si no elige uno, LUMS intenta usar el idioma del navegador; después de iniciar sesión, se prioriza un idioma guardado en su cuenta. Es posible que algunos textos técnicos o dinámicos permanezcan en su idioma original cuando no haya traducción disponible. Las guías Markdown están separadas de la interfaz web y no se traducen automáticamente.

---

LUMS es una plataforma centralizada de gestión de actualizaciones de Linux diseñada para proporcionar una gestión de software y actualizaciones controlada, auditable y segura para clientes Linux.

En lugar de depender de la actividad de actualización incontrolada del lado del cliente, LUMS proporciona una capa de gestión centralizada para el inventario de software, la detección de actualizaciones, las operaciones de paquetes, los trabajos de actualización, la supervisión de la ejecución y el informe de resultados.

LUMS está diseñado para entornos donde las actualizaciones deben ser **visibles, controladas, rastreables y recuperables**.

---

¿Qué es LUMS?

LUMS (**Linux Update Management Server** - Servidor de Gestión de Actualizaciones de Linux) consta de un servidor central y clientes Linux ligeros.

El servidor proporciona la interfaz de gestión, API, autenticación, autorización, gestión de trabajos, registro de auditoría y estado persistente.

El agente del lado del cliente realiza operaciones locales del gestor de paquetes e informa los resultados al servidor.

La arquitectura básica es:

```text
                    ┌──────────────────────┐
                    │      Web Browser      │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │     LUMS Server      │
                    │                      │
                    │ Web UI / API         │
                    │ Authentication       │
                    │ RBAC                 │
                    │ Job Management       │
                    │ Audit Logging        │
                    │ SQLite               │
                    └──────────┬───────────┘
                               │
                         HTTPS / API
                               │
              ┌────────────────┴────────────────┐
              │                                 │
              ▼                                 ▼
      ┌─────────────────┐             ┌─────────────────┐
      │   Linux Client  │             │   Linux Client  │
      │                 │             │                 │
      │ LUMS Agent      │             │ LUMS Agent      │
      │ Package Manager │             │ Package Manager │
      │ Watcher         │             │ Watcher         │
      └─────────────────┘             └─────────────────┘
```

---

¿Por qué LUMS?

Los sistemas Linux ya proporcionan excelentes herramientas de gestión de paquetes.

LUMS no intenta reemplazarlas.

En su lugar, LUMS proporciona una capa de gestión alrededor de esas herramientas para que los administradores puedan responder centralmente a preguntas como:

* ¿Qué clientes existen?
* ¿Qué software está instalado?
* ¿Qué actualizaciones están disponibles?
* ¿Qué paquetes deben instalarse o eliminarse?
* ¿Qué trabajos de actualización se están ejecutando?
* ¿Qué pasó durante una actualización?
* ¿El cliente informó correctamente del resultado?
* ¿Se requería un reinicio?
* ¿Puede un trabajo interrumpido recuperarse de forma segura?
* ¿Quién inició una acción administrativa?

El objetivo no es ocultar el gestor de paquetes Linux subyacente.

El objetivo es hacer que su operación sea **manejable y auditable**.

---

## Características principales

### Gestión de clientes

LUMS mantiene clientes Linux registrados y su estado de autenticación.

Cada cliente recibe un token de autenticación individual.

Los tokens de cliente no se almacenan como credenciales de texto plano. El servidor almacena un hash SHA-256 y valida la autenticación del cliente entrante en comparación con ese hash.

Los administradores pueden:

* registrar clientes
* deshabilitar clientes
* rotar tokens de cliente
* inspeccionar el estado del cliente
* supervisar los informes de clientes
* ver la telemetría del cliente (CPU, memoria, red cuando la telemetría está habilitada)

---

### Inventario de software

Los clientes informan su software instalado al servidor LUMS.

El servidor almacena el inventario y lo expone a través de la interfaz de gestión.

La vista de software instalado está deliberadamente separada de la búsqueda de gestión de paquetes.

Esto permite a los administradores y usuarios de solo lectura inspeccionar el software instalado sin exponer automáticamente las operaciones de gestión de paquetes.

---

### Telemetría de flota y panel de estado

El sistema de telemetría opcional supervisa la utilización de CPU, memoria y tráfico de red en toda la flota.

El panel `/health` proporciona:

* Estado de cliente en tiempo real (en línea, desconocido, sin conexión)
* Gráficos de utilización de CPU y memoria (línea, área o indicadores de valor actual)
* Supervisión de tráfico de red (bytes recibidos/transmitidos por segundo)
* Vistas históricas de 1 hora, 24 horas y 7 días
* Filtrado de clientes (por estado, telemetría obsoleta, carga alta)
* Lista de clientes con búsqueda y columnas ordenables
* Actualización automática de datos cada 5 segundos
* Estado de la copia de seguridad más reciente

Los datos de telemetría se conservan durante 7 días. El envío de telemetría ocurre aproximadamente cada 5 segundos cuando el temporizador systemd del agente está habilitado y el cliente puede alcanzar el servidor.

---

### Sistema de temas

LUMS incluye un sistema de temas opcional que proporciona seis temas visuales:

* **standard** - interfaz LUMS predeterminada
* **LUMSStadium** - tema corporativo alternativo
* **golf** - estética tranquilizadora
* **nerd** - tema enfocado a desarrolladores
* **geek** - tema técnico
* **admin** - tema específico para administradores

Los temas son solo presentación visual y no modifican la autenticación, autorización, ejecución de actualizaciones ni controles de seguridad. Las preferencias de tema se almacenan en el almacenamiento local del navegador y persisten entre sesiones.

---

### Inventario de actualizaciones

Los clientes determinen periódicamente si están disponibles actualizaciones de paquetes.

El servidor almacena la información de actualización reportada y la pone a disposición de los usuarios autorizados.

La información de actualización se puede utilizar como base para trabajos de actualización controlados.

---

### Gestión de paquetes

LUMS proporciona operaciones de gestión de paquetes a través del agente del cliente.

Las operaciones de gestión de paquetes admitidas incluyen:

* `INSTALL_PACKAGE`
* `REMOVE_PACKAGE`
* `UPDATE_PACKAGE`
* `UPDATE_SYSTEM`

La capa de gestión de paquetes abstrae el gestor de paquetes subyacente.

Las familias de gestores de paquetes actualmente admitidas son:

* **Debian / Ubuntu:** APT / dpkg
* **Arch Linux:** pacman

La búsqueda de paquetes también está disponible a través de LUMS.

Las solicitudes de búsqueda se envían al cliente de destino, se ejecutan utilizando el gestor de paquetes local y se devuelven al servidor para mostrarlas.

---

### Trabajos de actualización

Las operaciones de actualización se representan como trabajos persistentes.

Un trabajo puede contener una o más operaciones de paquetes y mantiene un estado de ejecución del lado del servidor.

El ciclo de vida general es:

```text
PENDIENTE
   │
   ▼
EJECUTANDO
   │
   ├──────────────► ÉXITO
   │
   └──────────────► FALLIDO
```

Los resultados a nivel de paquete se rastrean de forma independiente para que los trabajos interrumpidos puedan recuperarse sin repetir innecesariamente las operaciones que ya se completaron correctamente.

---

### Ejecución controlada

LUMS no ejecuta comandos shell arbitrarios suministrados por la interfaz web.

El servidor crea trabajos estructurados usando acciones validadas y nombres de paquetes.

El agente del cliente asigna esas acciones a la operación del gestor de paquetes local apropiada.

Esto crea un límite deliberado entre:

```text
Interfaz web
   ↓
API
   ↓
Trabajo validado
   ↓
Agente
   ↓
Gestor de paquetes
```

---

### Ejecución consciente de inactividad

LUMS puede diferir la ejecución de actualización mientras un cliente se considera activo.

El umbral de inactividad actual es **300 segundos**.

Cuando se admite, el agente utiliza la información de sesión/inactividad del sistema local a través de `loginctl`.

Si la detección de inactividad no está disponible, LUMS no simula que el cliente esté inactivo.

Esta distinción es importante porque **el estado de inactividad desconocido no es lo mismo que el estado de inactividad confirmado**.

---

### Recuperación de trabajos

Los trabajos de actualización están diseñados para sobrevivir a interrupciones.

El servidor mantiene un estado de trabajo y artículos de paquete persistente.

Durante la recuperación, los artículos de paquete ya exitosos no se ejecutan innecesariamente de nuevo.

Esto proporciona un modelo de ejecución similar a un punto de control para operaciones de múltiples paquetes.

El objetivo es:

> **Recuperar el trabajo, no reiniciar ciegamente todo el trabajo.**

---

### Detección de reinicio

Algunas operaciones de paquetes pueden requerir un reinicio del sistema.

LUMS, por lo tanto, trata la detección de reinicio como parte del manejo de resultados de actualización en lugar de asumir que una salida exitosa del gestor de paquetes siempre significa que el sistema está completamente operativo.

El cliente informa del requisito de reinicio detectado de nuevo al servidor.

---

### Autenticación del cliente

La comunicación del cliente se autentica usando tokens por cliente.

Los tokens son:

* asignados individualmente
* rotables
* almacenados solo del lado del servidor como digests SHA-256
* validados antes de aceptar informes de clientes

La rotación de tokens permite a un administrador invalidar una credencial de cliente emitida anteriormente sin recrear el cliente.

---

### Health dashboard

The authenticated health dashboard at `/health` summarizes the database status,
client reporting status, backup-storage visibility, and CPU/memory telemetry
when telemetry is configured. It is a quick operational view, not a substitute
for checking container, reverse-proxy, host, and backup logs or for performing
a restore test. See [LUMS_Health_Dashboard.md](LUMS_Health_Dashboard.md).

---

### Auditability
### Panel de estado

El panel de estado autenticado en `/health` resume el estado de la base de datos, el estado de los informes de clientes, la visibilidad del almacenamiento de copias de seguridad y la telemetr?a de CPU y memoria cuando est? configurada. Es una vista operativa r?pida, no sustituye la comprobaci?n de los registros del contenedor, del proxy inverso, del host y de las copias de seguridad, ni la realizaci?n de una prueba de restauraci?n. Consulte [panel-estado-sistema.md](panel-estado-sistema.md).

---

### Alertas

LUMS incluye una API de gesti?n de alertas y un panel b?sico para los registros de alertas almacenados. Los administradores pueden crear y gestionar reglas, activar una alerta manualmente y reconocer, resolver o escalar manualmente una alerta activa. Las condiciones y los umbrales de las reglas se almacenan como configuraci?n; el servidor actual no los eval?a autom?ticamente frente a la telemetr?a. Las integraciones de notificaci?n (correo electr?nico, Slack, PagerDuty y webhooks gen?ricos) no est?n disponibles mediante la API, y la eliminaci?n masiva est? deshabilitada para preservar el historial de alertas. Consulte [Gesti?n de alertas](Gesti%C3%B3n%20de%20alertas.md) para conocer los l?mites implementados.

---

### Auditabilidad

Administrative and security-relevant actions are recorded through the LUMS audit-log system.

The audit trail is intended to answer:

```text
Who?
What?
When?
Against which object?
With which result?
```

This includes security-sensitive operations such as authentication-related actions, client management, user management, and update-job creation.

---

## Design Principle

LUMS follows a simple principle:

> **Make Linux update management visible, controlled, recoverable, and auditable — without hiding the Linux tools underneath.**

## Arquitectura

LUMS separates management, execution, and persistence into clearly defined components.

The server is responsible for orchestration and policy.

The client is responsible for local system interaction.

The package manager remains responsible for actually installing, removing, or updating software.

This separation is intentional.

```text
Browser
   │
   │ HTTPS
   ▼
┌──────────────────────────────────────────┐
│                LUMS Server                │
│                                          │
│  Web UI                                  │
│  Authentication / Sessions               │
│  RBAC                                    │
│  API                                     │
│  Client Management                       │
│  Package Search                          │
│  Update Job Management                   │
│  Audit Logging                            │
│  SQLite Persistence                       │
└───────────────────┬──────────────────────┘
                    │
                    │ HTTPS / Client API
                    ▼
┌──────────────────────────────────────────┐
│               LUMS Agent                  │
│                                          │
│  Authentication                          │
│  Inventory Reporting                     │
│  Update Detection                        │
│  Package Search                          │
│  Job Execution                           │
│  Result Reporting                        │
│  Reboot Detection                        │
│  Idle Detection                          │
└───────────────────┬──────────────────────┘
                    │
                    ▼
          ┌────────────────────┐
          │ Package Manager    │
          │                    │
          │ APT / dpkg         │
          │ pacman             │
          └────────────────────┘
```

---

## Componentes del servidor

The LUMS server provides the central management layer.

### Web Application

The web application provides the administrative interface for:

* client management
* software inventory
* update information
* update jobs
* package management
* update history
* user management
* system maintenance

The interface respects the current user's RBAC role.

Frontend visibility is therefore adapted to the user's permissions, but authorization is always enforced server-side as well.

---

### API

The API connects the web interface and Linux clients to the server-side application logic.

It handles operations such as:

* client registration and management
* client reports
* package searches
* package-search results
* update jobs
* job results
* user management
* audit events

API endpoints validate their input before performing state-changing operations.

---

### Authentication and Sessions

Administrative users authenticate through the LUMS web application.

Sessions are server-controlled and support explicit session revocation.

Authentication security includes:

* password hashing using Argon2
* session management
* session revocation
* login rate limiting
* CSRF protection
* role-based authorization

Client authentication is separate from administrative authentication.

---

### RBAC

LUMS combines role templates with per-user permissions. The Administrator,
Operator, and Viewer templates provide starting permission sets that can be
customized for each account.

Authorization is enforced on the server using the account's stored permissions.

The frontend additionally hides functionality that the user's permissions do
not allow.

This means that hiding a button is never treated as a security boundary.

---

### SQLite Persistence

LUMS uses SQLite for persistent application state.

The database stores information such as:

* users
* sessions
* clients
* client authentication state
* software inventory
* available updates
* update jobs
* package-level job results
* package-search requests and results
* audit information

The application explicitly enables SQLite foreign-key enforcement for database connections.

The current production SQLite baseline is:

```text
journal_mode = wal
busy_timeout = 5000
synchronous = 2
foreign_keys = ON
```

LUMS uses SQLite WAL mode in the current production configuration.

---

## Container Architecture

The LUMS server is deployed as a hardened Docker container.

The application container is intentionally treated as disposable.

Persistent application state is stored in the dedicated Docker volume:

```text
lums-data
```

The production container uses a read-only root filesystem.

Writable locations are deliberately restricted to required runtime and persistent storage paths.

The production security baseline includes:

```text
read-only root filesystem
all Linux capabilities dropped
no-new-privileges
restricted /tmp
restricted /run
read-only secret mount
dedicated persistent data volume
non-root application user
```

The application is exposed internally through:

```text
127.0.0.1:5050
```

External HTTPS access is provided through the reverse proxy.

---

## Persistent and Disposable Components

LUMS separates persistent state from replaceable runtime components.

```text
Persistent
├── SQLite database
├── client state
├── user state
├── job state
└── audit state

Disposable
├── Docker container
├── application process
└── generated runtime state
```

Replacing the application container therefore does not inherently remove the LUMS database.

This separation is important for upgrades and recovery.

---

## Client Architecture

The Linux client consists of several cooperating components.

### LUMS Agent

The agent is responsible for interaction with the LUMS server and the local Linux system.

Current agent version:

```text
1.7.0
```

The agent handles:

* authentication
* inventory collection
* update detection
* package search
* package operations
* update-job execution
* result reporting
* reboot detection
* idle-state handling

---

### Package Manager Layer

The package-manager layer provides a controlled abstraction around the native Linux package manager.

The agent does not require LUMS to replace the package manager.

Instead:

```text
LUMS Action
     │
     ▼
Package Manager Abstraction
     │
     ├── Debian / Ubuntu → APT / dpkg
     │
     └── Arch Linux      → pacman
```

This keeps distribution-specific package handling inside the client.

---

### Execution Watcher

The watcher monitors update-job execution on the client.

Current watcher version:

```text
1.2.1
```

The watcher works together with the agent and the server-side job state.

Its purpose is to ensure that jobs which are expected to execute do not remain indefinitely unprocessed.

---

## Reporting Path

Normal client reporting follows this direction:

```text
Linux Client
    │
    │ inventory / update information
    ▼
LUMS API
    │
    ▼
SQLite
    │
    ▼
Web UI
```

For example, an update check performed by the client produces information that is reported to the server and stored as the client's current update state.

The browser does not directly query the client's package manager.

---

## Package Search Path

Package search follows a different request/response flow:

```text
Browser
   │
   │ search request
   ▼
LUMS Server
   │
   │ package-search request
   ▼
Linux Client
   │
   │ APT / pacman search
   ▼
Linux Client
   │
   │ search result
   ▼
LUMS Server
   │
   ▼
Browser
```

The server therefore does not need to maintain a complete remote package repository index for every client.

The search is performed using the client's own package-management environment.

---

## Update Execution Path

An update job follows the general architecture:

```text
Browser
   │
   │ create job
   ▼
LUMS API
   │
   │ validate request
   ▼
SQLite
   │
   │ persistent job
   ▼
Linux Client
   │
   │ execute action
   ▼
APT / dpkg / pacman
   │
   │ result
   ▼
Linux Client
   │
   │ validated result
   ▼
LUMS API
   │
   ▼
SQLite
   │
   ▼
Browser
```

This creates the central LUMS execution chain:

> **Browser → API → SQLite → Agent → Package Manager → Result → SQLite → UI**

---

## Atomic Job Claiming

Update jobs are persistent server-side objects.

Before execution, the agent must obtain a job that is eligible for execution.

Job claiming is performed atomically so that the same pending job is not unintentionally claimed by multiple execution paths.

This is particularly important when timers, retries, recovery, or multiple client-side processes are involved.

---

## Job Execution

The server creates structured jobs.

The client agent interprets the supported job actions and executes the corresponding local operation.

The supported package actions are:

```text
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

Package names are validated before a package job is created.

The agent does not treat package names as arbitrary shell fragments.

---

## Package Management Abstraction

Package operations are deliberately implemented behind a package-manager abstraction.

This keeps the higher-level LUMS job model independent from distribution-specific commands.

For example:

```text
INSTALL_PACKAGE
       │
       ├── Debian / Ubuntu → APT
       │
       └── Arch Linux      → pacman
```

The same principle applies to removal and package updates.

---

## Debian / Ubuntu

On Debian-family systems, LUMS uses the native APT/dpkg tooling.

Typical responsibilities include:

* package search
* package metadata lookup
* package installation
* package removal
* package updates
* system updates
* update detection

The LUMS agent does not replace APT.

It provides controlled orchestration around it.

---

## Arch Linux

On Arch Linux systems, LUMS uses the native pacman package manager.

Typical responsibilities include:

* package search
* package metadata lookup
* package installation
* package removal
* package updates
* system updates
* update detection

Distribution-specific behavior remains inside the package-manager layer.

---

## Package Search

Package search is separate from the installed-software inventory.

This distinction is important:

```text
Installed Software
        │
        └── What is already installed?

Package Management Search
        │
        └── What package can the client currently find?
```

Search results may contain package information such as:

* package name
* version
* description
* repository information where available

Search results are returned to the LUMS server and displayed in the Package Management interface.

---

## Package Management Permissions

Package management is a privileged operation.

The current permission model is:

```text
Administrator → allowed
Operator      → allowed
Viewer        → not allowed
```

A Viewer can still inspect installed software.

The Package Management interface itself is hidden for Viewers, and corresponding server-side mutation endpoints enforce authorization independently.

---

## Update Result Handling

LUMS treats the result of an update operation as structured state rather than simply displaying raw command output.

Relevant information can include:

* success or failure
* package-level result
* execution state
* error information
* reboot requirement
* completion timestamps

This allows the server to maintain a meaningful update history.

---

## Reboot Detection

After package operations, the client checks whether the operation indicates that a reboot is required.

The result is reported to the server as part of the job result.

A reboot requirement therefore remains associated with the update operation instead of being lost in a client-side terminal session.

---

## Client Authentication Boundary

The client API uses a separate authentication mechanism from administrative web sessions.

```text
Administrative User
        │
        ▼
 Web Authentication
        │
        ▼
    LUMS Server

Linux Client
        │
        ▼
 Client Token
        │
        ▼
    LUMS Server
```

This separation prevents administrative browser sessions and client credentials from becoming interchangeable authentication mechanisms.

---

## Audit Trail

Security-relevant and administrative actions are recorded by the server-side audit system.

The audit trail complements normal application logging.

Logging answers questions about application behavior.

Audit logging additionally records important administrative actions and their context.

This distinction is useful when investigating changes to clients, users, authentication state, or update jobs.

---

## Operational Principle

LUMS deliberately separates:

```text
Management
     │
     ▼
Policy / Authorization
     │
     ▼
Job
     │
     ▼
Client Execution
     │
     ▼
Native Package Manager
```

Each layer has a defined responsibility.

The server manages.

The agent executes.

The package manager performs the actual system change.

The result travels back through the same controlled chain.

## Role-Based Access Control

LUMS uses three administrative roles:

```text
Administrator
Operator
Viewer
```

Authorization is enforced server-side.

The frontend additionally adapts the visible interface to the user's
permissions, but frontend visibility is never considered a security boundary.

### Administrator

Administrators have access to:

* view clients
* view installed software
* view available updates
* create and execute update jobs
* view update history
* use package management
* perform system maintenance
* create and disable clients
* rotate client tokens
* create and manage users
* manage roles and user access

### Operator

Operators have access to:

* view clients
* view installed software
* view available updates
* create and execute update jobs
* view update history
* use package management
* perform system maintenance

Operators do not have access to:

* user management
* role administration
* client creation or disabling
* client-token rotation

### Viewer

Viewers have read-only access to:

* clients
* installed software

The following functionality is unavailable to Viewers:

* available-update management
* update jobs
* update history
* package management
* system maintenance
* other state-changing administrative operations

The server independently enforces these restrictions.

---

## User Management

LUMS provides user management to accounts with the `users.manage` permission.

Users with this permission can create accounts using a role template and
then assign permissions individually or explicitly apply that template. New
accounts start without permissions; the permission editor opens after creation.
User managers can also save private administrative notes that are not visible
to the account owner.

Administrators with `backups.manage` can create validated `.db` or `.db.gz`
database backups in a server-configured directory and choose a safe subfolder
within that mounted location. See [`administration.md`](administration.md) and
the in-app Markdown restore guide for Docker storage setup and recovery.
Los administradores con `backups.manage` pueden crear copias de seguridad de base de datos `.db` o `.db.gz` validadas en un directorio configurado en el servidor y elegir una subcarpeta segura dentro de esa ubicación montada. Consulte [`administration.md`](<Administración y copias de seguridad.md>) y la guía de restauración en Markdown integrada en la aplicación para la configuración de almacenamiento de Docker y la recuperación.

User passwords are stored using Argon2 password hashing rather than plaintext or reversible encryption.

User-management operations are protected by:

* authentication
* permission-based authorization
* CSRF protection
* input validation
* duplicate-user checks
* audit logging

The user-management interface is not exposed without `users.manage`.

---

## Session Security

Administrative authentication uses server-side session handling.

Session security includes:

* authenticated session state
* session revocation
* CSRF protection for state-changing requests
* login rate limiting
* disabled-account enforcement
* role checks

Revoking a session invalidates the corresponding authenticated state rather than merely hiding the user interface.

---

## Login Rate Limiting

Repeated failed login attempts are subject to progressive rate limiting.

The current thresholds are:

```text
5 attempts  → 30 seconds
6 attempts  → 60 seconds
7 attempts  → 120 seconds
8+ attempts → 300 seconds
```

The relevant state is persisted in SQLite.

Successful authentication clears the applicable failure state.

This prevents a simple application restart from being used to bypass the login protection.

---

## Client Token Security

Each registered client has its own authentication token.

The server stores the token as a SHA-256 digest.

The original token is not required for normal server-side validation.

Token rotation allows administrators to invalidate an existing credential and issue a replacement.

This creates a clear lifecycle:

```text
Create
  │
  ▼
Use
  │
  ▼
Rotate
  │
  ▼
Old token invalid
```

---

## API Security

LUMS validates API input before performing state-changing operations.

Security controls include:

* authentication
* per-user permission authorization
* CSRF protection where applicable
* input validation
* package-name validation
* structured job actions
* parameterized database queries
* controlled error handling

The application does not use user-provided package names as unrestricted shell commands.

---

## SQL Injection Protection

Database operations use parameterized SQL statements.

User-controlled values are not directly concatenated into SQL queries.

This applies to areas such as:

* authentication
* client management
* user management
* package searches
* update jobs
* audit data
* result reporting

The goal is to keep data values separate from SQL instructions.

---

## SQLite Security Baseline

The current production SQLite configuration is:

```text
journal_mode = wal
busy_timeout = 5000
synchronous = 2
foreign_keys = ON
```

Foreign-key enforcement is explicitly enabled by the application for database connections.

The current configuration uses WAL mode.

The database is stored in the persistent Docker volume rather than inside the disposable application container filesystem.

---

## Job Recovery and Checkpointing

LUMS treats update jobs as persistent state machines.

A multi-package job may contain several individual package operations.

Each package item can reach its own result state.

If execution is interrupted, recovery can distinguish between:

```text
already successful
        │
        └── do not unnecessarily repeat

not completed
        │
        └── eligible for recovery
```

This reduces the risk of blindly repeating completed package operations after an interruption.

---

## Controlled Update Execution

LUMS deliberately limits the actions that can be requested through the update-job API.

Supported actions are:

```text
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

The server validates the action and relevant package information before creating the job.

The agent then maps the structured action to the appropriate package-manager operation.

This avoids turning the update system into a generic remote-command execution mechanism.

---

## Package Operations

Package operations are executed through the native package manager of the client.

### Installation

A validated package name is passed to the package-manager abstraction for installation.

### Removal

A validated package name is passed to the package-manager abstraction for removal.

### Package Update

A specific package can be updated when the client reports it as an available update.

### System Update

The system update operation delegates the update process to the native package manager.

All operations return structured results to the LUMS server.

---

## Package Manager Safety

LUMS treats the package manager as a privileged local component.

The agent therefore does not attempt to emulate package-manager behavior itself.

Instead, it:

1. validates the requested operation
2. selects the appropriate package-manager implementation
3. executes the controlled operation
4. captures the result
5. reports the result to the server

Distribution-specific behavior remains isolated inside the package-manager layer.

---

## Reboot Handling

Some package operations may require a reboot.

LUMS records reboot requirements as part of update-job results.

This allows administrators to distinguish between:

```text
Update completed
```

and:

```text
Update completed
Reboot required
```

The reboot requirement is therefore part of the operational state rather than being treated as an unrelated notification.

---

## Audit Logging

LUMS maintains an application audit trail for important administrative and security-relevant actions.

Examples include:

* authentication-related events
* client management
* token operations
* user management
* update-job creation
* security-sensitive state changes

Audit logging is separate from ordinary diagnostic logging.

Diagnostic logs help troubleshoot the application.

Audit records provide an administrative history of relevant actions.

---

## Security Hardening

The current deployment includes multiple layers of hardening.

### Container Hardening

The production container uses:

* non-root application execution
* read-only root filesystem
* dropped Linux capabilities
* `no-new-privileges`
* restricted temporary filesystems
* read-only secret mount
* dedicated persistent data volume

### Network Hardening

The application container is bound to loopback on the host:

```text
127.0.0.1:5050
```

The application port is therefore not directly exposed as a LAN service.

External access is handled through the HTTPS reverse proxy.

The firewall does not expose the internal application port.

### Transport Security

Administrative access is provided through HTTPS.

The reverse proxy handles external TLS termination.

HTTP requests are redirected to HTTPS.

### Secrets and Configuration

Sensitive runtime credentials are kept outside the application source tree.

The production secret is mounted into the container as a read-only secret file.

Repository and Docker build context rules prevent common backup, secret, database, and certificate artifacts from unintentionally entering the image build context.

### Dependency and Build Security

The production Python dependencies are pinned.

The production Python base image is pinned by digest.

The Docker build context is restricted through `.dockerignore`.

These controls improve build reproducibility and reduce accidental inclusion of sensitive files.

---

## Security Audit Status

The LUMS security review has covered the following areas:

* SQLite foreign-key enforcement
* SQLite runtime configuration
* update timeout and process handling
* login rate limiting
* API input validation
* session revocation
* client-token rotation
* offline/IP handling
* job recovery and checkpointing
* APT robustness
* Arch reboot detection
* unit and API result validation
* simulation testing
* continuous integration
* application and audit logging
* versioning and release handling
* RBAC
* session and CSRF security
* credential security
* dependency and build security
* Docker/container hardening
* secrets and build-context protection
* HTTP/transport security
* filesystem/runtime permissions
* network exposure
* repository artifact hygiene

The remaining documentation review is handled separately as part of the final release-readiness process.
La revisión de la documentación forma parte del mantenimiento continuo; esta guía no registra una fase del proyecto ligada a una rama ni un estado de lanzamiento en tiempo real.

---

## Pruebas e IC

LUMS includes automated tests covering core application behavior and security controls.

Run the complete test suite from the repository root:

```bash
./.venv-test/bin/pytest -q
```

The number of tests changes over time. The required result is that the complete
suite finishes successfully with no failures. The test suite includes coverage
for areas such as:

* authentication
* RBAC
* client management
* user management
* package search
* update jobs
* job-result validation
* security behavior
* API behavior

Continuous integration executes the automated test suite before changes are considered ready.

A successful test run is required, but tests are only one part of the release process.

The release process also requires:

```text
Implementation
    ↓
Security Review
    ↓
Documentation Review
    ↓
Full Test Suite
    ↓
CI
    ↓
Version
    ↓
Git Tag
    ↓
GitHub Release
```

---

## Development Status

LUMS is currently in active development.

The core management architecture, client execution model, package management, RBAC, security hardening, and recovery mechanisms are implemented.

The project is intentionally not considered a finished release merely because the application is functional.

Release readiness also requires the surrounding documentation and operational procedures to describe the same current system.

This is why documentation consistency is treated as part of the engineering process rather than as an afterthought.

## Sistemas soportados

LUMS is designed to manage Linux systems using supported native package managers.

### Debian / Ubuntu

Supported package-management stack:

```text
APT
dpkg
```

The client uses the native Debian package-management tooling for:

* package inventory
* update detection
* package search
* package installation
* package removal
* package updates
* system updates

### Arch Linux

Supported package-management stack:

```text
pacman
```

The client uses the native Arch package-management tooling for:

* package inventory
* update detection
* package search
* package installation
* package removal
* package updates
* system updates

---

## Client Requirements

A managed Linux client requires:

* a supported Linux distribution
* the LUMS agent
* network connectivity to the LUMS server
* a registered client token
* a working native package manager
* systemd for the timer/service-based execution components

The client does not require the LUMS server to directly access its package database.

The client performs local package operations and reports the results to the server.

---

## Pila tecnológica

### Server

* Python
* Flask
* Gunicorn
* SQLite
* HTML
* CSS
* JavaScript
* Nginx
* Docker

### Authentication and Security

* Argon2 password hashing
* server-side sessions
* CSRF protection
* role templates with per-user permissions
* SHA-256 client-token digests
* HTTPS
* audit logging

### Client

* Python
* systemd
* APT / dpkg
* pacman
* `loginctl` where idle-state information is available

---

## Estructura del proyecto

The repository is organized into separate server, client, frontend, and test components.

A simplified structure is:

```text id="1rq7v7"
LUMS/
├── agent/
│   ├── agent.py
│   └── package_manager.py
│
├── server/
│   ├── app.py
│   ├── migrations/
│   ├── static/
│   ├── templates/
│   └── ...
│
├── tests/
│   ├── test_rbac.py
│   ├── test_package_search.py
│   ├── test_job_result.py
│   └── ...
│
├── Dockerfile
├── docker-entrypoint.sh
├── .dockerignore
├── .gitignore
└── documentation
```

The exact repository layout may evolve as LUMS develops.

The architectural separation between server, agent, package-manager abstraction, frontend, and tests is intentional.

---

## Server Application

The Flask application provides the central LUMS API and web interface.

Its responsibilities include:

* authentication
* authorization
* session handling
* client management
* user management
* software inventory
* update inventory
* package search
* update jobs
* job-result handling
* audit logging
* database persistence

The application is served by Gunicorn inside the container.

Nginx provides the external HTTPS entry point.

---

## Agent

The LUMS agent is installed directly on managed Linux clients.

Current agent version:

```text id="w8p4wz"
1.7.0
```

The agent is responsible for the client-side part of the LUMS execution chain.

Its responsibilities include:

* reporting client state
* collecting installed software
* detecting available updates
* searching packages
* executing package operations
* reporting job results
* detecting reboot requirements
* handling idle-state information
* participating in job recovery

The agent does not provide an unrestricted remote shell.

---

## Package Manager Layer

The package-manager implementation isolates distribution-specific behavior from the rest of the agent.

Conceptually:

```text id="zq8xq3"
Agent
  │
  ▼
Package Manager Interface
  │
  ├── Debian / Ubuntu
  │      └── APT / dpkg
  │
  └── Arch Linux
         └── pacman
```

This allows the higher-level update-job system to work with structured operations without needing to know every distribution-specific command.

---

## Watcher

The LUMS execution watcher monitors jobs that are expected to execute on the client.

Current watcher version:

```text id="7k6w3s"
1.2.1
```

The watcher operates together with the agent and server-side job state.

This architecture allows LUMS to detect execution situations where a job remains pending or otherwise requires attention.

---

## systemd Integration

The client uses systemd for scheduled and controlled execution.

Relevant components include service and timer units for:

* client reporting
* update detection
* job execution/watching

This provides predictable execution without requiring a continuously running foreground process for every periodic operation.

The client agent can also be executed manually during installation and troubleshooting.

---

## Idle-Aware Execution

Idle-aware execution is designed to reduce interference with active users.

The current idle threshold is:

```text id="g8v0lq"
300 seconds
```

The client determines idle state using the available local session information.

Where supported, `loginctl` is used.

The agent distinguishes between:

```text id="6v3m4k"
confirmed idle
active
idle state unavailable
```

An unavailable idle state is not silently interpreted as idle.

This makes the execution decision explicit and diagnosable.

---

## Update Job Lifecycle

The complete lifecycle of an update job can be represented as:

```text id="h4d9kv"
Create
  │
  ▼
Validate
  │
  ▼
Persist
  │
  ▼
Claim
  │
  ▼
Execute
  │
  ├──────────────► SUCCESS
  │
  ├──────────────► FAILED
  │
  └──────────────► RECOVERY
                         │
                         ▼
                      Execute
```

A job is persisted before execution.

This means the server retains knowledge of the intended operation even if the client or application is interrupted.

---

## Job Types

LUMS currently supports structured update actions including:

```text id="v7r1f8"
INSTALL_PACKAGE
REMOVE_PACKAGE
UPDATE_PACKAGE
UPDATE_SYSTEM
```

These actions are intentionally limited.

LUMS is an update-management system, not a general-purpose remote-command framework.

---

## Package-Level Job State

Jobs containing multiple packages can track package-level progress.

For example:

```text id="v9w1sh"
Job #42

package-a → SUCCESS
package-b → SUCCESS
package-c → FAILED
package-d → PENDING
```

Recovery can therefore operate on the incomplete portions of the job rather than blindly repeating successful package operations.

---

## Job Recovery

Recovery is designed around persistent checkpoints.

The server maintains the job state.

The client reports package-level results.

If execution is interrupted, the server can determine which work has already completed and which work remains eligible for recovery.

The intended recovery principle is:

> **Continue from known state instead of assuming that nothing happened.**

---

## Result Validation

Client job results are validated before being accepted into persistent server state.

This protects the job state from malformed or incomplete result submissions.

Validation is applied to relevant fields such as:

* job identity
* execution state
* package result data
* error information
* reboot information

The result-processing layer therefore acts as another boundary between an authenticated client and persistent server state.

---

## User Management

User management requires the `users.manage` permission.

Authorized users can create users from a role template and customize the
individual permissions assigned to each account.

The current roles are:

```text id="2xqv79"
Administrator
Operator
Viewer
```

User-management actions are authenticated, permission-checked, validated,
protected against CSRF where applicable, and recorded in the audit trail.

---

## Client Management

Administrators can manage registered clients.

Client-management functions include:

* registration
* disabling
* token rotation
* client status inspection

Client authentication is independent for every registered client.

Disabling a client prevents it from continuing normal authenticated communication with the server.

---

## Update History

LUMS maintains persistent update-job state so that completed and failed operations remain visible after execution.

Authorized users can inspect the history of update operations according to their role.

The history is intended to provide operational context rather than merely showing the latest package inventory.

---

## Auditability

LUMS maintains two related but distinct forms of operational information:

### Application Logs

Used primarily for:

* diagnostics
* errors
* runtime behavior
* troubleshooting

### Audit Logs

Used primarily for:

* administrative actions
* security-relevant events
* changes to important state
* accountability

Keeping these concepts separate makes troubleshooting and administrative review easier.

---

## Testing Strategy

The LUMS test suite covers multiple layers of the application.

### Authentication

Tests cover authentication behavior, session handling, and security controls.

### RBAC

Tests verify that:

* Administrators can perform administrative actions
* Operators receive their permitted management functions
* Viewers remain read-only

### Package Management

Tests cover package-search behavior and package-management-related API handling.

### Update Jobs

Tests cover:

* job creation
* validation
* state transitions
* result handling
* recovery behavior

### Security

Tests cover security-sensitive application behavior and regression cases.

### Full Suite

Run the complete test suite from the repository root:

```bash
./.venv-test/bin/pytest -q
```

The test count changes as the project evolves; rely on the command's result,
not a fixed number printed in this document.

---

## Continuous Integration

The project uses continuous integration to run automated checks against changes.

The CI pipeline helps detect regressions before changes are treated as release-ready.

The development workflow is therefore:

```text id="v3n9k8"
Change
  ↓
Test
  ↓
Security Review
  ↓
Documentation Review
  ↓
CI
  ↓
Release Preparation
```

A successful CI run does not replace manual security or documentation review.

---

## Documentation

LUMS maintains separate documentation for different operational concerns.

### `README.md`

Project overview, architecture, features, security baseline, development status, and project direction.

### `install.md`

Installation, deployment, client setup, validation, upgrade, and removal procedures.

### `administration.md`

Routine administration, maintenance, backups, upgrades, operational procedures, and emergency administration.

### `security.md`

Security architecture, security controls, audit findings, hardening, and release-readiness security information.

### `telemetry.md`

Optional CPU and memory telemetry, agent configuration, data retention, security, and troubleshooting.

### `LUMS_Health_Dashboard.md`

What the authenticated health dashboard reports, how client status is classified, telemetry limits, backup-storage interpretation, and operational checks.

### `telemetry.md`

Telemetr?a opcional de CPU, memoria, disco, red, host y operaciones; configuraci?n del agente, retenci?n de datos, seguridad y soluci?n de problemas.

### `LUMS_Health_Dashboard.md`

Qu? informa el panel de estado autenticado, c?mo se clasifica el estado de los clientes, los l?mites de telemetr?a, la interpretaci?n del almacenamiento de copias de seguridad y las comprobaciones operativas.

### `LUMS_Infrastructure_Topology.md`

C?mo LUMS importa los clientes registrados, gestiona la infraestructura y sus dependencias, protege las ediciones de topolog?a e identifica posibles puntos comunes de fallo.

### `server/static/backup-restore.md`

Recuperaci?n cuidadosa de una copia de seguridad SQLite verificada mediante Docker, incluidas las comprobaciones de integridad y una copia alternativa de la base de datos activa.

### `docs/update-tools-package.md`

Contenido del artefacto descargable de herramientas de actualizaci?n, c?mo lo publica CI y las comprobaciones necesarias antes de utilizarlo en producci?n.

### `troubleshooting.md`

Diagnostic procedures for server, client, jobs, package management, authentication, database, container, and network problems.

### `LUMS_Optional_Theme_System.md`

Architecture and maintenance guidance for optional LUMS frontend themes.

The documentation is intentionally separated by responsibility so that operational instructions do not become mixed with security design or visual customization.

---

## Documentation Principle

Documentation is treated as part of the system.

A feature is not considered completely finished when the code works but the documentation still describes an older architecture.

The intended relationship is:

```text id="0m1m5u"
Implementation
      │
      ├── Tests
      ├── Security Review
      └── Documentation
               │
               ▼
          Release Ready
```

This is particularly important for security-sensitive deployment and administration procedures.

## Current Status

LUMS is an actively developed Linux update-management platform.

The current implementation includes:

* centralized client management
* software inventory
* update detection
* package search
* package installation and removal
* package-specific updates
* system updates
* persistent update jobs
* package-level job state
* job recovery
* reboot detection
* idle-aware execution
* client-token authentication
* token rotation
* administrative authentication
* role-based access control
* user management
* audit logging
* container hardening
* HTTPS transport
* automated testing
* continuous integration

The project is currently in the final documentation and release-readiness phase.
* gestión centralizada de clientes
* inventario de software
* detección de actualizaciones
* búsqueda de paquetes
* instalación y eliminación de paquetes
* actualizaciones específicas de paquetes
* actualizaciones del sistema
* trabajos de actualización persistentes
* estado de trabajo a nivel de paquete
* recuperación de trabajos
* detección de reinicio
* ejecución consciente de la inactividad
* autenticación por token de cliente
* rotación de tokens
* autenticación administrativa
* control de acceso basado en roles
* gestión de usuarios
* registro de auditoría
* endurecimiento del contenedor
* transporte HTTPS
* pruebas automatizadas
* integración continua
* telemetría opcional de CPU, memoria, disco, red, host y eventos
* topología de infraestructura basada en clientes registrados e inventario mantenido manualmente
* registros persistentes de alertas y endpoints para gestionar reglas, con las limitaciones descritas en `docs/LUMS_REALTIME_ALERTING_IMPLEMENTATION.md`

Esta lista es un inventario general, no una afirmación de que todas las funciones estén completas o de que el proyecto esté listo para publicarse. Los componentes opcionales pueden requerir instalación y configuración por separado, y algunas funciones tienen limitaciones documentadas. Consulta la revisión del código fuente y sus pruebas para conocer el comportamiento de una versión concreta.

---

## Security Status

The major security-review areas have been implemented and reviewed.

The current security baseline includes:

```text
Authentication
    ├── Argon2 password hashing
    ├── session handling
    ├── session revocation
    └── login rate limiting

Authorization
    ├── Administrator
    ├── Operator
    └── Viewer

Client Security
    ├── per-client tokens
    ├── SHA-256 token digests
    └── token rotation

API Security
    ├── input validation
    ├── CSRF protection
    ├── RBAC enforcement
    └── parameterized SQL

Runtime Security
    ├── non-root container
    ├── read-only root filesystem
    ├── dropped capabilities
    ├── no-new-privileges
    ├── restricted temporary filesystems
    └── protected secret mount

Network Security
    ├── HTTPS
    ├── reverse proxy
    ├── loopback application binding
    └── firewall restrictions
```

Security is treated as an ongoing engineering responsibility rather than a one-time checklist.

---

## Release Status

LUMS does not currently claim a stable production release version.

There is currently:

* no final semantic version
* no stable release tag
* no GitHub Release

The project deliberately follows the release sequence:
## Proceso de publicación

```text id="f3c4y9"
Implementation
      ↓
Security Review
      ↓
Documentation Review
      ↓
Full Test Suite
      ↓
CI
      ↓
Version Assignment
      ↓
Git Tag
      ↓
GitHub Release
```

The first official release should only be created after the current implementation, security review, documentation, and regression testing are considered complete.
La disponibilidad de versiones y etiquetas puede cambiar sin que se actualice esta documentación; consulta la página Releases del repositorio y sus etiquetas para conocer el estado actual. Una versión solo debe publicarse cuando se hayan completado la implementación, la revisión de seguridad, la documentación y las pruebas de regresión correspondientes a esa revisión.

---

## Roadmap

The roadmap is intentionally focused on stability and maintainability rather than adding features without completing the existing foundation.

### Current Phase

* complete documentation review
* remove remaining documentation inconsistencies
* close documentation audit work
* perform final full test run
* verify CI
* prepare release version
* create the first official Git tag
* publish the first GitHub Release

### Future Development

Potential future work may include:
Esta guía no registra una fase del proyecto ligada a una rama o a un plazo. El trabajo futuro, una vez seleccionado y verificado, puede incluir:

* additional Linux distributions
* additional package-manager backends
* further UI improvements
* additional reporting capabilities
* expanded operational automation
* additional security controls
* further test coverage

Future features should preserve the existing architectural boundaries.

---

## What LUMS Is Not

LUMS is intentionally not designed as:

* a general-purpose remote shell
* a replacement for APT, dpkg, or pacman
* a full configuration-management platform
* an endpoint-management suite for every operating system
* a cloud-only service
* an uncontrolled command-execution framework

LUMS focuses on a narrower problem:

> **Controlled Linux software and update management with persistent state and auditability.**

---

## Development Philosophy

LUMS follows a simple development cycle:

```text id="8a0mve"
Build
  ↓
Test
  ↓
Secure
  ↓
Document
```

A feature is not considered complete simply because it works in the developer environment.

It should also be:

* tested
* security-reviewed
* documented
* reproducible
* understandable
* recoverable where appropriate

---

## Change Philosophy

Changes should be made deliberately.

A typical change should answer:

1. What problem does this solve?
2. Which component should own the change?
3. Does the change affect security?
4. Does it affect persistent state?
5. Does it affect clients?
6. Does it require documentation changes?
7. Which tests prove that existing functionality still works?

This reduces the risk of fixing one part of the system while silently breaking another.

---

## Development Workflow

The preferred development workflow is:

```text id="r8u6o1"
Understand
   ↓
Implement
   ↓
Test
   ↓
Inspect
   ↓
Harden
   ↓
Document
   ↓
Regression Test
```

Security-sensitive changes receive additional verification before being considered complete.

---

## Repository

The project repository is hosted on GitHub:

**NovaForgeCtrl/LUMS**

The repository contains the application source code, client components, tests, container configuration, and project documentation.

---

## Documentation Set

The current documentation set consists of:

```text id="0xw7cy"
README.md
install.md
administration.md
security.md
troubleshooting.md
telemetry.md
LUMS_Optional_Theme_System.md
```

Each document has a defined purpose.

The README provides the project-level overview.

The installation guide explains deployment.

The administration guide explains ongoing operation.

The security guide documents the security architecture and audit state.

The troubleshooting guide provides diagnostic procedures.

The optional theme document covers frontend theme architecture.

---

## License

LUMS is released under the MIT License.

The license is intended to keep the project open and accessible while allowing use, modification, and redistribution under the terms of the license.

See the repository license file for the complete legal text.

---

## Community and Contributions

LUMS is an open-source project and contributions are welcome.

Useful contributions can include:

* bug reports
* security reports
* documentation improvements
* tests
* package-manager support
* frontend improvements
* backend improvements
* deployment improvements

Contributions should preserve the project's architectural and security principles.

---

## Security Reports

Security issues should not be treated like ordinary feature requests.

When reporting a security problem, provide enough information to reproduce and understand the issue without unnecessarily exposing sensitive information.

Security-related changes should be reviewed carefully before being merged.

---

## Project Identity

LUMS is built around a simple idea:

> **Linux update management without the noise.**

The project does not attempt to hide complexity by pretending that Linux package management is simple.

Instead, it makes the relevant state visible:

```text id="q2j5r0"
What is installed?
        ↓
What can be updated?
        ↓
What should change?
        ↓
Who requested it?
        ↓
What actually happened?
        ↓
What state remains?
```

That information is the foundation of controlled update management.

---

## Final Architecture

At its highest level, LUMS can be understood as five layers:

```text id="7b4p6n"
┌───────────────────────────────────────────────┐
│                    UI                         │
│       Human interaction and visibility        │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                    API                        │
│    Authentication, authorization, validation  │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                  Persistence                   │
│       Jobs, clients, users, results, audit   │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│                    Agent                      │
│      Local execution and system reporting     │
└───────────────────────┬───────────────────────┘
                        │
┌───────────────────────▼───────────────────────┐
│              Native Linux Tools               │
│              APT / dpkg / pacman             │
└───────────────────────────────────────────────┘
```

Each layer has a specific responsibility.

The UI provides interaction.

The API enforces policy.

SQLite provides persistent state.

The agent performs controlled client-side execution.

The native package manager performs the actual system change.

---

## Final Principle

LUMS is built around one central principle:

> **Observe the system. Control the change. Record the result.**

That principle applies to the software architecture, update execution, security model, recovery mechanisms, and documentation.

**Gestión de actualizaciones de Linux sin ruido.**