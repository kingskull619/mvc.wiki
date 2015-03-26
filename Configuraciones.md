# Configuraciones

Silvercoding tiene ciertos archivos que pueden ser configurados para un mejor uso del mismo, estos archivos tendran que ser abiertos y personalizados luego de instalar el framework.

Dichos archivos se encuentran ubicados en el directorio `aplication/config/`

Entre esos archivos se encuentran:

Archivo | Proposito
------- | -------
`config.php` | Este archivo esta destinado a contener las variables de configuracion principales, estas variables son necesarias para el funcionamiento correcto del framework, no llenar correctamente alguna variable podria ocasionar errores del framework.
`database.php` | Contiene variables para configurar las conecciones a base de datos, permitiendo cambiar el manejador de bases de datos y configurar los accesos, para el uso de conecciones. <br> Este archivo puede no ser configurado si no se necesita conectar a base de datos durante la aplicacion.
 

#config.php

Las variables que encontramos en nuestro archivo son:

Variable | Descripcion
------- | -------
`app_name` | app_name de manera opcional se describe el nombre de su aplicacion web, puede poner el nombre del directorio donde esta instalado el framework.
`aplication_folder` | usted puede cambiar de nombre el directorio donde se aloja su aplicacion (directorio: aplication) siempre y cuando modifique la variable que hace referencia a esta.
`public_folder` | usted puede cambiar de nombre el directorio donde se aloja sus archivos publicos (directorio: public)	siempre y cuando modifique la variable que hace referencia a esta
`base_url` | Esta variable se llena de manera automatica si su directorio donde se aloja su framework tiene el mismo nombre que su variable app_name, en caso de no serlo puede modificar esta variable con la url donde esta su aplicacion.
`default_controller` | cuando la url no contiene ningun controlador definido en esta, se puede llamar a un controlador por default. Usualmente podria ser la pagina de inicio de su aplicacion web, para que esta sea ejecutada cuando se acceda a la url raiz

#database.php
El archivo de configuracion database puede ser configurado para aceptar diferentes manejadores de base de datos.
Cada una tiene una configuracion especial:

##DBDRIVER
EL dbdriver es el que determina el manejador de base de datos que puede usar, la versión de silvercoding `1.0` puede manejar los siguientes manejadores de base de datos:

* mysql
* csv

###MYSQL
La configuración para mysql es la que viene por default en el archivo `database.php`. Las variables necesarias para usar esta configuración son:

Variable | Descripción
------- | -------
`dbdriver = mysql` | Esta variable determina el manejador que se va a usar, para poder usar la configuracion de mysql es necesario definir esta variable con el valor: `mysql`.
`dbhostname` | Define el host donde esta alojado la base de datos que se va a usar.
`dbusername` | El usuario para acceder al host donde esta alojado la base de datos.
`password`   | La contraseña para acceder al host donde esta alojado la base de datos.
`dbname`| El nombre de la base de datos a usar.

###CSV
Se puede usar un archivo csv para almacenar informacion de base datos, esto no es recomendable para nada, sin embargo silvercoding puede manejar esto.

Variable | Descripción
------- | -------
`dbdriver = csv` | Esta variable determina el manejador que se va a usar, para poder usar la configuracion para un archivo csv es necesario definir esta variable con el valor: `csv`.
`csvpath` o `dbname`| Se puede usar cualquiera de estos dos nombres de variables. <br> Define el directorio donde se encuentra ubicado el archivo csv. <br> Se recomienda poner el archivo en la carpeta `aplication` creando un nuevo directorio llamado `csv`.