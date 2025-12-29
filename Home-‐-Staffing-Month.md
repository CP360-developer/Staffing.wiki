##  Descripción General

**Staffing Month** es una aplicación web diseñada para facilitar la gestión y planificación de la dotación de personal (staffing) a nivel mensual. Proporciona una interfaz intuitiva que permite visualizar y actualizar información de staffing por divisiones, combinando datos de múltiples fuentes para generar reportes consolidados.

###  Características Principales

-  **Gestión por Divisiones** - Organiza el staffing por diferentes divisiones o LOBs (Lines of Business)
-  **Reportes Mensuales** - Genera reportes consolidados del staffing mensual
-  **Interfaz Intuitiva** - Diseño limpio y fácil de usar
-  **Autenticación Segura** - Acceso mediante tokens de autorización
-  **Base de Datos Robusta** - PostgreSQL para almacenamiento confiable
-  **Hosting en la Nube** - Deployado en Render para máxima disponibilidad
-  **Actualizaciones en Tiempo Real** - Sincronización automática de datos

---

##  Acceso Rápido

- **URL de Producción:** [Staffing Month - Live](https://staffing-7lt9.onrender.com)
- **Repositorio de Código:** [GitHub - CP360-developer/Staffing](https://github.com/CP360-developer/Staffing)
- **Dashboard Render:** [Render - Staffing Services](https://dashboard.render.com/)
- **Proyecto en Replit** [Replit - Staffing PostgreSQL](https://replit.com/@cp360developer/Staffing-PostgreSQL-CP360-Backup)
- **Base de datos en Neon** [Neon - Staffing](https://console.neon.tech/app/projects/old-sun-73476831)

---

##  Stack Tecnológico

| Capa | Tecnología | Descripción |
|------|-----------|-------------|
| **Frontend** | HTML, CSS, JavaScript | Interfaz web moderna y responsiva |
| **Backend** | Node.js + Express | API REST robusta y escalable |
| **Base de Datos** | PostgreSQL | Base de datos relacional confiable |
| **Hosting** | Render | Plataforma en la nube con auto-scaling |
| **Versionamiento** | Git + GitHub | Control de versiones profesional |

---

##  Estructura del Proyecto

```
Staffing-PostgreSQL-CP360/
├── /db                       # Configuración Base de datos
│   ├── db.js                 # Estructura de la Base de datos
├── /public                   # Frontend
│   ├── /css
│   │   ├── style.css         # Estilos de la pagina
│   └── js
│   │   ├── 5weeks.js         # Detección de las semanas por mes
│   │   ├── main.js           # Lógica del frontend
│   │   └── weeklyLogic       # Descarga de archivos en la BD
│   ├── index.html            # HTML principal
├── /src                      # Backend / API
│   ├── /controllers                       # Controladores del backend
│   │   ├── download.controller.js         # Lógica de descarga de archivos en la DB
│   │   ├── excel.controller.js            # Controlador de la tabla excel_files
│   │   ├── export.controller.js           # Unificación y exportación de archivos
│   │   └── lob.controller.js              # Controlador de la tabla lob
│   ├── /routes                        # Rutas API
│   │   ├── download.routes.js         # Rutas del archivo download.controller.js
│   │   ├── excel.routes.js            # Rutas del archivo excel.controller.js
│   │   ├── export.routes.js           # Rutas del archivo export.controller.js
│   │   └── lob.routes.js              # Rutas del archivo lob.controller.js
├── .env                          # Variables de entorno
├── .gitignore                    # Variables de git
├── index.js                      # Index para la ejecución del proyecto
├── package-lock.json 
├── package.json
```

---

##  ¿Qué Puedes Hacer con Staffing Month?

### Análisis
-  Exportar datos a Excel
-  Analizar tendencias de staffing
-  Identificar necesidades de personal
-  Comparar real vs. planeado

---

##  Documentación

### Para Usuarios
- **[Guía de Uso](wiki/Guia-de-Uso)** - Cómo usar la aplicación paso a paso
- **[Preguntas Frecuentes](wiki/FAQ)** - Respuestas a dudas comunes
- **[Solución de Problemas](wiki/Troubleshooting)** - Errores y cómo resolverlos

### Para Desarrolladores
- **[Arquitectura del Proyecto](wiki/Arquitectura)** - Estructura técnica completa
- **[Base de Datos](wiki/Base-de-Datos)** - Esquema y tablas
- **[API Reference](wiki/API-Reference)** - Endpoints disponibles
- **[Guía de Desarrollo](wiki/Desarrollo)** - Cómo trabajar con el código
- **[Deploy & Mantenimiento](wiki/Deploy-y-Mantenimiento)** - Cómo desplegar cambios


---

##  Inicio Rápido

### Requisitos Previos
- Node.js 18+ instalado
- npm o yarn
- PostgreSQL 12+
- Git

### Instalación Local

**1. Clona el repositorio**
```bash
git clone https://github.com/CP360-developer/Staffing.git
cd Staffing
```

**2. Instala dependencias del Frontend**
```bash
cd frontend
npm install
```

**3. Instala dependencias del Backend**
```bash
cd ../backend
npm install
```

**4. Configura variables de entorno**
```bash
# Copia el archivo de ejemplo
cp .env.example .env

# Edita .env con tus credenciales
nano .env
```

**5. Inicia el servidor de desarrollo**
```bash
# Terminal 1 - Backend (desde /backend)
npm run dev

# Terminal 2 - Frontend (desde /frontend)
npm start
```

**6. Accede a la aplicación**
```
http://localhost:3000
```

---

##  Autenticación

La aplicación utiliza **Bearer Tokens** para autenticación. Antes de usar la aplicación, necesitas:

1. **Obtener un Token:** Ejecuta el programa `SchedulyV4.1.exe` que genera un archivo `token.txt`
2. **Copiar el Token:** Copia el contenido completo del archivo (sin espacios)
3. **Pegarlo en la Aplicación:** En el campo "Authorization Token"

> ** Importante:** Los tokens vencen periódicamente. Si ves errores de autenticación, genera uno nuevo.

---

##  Flujo de Datos

```
┌─────────────────────────────────────────────────┐
│           Usuario / Navegador                   │
└──────────────────┬──────────────────────────────┘
                   │ HTTP Request
                   ▼
┌─────────────────────────────────────────────────┐
│         Frontend (HTML/CSS/JS)                  │
│  - Interfaz de usuario intuitiva               │
│  - Validación de datos                         │
│  - Manejo de respuestas                        │
└──────────────────┬──────────────────────────────┘
                   │ API Call (JSON)
                   ▼
┌─────────────────────────────────────────────────┐
│    Backend API (Node.js/Express)                │
│  - Procesa solicitudes                         │
│  - Valida autorización                         │
│  - Ejecuta lógica de negocio                   │
└──────────────────┬──────────────────────────────┘
                   │ SQL Query
                   ▼
┌─────────────────────────────────────────────────┐
│     Base de Datos (PostgreSQL)                  │
│  - Almacena datos de staffing                  │
│  - Maneja relaciones entre tablas              │
└─────────────────────────────────────────────────┘
```

---

##  Mantenimiento

### Actualizar Dependencias
```bash
npm outdated
npm update
```

### Hacer Deploy en Render
1. Realiza cambios locales
2. Haz push a GitHub: `git push origin main`
3. Ve a [Render Dashboard](https://dashboard.render.com/)
4. Haz clic en "Deploy latest commit"
5. Monitorea los logs

### Backup de Base de Datos
```bash
pg_dump -h host -U usuario -d staffing_month > backup.sql
```

---

##  Reportar Problemas

Si encuentras un problema:

1. **Verifica la documentación** en la sección de [Troubleshooting](wiki/Troubleshooting)
2. **Abre un Issue** en [GitHub Issues](https://github.com/CP360-developer/Staffing/issues)
3. **Incluye:**
   - Descripción clara del problema
   - Pasos para reproducirlo
   - Navegador y versión
   - Mensajes de error (si los hay)
   - Screenshots (si aplicable)

---
