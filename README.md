# Eventide App

**Una aplicación multiplataforma para descubrir, organizar y participar en eventos educativos.**

Eventide conecta a estudiantes, docentes y administradores con las actividades de su centro. La aplicación ofrece una experiencia compartida entre plataformas y consume una API REST propia que gestiona los usuarios, la visibilidad y las inscripciones.

[Proyecto completo y arquitectura](https://github.com/IvaBagba/Eventide) · [Backend REST](https://github.com/IvaBagba/Eventide_Api)

`Kotlin 2.3.20` · `Compose Multiplatform 1.10.3` · `Material 3` · `Ktor 3.4.3` · `Voyager`

## Funcionalidades actuales

| Participante | Administrador |
| --- | --- |
| Inicio y cierre de sesión | Inicio y cierre de sesión |
| Listado personalizado de eventos | Consulta de todos los eventos |
| Detalle con fecha, hora, lugar, estado y colectivos | Creación y edición mediante formularios |
| Inscripción y baja con la lista abierta | Eliminación con confirmación |
| Visualización del número de inscritos | Configuración de estados y etiquetas |

La aplicación solicita el catálogo de estados y colectivos al backend, de forma que los formularios utilizan los valores definidos en la API. Incluye indicadores de carga, mensajes de error y confirmaciones para acciones relevantes.

## Flujo principal

```mermaid
flowchart TD
    S[Splash] --> L[Inicio de sesión]
    L --> M[Listado de eventos]
    M --> D[Detalle del evento]
    D --> R[Inscripción o baja]
    D --> E[Editar o eliminar - ADMIN]
    M --> C[Crear evento - ADMIN]
    R --> M
    C --> M
    E --> M
```

El perfil recibido tras el login alimenta la pantalla principal. La interfaz adapta las acciones visibles a los roles `ADMIN` y `USER`; la API es responsable de aplicar las reglas del dominio. Los cambios de inscripción actualizan los datos del evento en la interfaz.

## Arquitectura

La mayor parte de la interfaz y la lógica de cliente reside en `commonMain`. El proyecto separa pantallas, clases de estado (ViewModels propios), DTO y acceso HTTP.

```mermaid
flowchart LR
    UI[Compose UI<br/>Material 3] --> VM[ViewModels]
    VM --> API[EventApiService]
    API --> K[Ktor Client<br/>JSON]
    K -->|REST| B[Eventide API]
```

| Módulo o paquete | Responsabilidad |
| --- | --- |
| [composeApp](composeApp) | Aplicación compartida y configuración de los targets |
| [commonMain](composeApp/src/commonMain) | UI, lógica de presentación, recursos y datos compartidos |
| [ui](composeApp/src/commonMain/kotlin/com/ivabagba/eventide_app/ui) | Splash, login, listado, detalle, creación y edición |
| [viewModel](composeApp/src/commonMain/kotlin/com/ivabagba/eventide_app/viewModel) | Estado de pantallas, validación y operaciones asíncronas |
| [data/api](composeApp/src/commonMain/kotlin/com/ivabagba/eventide_app/data/api) | Cliente HTTP y servicio REST |
| [iosApp](iosApp) | Punto de entrada nativo de iOS |

La navegación utiliza Voyager (versión efectiva `1.1.0-beta02` declarada en el módulo). La comunicación se realiza mediante Ktor, serialización Kotlinx y corrutinas. Los formularios comparten el contrato de eventos del backend.

### Plataformas

| Target configurado | Tecnología o requisito |
| --- | --- |
| Android | SDK 36, mínimo 24; motor Ktor OkHttp |
| Desktop | JVM; motor Ktor CIO |
| iOS | ARM64 dispositivo y simulador; requiere macOS y Xcode |
| Web | JavaScript y Kotlin/Wasm |

Los targets están definidos en Gradle; eso no implica que todos tengan el mismo grado de validación o estén publicados. En particular, se debe verificar la configuración del cliente HTTP en iOS y Web y la compatibilidad de cada distribución.

## Ejecutar el proyecto

### Requisitos

- JDK 17 para el entorno Gradle (el código Android tiene objetivo JVM 11).
- Android Studio o IntelliJ IDEA con soporte Kotlin Multiplatform.
- Android SDK 36 para compilar Android.
- Xcode y macOS para iOS.
- Conexión con una instancia de [Eventide API](https://github.com/IvaBagba/Eventide_Api).

```bash
git clone https://github.com/IvaBagba/Eventide_App.git
cd Eventide_App
```

### Conexión con la API

La URL base se configura actualmente en [EventApiService.kt](composeApp/src/commonMain/kotlin/com/ivabagba/eventide_app/data/api/EventApiService.kt), en la propiedad `serverUrl`. El código referencia el despliegue de Railway y contiene una alternativa de desarrollo local.

Para trabajar con el backend local, configura ese valor según el dispositivo:

| Cliente | URL de desarrollo orientativa |
| --- | --- |
| Desktop o navegador en el mismo equipo | `http://localhost:8081` |
| Emulador Android | `http://10.0.2.2:8081` |
| Dispositivo físico | Dirección accesible de la máquina donde se ejecuta la API |

Ajusta el puerto a la configuración del backend. El uso de HTTP local puede exigir una configuración de red de desarrollo específica del sistema. En Web, revisa CORS y el protocolo del frontend. No es necesario conservar cambios locales de URL en el repositorio: su externalización por entorno está en el roadmap.

### Compilar y ejecutar

| Plataforma | Comando (macOS / Linux) |
| --- | --- |
| Android | `./gradlew :composeApp:assembleDebug` |
| Desktop | `./gradlew :composeApp:run` |
| Web JS | `./gradlew :composeApp:jsBrowserDevelopmentRun` |
| Web Wasm | `./gradlew :composeApp:wasmJsBrowserDevelopmentRun` |
| iOS | Abrir `iosApp` en Xcode y ejecutar el target correspondiente |

En Windows sustituye `./gradlew` por `gradlew.bat` (o `.\gradlew.bat` en PowerShell). Para Android, instala el APK de depuración o usa el botón Run del IDE.

El módulo Desktop también declara empaquetado nativo DMG, MSI, DEB y EXE. La generación y firma de paquetes se realizará y verificará por plataforma.

## Roadmap

La siguiente etapa busca convertir el prototipo académico en una aplicación más consistente, mantenible y preparada para distintos dispositivos. El roadmap describe mejoras pendientes y propuestas futuras, coordinadas con la API.

| Fase | Prioridad | Objetivo |
| --- | --- | --- |
| 01 · Consolidación | Alta | Estado, sesión, errores y estabilidad |
| 02 · Experiencia | Alta | Rendimiento, accesibilidad y multiplataforma |
| 03 · Producto | Media | Agenda, notificaciones y participación |
| 04 · Distribución | Media | Pruebas, builds y publicación |

### 01 · Arquitectura y estabilidad
- [ ] Centralizar el cliente Ktor y gestionar su ciclo de vida en lugar de instanciarlo por pantalla.
- [ ] Vincular las corrutinas al ciclo de vida de los ViewModels y cancelar operaciones obsoletas.
- [ ] Unificar estados de UI (carga, éxito, vacío y error) y gestión de respuestas HTTP.
- [ ] Incorporar una capa de repositorio para aislar la UI de la red y facilitar pruebas.
- [ ] Externalizar la URL base y adaptar la sesión al nuevo sistema de autenticación de la API, con almacenamiento seguro.

### 02 · Experiencia y rendimiento
- [ ] Adaptar navegación y layouts específicamente a móviles, tablets y escritorio.
- [ ] Optimizar listas de eventos con carga diferida, paginación y búsqueda.
- [ ] Añadir filtros por estado, fecha y categoría, con un acceso directo a las inscripciones propias.
- [ ] Mejorar accesibilidad semántica, navegación mediante teclado, contraste y tamaños de texto.
- [ ] Unificar componentes de formularios, validación de fechas y feedback visual.
- [ ] Revisar dependencias preliminares, motores Ktor y configuración de red en cada plataforma.

### 03 · Nuevas funcionalidades
- [ ] Agenda personal y vista de calendario con exportación de actividades.
- [ ] Recordatorios y notificaciones ante cambios de estado o fechas.
- [ ] Visualización de aforo disponible y lista de espera.
- [ ] Historial de actividades e inscripciones, con información de asistencia.
- [ ] Panel de gestión de participantes y métricas agregadas para administradores.
- [ ] Caché de lectura y experiencia sin conexión para consultar información previamente cargada; gestionar las escrituras de forma explícita al recuperar conexión.

### 04 · Pruebas y distribución
- [ ] Incorporar pruebas unitarias de estado y validación, pruebas de UI y pruebas contra un servidor simulado.
- [ ] Automatizar builds y pruebas con CI, empezando por Android, JVM y Web.
- [ ] Verificar la paridad funcional entre targets y establecer una matriz de compatibilidad.
- [ ] Preparar paquetes firmados y un proceso de versionado y releases.
- [ ] Documentar capturas actualizadas de cada flujo y publicar una demostración cuando la API esté preparada.

## Desarrollo coordinado

Las reglas de negocio —visibilidad, estados e inscripciones— pertenecen a [Eventide API](https://github.com/IvaBagba/Eventide_Api). La app se ocupa de presentar sus datos y facilitar la interacción; las futuras funcionalidades dependientes del backend se implementarán con contratos acordados en ambos repositorios.

**Autor:** [Iván Baguena](https://github.com/IvaBagba).
