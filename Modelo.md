# MODELOS

Un modelo en el framework, es aquella clase ubicada en el directorio `aplication/model` y que extiende de la clase `core_model` definida en el core del framework.

Un modelo es una clase encargada del manejo de entidades y su almacenamiento, un modelo representa la Lógica del negocio durante las explicaciones sera común escuchar dos términos importantes.

Lógica del negocio
Lógica de la aplicación
El primero indica la lógica que representa entidades de la vida real, mientras que la segunda se encarga de la lógica que nuestra aplicación necesita realizar para que sea funcional.

El modelo administra las conexiones a bases de datos para hacer movimientos de entidades entre la base de datos y la aplicación.
Por lo que un modelo también es un medio de comunicación entre la base de datos y nuestra aplicación.

# La variable DB
Todos los modelos del framework pueden hacer uso de la variable DB, `$this->db`; esta variable representa un objeto de coneccion a base de datos, independientemente del DBDRIVER ( [ver configuraciones de base de datos](https://github.com/kingskull619/mvc/wiki/Configuraciones#databasephp) ) la variable se comportara igual.

El objeto DB tiene varios metodos [Active Record]() que pueden ser usados para hacer transacciones a la base de datos.

#Ejemplo de un modelo

```
class modelo extends core_model{
    function __construct(){
          parent::__construct();
    }

    function getFronDB(){
          $this->db->get('modelo');
    }
}
```