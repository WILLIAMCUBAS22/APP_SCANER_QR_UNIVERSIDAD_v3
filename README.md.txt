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


