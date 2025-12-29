**Tipo de Proyecto:** Aplicación Web Full Stack  
**Repositorio:** GitHub  
**Hosting:** Render  
**Base de Datos:** PostgreSQL  
**Última Actualización:** Diciembre 2025

---

## 1. Descripción General

**Staffing Month** es una aplicación web que permite gestionar y planificar la dotación de personal (staffing) mensualmente. Proporciona una interfaz para visualizar, crear y actualizar información de staffing por divisiones.

### 1.1 Tecnologías Principales

| Capa | Tecnologías |
|------|------------|
| **Frontend** | HTML, CSS, JavaScript (Vanilla o Framework) |
| **Backend** | Node.js / Express (o similar) |
| **Base de Datos** | PostgreSQL |
| **Hosting** | Render |
| **Versionamiento** | Git / GitHub |

---

## 2. Estructura del Proyecto

### 2.1 Organización de Carpetas

El proyecto está organizado de la siguiente manera:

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

### 2.2 Flujo de la Aplicación

```
Usuario → Frontend UI → Backend API → Base de Datos
                    ↓
            Procesa datos
                    ↓
            Responde al Frontend
```

**Proceso:**
1. El usuario interactúa con la interfaz (Frontend)
2. El Frontend envía solicitudes HTTP al Backend (API)
3. El Backend procesa la solicitud y consulta/modifica la Base de Datos
4. La Base de Datos retorna los datos
5. El Backend responde al Frontend con los datos procesados
6. El Frontend actualiza la interfaz para el usuario

---

## 3. GitHub - Repositorio

### 3.1 Acceso al Repositorio

**URL del Repositorio:**
```
https://github.com/[usuario]/staffing-month
```

> **Nota:** Reemplaza `[usuario]` con el usuario de GitHub donde está alojado el proyecto.

### 3.2 Estructura de Ramas (Branching)

Es común que el proyecto tenga las siguientes ramas:

| Rama | Propósito |
|------|-----------|
| `main` | Código en producción (estable) |
| `develop` | Rama de desarrollo (integración) |
| `feature/*` | Nuevas características |
| `bugfix/*` | Correcciones de errores |

### 3.3 Clonar el Repositorio

Si necesitas trabajar localmente en el proyecto:

```bash
# Navega a una carpeta donde quieras descargar el proyecto
cd /ruta/a/tu/carpeta

# Clona el repositorio
git clone https://github.com/[usuario]/staffing-month.git

# Entra al directorio del proyecto
cd staffing-month

# Si tienes acceso, usa SSH (más seguro)
git clone git@github.com:[usuario]/staffing-month.git
```

### 3.4 Cambios y Actualizaciones

**Workflow básico para realizar cambios:**

```bash
# 1. Actualiza tu rama local con los cambios más recientes
git pull origin main

# 2. Crea una nueva rama para tu trabajo (si es una característica nueva)
git checkout -b feature/nombre-de-la-caracteristica

# 3. Realiza tus cambios en los archivos

# 4. Verifica los cambios realizados
git status

# 5. Agrega los cambios al área de preparación
git add .

# 6. Crea un commit con un mensaje descriptivo
git commit -m "Descripción clara del cambio realizado"

# 7. Sube tu rama al repositorio remoto
git push origin feature/nombre-de-la-caracteristica

# 8. Crea un Pull Request (PR) en GitHub para revisión
```

> **Consejo:** Siempre crea un Pull Request antes de hacer merge a `main` o `develop`. Esto permite revisión de código y pruebas.

---

## 4. Base de Datos - PostgreSQL

### 4.1 Estructura de la Base de Datos

**Tablas principales:**

#### Tabla: `divisions`
Almacena la información de las divisiones de la empresa.

```sql
CREATE TABLE divisions (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Campos:**
- `id` - Identificador único (clave primaria)
- `name` - Nombre de la división (único)
- `description` - Descripción de la división (opcional)
- `created_at` - Fecha de creación
- `updated_at` - Fecha de última actualización

#### Tabla: `staffing_records`
Almacena los registros de staffing por división y mes.

```sql
CREATE TABLE staffing_records (
    id SERIAL PRIMARY KEY,
    division_id INTEGER NOT NULL REFERENCES divisions(id),
    month DATE NOT NULL,
    planned_headcount INTEGER,
    actual_headcount INTEGER,
    notes TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Campos:**
- `id` - Identificador único
- `division_id` - Referencia a la división (clave foránea)
- `month` - Mes del registro (YYYY-MM-01)
- `planned_headcount` - Número de personas planeadas
- `actual_headcount` - Número de personas actual
- `notes` - Notas adicionales
- `created_at` - Fecha de creación
- `updated_at` - Fecha de última actualización

### 4.2 Conectar a la Base de Datos

**Información de conexión:**

En el archivo `.env` del backend, debes tener:

```env
DATABASE_URL=postgresql://usuario:contraseña@host:puerto/nombre_bd
DATABASE_HOST=host
DATABASE_PORT=5432
DATABASE_USER=usuario
DATABASE_PASSWORD=contraseña
DATABASE_NAME=staffing_month
```

> **Nota:** Estos valores varían según tu entorno (local, desarrollo, producción).

### 4.3 Agregar una Nueva División

**Opción 1: Por SQL directo**

```sql
-- Inserta una nueva división
INSERT INTO divisions (name, description)
VALUES ('Nombre de la División', 'Descripción de la división');
```

**Opción 2: Por la interfaz de la aplicación**

Si la aplicación tiene un formulario para agregar divisiones:

1. Inicia sesión en la aplicación
2. Navega a la sección de **Administración** o **Configuración**
3. Busca **Divisiones** o **Departments**
4. Haz clic en **Agregar Nueva División**
5. Completa los campos:
   - **Nombre:** Nombre único de la división
   - **Descripción:** (Opcional) Descripción de la división
6. Haz clic en **Guardar** o **Crear**

**Opción 3: Por API (usando Postman o curl)**

```bash
# Realizar una solicitud POST a la API
curl -X POST http://localhost:3000/api/divisions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer TOKEN" \
  -d '{
    "name": "Nombre de la División",
    "description": "Descripción de la división"
  }'
```

### 4.4 Verificar Divisiones Existentes

**Por SQL:**

```sql
-- Ver todas las divisiones
SELECT * FROM divisions;

-- Ver una división específica
SELECT * FROM divisions WHERE name = 'Nombre de la División';

-- Contar el número de divisiones
SELECT COUNT(*) FROM divisions;
```

**Por la aplicación:**

1. Inicia sesión
2. Navega a **Configuración** → **Divisiones**
3. Verás una lista de todas las divisiones actuales

### 4.5 Modificar una División

**Por SQL:**

```sql
-- Actualizar una división
UPDATE divisions 
SET description = 'Nueva descripción'
WHERE name = 'Nombre de la División';
```

**Por la aplicación:**

1. Ve a **Configuración** → **Divisiones**
2. Haz clic en la división que quieres editar
3. Modifica los campos necesarios
4. Haz clic en **Guardar Cambios**

### 4.6 Eliminar una División

>  **ADVERTENCIA:** Solo elimina divisiones que no tengan registros de staffing asociados.

**Por SQL:**

```sql
-- Eliminar una división (solo si no tiene registros)
DELETE FROM divisions 
WHERE name = 'Nombre de la División';
```

**Por la aplicación:**

1. Ve a **Configuración** → **Divisiones**
2. Haz clic en la división que quieres eliminar
3. Haz clic en **Eliminar**
4. Confirma la acción

---

## 5. Render - Hosting y Deployment

### 5.1 ¿Qué es Render?

**Render** es una plataforma en la nube que aloja aplicaciones web y bases de datos. El proyecto "Staffing Month" está alojado en Render.

**Características:**
-  Hosting automático de Frontend y Backend
-  Base de datos PostgreSQL incluida
-  Deployments automáticos desde GitHub (optional)
-  SSL/HTTPS automático
-  Logs y monitoreo

### 5.2 Acceso a Render

**URL del Dashboard:**
```
https://dashboard.render.com/
```

**Para acceder:**
1. Abre la URL en tu navegador
2. Inicia sesión con tu cuenta (o solicita acceso)
3. Busca el servicio "staffing-month" en la lista

### 5.3 Estado de la Aplicación en Render

En el dashboard de Render puedes ver:

- **Estado:** Verde (activo) o Rojo (error)
- **Logs:** Registro de actividades y errores
- **Métricas:** CPU, memoria, solicitudes
- **Configuración:** Variables de entorno, SSL

### 5.4 URLs de Producción

Una vez desplegado en Render, tendrás URLs para acceder:

| Componente | URL |
|------------|-----|
| **Frontend** | `https://staffing-month.onrender.com` (o similar) |
| **Backend/API** | `https://staffing-month-api.onrender.com` (o similar) |
| **Base de Datos** | Host: `dpg-xxxxx.postgres.render.com` |

> **Nota:** Las URLs exactas aparecen en el dashboard de Render.

---

## 6. Deploy Manual en Render

### 6.1 ¿Cuándo hacer un Deploy Manual?

Haz un deploy manual cuando:

-  Realizaste cambios en el código
-  Actualizaste la base de datos
-  Necesitas que los cambios estén en producción
-  El auto-deploy no funcionó correctamente
-  Hiciste cambios de configuración

### 6.2 Proceso de Deploy Manual - Opción 1: Desde GitHub

**Prerequisito:** El repositorio debe estar conectado a Render.

**Pasos:**

1. **Realiza tus cambios localmente**
   ```bash
   # Realiza cambios, prueba localmente
   # Luego, sube los cambios a GitHub
   
   git add .
   git commit -m "Descripción del cambio"
   git push origin main
   ```

2. **Ve al Dashboard de Render**
   - Abre https://dashboard.render.com/
   - Haz clic en el servicio "staffing-month"

3. **Manualmente disparar un Deploy**
   - En el dashboard, busca el botón **"Deploy"** o **"Redeploy"**
   - Haz clic en **"Deploy latest commit"**
   - Render comenzará a descargar el código más reciente de GitHub

4. **Monitorear el Deployment**
   - Verás el estado del deploy en tiempo real
   - Los logs mostrarán el progreso
   - Espera hasta que veas **"Deploy successful"** o similar

5. **Verificar que todo funciona**
   - Accede a la URL de producción
   - Prueba las funcionalidades principales
   - Revisa los logs para errores

### 6.3 Proceso de Deploy Manual - Opción 2: Usando Render CLI

Si Render ofrece CLI (herramienta de línea de comandos):

```bash
# 1. Instala la CLI de Render (si no la tienes)
npm install -g render

# 2. Inicia sesión en Render
render login

# 3. Despliega el proyecto
render deploy

# 4. Sigue las instrucciones en pantalla
```

### 6.4 Proceso de Deploy Manual - Opción 3: Mediante Git

Si Render está conectado a tu repositorio, simplemente haz push:

```bash
# 1. Realiza cambios localmente
# ... edita archivos ...

# 2. Sube los cambios a GitHub
git add .
git commit -m "Descripción del cambio"
git push origin main

# 3. Render automáticamente o manualmente disparará el deploy
# (Depende de la configuración en Render)

# 4. Monitorea los logs en el dashboard de Render
```

### 6.5 Checklist antes de Hacer Deploy

Antes de desplegar cambios a producción, verifica:

- [ ] Probé los cambios localmente
- [ ] No hay errores en la consola de desarrollador
- [ ] Los cambios están commitidos en Git
- [ ] Actualicé la rama correspondiente (main/develop)
- [ ] La base de datos está actualizada (si hubo cambios en schema)
- [ ] Las variables de entorno están configuradas en Render
- [ ] Realicé un Pull Request y fue revisado
- [ ] Los tests pasaron (si hay tests)

### 6.6 En caso de Error en el Deploy

Si algo falla durante el deploy:

1. **Revisa los logs en Render**
   - Haz clic en la pestaña **"Logs"** en el dashboard
   - Busca mensajes de error (en rojo)

2. **Errores comunes:**
   - **"Port already in use"** → Cambia el puerto o reinicia el servicio
   - **"Database connection failed"** → Verifica credenciales de BD en `.env`
   - **"Module not found"** → Instala las dependencias: `npm install`
   - **"Build failed"** → Revisa que los comandos en `package.json` sean correctos

3. **Solucionar:**
   ```bash
   # Corrige el error localmente
   # Luego, sube los cambios nuevamente
   git add .
   git commit -m "Fix: descripción del error corregido"
   git push origin main
   
   # Y dispara el deploy nuevamente en Render
   ```

4. **Rollback (Volver a versión anterior):**
   - En Render, si un deploy falla, puedes hacer rollback
   - Haz clic en **"Rollback to previous deployment"**
   - Esto restaurará la versión anterior que sí funcionaba

### 6.7 Monitoreo Post-Deploy

Después de hacer deploy, monitorea:

- **Logs** - Revisa que no haya errores
- **Métricas** - Verifica CPU y memoria
- **Funcionalidad** - Prueba las características principales
- **Base de Datos** - Confirma que los datos están correctos
- **URLs externas** - Verifica que la aplicación sea accesible

---

## 7. Workflow Completo - De Cambios a Producción

### Ejemplo: Agregar una nueva división

**Paso 1: Desarrollo local**
```bash
# Actualiza tu rama
git pull origin main

# Crea rama para la característica
git checkout -b feature/add-new-division

# Realiza cambios en el código (frontend, backend)
# Por ejemplo, modifica componentes o rutas
```

**Paso 2: Prueba local**
```bash
# Inicia el servidor local
npm start

# Prueba la nueva funcionalidad en http://localhost:3000
# Verifica en la Base de Datos local que los cambios funcionan
```

**Paso 3: Commit y Push**
```bash
# Verifica cambios
git status

# Agrega cambios
git add .

# Crea commit
git commit -m "feat: Agregar formulario para crear nuevas divisiones"

# Sube a GitHub
git push origin feature/add-new-division
```

**Paso 4: Pull Request**
- Ve a GitHub
- Crea un Pull Request desde `feature/add-new-division` a `main`
- Solicita revisión a compañeros
- Espera a que sea aprobado

**Paso 5: Merge a Main**
- Aprueba el PR
- Hace merge a `main`
- Elimina la rama de característica

**Paso 6: Deploy a Producción**
- Ve a Render dashboard
- Dispara un deploy manual
- Monitorea los logs
- Verifica que funciona en https://staffing-month.onrender.com

**Paso 7: Testing en Producción**
- Abre la aplicación en producción
- Prueba la nueva funcionalidad
- Verifica que se agregó la división correctamente

---

## 8. Mantenimiento Común

### 8.1 Actualizar Dependencias

```bash
# Ver dependencias desactualizadas
npm outdated

# Actualizar todas las dependencias
npm update

# O actualizar una específica
npm install nombre-paquete@latest

# Commit y deploy
git add package.json package-lock.json
git commit -m "chore: Update dependencies"
git push origin main
```

### 8.2 Reiniciar la Aplicación en Render

Si la aplicación se comporta extraño:

1. Ve a Render Dashboard
2. Haz clic en el servicio
3. Busca el botón **"Restart"** o **"Restart Service"**
4. Confirma
5. Espera a que se reinicie

### 8.3 Limpiar Logs Antiguos

En Render, los logs se guardan automáticamente. Para ver logs más antiguos:

1. Ve a Dashboard → Servicio
2. Pestaña **"Logs"**
3. Selecciona el rango de fechas deseado

### 8.4 Backup de Base de Datos

Aunque Render realiza backups automáticos, es buena práctica hacer backups manuales:

```bash
# Exportar base de datos (desde tu máquina local)
pg_dump -h host -U usuario -d staffing_month > backup_fecha.sql

# Importar en caso de necesidad
psql -h host -U usuario -d staffing_month < backup_fecha.sql
```

---

## 9. Recursos Útiles

| Recurso | URL |
|---------|-----|
| **GitHub Staffing Month** | https://github.com/[usuario]/staffing-month |
| **Render Dashboard** | https://dashboard.render.com/ |
| **Documentación Render** | https://render.com/docs |
| **Documentación PostgreSQL** | https://www.postgresql.org/docs/ |
| **Git Cheat Sheet** | https://git-scm.com/docs |

---

## 10. Contactos y Soporte

En caso de dudas o problemas:

| Aspecto | Contacto |
|--------|----------|
| **Código / GitHub** | [Tu nombre / Lead Developer] |
| **Base de Datos** | [DBA o Backend Lead] |
| **Render / Hosting** | [DevOps / Render Admin] |
| **Funcionalidades** | [Product Owner / Manager] |

---

## Notas Finales

-  **Siempre prueba localmente antes de desplegar**
-  **Mantén el código en GitHub actualizado**
-  **Monitorea los logs regularmente**
-  **Documenta cambios importantes**
-  **Haz backups regulares de la BD**
-  **Comunica cambios al equipo**
