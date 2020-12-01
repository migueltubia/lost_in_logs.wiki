La base del sistema es el almacenamiento de datos de las conexiones de redes vistas en distintos sistemas (ficheros de logs) y su explotación y visualización.

Por lo tanto, para que el almacenamiento y la visualizacion sea consistente, se debe establecer un mismo diccionario de datos (variables) a tener en cuenta. Dado que cada log o sistema puede tener una estructura distinta, nombres diferentes para mismos campos, este [[diccionario de datos|DES Nomenclatura]] marcará la coherencia y uniformidad entre todos los sistemas.

El sistema debe proveer de una base común, que hable con la BD, y se comunique con los logs. Dado que se puede hablar con diferentes logs, y cada uno tendrá una estructura propia, podemos decir que cada log necesitará su propia definición de parseo. Esto significa que se necesitará un fichero de definición para cada tipo de log. Además, identificamos varios tipos de logs diferentes:

* Ficheros de log en texto plano.
* Fichero en JSON.
* Ficheros de logs de Windows, en evtx.
* Ficheros en XML.
* Otros... ¿?

Y cada fichero identificará los campos que se necesitan de distinta forma.

A alto nivel se puede definir el esquema de la siguiente forma:

`
    BD <-- Engine <-- Parser <-- Parser_Text <-- Fortinet

                                             <-- Palo alto

                             <-- Parser_JSON

                             <-- Parser_Win

                             <-- Parser_XML`


