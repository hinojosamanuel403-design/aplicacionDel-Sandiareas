#  GTA Chetos — Guía de Trucos para GTA: The Trilogy (Nintendo Switch)

Aplicación móvil nativa para Android desarrollada con **Kotlin** y **Jetpack Compose** que reúne el catálogo completo de trucos y combinaciones de botones para **Grand Theft Auto: The Trilogy – The Definitive Edition** en Nintendo Switch, traducidos al español y disponibles 100 % sin conexión a internet.

---

##  Características principales

* **Catálogo completo de la trilogía:** Trucos organizados para *Grand Theft Auto III*, *Grand Theft Auto: Vice City* y *Grand Theft Auto: San Andreas*.
* **Traducido al español:** Nombres, categorías y descripciones claras en español junto con la secuencia exacta de botones para Nintendo Switch.
* **Búsqueda instantánea en tiempo real:** Filtra trucos por nombre, efecto o combinación de botones mientras escribes, sin distinguir entre mayúsculas y minúsculas.
* **Funcionamiento 100 % Offline:** Todos los datos están integrados localmente en la aplicación; no requiere conexión a internet ni permisos especiales.
* **Tema Claro y Tema Oscuro:** Soporte dinámico que se adapta automáticamente a la configuración del sistema Android mediante Material Design 3.
* **Interfaz fluida y responsiva:** Optimizada con `LazyColumn` y ajuste automático a bordes de pantalla (`Edge-to-Edge`) y teclado virtual (`imePadding`).

---

## Tecnologías y arquitectura

* **Lenguaje:** Kotlin
* **Interfaz de usuario:** Jetpack Compose & Material 3
* **Arquitectura de datos:** Modelos inmutables (`data class`) y colecciones estáticas en memoria para acceso instantáneo.
* **Entorno de desarrollo:** Android Studio & Gradle (Kotlin DSL)

---

##  Estructura del proyecto

```text
app/src/main/
├── java/com/example/gtatrilogycheats/
│   ├── MainActivity.kt          # Pantalla principal, buscador en tiempo real y lista de trucos
│   └── ui/theme/
│       ├── Color.kt             # Paleta de colores personalizada
│       ├── Theme.kt             # Configuración de modo claro y modo oscuro
│       └── Type.kt              # Estilos tipográficos
└── res/
    ├── drawable/                # Portadas e imágenes de cada título de la trilogía
    ├── mipmap-*/                # Íconos adaptativos de la aplicación
    └── values/
        └── strings.xml          # Cadenas de texto y nombre oficial de la app
