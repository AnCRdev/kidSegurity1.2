# KidSegurity 1.2 🛡️📍

Aplicación móvil nativa **Android** desarrollada en **Kotlin**, orientada a la **seguridad, monitoreo de ubicación y alertas rápidas (SOS)** para protección infantil.

---

## 📱 ¿Qué hace la app?

KidSegurity 1.2 permite a padres o tutores registrar y verificar cuentas de acceso, visualizar la ubicación en mapa mediante **Google Maps** y activar un flujo rápido de alerta **SOS** y seguimiento de actividades desde una interfaz móvil intuitiva.

---

## 🛠️ Tecnologías usadas

- **Lenguaje:** Kotlin (JVM 1.8)
- **Plataforma:** Android SDK (`compileSdk 34`, `minSdk 24`, `targetSdk 34`)
- **UI & Layouts:** Material Design (`com.google.android.material`), `AppCompat`, `ConstraintLayout`, `GridLayout`
- **Mapas & Geolocalización:** Google Play Services Maps (`play-services-maps`)
- **Build & Testing:** Gradle Kotlin DSL (`build.gradle.kts`), JUnit & Espresso

---

## ✨ Funcionalidades y vistas principales

- **Registro y Verificación (`singup.xml`, `verificacion.xml`):** alta de usuario y flujo de validación de cuenta.
- **Inicio y Navegación (`homepage.xml`, `navegation.xml`):** panel principal de acceso rápido con botón de **alerta SOS (`sos.xml`)** y búsqueda.
- **Ubicación en Mapa (`location.xml`):** integración con `Google Play Services Maps` para visualización geográfica.
- **Actividades (`activitis.xml`):** vista de seguimiento de actividades registradas.

---

## 🚀 Cómo abrirlo en Android Studio

```bash
git clone https://github.com/AnCRdev/kidSegurity1.2.git
```

1. Abre la carpeta en **Android Studio** y espera la sincronización de Gradle.
2. Ejecuta en un emulador o dispositivo físico con Android 7.0+ (API 24+).
