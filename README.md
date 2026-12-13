# Blog de Pastelería

Proyecto personal dedicado a la pastelería, donde documento recetas, técnicas y aprendizajes durante mi formación gastronómica.

En esta etapa, el blog comienza su transición de un programa de Python por consola a una aplicación web desarrollada con Django.

El proyecto cuenta con una estructura base de Django, una configuración regional en español y una aplicación llamada `posts`, destinada a gestionar las futuras publicaciones del blog.

## Estructura del proyecto

```
blog_pasteleria_django/
│
├── manage.py
├── README.md
├── requirements.txt
├── .gitignore
│
├── blog_project/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── posts/
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── tests.py
    ├── views.py
    └── migrations/
        └── __init__.py
```

## Organización del proyecto y aplicación

- `manage.py`: permite ejecutar los comandos de administración de Django.
- `blog_project/`: contiene la configuración general del proyecto, incluyendo el idioma, la zona horaria y las aplicaciones registradas.
- `posts/`: aplicación destinada a gestionar las futuras publicaciones del blog de pastelería.
- `requirements.txt`: contiene las dependencias y sus versiones necesarias para ejecutar el proyecto.
- `.gitignore`: evita incluir el entorno virtual, la base de datos local y los archivos temporales de Python en el repositorio.

## Cambios respecto a la entrega anterior

En la Pre-entrega 6, el blog de pastelería funcionaba como un programa de Python por consola, utilizando Programación Orientada a Objetos (POO) y persistencia de datos mediante JSON.

En esta entrega, comenzamos la transición del blog hacia una aplicación web con Django. Creamos la estructura base del proyecto, configuramos el idioma y la zona horaria, registramos la aplicación `posts` y preparamos los archivos necesarios para su instalación y ejecución.

Esta estructura será el punto de partida para desarrollar un blog web dedicado a compartir recetas, técnicas y aprendizajes relacionados con la pastelería, incorporando nuevas funcionalidades en las próximas entregas.

## Instalación y ejecución del proyecto

Para ejecutar el blog de pastelería de forma local, es necesario tener una versión de Python 3 compatible con Django y Git instalados.

### 1. Clonar el repositorio

```bash
git clone https://github.com/andrevisuales/blog_pasteleria_django.git
```

### 2. Entrar en la carpeta del proyecto

```bash
cd blog_pasteleria_django
```

### 3. Crear el entorno virtual

En macOS o Linux:

```bash
python3 -m venv venv
```

En Windows:

```powershell
python -m venv venv
```

### 4. Activar el entorno virtual

En macOS o Linux:

```bash
source venv/bin/activate
```

En Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Instalar las dependencias

```bash
pip install -r requirements.txt
```

### 6. Iniciar el servidor de desarrollo

```bash
python manage.py runserver
```

### 7. Abrir el proyecto en el navegador

Ingresar a:

http://127.0.0.1:8000/

En esta etapa del blog de pastelería, se visualizará la pantalla inicial de Django, que permite comprobar que la instalación y la configuración del proyecto funcionan correctamente.

Para detener el servidor, presionar `Ctrl + C`.