
![BannerLab6](https://github.com/user-attachments/assets/83c926e2-7c29-493f-beae-a048ad265806)
***
# Información general
 
En esta wiki, se documenta el proceso seguido durante la segunda etapa del proyecto. Para encontrar la información de forma más detallada, se puede remitir al informe del proyecto, disponible [aquí](https://github.com/user-attachments/files/17352701/P1E2.-.ISIS3301.pdf).
***
# Preparación previa.

Para poder correr el proyecto, es necesario correr la API y el front end _al mismo tiempo_, para esto, se deben seguir los siguientes procedimientos. Al finalizar esto, FastAPI estará ubicado en el pueblo 8000, y la aplicación de React en el 3000. 
## Para correr el API

* Pararse sobre la carpeta del FastAPI y abrir terminal ```cd Etapa2/FastAPI```
* Crear un entorno virtual ```python -m venv .venv```
* Activar el entorno virtual ```.venv/Scripts/Activate.ps1```
* Instalar requerimientos ```pip install -r requirements.txt```
* (Opcional) instalar fastapi[standard] si hace falta ```pip install "fastapi[standard]"``` 
* Ejecutar el main del API ````uvicorn main:app --reload````

## Para correr el front

* Tener Node.js instalado
* Pararse sobre la carpeta frontend y abrir terminal ```cd Etapa2/frontend```
* Hacer ```npm install```
* Abrir el front en el editor del codigo (o en la misma consola) y usar ```npm start```
* Se navega a través de los links del navbar.
***
# Sección 1. Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API.

El modelo se persistió a través de un Pipeline, el cual sigue la siguiente estructura.

<img width="115" alt="image" src="https://github.com/user-attachments/assets/27908859-4efd-4859-8b2f-cc53992ea0c2">

Este proceso fue almacenado y empleado por la API, además el código fue empleado también para poder permitir el proceso de reentrenamiento. Finalmente, se expuso el proceso a través de una API en FastAPI.

<img width="161" alt="image" src="https://github.com/user-attachments/assets/38d88ccf-0bca-4375-99b2-fbdd3bd6851e">

***

# Sección 2. Desarrollo de la aplicación y justificación.

Se empleó el framework React para desarrollar el front de la aplicación, la justificación solicitada puede ser hallada en el documento. El primer endpoint (predicción) se observa así.

<img width="749" alt="image" src="https://github.com/user-attachments/assets/0a48ed06-20a4-4ee0-9d59-9d759e6da2e4">

Por su parte, el endpoint de reentrenamiento se ve de la siguiente forma.

<img width="743" alt="image" src="https://github.com/user-attachments/assets/73386906-849a-4330-9b13-04fe1a233402">

***

# Sección 3. Resultados

* [Presentacion](https://uniandes-my.sharepoint.com/:p:/g/personal/ja_reyes2_uniandes_edu_co/EdL-sZv5zsBKld_Rpb-bEvwBNWexUoeqI8AXPGpWpQkMIQ?e=zHWprF)
* [Video (Padlet)](https://uniandes.padlet.org/mavillam/exposici-n-proyecto-anal-tica-de-texto-de-bi-202420-2bbr4z5cpypb3bis )

## Resultados primer endpoint.

![image](https://github.com/user-attachments/assets/fef83289-f624-4d96-9199-2e1775deda85)

Con texto más significativo, se observaría de la siguiente forma.

![image](https://github.com/user-attachments/assets/62576c8d-e780-433c-94cd-e37c1d4d40b2)

## Resultados segundo endpoint.

![image](https://github.com/user-attachments/assets/19b3c837-17ca-40d9-8219-ff2fc7003f2f)

***

# Sección 4. Trabajo en equipo.  

Para observar a detalle la tabla de aportes de trabajo, remitirse al documento. Esta es una versión simplificada.

| Nombre estudiante | Rol de trabajo | Labor desempeñada |
|:-------------------:|:------------:|:------------------:|
| Leidy Lozano | Ingeniera de datos, Ingeniero de software responsable del diseño y desarrollo de la aplicación (Front)| Construcción del Frontend, corrección y persistencia del modelo y conexión con la API de la aplicación y apoyo al documento |
| Juan Camilo Beltrán | Líder del proyecto, Ingeniero de software responsable de desarrollar la aplicación final (Back) | Generación y publicación de la API, conexión con el front y  apoyo al documento|
| Andrés Reyes | Ingeniero de software responsable del diseño de los resultados. | Construcción del documento y generación de la presentación y el video | 
