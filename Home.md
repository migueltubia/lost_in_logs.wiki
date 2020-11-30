**Bienvenido a Lost in Logs**

**PROYECTO EN DESARROLLO AÚN**

Esta página servirá de índice para toda la documentación desarrollada. Distinguimos dos tipos de documentación:
* Desarrollador. Info de desarrollo, interesante para ver las tripas o nuestra falta de cordura mental.
* Usuario. Útil para saber como usar la herramienta.

**Objetivo del proyecto**

Lo primero es introducir el proyecto. Nosotros, como profesionales de la ciberseguridad, nos enfrentamos a numerosos [DFIR](https://en.wikipedia.org/wiki/Digital_forensics). Si tú también tienes los mismos retos, ¿nunca te has sentido abrumado por la cantidad de logs a analizar? ¿No tienes la sensación que esa IP que estas verificando ya la has verificado antes? ¿No tienes que hacer mucho trabajo manual y estar pico y pala analizando, anotando y tirando de muchos Excel?

Pues nosotros sí. Y por eso, hartos de tanto Excel, hemos querido desarrollar algo que nos facilite la vida. 

Esta herramienta pretende automatizar ciertas tareas que realizamos en los DFIR, sobre todo orientado a conexiones de red (hay otras herramientas que analizan los logs de Windows hay otras herramientas fantásticas como [LogonTracer](https://github.com/JPCERTCC/LogonTracer)).
Podemos tener eventos de conexiones de red en varios sitios:
* Firewalls, lo más habitual.
* Windows. Sin meternos en los códigos (que algo haremos también), te dan información de comunicación interna.
* NIDS o sondas de red.
* Sitios en Cloud, como Office365.

Estos son los más habituales. Lo que queremos hacer es recoger estos logs y:
* Sacar las IPs origen y destino y tener un registro de la comunicación (puertos, aplicaciones, usuarios, bytes enviados/recibidos...).
* Las IPs externas, consultarlas con sitios de intel, como VirusTotal, para tener registrados "sitios sospechosos".
* Durante un DFIR irán dando las evidencias poco a poco, por lo que podríamos ir añadiendo nuevas evidencias/ficheros a las almacenadas e ir ampliando la visión del incidente.
* Poder consultar esta información de forma ágil: filtros, ver grafos de conexión por usuario, información transmitida, etc.

Como no, nos gustaría crear una herramienta escalable, esto, que cualquier persona pueda contribuir con más información:
* Nuevos parseos para sistemas que no teníamos controlados.
* Nuevas integraciones con más sistemas de intel.
* Más indicadores a tener en cuenta en los análisis.

Empezaremos poco a poco, y esperamos ir añadiendo cada vez más capacidades.

**Información de desarrollo**

[[Estructura y conceptos|DES-Estructura-y-Conceptos]]

[[Nomenclatura y diccionario de datos|DES Nomenclatura]]

[[Almacenamiento en la BD|DES DataBase]]

[[Diseño|DES Diseño]]


**Información de usuario**

Espera a que acabemos la herramienta primero, ¿no?
