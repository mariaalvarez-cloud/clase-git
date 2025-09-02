\# Clase 1 - GIT



En esta clase, realizamos varios pasos para configurar Git y crear un repositorio en GitHub.



\## Paso 1: Configuración del nombre de usuario en Git



Se configuró el nombre de usuario para Git con el siguiente comando:



```bash

git config --global user.name "mariaalvarez-cloud"



\## Paso 2: Configuración del correo electrónico en Git



Se configuró el correo electrónico para Git con el siguiente comando:



```bash

git config --global user.email "maria.alvarez@sofka.com.co"



\## Paso 3: Crear la carpeta `Clase-Git`



Se creó la carpeta `Clase-Git` dentro del directorio `Documentos` para almacenar el repositorio local.



```bash

mkdir Clase-Git

cd Clase-Git



\## Paso 4: Ejecutar el comando `ls`



Se ejecutó el comando `ls` para listar las carpetas y asegurarse de que estábamos en el directorio correcto.



```bash

ls



\## Paso 5: Ejecutar el comando `cd` para ir a la carpeta `Documentos`



Se utilizó el comando `cd` para navegar hasta el directorio `Documentos`.



```bash

cd C:/Users/maria.alvarez/Documents



\## Paso 6: Convertir la carpeta en un repositorio local de Git



Se convirtió la carpeta `Clase-Git` en un repositorio Git local con el siguiente comando:



```bash

git init



\## Paso 7: Usar el comando `git commit`



Se utilizó el comando `git commit` para registrar los cambios realizados en el repositorio local.



```bash

git commit -m "Primer commit en el repositorio"



\## Paso 8: Crear el archivo `README.md`



Se creó el archivo `README.md` para documentar el proceso realizado en el repositorio.



```bash

touch README.md



\## Paso 9: Confirmar el archivo con `git add` y `git commit`



Se agregó el archivo `README.md` al área de preparación con el comando `git add` y se guardaron los cambios con `git commit`.



```bash

git add README.md

git commit -m "Agrega el archivo README.md"



\## Paso 10: Subir al repositorio remoto en GitHub



Finalmente, subimos los cambios al repositorio remoto en GitHub.



```bash

git push -u origin main







