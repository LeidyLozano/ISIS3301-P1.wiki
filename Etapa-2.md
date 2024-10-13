
![BannerLab6](https://github.com/user-attachments/assets/83c926e2-7c29-493f-beae-a048ad265806)
***
# Información general
 
En esta wiki, se documenta el proceso seguido durante la segunda etapa del proyecto. Para encontrar la información de forma más detallada, se puede remitir al informe del proyecto, disponible [aquí](https://github.com/user-attachments/files/17352701/P1E2.-.ISIS3301.pdf).
***
#Preparación previa.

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

[Presentacion](https://uniandes-my.sharepoint.com/:p:/g/personal/ja_reyes2_uniandes_edu_co/EdL-sZv5zsBKld_Rpb-bEvwBNWexUoeqI8AXPGpWpQkMIQ?e=zHWprF)