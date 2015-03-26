#CONTROLADORES
Un controlador en el framework, es aquella clase ubicada en el directorio `aplication/controller` y que extiende de la clase `core_controller` definida en el core del framework.

Un controlador es un medio de comunicación entre el modelo y la vista, un controlador representa la **Lógica de la aplicación** durante las explicaciones sera común escuchar dos términos importantes.
* Lógica del negocio
* Lógica de la aplicación

El primero indica la lógica que representa entidades de la vida real, mientras que la segunda se encarga de la lógica que nuestra aplicación necesita realizar para que sea funcional.

El acceso a nuestra aplicación es hecha mediante los controladores, recordando que nuestra URL es la que llama al controlador necesario.

###Metodo Action()
Cuando la URL llama a un controlador sin especificar un método especifico, SilverCoding intentara ejecutar el método `action()` del controlador que se halla solicitado.

Por lo que cada controlador que se implemente **debera definir el metodo** `action()`.


#MÉTODOS DE LAS CLASES CONTROLADORES:

##redirect
Redirecciona hacia una url especifica.

####Descripción 
```
void redirect(String $url);
```
Redirecciona hacia una url especificada, y termina la ejecución, 
puede ser usado para redireccionar hacia otro controlador y a un método especifico.
Si se ha configurado el `.htaccess` correctamente, bastara con solo poner el nombre del controlador que se quiere redireccionar.

####Parámetros
> **url** : define la url a la cual se va a redireccionar.

####Retorno
Ninguno.

####Ejemplo
```
class controller extends core_controller {
   function __construct(){}

   function action() {
     $this->redirect('anotherController')
   }
}
```

Se redireccionara hacia el controlador: `anotherController` (Tomando en cuenta que se ha configurado el `.htaccess`)


##load_model
Carga un modelo en el controlador.

####Descripción 
```
void load_model(String $modelName);
```
Carga un modelo en la clase controlador para luego poder ser accedida como una variable de clase, desde el mismo controlador.
SilverCoding ya conoce el directorio donde están alojados los modelos, por lo que solo es necesario pasar el nombre de la clase del modelo.

####Parámetros
> **modelName** : El nombre de la clase modelo que se quiere llamar.

####Retorno
Ninguno.

####Ejemplo:
```
class model extends core_model {
   function get(){}
}

//======================

class controller extends core_controller{
  function __construct(){}

  function action(){
    $this->load_model('model');       //Usando el metodo
    $this->model->get();              //invocando el metodo get() de la clase model
  }
}
```
