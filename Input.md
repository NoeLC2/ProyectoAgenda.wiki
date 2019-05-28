# Lectura de los ficheros
La manera en que se leen los diferentes tipos de archivos que utilizaremos es similar, el resultado final es el almacenamiento de la información en objetos que iremos utilizando a través de la ejecución del programa.

### Peticiones

El fichero de peticiones contiene una serie de líneas con la información organizada de la siguiente manera:

| Actividad | Sala  | Fecha Inicio | Fecha Finalización | Días de la semana | Horario |
|:---------:|-------|--------------|--------------------|-------------------|---------|
| Reunión1  | Sala1 | 20/12/2018   | 14/07/2019         | LMJV              | 13-14   |

Como la estructura de cada línea debería ser la misma (en caso contrario seguramente habrá una excepción), podemos recorrer cada línea y para cada una crear un objeto Petition. Usamos un Scanner para leer cada línea y separamos cada parámetro por espacios. Al final el método devolverá una List de Petitions. En este método también aprovechamos para desechar todas las peticiones que tengan errores de formato, como que la fecha de inicio sea posterior a la de finalización, que se usen demasiadas franjas horarias o que la hora de inicio sea posterior a la de finalización. Si esto ocurre, la petición se desestimará y se llamará a un método de OutputLogIncidents para que se escriba en el log de incidentes por qué no se ha procesado esa petición.

### Config

El fichero config tiene dos líneas, cada una con dos parámetros diferentes. La primera línea contiene el año y el mes para los que queremos imprimir la agenda, y la segunda incluye los códigos de idioma para el idioma de entrada y el de salida. De manera parecida a como se ha hecho con las peticiones, usamos un Scanner para leer las dos líneas y creamos un objeto Petition, que es lo que el método devolverá.

### Internacional

Los ficheros internacional tienen una extensión diferente dependiendo del idioma (.CAT, .ESP, .ENG). Estos incluyen todas las palabras específicas para un cierto idioma y se usarán dependiendo de lo que se especifique en el fichero config. Originalmente tenía 8 líneas, pero una más fue añadida con una palabra extra para indicar la disponibilidad de la sala. Algunos de los atributos son Strings simples y otros son arrays de Strings. Usamos un bucle for que iterará por cada línea y detectará si se debe usar un String o un String[], y cada atributo se irá añadiendo a un ArrayList de objetos. Finalmente creamos un objeto International a partir de esa lista.