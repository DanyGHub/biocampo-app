# BioCampo (v2.0.0)

Sistema Móvil Offline-First para Registro de Avistamientos de Biodiversidad en Entornos Naturales.
Desarrollado en Flutter siguiendo el ciclo **OpenUP-TSP** y el marco ágil **SCRUM-XP (Metodología CAMP)** para la materia *Metodologías de Desarrollo de Sistemas* (9º ISC · UAA).

## Funcionalidades Implementadas (Incremento Final · v2.0.0)

### Núcleo Base (OpenUP-TSP)
- **Persistencia Transaccional Local**: SQLite con modo `WAL` e integridad referencial (`PRAGMA foreign_keys = ON`) + almacenamiento adaptativo persistente para Web (`SharedPreferences`).
- **Autenticación Offline JWT (RFC 7519)**: Firma simétrica HMAC-SHA256, hashing de contraseñas con Salt (`SHA-256`) y restauración automática de sesión.
- **Telemetría GNSS Real**: Captura de coordenadas WGS84, altitud, precisión radial (`RNF-05 <= 5 m`) y formato cartográfico DMS.
- **CRUD Seguro con Bloqueos de Confirmación**: Edición y eliminación de avistamientos protegidas mediante confirmación explícita.

### Sprint 1 (Incremento 1 · `HU-01` a `HU-04`)
- **HU-01**: Captura fotográfica interactiva con permisos multimedia, compresión adaptativa (<= 350 KB) y visualización fija en reportes con visor ampliable.
- **HU-02**: Autocompletado taxonómico offline bajo estándar **Darwin Core** (< 20 ms) con detección de especies protegidas NOM-059-SEMARNAT.
- **HU-03**: Exportación tabular local a **CSV RFC 4180** (UTF-8) con respeto a ofuscación de especies protegidas.
- **HU-04**: Captura ergonómica One-Hand de variables ecológicas de microhábitat (sustrato, estrato, condición) con validación segura.

### Sprint 2 (Incremento 2 · `HU-05` a `HU-07`)
- **HU-05**: Visor cartográfico real (`flutter_map` + `latlong2` con capas Esri Street, Topográfico y Satelital), control estricto de permisos de ubicación y conectividad a internet.
- **HU-06**: Cola transaccional **FIFO** sin duplicados (`SyncQueueService`) y monitoreo reactivo de red (`NetworkStatusService`).
- **HU-07**: Protección criptográfica **AES-256-GCM** (`pointycastle`) de coordenadas de especies protegidas, ofuscación radial (`±5 km`) y control de acceso por rol (`Revelar Exactas`).

## Credenciales de Evaluación Académica

- **Usuario:** `docente_eval`
- **Contraseña:** `BioCampo2026!`
- **Despliegue Web:** https://danyghub.github.io/biocampo-app/
- **Releases / APK Android:** https://github.com/DanyGHub/biocampo-app/releases

## Verificación y Compilación

```bash
flutter analyze
flutter test
flutter build web --release --no-wasm-dry-run --base-href "/biocampo-app/"
flutter build apk --release --no-tree-shake-icons
```
