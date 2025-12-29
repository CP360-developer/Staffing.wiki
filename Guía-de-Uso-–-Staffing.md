Bienvenido/a a **Staffing**, una herramienta web para visualizar el Staffing de cada LOB de manera mensual en Excel, dividido por **Requirement FTE** y **Schedule FTE**, donde se podrá tener seguimiento de cada intervalo del día en el rango de fecha seleccionado.

A continuación encontrarás las instrucciones para usar la aplicación.

---

##  Acceso a la aplicación

Ingresa a la siguiente URL en tu navegador:

**Weekly Staffing API Month**

Luego de cargar la URL, probablemente lo primero que veas sea esta pantalla de bienvenida.  
Si la web estuvo inactiva durante un tiempo, solo tardará unos segundos en cargar.

![Pantalla de bienvenida](images/bienvenida.png)

La vista del aplicativo es la siguiente.  
Aquí se procesa y descarga la información del Staffing de cada LOB.

![Vista principal](images/vista_principal.png)

---

## Paso a paso para el uso de Weekly Staffing

Primero hay que acceder al apartado en donde se encuentra el robot que genera el token:

![Ubicación del robot](images/robot_token.png)

Luego dar doble click en el archivo **SchedulyV4.1.exe** para ejecutar el programa.

![Ejecutar Scheduly](images/ejecutar_scheduly.png)

Al ejecutar el programa, se creará un nuevo archivo de texto llamado **`token.txt`**, ese es el token que se usará para el Weekly Staffing.

![Archivo token](images/token_txt.png)

Al abrir el archivo, solo hay que copiar todo el texto, asegurándose de que no haya espacios.

![Copiar token](images/copiar_token.png)

Ya de vuelta en **Weekly Staffing Month**, se pega el token en el campo **Authorization Token**, luego se selecciona la división y el mes de los cuales se quiere obtener el archivo del staffing.

![Pegar token](images/pegar_token.png)

Antes de descargar el archivo y para asegurarse de obtener la información más reciente, lo primero que se debe hacer es actualizar la base de datos, seleccionando el botón **Database Update**, lo que mostrará una pantalla de carga durante el proceso.

![Database Update](images/database_update.png)

Luego de esto podremos ver una notificación de que el proceso se completó exitosamente.

![Update exitoso](images/update_exitoso.png)

Con la confirmación de ese mensaje, ya podemos descargar el archivo seleccionando **Download**.  
Se empezará a descargar el archivo junto con la confirmación de que la descarga fue exitosa.

![Download exitoso](images/download_exitoso.png)

Con esto ya tendremos el archivo con el Staffing del LOB y mes seleccionado, donde se incluye el **Requirement FTE** y el **Schedule FTE** de ese rango de fechas.

---

## Recomendaciones

- Asegúrate de ingresar siempre con el token válido.
- Realiza el **Update** antes del **Download** para evitar que el archivo descargado esté incompleto o desactualizado.
- Usa navegadores actualizados (Google Chrome, Microsoft Edge, Firefox) para evitar problemas de compatibilidad.
- Recuerda tener una conexión de internet estable para no interrumpir el proceso.

---

## Preguntas Frecuentes

### ¿Qué hago si el token no funciona?

Si obtienes este error al intentar actualizar la base de datos, lo más probable es que hayas copiado mal el token o que esté vencido.

**Posibles soluciones:**

- **Token copiado erróneamente:**  
  Vuelve a copiar el token desde el archivo de texto, asegurándote de que no haya espacios.

- **Token vencido:**  
  Borra el archivo `token.txt`, luego ejecuta nuevamente **SchedulyV4.1.exe**.  
  Una vez que se genere el nuevo archivo, copia el token y pégalo en la web.

---

### ¿Qué pasa si descargo sin hacer el Update?

No se mostrará ningún error, pero el archivo Excel puede estar desactualizado o incompleto.  
La recomendación es siempre realizar primero el **Update**.

---

### ¿Se guardan mis archivos en la aplicación?

No.  
El sistema combina y procesa la información en la base de datos y solo entrega el archivo final listo para descargar a través del navegador.  
Los archivos quedarán en la carpeta de **Descargas** de tu computador.

---

## Errores comunes

### Campos requeridos

Uno de los errores más comunes es olvidar llenar todos los campos.  
Asegúrate de haber ingresado el token y seleccionado tanto la división como el mes requerido.

![Campos requeridos](images/campos_requeridos.png)

---

### Error de conexión

Verifica siempre que tengas conexión a internet antes de realizar los procesos de actualización y descarga.

Si se pierde la conexión durante la actualización de la base de datos, lo más recomendable es:
1. Recargar el sitio web (F5).
2. Volver a realizar la actualización del LOB que deseas descargar.

![Error de conexión](images/error_conexion.png)

---

## ¿Algún problema que no se encuentre en la documentación?

En caso de presentar algún otro problema que no se ajuste a los anteriores, por favor contactar con el administrador.
