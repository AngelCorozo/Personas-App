# 📱 Personas App - Registro de Personas

App Flutter con arquitectura en capas (Clean Architecture) para registrar, editar y eliminar personas.

---

## 🏗️ Arquitectura en Capas

```
lib/
├── core/                          # Núcleo transversal
│   ├── constants/                 # Constantes y validadores
│   ├── di/                        # Inyección de dependencias (GetIt)
│   └── theme/                     # Tema de la app
│
├── domain/                        # 🔵 CAPA DE DOMINIO (reglas de negocio)
│   ├── entities/
│   │   └── persona.dart           # Entidad pura
│   ├── repositories/
│   │   └── persona_repository.dart # Contrato/interfaz
│   └── usecases/
│       └── persona_usecases.dart  # Casos de uso (CRUD)
│
├── data/                          # 🟡 CAPA DE DATOS
│   ├── datasources/
│   │   └── persona_local_datasource.dart  # SQLite
│   ├── models/
│   │   └── persona_model.dart     # Modelo con serialización
│   └── repositories/
│       └── persona_repository_impl.dart   # Implementación
│
└── presentation/                  # 🟢 CAPA DE PRESENTACIÓN
    ├── blocs/                     # BLoC (eventos, estados, lógica)
    │   ├── persona_bloc.dart
    │   ├── persona_event.dart
    │   └── persona_state.dart
    ├── pages/                     # Pantallas
    │   ├── home_page.dart
    │   ├── persona_form_page.dart
    │   └── persona_detail_page.dart
    └── widgets/                   # Componentes reutilizables
        ├── persona_avatar.dart
        ├── search_bar_widget.dart
        └── stats_header.dart
```

---

## ✨ Funcionalidades

- ✅ **Crear** nueva persona con todos sus datos
- ✅ **Listar** todas las personas con búsqueda en tiempo real
- ✅ **Ver detalle** completo de cada persona
- ✅ **Editar** información de una persona
- ✅ **Eliminar** persona con confirmación (deslizar o botón)
- ✅ **Búsqueda** por nombre, apellido, cédula o correo
- ✅ **Validaciones** de formulario (correo, cédula, teléfono, etc.)
- ✅ **Persistencia local** con SQLite
- ✅ **Cálculo automático** de edad

## 📋 Datos que se registran

| Campo | Tipo |
|-------|------|
| Nombres | Texto |
| Apellidos | Texto |
| Cédula / Documento | Texto |
| Fecha de nacimiento | Fecha |
| Género | Selección |
| Correo electrónico | Email |
| Teléfono | Teléfono |
| Dirección | Texto largo |

---

## 🚀 Cómo ejecutar

### Requisitos previos
- Flutter SDK 3.0+
- Android Studio o VS Code con extensión Flutter
- Dispositivo Android / Emulador

### Pasos

```bash
# 1. Clonar o descomprimir el proyecto
cd personas_app

# 2. Instalar dependencias
flutter pub get

# 3. Ejecutar en dispositivo/emulador
flutter run

# 4. Build APK para Android
flutter build apk --release
```

---

## 📦 Dependencias principales

| Paquete | Uso |
|---------|-----|
| `flutter_bloc` | Gestión de estado (BLoC pattern) |
| `sqflite` | Base de datos SQLite local |
| `get_it` | Inyección de dependencias |
| `equatable` | Comparación de objetos |
| `uuid` | Generación de IDs únicos |
| `flutter_slidable` | Acciones al deslizar tarjetas |
| `intl` | Formateo de fechas en español |

---

## 👨‍💻 Autor

Desarrollado con Flutter + Clean Architecture  
Universidad Técnica "Luis Vargas Torres" — Esmeraldas, Ecuador
