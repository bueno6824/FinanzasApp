# FinanzasApp

Aplicación Android de finanzas personales para gestionar ingresos y gastos,
con persistencia local, dashboard, filtros y respaldo/restauración de datos.

## Funciones

- Gestión de ingresos y gastos (CRUD de movimientos).
- Persistencia local de datos con Room y SQLite.
- Dashboard con gráficas y filtros.
- Respaldo y restauración de datos.

## Tecnologías

- Kotlin
- Android Studio
- Room y SQLite
- Gradle
- Git / GitHub

## Arquitectura

El proyecto sigue el patrón **DAO–Repository–ViewModel**, que separa la app en capas:

- **DAO (Data Access Object):** define las operaciones sobre la base de datos (consultas, inserciones, actualizaciones y borrados) usando Room.
- **Repository:** actúa como intermediario entre la fuente de datos y el resto de la app, de modo que la interfaz no depende directamente de la base de datos.
- **ViewModel:** prepara y mantiene los datos que muestra la interfaz, sobreviviendo a cambios de configuración como la rotación de pantalla.

Esta separación hace el código más fácil de mantener y de probar, porque cada capa tiene una sola responsabilidad.

## Cómo correr el proyecto

1. Clona el repositorio:

   ```bash
   git clone https://github.com/bueno6824/FinanzasApp.git
   ```

2. Ábrelo en Android Studio.
3. Sincroniza Gradle y ejecuta la app en un emulador o dispositivo físico.

## Estado del proyecto

En desarrollo.

## Autor

Miguel Ángel Bueno Montelongo — Estudiante de Ingeniería en Sistemas
Computacionales (UVEG). León, Guanajuato, México.

- GitHub: https://github.com/bueno6824
- Portafolio: https://bueno6824.github.io/miguel-bueno-portafolio.github.io/
