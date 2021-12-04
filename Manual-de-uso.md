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