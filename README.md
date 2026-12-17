
# Blog de Pastelería

Proyecto personal dedicado a la pastelería, donde documento recetas, técnicas y aprendizajes durante mi formación gastronómica.

El proyecto consiste en un blog web desarrollado con Django, que incorpora progresivamente nuevas funcionalidades a lo largo de la diplomatura de Python.

En esta etapa, el blog cuenta con una primera interfaz visual, dos páginas navegables, templates HTML reutilizables y estilos CSS personalizados.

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
    ├── urls.py
    │
    ├── migrations/
    │   └── __init__.py
    │
    ├── templates/
    │   └── posts/
    │       ├── base.html
    │       ├── inicio.html
    │       └── acerca.html
    │
    └── static/
        └── posts/
            └── css/
                └── estilos.css
```

## Organización del proyecto y aplicación

- `manage.py`: permite ejecutar los comandos de administración de Django.
- `blog_project/`: contiene la configuración general del proyecto, incluyendo el idioma, la zona horaria, las aplicaciones registradas y las rutas principales.
- `posts/`: aplicación destinada a gestionar el contenido y las futuras publicaciones del blog.
- `posts/views.py`: contiene las funciones que renderizan los templates de cada página.
- `posts/urls.py`: define las rutas de navegación de la aplicación.
- `templates/posts/`: contiene los archivos HTML y la plantilla base reutilizable.
- `static/posts/css/`: contiene la hoja de estilos personalizada del blog.
- `requirements.txt`: contiene las dependencias y sus versiones necesarias para ejecutar el proyecto.
- `.gitignore`: evita incluir el entorno virtual, la base de datos local y los archivos temporales de Python en el repositorio.

## Cambios respecto a la entrega anterior

En la Pre-entrega 7, comenzamos la transición del blog hacia una aplicación web con Django, creando la estructura base del proyecto, configurando el entorno de desarrollo y registrando la aplicación `posts`.

En la Pre-entrega 8, avanzamos en la construcción de una primera versión visual y navegable del blog, incorporando:

- Una plantilla base HTML reutilizable.
- Una página de Inicio con la presentación del blog.
- Una página Acerca de con una breve presentación personal y el propósito del sitio.
- Herencia de templates mediante las etiquetas `extends` y `block`.
- Vistas basadas en funciones que utilizan `render()`.
- Configuración de rutas mediante `path()` e `include()`.
- Un menú de navegación entre ambas páginas.
- Archivos estáticos y estilos CSS personalizados.
- Una identidad visual inspirada en la pastelería, utilizando una paleta de colores chocolate, rosa, blanco y pequeños detalles en vainilla.
- Adaptación básica a pantallas pequeñas.

En esta etapa, el proyecto permite comprender e implementar el flujo de rutas, vistas, templates y archivos estáticos de Django.

La gestión de publicaciones mediante modelos, bases de datos y formularios se incorporará en las próximas entregas.

## Requisitos del proyecto

Para ejecutar el blog de pastelería de forma local, es necesario contar con:

- Python 3.12 como versión mínima.
- Git.
- pip para instalar las dependencias.

El proyecto fue desarrollado y probado localmente con Python 3.15.0.

Las dependencias utilizadas son:

- Django 6.1.4
- asgiref 3.13.0
- sqlparse 0.6.1

Estas dependencias se encuentran especificadas en el archivo `requirements.txt`.

Documentación de compatibilidad de Python y Django:
https://docs.djangoproject.com/en/6.1/faq/install/

## Instalación y ejecución del proyecto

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

Página de Inicio:

http://127.0.0.1:8000/

Página Acerca de:

http://127.0.0.1:8000/acerca/

Ambas páginas comparten una estructura HTML base, un menú de navegación y una hoja de estilos CSS personalizada.

En esta etapa pueden aparecer advertencias sobre migraciones pendientes de Django, las cuales no impiden el funcionamiento de las páginas implementadas.

Para detener el servidor, presionar `Ctrl + C`.
