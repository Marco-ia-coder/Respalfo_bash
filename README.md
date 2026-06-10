☁️ Sistema de Respaldo Automatizado a Google Drive con Bash

Este proyecto es una solución robusta y automatizada escrita en Bash para respaldar directorios locales en un entorno Linux (Ubuntu Server) y subirlos de forma segura a Google Drive utilizando la API REST de Google y OAuth 2.0.

🚀 Características Principales

Compresión eficiente: Utiliza tar y gzip para empaquetar los archivos antes de la subida.

Autenticación Segura (OAuth 2.0): Implementa un flujo Out-of-Band (OOB) para obtener tokens sin almacenar contraseñas en texto plano.

Renovación automática de Tokens: Incluye un middleware (refresh_token.sh) que solicita nuevos tokens de acceso caducados de forma transparente.

Automatización con Cron: Diseñado para ejecutarse de forma desatendida mediante trabajos programados.

Notificaciones por Correo: (Opcional) Integración con msmtp para enviar reportes de éxito vía Gmail al finalizar la ejecución.

Registro detallado (Logging): Genera logs de todas las transacciones para facilitar la auditoría y solución de problemas.

📂 Estructura del Proyecto

backup_gdrive/
├── scripts/
│   ├── auth_gdrive.sh      # Script de autorización inicial
│   ├── refresh_token.sh    # Middleware de renovación de token
│   └── backup_gdrive.sh    # Script principal de respaldo
├── config/                 # (Ignorado en git) Credenciales y tokens JSON
├── logs/                   # (Ignorado en git) Registros de ejecución
└── temp/                   # (Ignorado en git) Archivos temporales .tar.gz


🛠️ Requisitos Previos

Sistema Operativo Linux (Ubuntu 22.04 LTS recomendado o WSL).

Paquetes instalados: curl, jq, tar, gzip, cron (y opcionalmente msmtp).

Un proyecto configurado en Google Cloud Console con la API de Google Drive habilitada.

Credenciales de aplicación de escritorio OAuth 2.0 (archivo credentials.json).

⚙️ Instalación y Uso

Clonar este repositorio y recrear la estructura de directorios:

mkdir -p ~/backup_gdrive/{scripts,logs,config,temp}


Colocar tu archivo credentials.json de Google Cloud dentro del directorio config/.

Dar permisos de ejecución a los scripts:

chmod +x scripts/*.sh


Ejecutar el flujo de autenticación por primera vez (manual):

./scripts/auth_gdrive.sh


Configurar la automatización en crontab -e:

0 * * * * /bin/bash $HOME/backup_gdrive/scripts/backup_gdrive.sh >> $HOME/backup_gdrive/logs/cron.log 2>&1


🛡️ Seguridad

Este repositorio incluye un archivo .gitignore configurado específicamente para evitar la subida accidental de tokens OAuth 2.0 y archivos de configuración sensibles.

Proyecto desarrollado para la asignatura Sistemas Operativos - Redes Avanzadas I.
