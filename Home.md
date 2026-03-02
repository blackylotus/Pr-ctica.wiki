Welcome to the Pr-ctica wiki!
# 🛡️ SOC Log Analyzer - Automatización de Reportes

Herramienta desarrollada en Python para la extracción y categorización de incidentes de seguridad a partir de logs JSON de Splunk.

## 🌟 Características
- **Rutas Universales**: Funciona en cualquier estación de trabajo buscando automáticamente la carpeta `Desktop/Informes`.
- **Detección de Amenazas**: Clasificación automática de ataques (RCE, Brute Force, Scanning).
- **Acceso Directo**: Diseñado para ejecutarse mediante un acceso directo en la carpeta raíz de trabajo.

## ⚙️ Uso
1. Coloca tus archivos `.json` en la carpeta `Informes`.
2. Ejecuta el acceso directo o el `.exe`.
3. Introduce el ID del informe.
4. El reporte Excel aparecerá instantáneamente en la carpeta `Informes`.