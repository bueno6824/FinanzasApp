# FinanzasApp

Aplicación Android de finanzas personales desarrollada en Kotlin para registrar ingresos y gastos, consultar el comportamiento del dinero por categoría y generar reportes sin depender de una cuenta ni de una conexión a internet.

**Versión publicada:** v1.0.0 · **Android mínimo:** 8.0 (API 26) · **Datos:** locales, con Room/SQLite

## Funciones

- Registro, consulta, edición y eliminación de movimientos de ingresos y gastos.
- Organización de cada movimiento por fecha, categoría, descripción y monto.
- Dashboard con gráfica circular de ingresos o gastos por categoría.
- Resumen por categoría y filtros por fecha, incluidos hoy, semana y mes actual.
- Exportación a Excel (`.xlsx`) de los movimientos correspondientes al filtro activo, con opción para compartir el archivo generado.
- Respaldo y restauración de movimientos mediante un archivo JSON versionado.
- Recordatorio diario para registrar movimientos, programado con WorkManager.
- Tema claro, oscuro o según la configuración del sistema, con preferencia guardada en el dispositivo.
- Persistencia local con Room y SQLite: la información principal permanece en el teléfono.

## Tecnologías

### Lenguaje e interfaz

- Kotlin
- Android Views con View Binding
- Material Design
- RecyclerView
- Navigation Component

### Arquitectura y estado

- AndroidViewModel
- LiveData
- StateFlow
- Corrutinas de Kotlin

### Datos y utilidades

- Room y SQLite
- KSP para el procesamiento de anotaciones de Room
- MPAndroidChart para las gráficas
- Apache POI para la exportación a Excel
- WorkManager para el recordatorio diario
- MediaStore para guardar respaldos y reportes en Descargas

### Herramientas

- Android Studio
- Gradle con Kotlin DSL
- JDK 17
- Git y GitHub

## Arquitectura

El proyecto sigue el patrón **DAO–Repository–ViewModel**, con una separación clara entre interfaz, estado y acceso a datos:

```text
Interfaz (Fragments)
        ↓
ViewModel y estado observable
        ↓
Repository
        ↓
DAO
        ↓
Room / SQLite
```

- **Interfaz:** los fragments presentan el dashboard, el registro de movimientos y el libro mayor, y envían las acciones del usuario al ViewModel.
- **ViewModel:** mantiene el filtro de fechas, combina los movimientos con ese filtro y prepara los resúmenes por categoría mediante LiveData y StateFlow.
- **Repository:** centraliza el acceso a los movimientos y evita que la interfaz dependa directamente del DAO.
- **DAO (Data Access Object):** define las operaciones de inserción, actualización, eliminación y consulta sobre la base de datos usando Room.
- **Room / SQLite:** almacena localmente los movimientos y permite consultarlos de forma persistente entre sesiones.

Esta organización mantiene cada responsabilidad en una capa concreta y facilita mantener o ampliar la aplicación sin mezclar la lógica de presentación con la persistencia.

## Cómo correr el proyecto

### Requisitos

- Android Studio
- JDK 17
- Un emulador o dispositivo físico con Android 8.0 (API 26) o superior

### Pasos

1. Clona el repositorio:

   ```bash
   git clone https://github.com/bueno6824/FinanzasApp.git
   ```

2. Abre la carpeta del proyecto en Android Studio.
3. Espera a que Gradle sincronice las dependencias.
4. Selecciona un emulador o dispositivo compatible y ejecuta la aplicación.

También puedes compilar una versión de depuración desde la terminal:

```bash
./gradlew assembleDebug
```

En Windows:

```powershell
.\gradlew.bat assembleDebug
```

## Descargar e instalar el APK

Puedes descargar el APK firmado de la [release v1.0.0](https://github.com/bueno6824/FinanzasApp/releases/tag/v1.0.0). Requiere Android 8.0 (API 26) o superior.

1. Descarga el archivo `app-release.apk` desde la release.
2. Ábrelo en tu dispositivo Android.
3. Si Android muestra un aviso de fuente desconocida, permite la instalación para completar el proceso. Este aviso es habitual en aplicaciones distribuidas fuera de Google Play.

Los movimientos se guardan localmente en el dispositivo. Los respaldos JSON y los reportes de Excel generados por la aplicación se guardan en la carpeta `Descargas/FinanzasApp` en las versiones compatibles de Android.

## Estado del proyecto

La versión **v1.0.0** está publicada como APK firmado en GitHub Releases. FinanzasApp es un proyecto personal en evolución, desarrollado para aplicar de forma práctica arquitectura Android, persistencia local, visualización de datos y exportación de reportes.

## Autor

**Miguel Ángel Bueno Montelongo**  
Ingeniería en Sistemas Computacionales, UVEG · León, Guanajuato, México

- GitHub: https://github.com/bueno6824
- Portafolio: https://bueno6824.github.io/miguel-bueno-portafolio.github.io/
