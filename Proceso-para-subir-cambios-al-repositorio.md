# Branches

## master
Esta es branch principal desde la que se publica a www.hojaalviento.com automáticamente.

## develop
Branch para desarrollo back end y front end. Una vez que el equipo de desarrollo da el visto bueno al contenido de esta branch, se realiza un merge a master para su publicación.

# Cómo subir cambios a develop
_Nota:_ Todos los comandos se ejecutan desde el directorio principal del proyecto HojaAlViento

1. Realizar cambios en ambiente local y probar que funcionen correctamente.

2. Asegurarse de que el repositorio local apunta a develop y contiene los últimos cambios

`   $ git stash`

`   $ git checkout develop`

`   $ git pull`

`   $ git stash pop`

3. Agregar cada archivo modificado a commitear al area de stage

`   $ git add ruta/del/archivo/modificado`

4. Asegurarse que todos los archivos modificados están en area de stage

`   $ git status`

5. Realizar commit en el repositorio local

`   $ git commit -m "Mensaje explicando de forma breve el cambio realizado"`

6. Enviar el commit a la branch en este repositorio remoto

`   $ git push`

7. Avisar al equipo de desarrollo.

_Notas adicionales_

* Realizar commits atómicos: Es decir, que cada conjunto de cambios deben funcionar como una sola unidad. 
* Antes de 

