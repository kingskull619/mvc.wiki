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

#Ejemplo de un controlador:

```
class controller extends core_controller{
    function __construct(){}

    function action(){
         echo "Hello world";
    }

    function hello($name){
        echo "Hello ".$name;
    }
}
```

#MÉTODOS DE LAS CLASES CONTROLADORES:
<br><br>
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

<br><br><br>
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
<br><br><br>
##load_view
Carga una vista en el controlador.

####Descripción 
```
Mixed load_view(String $viewName [, array() $data, bool $async]);
```
Carga una vista en el controlador para ser mostrada en pantalla o cargada como variable.
Tiene dos formas de cargar la vista dependiendo si es especificada la variable opcional `$async`.
Si la variable no se especifica, cargara la vista en pantalla, si es especificada, regresara la vista en forma de variable.

####Parámetros
> **viewName** : El nombre de la clase modelo que se quiere llamar.

> **data** : Un arreglo asociativo de la forma: `array('key' => $value)`; en el cual se declaran los datos que pueden ser pasados a la vista.
Y luego ser solicitados en la vista llamando a la variable por el nombre de su llave (key): `$key`.

> **async** : un booleano que especifica la forma en la que la vista sera cargada.
> * *async = false o variable no especificada* : Se cargara la vista en pantalla, mostrandose en el navegador.
> * *async = true* : Se devolvera la vista como variable.

####Retorno
- Si `$async = true` Devolverá el contenido del búfer de salida, en otras palabras devolvera la vista del navegador.

- Si `$async = false` o `$async` no especificada, no devolverda nada.

####Ejemplo:
```
 //vista.php
<php?
 echo "Hello world";
?>
//======================

class controller extends core_controller{
  function __construct(){}

  function action(){
    $this->load_view('vista');          //esto seria equivalente a: $this->load_view('vista', array(), false);
                                        //Tambien: $this->load_view('vista', array());
  }
}
```

Resultado del buffer de salida:

```
hello world;
```

**Pasando variables por el parametro** `data`:

```
 //vista.php
<php?
 echo $var;
?>
//======================

class controller extends core_controller{
  function __construct(){}

  function action(){
    $msg = 'Hello world';
    $this->load_view('vista', array('var' => $msg));     //esto seria equivalente a: $this->load_view('vista', array('var' => $msg), false);
  }
}
```

Resultado del buffer de salida:
```
hello world
```

**Pasando vista a una variable:**
```
//vista.php
<php?
 echo "Hello world"
?>
//======================

class controller extends core_controller{
  function __construct(){}

  function action(){
    $view = $this->load_view('vista', array(), true);     
  }
}
```

Resultado del buffer de salida:
```
```