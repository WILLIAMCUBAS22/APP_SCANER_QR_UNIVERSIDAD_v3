#  Lector QR Python (Android)

Aplicación Android para escanear códigos QR y gestionar un historial de registros, desarrollada con **Kotlin**, **Room**, **ZXing**, y **Material Design 3**.  
Diseño visual inspirado en el **modo oscuro de Facebook**.

---

##  Características principales
- Escaneo de códigos QR y de barras con cámara integrada.
- Guardado automático de resultados en base de datos local (Room).
- Historial de escaneos con opciones de búsqueda, compartir y exportar.
- Panel de ajustes para borrar historial y cambiar preferencias.
- Interfaz moderna con animaciones y tema oscuro.

---

##  Tecnologías utilizadas
| Componente | Descripción |
|-------------|-------------|
| **Kotlin** | Lenguaje principal del proyecto |
| **ZXing** | Librería para lectura de códigos QR |
| **Room** | Persistencia local con base de datos SQLite |
| **Material Design 3** | Interfaz moderna y adaptable |
| **Coroutines** | Manejo asíncrono de operaciones |
| **RecyclerView / CardView** | Visualización del historial |

---

## Estructura del proyecto
com.example.lectorqrpython/
│
├── ui/
│   ├── MainActivity.kt
│   ├── ScanFragment.kt
│   ├── HistoryFragment.kt
│   ├── SettingsFragment.kt
│   ├── HistoryAdapter.kt
│   ├── HistoryItem.kt
│
├── data/
│   ├── HistoryDao.kt
│   ├── HistoryDatabase.kt
│   ├── HistoryEntity.kt
│
└── res/
├── layout/
├── drawable/
├── color/
├── anim/
└── menu/

///////////////////////////////////////////////////
## Instalación y ejecución
1. Clona el repositorio:
   ```bash
   git clone https://github.com/tuusuario/lectorqrpython.git

2.Abre el proyecto en Android Studio.

3.Sincroniza las dependencias de Gradle.

4.Ejecuta la app en un dispositivo físico o emulador.

///////////////////////////////////////////////
Funcionamiento general
El usuario inicia la app y selecciona Escanear QR.

Se activa la cámara y se procesa el código con ZXing.

Si el código es válido, se guarda en Room y se muestra confirmación.

El usuario puede consultar el Historial, compartir o borrar registros.

En Ajustes, puede limpiar datos o cambiar preferencias.

////////////////////////////////////////////
Tema visual

Fondo: #18191A

Superficies: #242526

Texto principal: #E4E6EB

Acento azul: #2D88FF

///////////////////////////////////////////////
Licencia
Proyecto bajo licencia Apache 2.0
https://www.apache.org/licenses/LICENSE-2.0
//////////////////////////////////////////////
 Autor
Bellzebu 1 (William cubas)

-GitHub WILLIAMCUBAS22
Bellzebu1 https://github.com/WILLIAMCUBAS22

/////////////////////////////////////////////////

//1. Funciones Principales de la App
La aplicación está diseñada como un Sistema de Asistencia de Empleados basado en escaneo de códigos.
•
Escaneo Inteligente (ScanFragment):
◦
Modos de Escaneo: Posee tres modos seleccionables: QR, Barcode y URL.
◦
Parseo Automático: Detecta y extrae información específica de empleados como Nombre, DUI, ISSS, Cargo y Código de Empleado desde una cadena de texto plana o formateada.
◦
Acciones Automáticas: En modo URL, abre enlaces automáticamente en el navegador.
◦
Feedback Inmediato: Emite un pitido (ToneGenerator) y vibración al detectar un código exitoso.
◦
Confirmación Visual: Muestra un diálogo personalizado con animaciones que se cierra automáticamente tras 2 segundos para permitir el flujo continuo de escaneo.

Gestión de Historial (HistoryFragment):
◦
Visualización: Lista todos los registros guardados en una RecyclerView.
◦
Búsqueda en Tiempo Real: Filtro dinámico por nombre o contenido del código.
◦
Selección Múltiple: Permite marcar varios registros para acciones en lote.
◦
Exportación y Compartido:
▪
Genera archivos CSV para reportes de asistencia.
▪
Permite compartir los datos como texto plano.
▪
Vista previa de datos en formato de tabla monoespaciada.
◦
Borrado Selectivo: Opción para eliminar registros específicos o todos a la vez.
•
Configuración (SettingsFragment):
◦
Control de preferencias (como habilitar/deshabilitar apertura de links).
◦
Opción de limpieza total de la base de datos.

2. Tecnologías y Librerías Aplicadas
La app utiliza un stack moderno de desarrollo Android Nativo con Kotlin:
•
Lenguaje: Kotlin (JVM 11).
•
Arquitectura:
◦
Single Activity Architecture (MainActivity gestiona fragmentos).
◦
Uso de ViewBinding para una interacción segura con las vistas.
◦
Navegación personalizada con animaciones de transiciones (FragmentTransaction).
•
Librerías de Terceros:
◦
ZXing (Zebra Crossing): zxing-android-embedded:4.3.0 para el motor de escaneo de cámara.
◦
Gson: Para el manejo y serialización de datos JSON (si se requiere).
Android Jetpack:
◦
Room Database: Persistencia local de datos con una base de datos SQLite gestionada mediante entidades y DAOs.
◦
Corrutinas (Kotlin Coroutines): Para operaciones en segundo plano (consultas a DB, exportación de archivos) sin bloquear la interfaz de usuario.
◦
Lifecycle Scope: Gestión automática del ciclo de vida para evitar fugas de memoria en procesos asíncronos.
◦
Material Design 3 (M3): Uso de componentes modernos como FloatingActionButton, MaterialSwitch y botones con estilos actualizados.
 Componentes Técnicos Relevantes
•
Base de Datos (HistoryDatabase): Almacena objetos HistoryEntity con campos: id, nombre, dui, isss, cargo, codigoEmpleado, fecha, hora y rawContent.
•
Manejo de Permisos: Gestión dinámica del permiso de cámara en tiempo de ejecución.
•
Interfaz Adaptativa: Manejo de WindowInsets para que el diseño respete las barras de sistema (status bar) y ofrezca una experiencia "edge-to-edge".
•
Animaciones: Uso de AnticipateOvershootInterpolator para menús flotantes dinámicos y estilos XML para diálogos.


