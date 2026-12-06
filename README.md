# U.V.A. — Comunidad universitaria

**Autoras:** Diana Guillén · Priscila Segura

U.V.A. (*Universidad · Voces · Aprendizaje*) es una red social dirigida a estudiantes de una universidad ficticia que buscan un espacio con información útil sobre las diferentes carreras, sus enfoques y las experiencias de estudiantes más avanzadas. Es un entorno **por y para estudiantes**: cualquier persona puede leer las publicaciones, y quienes se registran pueden compartir consejos, experiencias y preguntas organizadas por carrera y tema.

**Tipo de proyecto:** aplicación web con Django.

---

## Tecnologías y bibliotecas

| Herramienta | Versión | Uso |
|---|---|---|
| Python | 3.15 (compatible con 3.12 o superior) | Lenguaje de programación |
| Django | 6.1.3 | Framework web |
| asgiref | (dependencia de Django) | Soporte ASGI |
| sqlparse | (dependencia de Django) | Formateo de SQL |
| tzdata | (solo Windows, dependencia de Django) | Zonas horarias |
| SQLite | incluida en Python | Base de datos |

Todas las dependencias se encuentran en `requirements.txt`.

---

## 6. Instalación y ejecución

**Requisitos previos:** tener instalados Python 3.12 o superior y Git.

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/USUARIO/REPOSITORIO.git
   cd REPOSITORIO
   ```

2. **Crear y activar un entorno virtual**
   - Windows:
     ```bash
     python -m venv venv
     venv\Scripts\activate
     ```
   - macOS / Linux:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. **Instalar las dependencias**
   ```bash
   pip install -r requirements.txt
   ```

4. **Aplicar las migraciones** (crea la base de datos `db.sqlite3` con las tablas de usuarias y publicaciones)
   ```bash
   python manage.py migrate
   ```

5. **Crear una cuenta de administración** (el sistema pedirá nombre de usuario, correo y contraseña)
   ```bash
   python manage.py createsuperuser
   ```

6. **Ejecutar el servidor de desarrollo**
   ```bash
   python manage.py runserver
   ```

7. **Abrir la aplicación en el navegador**
   - Sitio web: <http://127.0.0.1:8000/>
   - Panel de administración: <http://127.0.0.1:8000/admin/>

Para detener el servidor, presionar `Ctrl + C` en la terminal.

---

## 7. Instrucciones de uso (recorrido de la aplicación)

### Visitante (sin cuenta)
1. **Inicio** (`/`): portada con la presentación de U.V.A. y las **3 publicaciones más recientes**.
2. **Publicaciones** (`/publicaciones/`): lista de todas las publicaciones, de la más nueva a la más antigua. Cada tarjeta muestra la carrera, el tema, el título, un resumen de 150 caracteres, la autora y la fecha.
3. **Filtrar por carrera:** en la barra superior se escribe una carrera (por ejemplo *Informática*) y se presiona **Buscar**. La búsqueda no distingue mayúsculas y acepta coincidencias parciales. **Limpiar** quita el filtro.
4. **Detalle** (`/publicaciones/<id>/`): al presionar *Leer publicación →* se ve el contenido completo. Si el ID no existe, el sitio vuelve a la lista con un mensaje de error.

### Usuaria registrada
5. **Registrarse** (`/cuentas/registro/`): se ingresa nombre de usuario, correo electrónico y contraseña (dos veces). El correo no puede estar registrado previamente. Al crear la cuenta, la sesión se inicia automáticamente.
6. **Iniciar sesión** (`/cuentas/login/`) y **Cerrar sesión** (botón del menú superior).
7. **Crear publicación** (`/publicaciones/crear/`): se completan **título** (mínimo 5 caracteres), **carrera**, **tema** y **contenido** (mínimo 10 y máximo 5000 caracteres). Si se intenta entrar sin sesión, el sitio redirige al inicio de sesión.
8. **Editar** y **Eliminar:** en el detalle de una publicación propia aparecen los botones *Editar* y *Eliminar*. Eliminar pide confirmación. Una usuaria **no puede** editar ni eliminar publicaciones de otras personas.

### Administración
9. **Panel de administración** (`/admin/`): con la cuenta creada en el paso 5 de la instalación se pueden gestionar usuarias y publicaciones. La lista de publicaciones permite filtrar por carrera, tema y fecha, y buscar por título, contenido o autora.

---

## 8. Documentación técnica

### Estructura de carpetas y archivos

```
REPOSITORIO/
├── manage.py                  # Utilidad de línea de comandos de Django
├── requirements.txt           # Dependencias del proyecto
├── README.md
├── uvaweb/                    # Configuración del proyecto
│   ├── settings.py            # Apps instaladas, base de datos, plantillas, archivos estáticos
│   ├── urls.py                # Rutas principales
│   ├── asgi.py
│   └── wsgi.py
├── posts/                     # App de publicaciones
│   ├── migrations/
│   │   └── 0001_initial.py    # Crea la tabla de publicaciones
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── services.py            # Funciones auxiliares y clase de análisis
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── users/                     # App de cuentas
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── templates/                 # Plantillas HTML
│   ├── base.html              # Estructura común: encabezado, menú, mensajes y pie
│   ├── inicio.html            # Portada
│   ├── posts/
│   │   ├── lista.html
│   │   ├── detalle.html
│   │   ├── formulario.html    # Se usa para crear y para editar
│   │   └── confirmar_eliminar.html
│   └── users/
│       ├── login.html
│       └── registro.html
└── static/
    └── css/
        └── styles.css         # Hoja de estilos del sitio
```

### Rutas (URLs)

| Ruta | Vista | Nombre | Requiere sesión |
|---|---|---|---|
| `/` | `users.views.inicio` | `inicio` | No |
| `/publicaciones/` | `lista_publicaciones` | `lista_publicaciones` | No |
| `/publicaciones/crear/` | `crear_publicacion` | `crear_publicacion` | Sí |
| `/publicaciones/<id>/` | `detalle_publicacion` | `detalle_publicacion` | No |
| `/publicaciones/<id>/editar/` | `editar_publicacion` | `editar_publicacion` | Sí (solo la autora) |
| `/publicaciones/<id>/eliminar/` | `eliminar_publicacion` | `eliminar_publicacion` | Sí (solo la autora) |
| `/cuentas/registro/` | `users.views.registro` | `registro` | No |
| `/cuentas/login/` | `LoginView` de Django | `login` | No |
| `/cuentas/logout/` | `LogoutView` de Django | `logout` | Sí |
| `/admin/` | Panel de Django | — | Cuenta de administración |

### Proyecto `uvaweb`

- **`settings.py`:** registra las apps `posts` y `users`, usa SQLite (`db.sqlite3`), busca plantillas en `templates/` y archivos estáticos en `static/`. Después de iniciar o cerrar sesión redirige a `inicio`. Los correos se muestran en la consola.
- **`urls.py`:** conecta `/publicaciones/` con `posts.urls`, `/cuentas/` con `users.urls`, `/admin/` con el panel de administración y `/` con la portada.

### App `posts` (publicaciones)

**`models.py`**
- **Clase `Post`:** representa una publicación. Campos: `author` (usuaria autora, se borra en cascada), `title` (máx. 120), `content` (máx. 5000), `career` (máx. 100), `topic` (máx. 80), `created_at` y `updated_at`. Se ordena de la más reciente a la más antigua.
  - `__str__()`: devuelve "título — usuario".
  - `resumen(limite=150)`: devuelve el contenido recortado a `limite` caracteres, con "..." al final si es más largo.

**`forms.py`**
- **Clase `PostForm`** (`ModelForm`): formulario con los campos título, carrera, tema y contenido, con textos de ejemplo.
  - `clean_title()`: quita espacios y exige al menos 5 caracteres.
  - `clean_content()`: quita espacios y exige al menos 10 caracteres.

**`services.py`**
- **Clase `ResumenPublicaciones`:** calcula estadísticas sobre una lista de publicaciones.
  - `contar_por_carrera()`: devuelve un diccionario `{carrera: cantidad}`.
  - `obtener_recientes(cantidad=5)`: devuelve las primeras `cantidad` publicaciones.
- `contar_publicaciones(publicaciones)`: devuelve el total de publicaciones recibidas.
- `obtener_carreras(publicaciones)`: devuelve una lista ordenada de carreras sin repetir.

**`views.py`**
- `lista_publicaciones`: muestra todas las publicaciones y aplica el filtro `?carrera=` si existe.
- `detalle_publicacion`: muestra una publicación. Si no existe, redirige a la lista con un mensaje de error.
- `crear_publicacion`: valida el formulario, asigna la usuaria actual como autora y guarda. Maneja `IntegrityError` y `ValidationError`.
- `editar_publicacion`: solo busca publicaciones de la usuaria actual. Si la publicación es ajena o no existe, redirige con un mensaje.
- `eliminar_publicacion`: muestra una página de confirmación (GET) y elimina con POST. Devuelve 404 si la publicación no es de la usuaria.

**`admin.py`**
- **Clase `PostAdmin`:** configura la lista del panel de administración (columnas, filtros por carrera, tema y fecha, búsqueda y campos de fecha de solo lectura).

### App `users` (cuentas)

**`forms.py`**
- **Clase `SignupForm`** (hereda de `UserCreationForm`): agrega un correo electrónico obligatorio.
  - `clean_email()`: guarda el correo en minúsculas y rechaza los que ya están registrados.

**`views.py`**
- `inicio`: portada con las 3 publicaciones más recientes.
- `registro`: crea la cuenta e inicia la sesión automáticamente. Si ya hay una sesión iniciada, redirige al inicio.

**`urls.py`:** rutas de registro, login y logout. Login y logout usan las vistas incluidas en Django.

**`admin.py`:** vuelve a registrar el modelo `User` con `UserAdmin`.

### Plantillas y estilos

- **`base.html`:** plantilla que heredan todas las demás. Contiene el menú (cambia según haya sesión iniciada o no), los mensajes de éxito y error, y el pie de página.
- **`styles.css`:** hoja de estilos propia con paleta morada y crema, tipografías DM Sans y Manrope, y diseño adaptable a pantallas de 800 px y 560 px.

---

## 9. Pruebas unitarias

El proyecto tiene **6 pruebas**:

| Archivo | Prueba | Qué comprueba |
|---|---|---|
| `posts/tests.py` | `test_contar_publicaciones` | `contar_publicaciones` cuenta todos los elementos |
| `posts/tests.py` | `test_obtener_carreras_sin_repetir` | `obtener_carreras` devuelve carreras únicas y ordenadas |
| `posts/tests.py` | `test_resumen_por_carrera` | `ResumenPublicaciones.contar_por_carrera` agrupa correctamente |
| `posts/tests.py` | `test_una_usuaria_solo_edita_sus_publicaciones` | Una usuaria no puede editar una publicación ajena (redirección 302) |
| `users/tests.py` | `test_registro_valido` | El registro acepta datos correctos |
| `users/tests.py` | `test_correo_duplicado` | El registro rechaza un correo ya usado |

Para ejecutarlas, con el entorno virtual activado y desde la carpeta donde está `manage.py`:

```bash
python manage.py test
```

Para ver el detalle de cada prueba:

```bash
python manage.py test -v 2
```

Para ejecutar solo una app:

```bash
python manage.py test posts
python manage.py test users
```

Resultado esperado:

```
Ran 6 tests in ...s

OK
```

Django crea una base de datos temporal para las pruebas, así que no modifican `db.sqlite3`.

---

## 10. Créditos

- **Framework:** [Django](https://www.djangoproject.com/), licencia BSD.
- **Tipografías:** [DM Sans](https://fonts.google.com/specimen/DM+Sans) y [Manrope](https://fonts.google.com/specimen/Manrope), de Google Fonts, bajo la licencia SIL Open Font License 1.1.
- **Estilos y diseño:** hoja de estilos CSS propia, sin frameworks externos. El círculo de la portada está hecho solo con CSS; el proyecto no usa imágenes.
- **Datos:** la universidad, las carreras y las publicaciones son ficticias, creadas para el proyecto.
- **Documentación consultada:** [documentación oficial de Django 6.1](https://docs.djangoproject.com/en/6.1/) (modelos, formularios, vistas de autenticación y pruebas).
