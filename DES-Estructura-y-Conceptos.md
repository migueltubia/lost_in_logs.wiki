# Estructura y conceptos

En esta página se expondrán las motivaciones, cómo se pretenden abordar las diferentes ideas y necesidades, estructura global. Se marcará la estructura global del proyecto, cómo hacer que se escalable, etc.

## Situación y contexto

En un DFIR se suelen recibir numerosos logs a analizar, de diferentes dispositivos. Lo más normal, Firewalls y Servidores (Windows/Linux) y Estaciones de trabajo.

Una de las tareas que nos parecen más duras es analizar todas las conexiones de red establecidas. Muchas veces no se sabe de donde viene el ataque, o cuál fue el vector de entrada. Mientras se analizan otros elementos (correos sospechosos, etc.), una de las primeras acciones es la revisión de conexiones de red.
Además, según se avanza en el ejercicio, se reciben más logs de otros sistemas, que entre otros datos dicen qué equipos han conectado con este en investigación. Esta información debería ser complementaria a la ya recopilada, y se debe evitar tener que repetir trabajo. Es habitual que las mismas IPs, vistas en lugares y días diferentes, se vuelvan a revisar, con la consecuente pérdida de tiempo.

Con esto en mente, pretendemos hacer una herramienta que pueda ingestar diferentes tipos tipos de evidencias (en formato ficheros de log). Tratamos dos tipos diferentes, por su formato:
* Eventos en fichero de texto. Cada uno será diferente, pero con diferentes parseos y técnicas, poder extraer la información que necesitamos.
* Evento en formato evtx de Windows.

De todos modos, estaría bien dejar esto abierto para poder añadir más formato que a día de hoy no contemplamos. De estos eventos debemos sacar la siguiente información de las conexiones:
* IP y puerto origen.
* IP y puerto destino.
* Usuario que realiza la conexión.
* Aplicación utilizada, si se dispone del dato.
* Cantidad de bytes transferidos/recibidos.
* Estaría bien disponer del resultado de la conexión (permitida, o no permitida) o de la acción realizada (login correcto o no).

Además, como en todo DFIR vendrá bien poder añadir información adicional que sirve de apoyo, como:
* Inventario de equipos (relación IP-Nombre).

Toda esta información se ingestará y almacenará de forma relacionada, de forma que luego, en una visualización Web, se pueda consultar, por ejemplo:
* Visión global de todas las conexiones existentes.
* Conexiones de una máquina, y distintos caminos posibles.
* Filtros por usuarios, IPs, nombres...
* Distinguir, por colores, el resultado de la acción.
* Distinguir, por grosor de la conexión, el volumen de información transmitido.
* Poder desarrollar otras funciones a medida.

Estas son las necesidades de base, que no impide que se vayan a añadir más poco a poco, pero es la idea con la que nace.

## Arquitectura

Para poder realizar estas funciones, necesitamos:

* Un sistema de recogida de eventos y que los parsee.
* Una BD dónde almacenar la información de forma relacionada.
* Un sistema de visualización.

Se deciden las siguientes tecnologías para los diferentes tipos de logs que se pueden recoger:

* Para ficheros de texto, se usará pygrok.
* Para logs de Windows en evtx, se usará python-evtx.
* Para logs en formato JSON, se usará la propia librería JSON de Python.
* Para logs en XML, se usará la propia librería XML de Python.

Además, se usarán:

* Neo4J como BD de grafos para almacenar la información.
* Como servidor Web para visualizar los datos, POR DEFINIR.

De forma resumida, la cosa quedaría así:

Fichero de log --> Parseo y Normalización --> Neo4J --> Visualización Web

Para cada fichero se realizarán las siguientes acciones:

* Leer el fichero línea a línea.
* Parsear y recoger [[los datos necesarios|DES Nomenclatura]].
* [[Almacenar los datos en la BD|DES DataBase]].