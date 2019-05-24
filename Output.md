# Output
Tenemos dos salidas, los ficheros HTML y el log de incidencias.

## Salida HTML

Esta parte del programa es una de las más retorcidas, funciona correctamente pero no es agradable a la vista. El método recibe un String "room", dos objetos International (in y out), una lista de peticiones procesadas para esa sala y un objeto Config. Primero se genera el array bidimensional con toda la información para ese mes. A continuación plantamos el terreno para poder iterar sobre la tabla de manera coherente con los días que se van recorriendo. A partir del mes y el año de la config (aunque lo podríamos sacar de las peticiones directamente) obtenemos toda la información del mes, como el día de la semana en que empieza, el número de días que tiene y el número de semanas que tiene el mes. Luego, como extra, creamos un set con todas las actividades que se hacen, y un array con nombres de colores que utilizaremos más adelante.

Luego se pasa a crear un StringBuilder que irá añadiendo todo el texto del HTML que queramos. Empezamos dando un mínimo de CSS y un título de la página usando las palabras del objeto International de salida. Como las salas tienen el formato "Sala1", hemos usado regex para separarlo en "Sala 1", lo mismo con las actividades. Una vez creados los títulos pasamos a crear las tablas.

Con un bucle for creamos las tablas que sean necesarias (4, 5 o 6, dependiendo del número de semanas en el mes). Para cada tabla creamos sus correspondientes th, que incluirán información sobre la semana del año en la que estamos y los días de la semana.

## Log de incidencias
El log se va escribiendo dinámicamente a medida que se ejecuta el programa. De esta manera evitamos tener que recoger todas las incidencias que se vayan produciendo, así cuando se encuentra un error de formato o una colisión, nos encargamos de ello directamente. El método recibe dos argumentos, la petición que ha fallado y el tipo de colisión (o, en el caso de colisiones la petición y la actividad con la que ha colisionado). Hay un contador estático que, si al ejecutarse el método es 0, escribe un "título" para agrupar las incidencias en dos grupos. También sirve para llevar la cuenta de las peticiones creadas.
Al finalizar el programa, en el main llamamos a un método extra que nos informará de cuántas peticiones no se han podido realizar, ya sea por un formato inadecuado o por solapamientos entre horarios.