# Blog de Pastelería

Proyecto personal dedicado a la pastelería, donde documento recetas, técnicas y aprendizajes durante mi formación gastronómica.

El proyecto consiste en un blog web desarrollado con Django, que incorpora progresivamente nuevas funcionalidades a lo largo de la diplomatura de Python.

En esta etapa, el blog cuenta con una interfaz visual, dos páginas navegables, templates HTML reutilizables, estilos CSS personalizados y un sistema de gestión de publicaciones mediante modelos, bases de datos y el panel administrativo de Django.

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
    │   ├── __init__.py
    │   └── 0001_initial.py
    │
    ├── templates/
    │   └── posts/
    │       ├── base.html
    │       ├── inicio.html
    │       ├── acerca.html
    │       └── lista_posts.html
    │
    └── static/
        └── posts/
            └── css/
                └── estilos.css
```

## Organización del proyecto y aplicación

- `manage.py`: permite ejecutar los comandos de administración de Django.
- `blog_project/`: contiene la configuración general del proyecto, incluyendo el idioma, la zona horaria, las aplicaciones registradas y las rutas principales.
- `posts/`: aplicación destinada a gestionar el contenido y las publicaciones del blog.
- `posts/models.py`: define el modelo Post y los campos que conforman cada publicación.
- `posts/admin.py`: configura la administración de publicaciones desde el panel administrativo de Django.
- `posts/migrations/`: contiene las migraciones que permiten crear y actualizar la estructura de la base de datos.
- `posts/views.py`: contiene las funciones que realizan consultas a la base de datos y renderizan los templates.
- `posts/urls.py`: define las rutas de navegación de la aplicación.
- `templates/posts/`: contiene los archivos HTML y la plantilla base reutilizable.
- `lista_posts.html`: presenta la bienvenida al blog y muestra dinámicamente las publicaciones disponibles.
- `static/posts/css/`: contiene la hoja de estilos personalizada del blog.
- `requirements.txt`: contiene las dependencias y sus versiones necesarias para ejecutar el proyecto.
- `.gitignore`: evita incluir el entorno virtual, la base de datos local y los archivos temporales de Python en el repositorio.

## Evolución del proyecto

### Pre-entrega 7

Comenzamos la transición del blog hacia una aplicación web con Django, creando la estructura base del proyecto, configurando el entorno de desarrollo y registrando la aplicación `posts`.

### Pre-entrega 8

Avanzamos en la construcción de una primera versión visual y navegable del blog, incorporando:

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

### Pre-entrega 9

En esta etapa, incorporamos la gestión de publicaciones mediante modelos, bases de datos y el panel administrativo de Django.

Las funcionalidades implementadas son:

- Creación del modelo `Post`.
- Generación y aplicación de migraciones.
- Almacenamiento de publicaciones en una base de datos SQLite.
- Registro y configuración del modelo en el panel administrativo de Django.
- Creación de un superusuario para administrar el contenido.
- Creación de tres publicaciones de prueba con diferentes estados.
- Consultas a la base de datos mediante el ORM de Django.
- Filtrado de publicaciones según su estado.
- Ordenamiento de publicaciones por fecha de creación, de la más reciente a la más antigua.
- Renderizado dinámico de publicaciones mediante un template HTML.
- Visualización de un mensaje cuando no existen publicaciones disponibles.
- Actualización de los enlaces del menú mediante la etiqueta `url` de Django.
- Incorporación de tarjetas y estilos CSS para mejorar la presentación y lectura de las recetas.

La página de Inicio conserva la presentación del blog e incorpora un listado dinámico de las publicaciones que se encuentran en estado publicado.

## Modelo de publicaciones

El modelo `Post` contiene los siguientes campos:

| Campo | Tipo | Descripción |
|---|---|---|
| titulo | CharField | Título de la publicación, con un máximo de 200 caracteres. |
| contenido | TextField | Contenido de la publicación. |
| autor | CharField | Nombre de la persona autora, con un máximo de 100 caracteres. |
| fecha_creacion | DateTimeField | Fecha y hora de creación, generadas automáticamente. |
| estado | CharField | Estado actual de la publicación. |

Los estados disponibles son:

- Borrador.
- Publicado.
- Archivado.

El estado predeterminado de una nueva publicación es Borrador.

Únicamente las publicaciones en estado Publicado se muestran en la página de Inicio.

## Requisitos del proyecto

Para ejecutar el blog de pastelería de forma local, es necesario contar con:

- Python compatible con la versión de Django especificada.
- Git.
- pip para instalar las dependencias.

El proyecto fue desarrollado y probado localmente con Python 3.15.0.

Las dependencias utilizadas son:

- Django 6.1.4
- asgiref 3.13.0
- sqlparse 0.6.1

Estas dependencias se encuentran especificadas en el archivo `requirements.txt`.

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

### 6. Aplicar las migraciones

```bash
python manage.py migrate
```

Este comando crea la base de datos local SQLite y las tablas necesarias para el funcionamiento del proyecto.

### 7. Crear un superusuario

```bash
python manage.py createsuperuser
```

Completar los datos solicitados en la terminal para crear una cuenta con acceso al panel administrativo.

### 8. Iniciar el servidor de desarrollo

```bash
python manage.py runserver
```

### 9. Abrir el proyecto en el navegador

Página de Inicio:

http://127.0.0.1:8000/

Página Acerca de:

http://127.0.0.1:8000/acerca/

Panel administrativo:

http://127.0.0.1:8000/admin/

Las páginas de Inicio y Acerca de comparten una estructura HTML base, un menú de navegación y una hoja de estilos CSS personalizada.

Para detener el servidor, presionar `Ctrl + C`.

## Gestión de publicaciones

Para crear y administrar publicaciones:

1. Ingresar al panel administrativo de Django.
2. Iniciar sesión con las credenciales del superusuario creado anteriormente.
3. Acceder al modelo Post.
4. Crear una nueva publicación.
5. Completar los campos de título, contenido y autor.
6. Seleccionar el estado de la publicación.
7. Guardar los cambios.
8. Regresar a la página de Inicio para visualizar las publicaciones que se encuentran en estado Publicado.

El panel administrativo también permite buscar publicaciones por título, contenido o autor, filtrar por estado y fecha de creación, y modificar el estado directamente desde el listado.

## Publicaciones de prueba

Durante el desarrollo de la Pre-entrega 9 se crearon las siguientes publicaciones:

| Publicación | Estado |
|---|---|
| Ganache de chocolate y naranja | Publicado |
| Crema pastelera de vainilla y limón | Publicado |
| Masa sablée de almendras y vainilla | Borrador |

Estas publicaciones permitieron comprobar el funcionamiento del modelo, el panel administrativo, las consultas mediante el ORM y el renderizado dinámico del contenido.

La base de datos local `db.sqlite3` no se incluye en el repositorio. Por lo tanto, al instalar el proyecto por primera vez, será necesario crear nuevas publicaciones desde el panel administrativo.

Si no existen publicaciones en estado Publicado, la página de Inicio mostrará el mensaje:

"Todavía no hay publicaciones disponibles."