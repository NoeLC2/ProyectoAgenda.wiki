# Output
Tenemos dos salidas, los ficheros HTML y el log de incidencias.

## Salida HTML

## Log de incidencias
El log se va escribiendo dinámicamente a medida que se ejecuta el programa. De esta manera evitamos tener que recoger todas las incidencias que se vayan produciendo, así a medida que se encuentra un error de formato o una colisión, nos encargamos de ello directamente.
Al finalizar el programa, en el main llamamos a un método extra que nos informará de cuántas peticiones no se han podido realizar, ya sea por un formato inadecuado o por solapamientos entre horarios.