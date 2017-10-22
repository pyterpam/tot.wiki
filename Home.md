Tourism on Twitter:
Servicio para la creación de Datasets, en el ámbito del turismo local.
Datos base:
* Dataset público establecimientos turísticos en formato .csv (por ejemplo Castilla y León)
* API Twitter: Creación fichero con la escucha de términos extraídos del dataset anterior. (nombre de establecimientos, poblaciones, etc).

Arquitectura:
* Lectura del fichero .csv por el aplicativo que al que se le pasarán dos parámetros, el nombre del fichero y el nombre de la columna del fichero .csv de la que se van a extraer los datos para la escucha.
* Inyección al aplicativo de escucha de tuits, de los términos a escuchar y creación de un fichero.
* Tratamiento de los ficheros para la creación del dataset final.
