# AGENTS.md - LectorQRPython Android App

## Architecture Overview
- **Single Activity Architecture**: MainActivity hosts fragments via BottomNavigationView (Scan, History, Settings)
- **Fragment Navigation**: Manual fragment replacement in MainActivity, no Navigation Component
- **Data Layer**: Room database for scan history (HistoryEntity: id, code, dateTime)
- **UI Framework**: Traditional Views (no Compose usage despite dependency)
- **QR Scanning**: ZXing Embedded library with DecoratedBarcodeView for single-shot scanning

## Key Patterns
- **Database Access**: Singleton RoomDatabase instance, suspend DAO methods called via lifecycleScope.launch()
- **Permission Handling**: Camera permission requested in ScanFragment.onCreateView()
- **History Management**: RecyclerView with real-time search filtering by QR code content
- **Scan Flow**: Decode → Save to DB → Play beep → Show dialog → Restart scan
- **Package Structure**: Intended ui.scan/ui.history/ui.settings packages, but source files placed flat in com.example.lectorqrpython/

## Build & Dependencies
- **Version Catalogs**: Dependencies managed in gradle/libs.versions.toml
- **Key Libraries**: ZXing (4.3.0) for QR, Room (2.8.4) for DB, Compose BOM (2024.11.00) unused
- **Build Commands**: `./gradlew assembleDebug` or `./gradlew build`
- **Min SDK**: 24, Target SDK: 35, JVM: 11

## Developer Workflows
- **Testing**: No unit/integration tests present
- **Debugging**: Standard Android Studio debugging, logcat for QR decode results
- **Code Style**: kotlin.code.style=official in gradle.properties
- **Resource Naming**: Spanish labels (e.g., "Escanear", "Historial")

## Conventions
- **Database Naming**: history_db, table "history"
- **Date Format**: "dd/MM/yyyy HH:mm:ss" for scan timestamps
- **Dialog Animations**: Custom R.style.DialogAnimation for scan confirmation
- **Insets Handling**: Manual WindowInsetsCompat for status bar padding in ScanFragment</content>
<parameter name="filePath">C:\Users\JC\AndroidStudioProjects\LECTORQRPYTHON_version_2\AGENTS.md
