# Funcionamiento

Estamos usando Flask con el modelo MVC, se ve reflejado en la estructura de nuestras carpetas y archivos.

![image](https://github.com/user-attachments/assets/7cc2c32f-37e8-4771-83d7-f4d2bec427d0)

Tenemos una aplicación, que tiene su propia vista y su controlador, no usamos modelo (podríámos), ya que no necesitamos ninguna estructura lógica ni debemos guardar valores en una base de datos.

En el archivo run.py ejecutamos la aplicación en Flask y se levanta en un servidor local, solo se encarga de iniciar la aplicación.
La carpeta app representa el módulo principal de la aplicación, aquí definimos todos sus componentes de MVC.
- En el archivo __init__.py, preparamos la aplicación para su ejecución, creando una instancia de flask y registrando las rutas y controladores.
- En la carpeta controllers, definimos los controladores del módulo, en este caso solo tenemos un archivo llamado controller, donde definimos una función, donde escribimos la lógica para ejecutar la vista y los valores que se trasnportarán para usar en el html. También definimos la url, en un decorador, encima de la función, definimos la ruta y el método que usará (Get, Post, etc).
- En la carpeta templates definimos todas las vistas que usaremos en nuestra aplicación, en este caso solo usaremos, una vista, donde escribimos el html y renderizamos los párametros/valores que viajan desde el controlador.


# Evidencia

![image](https://github.com/user-attachments/assets/8a3c3e3c-44fa-495f-97ef-d35317e01631)

![image](https://github.com/user-attachments/assets/0d8340e0-4f2d-473e-8da7-5847144376b0)
