# Instalación

Software necesario:
* python 3.8 o superior. [descargar python](https://www.python.org/downloads/)
* git system control [descargar git](https://git-scm.com/downloads)

Clonar los archivos del repositorio en una carpeta local
```
git clone https://github.com/yagopajarino/mag-Bingo.git
```

Instalar las librerías y dependencias:
```
pip install -r requirements.txt
```


# Bingo numérico

Para crear un tablero de por ejemplo 90 números:
* Abrir una terminal en la carpeta donde se clonó el repositorio
* Ejecutar ```python numerico/create_tablero.py```
* Ingresar 90 en `Cantidad de números: `

El tablero se guarda en `numerico/tablero.html`

Se puede abrir ejecutando `open numerico/tablero.html`

## Utilización del tablero numérico

El tablero consta de una cuadrilla de los números del 1 al número elegido en la creación, en el ejemplo, 90.

Al hacer click sobre cualquiera de los números se cambia el color de rojo a verde, en señal de haber sido ya nombrado en el juego. Un nuevo click sobre el número lo regresa al color inicial.

El mensaje "Último número" se completa con el último presionado en la tabla.

# Bingo musical

El proceso para la partida musical consta las siguientes etapas:
1. Generación de la playlist en Spotify
2. Generación del listado de canciones
3. Creación de los cartones musicales
4. Creación del tablero de control musical

## Generación de la playlist

En una cuenta de Spotify, crear una playlist con las canciones elegidas para el juego. En lo que sigue del tutorial utilizaremos esta playlist: https://open.spotify.com/playlist/6kSIoB0kOUq5QQS3acx4ud?si=ae3a87300de141f9&pt=eebbf4bcdd51143b52f3dc7171829887

Es necesario rescatar del link de compartido de la playlist el id de la misma, que se encuentra luego de `playlist/` y antes del `?`, el id del ejemplo es: 6kSIoB0kOUq5QQS3acx4ud

## Generación del listado de canciones
Lo siguiente es:
1. Ir a https://developer.spotify.com/console/get-playlist-tracks/
2. Completar playlist_id con el id de la playlist conseguido en el paso anterior, en el ejemplo `6kSIoB0kOUq5QQS3acx4ud`
3. Completar el campo makert con `ES`
4. Completar el campo fields con `items(track(name,album(artists)))`
5. En el campo Oauth token, hacer click en **Get Token** y sin selección ninguna casilla de verificación, hacer click en **request token**
6. Hacer click en **Try it**

Luego del click, a la derecha se genera un texto que comienza

```
{
  "items": [
    {
      "track": {
        "album": {
          "artists": [
            {
               ...
```
el cual lista todas las canciones de la playlist. 

Copiar todo el texto y pegarlo en el archivo `musical/tracks.json` borrando lo que hubiera previamente en este.

Debe quedar algo como [esto](https://github.com/yagopajarino/mag-Bingo/blob/main/musical/tracks.json).

Una vez se tenga actualizado `musical/tracks.json` ejecutar lo siguiente
`python musical/get_songs.py`
que genera un excel con las canciones que se puede usar para control u otras tareas.

## Creación de cartones musicales

Ejecutar:
```
musical/createCartonesMusicales.py
```
Ingresar la cantidad de cartones y el id de la playlist.

Los archivos son guardados en `musical/cartones`

## Creación del tablero musical
Ejecutar el siguiente comando
`python musical/songsToTxt.py`

que genera el archivo `musical/canciones.txt`. Abrir el archivo, seleccionar todo el texto del mismo, copiarlo y pegarlo en `python musical/scrips.js` como lo indica el archivo.

Para abrir el tablero ejecutar: `open musical/tablero_musical.html`

