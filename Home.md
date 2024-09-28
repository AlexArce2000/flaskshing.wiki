# Welcome to the flaskshing wiki!
Flaskshing está diseñado con Flask. Flask es un microframework para Python que se utiliza para desarrollar aplicaciones web. Es ligero y fácil de usar, ideal para proyectos pequeños y medianos. Permite crear aplicaciones web rápidamente, proporcionando las herramientas necesarias para manejar rutas, solicitudes y respuestas.

## Instalación
Puede ser desde un entorno virtual o local
```
pip install Flask
```

## Estructura básica
```
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return '¡Hola, mundo!'

if __name__ == '__main__':
    app.run(debug=True)

```
Se ejecuta con `python nombreapp.py`, abre el navegador y ve en `http://127.0.0.1:5000/` donde se estará ejecutando


## Descripción de las funciones utilizadas en el proyecto
1. `render_template_string`: Esta función permite renderizar una cadena de texto como HTML. Es útil cuando deseas devolver contenido HTML dinámico directamente desde una función de vista, sin necesidad de crear un archivo de plantilla por separado.
2. `request`: Este objeto se utiliza para acceder a los datos enviados en las solicitudes HTTP, como los datos de formularios. Permite obtener información del usuario, como el nombre de usuario y la contraseña en un formulario de inicio de sesión.
3. `redirect`: Esta función se utiliza para redirigir al usuario a una URL diferente después de una acción, como un inicio de sesión exitoso. Facilita la navegación en la aplicación, guiando a los usuarios a las páginas adecuadas tras sus interacciones.

## Componentes Principales
1. Instanciación de Flask:
```
app = Flask(__name__)
```
Se crea la instancia de la aplicación Flask, que gestiona las rutas y las configuraciones.
2. Rutas y Métodos HTTP:
* @app.route('/'): La ruta principal que presenta las opciones de inicio de sesión.
* @app.route('/fake_login', methods=['POST']): Ruta que procesa el formulario de inicio de sesión. Captura las credenciales y redirige al usuario.
3. Captura y Almacenamiento de Credenciales:
Las credenciales se guardan en un archivo de texto (credenciales.txt) usando el siguiente código:
```
def handle_login(self, username, password, template_name):
    with open("credenciales.txt", "a") as f:
        f.write(f"User: {username}\nPass: {password}\nRed: {template_name}\n")
```
4. Carga de Plantillas HTML:
Se utilizan archivos HTML para crear las interfaces de inicio de sesión. La función get_html carga el contenido de estos archivos:
```
def get_html(self, option):
    with open('template/facebook/index-Facebook.html', 'r', encoding='utf-8') as file:
        contenido = file.read()
    return contenido
```
Puede que se carguen más plantillas utilizando el mismo script.

5. Redirección Post-Ingreso:
Después de capturar las credenciales, el usuario es redirigido a la página real de la red social correspondiente utilizando la función `redirect`.


### Ejecución del Servidor
La aplicación se ejecuta con el siguiente bloque de código, que también permite reiniciar el servidor en modo de depuración:
```
if __name__ == '__main__':
    app.run(host='127.0.0.1', port=5000, debug=False)
``` 