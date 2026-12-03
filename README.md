<div align="center">
  <img src="md-images/icon.png" alt="JFile Logo" width="120" height="120">
  <h1>JFile </h1>
  <p><b>El puente definitivo entre tus carpetas locales y las Inteligencias Artificiales.</b></p>
  
  [![License: Cordova](https://img.shields.io/badge/License-Cordova-blue.svg)](LICENSE)
  [![Platform](https://img.shields.io/badge/Platform-Android-green.svg)]()
  [![Offline](https://img.shields.io/badge/100%25-Offline-success.svg)]()
  [![Java](https://img.shields.io/badge/Java-7-orange.svg)]()
</div>

---

## ¿Qué es JFile?

**JFile** es una aplicación nativa para Android que empaqueta cualquier carpeta de tu dispositivo en un único archivo `.jf` (formato JSON). 

Nació de una necesidad real: las Inteligencias Artificiales (como ChatGPT, Claude o Gemini) **no pueden leer archivos `.zip` o `.rar`**, pero procesan texto JSON a la perfección. JFile resuelve ese puente de forma rápida, local y sin depender de internet.

## JFile vs. Otras Herramientas

¿Por qué no usar simplemente un `.zip` o un script de PC? Aquí las diferencias clave:

| Característica | JFile (Android) | Scripts de PC (Python/Node) | Archivos .ZIP / .RAR |
| :--- | :---: | :---: | :---: |
| **Compatibilidad con IAs** | Total (JSON puro) | ✅ Sí | Nula |
| **Diseñado para Móvil** | Nativo | No | No |
| **Modo Numerado** |  Sí | Depende del script | No |
| **Filtros automáticos** | Ignora `build/`, `.git/` | Depende del script | No |
| **100% Offline** | Sí | Sí | Sí |
| **Fácil de usar** | Interfaz gráfica | Requiere terminal | Interfaz gráfica |

## Características Principales

- **100% Offline**: No necesita conexión a internet, ni cuentas, ni servidores.
- **Modo Numerado**: Añade números de línea al código para que sea más fácil discutirlo con una IA.
- **Privacidad total**: Tus archivos nunca salen de tu teléfono (a menos que tú los compartas).

## Capturas de Pantalla

| Explorador | Generando JFile | Archivo Generado |
| :---: | :---: | :---: |
| <img src="md-images/screenshot1.png" width="200"> | <img src="md-images/screenshot2.png" width="200"> | <img src="md-images/screenshot3.png" width="200"> |

## Descarga

Puedes descargar la última versión estable directamente desde aquí:

**[Descargar JFile (Última versión)](https://github.com/Cordova-s/JFile/releases/latest)**
*(Nota: Al no estar en Google Play, deberás permitir la instalación desde "Fuentes desconocidas" en los ajustes de tu Android).*

## Roadmap (Próximamente)

- [x] **1.0**: Core (Empaquetador de JSON).
- [ ] **1.1**: Selección granular de carpetas y filtros Pro.
- [ ] **1.2**: Sistema de cifrado y contraseñas para JFiles.
- [ ] **2.0**: **IndexDB** y Salas (Comparte JFiles con otros desarrolladores).

## Autor

Desarrollado con mucho café y **Java 7** por **Samik** (fundador de **Cordova**).
Si te gusta el proyecto, ¡no dudes en dejar una estrella! ⭐

## Licencia

Este proyecto está bajo la **Cordova License v1.0**. 
Consulta el archivo [LICENSE](LICENSE) para más detalles.
