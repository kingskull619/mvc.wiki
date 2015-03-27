Una vista en el framework, es aquel archivo `.php` ubicado en el directorio: `aplication/view`

Una vista generalmente contiene formatos de HTML y esta dedicada a la presentacion visual de nuestra aplicacion; la vista, es lo que el usuario final ve e interactua.
Es un medio de comunicacion entre el usuario final y nuestra aplicacion.

Una vista puede no contener sentencias `php` aunque la extension del archivo sea `.php` puede solo tener contenido estatico en `html`.

Las vistas no necesitan ser clases ni extender de ningun tipo de clase php, son contenido estructural frecuentemente en `html`.
Sin embargo aunque esto no sea lo adecuado, no esta prohibido el hacerlo.

#Ejemplo de una vista

`vista.php`
```
<!DOCTYPE html>
<html lang="en">
<head>
	<meta charset="UTF-8">
	<title>My view</title>
</head>
<body>
	<?php echo $var ?>
        <!-- la variable var es contenido dinamico que pasa por el metodo load_view en el controlador que llama a la vista. -->
</body>
</html>
```

la variable var es contenido dinamico que pasa por el metodo [load_view](https://github.com/kingskull619/mvc/wiki/Controladores#load_view) en el controlador que llama a la vista.