# 🛠 Manual de Instalación y Despliegue

Este sistema se compone de dos repositorios independientes: `cubiko` (App iOS) y `cubito-admin` (Panel Web / API).

## 1. Requisitos Globales del Sistema
* Node.js y npm
* Xcode y macOS
* Servidor MySQL

## 2. Instalación del Backend y Panel Admin (`cubito-admin`)
* URL del repositorio: [[Enlace a cubito-admin]](https://github.com/Diego-Ivan/cubiko-admin)
* Clonación y variables de entorno (`.env`).
* Inicialización de la base de datos (Scripts SQL).
* Ejecución del servidor API y entorno de pruebas (Jest).
* Despliegue del Panel Web.

## 3. Instalación de la App iOS (`cubiko`)
* URL del repositorio: [[Enlace a cubiko]](https://github.com/Diego-Ivan/cubiko)
* Clonación e instalación de Pods/Paquetes Swift.
* Configuración del entorno (Conexión a la IP del servidor API).
* Compilación y ejecución en el Simulador de Xcode.