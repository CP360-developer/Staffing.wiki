Bienvenido/a a **Staffing**, una herramienta web para visualizar el Staffing de cada LOB de manera mensual en Excel, dividido por **Requirement FTE** y **Schedule FTE**, donde se podrá tener seguimiento de cada intervalo del día en el rango de fecha seleccionado.

A continuación encontrarás las instrucciones para usar la aplicación.

---

##  Acceso a la aplicación

Ingresa a la siguiente URL en tu navegador:

**Weekly Staffing API Month**

Luego de cargar la URL, probablemente lo primero que veas sea esta pantalla de bienvenida.  
Si la web estuvo inactiva durante un tiempo, solo tardará unos segundos en cargar.

**Pantalla de bienvenida**

<img width="548" height="244" alt="Imagen1" src="https://github.com/user-attachments/assets/8f13b553-809f-4b01-8a71-e5086dfc948c" />

La vista del aplicativo es la siguiente.  
Aquí se procesa y descarga la información del Staffing de cada LOB.

**Vista principal**

<img width="866" height="323" alt="image" src="https://github.com/user-attachments/assets/a6801ddd-2068-4ad3-bb3a-80ea91deb703" />

---

## Paso a paso para el uso de Weekly Staffing

Primero hay que acceder al apartado en donde se encuentra el robot que genera el token:

**Ubicación del robot**

<img width="792" height="376" alt="image" src="https://github.com/user-attachments/assets/b8aef498-2dcd-42d7-aa34-d6a2b8345704" />


Luego dar doble click en el archivo **SchedulyV4.1.exe** para ejecutar el programa.

**Ejecutar Scheduly**

<img width="797" height="466" alt="image" src="https://github.com/user-attachments/assets/917d6b65-cbca-42cd-8639-c99b87eda4cf" />


Al ejecutar el programa, se creará un nuevo archivo de texto llamado **`token.txt`**, ese es el token que se usará para el Weekly Staffing.

**Archivo token**

<img width="894" height="487" alt="image" src="https://github.com/user-attachments/assets/a6f1a2e7-0f94-4c70-993d-f639fd2cfa69" />


Al abrir el archivo, solo hay que copiar todo el texto, asegurándose de que no haya espacios.

**Copiar token**

<img width="841" height="230" alt="image" src="https://github.com/user-attachments/assets/f9684f9d-c441-4089-8507-6a7aad9bead7" />


Ya de vuelta en **Weekly Staffing Month**, se pega el token en el campo **Authorization Token**, luego se selecciona la división y el mes de los cuales se quiere obtener el archivo del staffing.

**Pegar token**

<img width="860" height="351" alt="image" src="https://github.com/user-attachments/assets/feede4a4-9c72-41b4-b102-0b81eb195451" />


Antes de descargar el archivo y para asegurarse de obtener la información más reciente, lo primero que se debe hacer es actualizar la base de datos, seleccionando el botón **Database Update**, lo que mostrará una pantalla de carga durante el proceso.

**Database Update**

<img width="897" height="363" alt="image" src="https://github.com/user-attachments/assets/ee61a0c2-eb37-4f0a-8da7-58bb99a9f638" />


Luego de esto podremos ver una notificación de que el proceso se completó exitosamente.

**Update exitoso**

<img width="910" height="348" alt="image" src="https://github.com/user-attachments/assets/06f39f8c-1f05-4ee7-9271-1bc3173a754a" />


Con la confirmación de ese mensaje, ya podemos descargar el archivo seleccionando **Download**.  
Se empezará a descargar el archivo junto con la confirmación de que la descarga fue exitosa.

**Download exitoso**

<img width="899" height="400" alt="image" src="https://github.com/user-attachments/assets/5298c3da-006f-4d98-b657-5c0fff75ae70" />


Con esto ya tendremos el archivo con el Staffing del LOB y mes seleccionado, donde se incluye el **Requirement FTE** y el **Schedule FTE** de ese rango de fechas.

<img width="821" height="441" alt="image" src="https://github.com/user-attachments/assets/3589b996-8a41-4ef6-9075-90ab2e2673ad" />

---

## Recomendaciones

- Asegúrate de ingresar siempre con el token válido.
- Realiza el **Update** antes del **Download** para evitar que el archivo descargado esté incompleto o desactualizado.
- Usa navegadores actualizados (Google Chrome, Microsoft Edge, Firefox) para evitar problemas de compatibilidad.
- Recuerda tener una conexión de internet estable para no interrumpir el proceso.

---

## Preguntas Frecuentes

### ¿Qué hago si el token no funciona?

<img width="886" height="344" alt="image" src="https://github.com/user-attachments/assets/5648575a-c1fd-493d-b43a-e559b8850dfd" />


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

**Campos requeridos**

<img width="869" height="325" alt="image" src="https://github.com/user-attachments/assets/17a749bc-bca9-4441-abd5-c68c4c783d5d" />


---

### Error de conexión

Verifica siempre que tengas conexión a internet antes de realizar los procesos de actualización y descarga.

Si se pierde la conexión durante la actualización de la base de datos, lo más recomendable es:
1. Recargar el sitio web (F5).
2. Volver a realizar la actualización del LOB que deseas descargar.

Error de conexión

<img width="527" height="351" alt="image" src="https://github.com/user-attachments/assets/3d0cfd27-bf73-418b-a392-e485720b5656" />


---

## ¿Algún problema que no se encuentre en la documentación?

En caso de presentar algún otro problema que no se ajuste a los anteriores, por favor contactar con el administrador.
