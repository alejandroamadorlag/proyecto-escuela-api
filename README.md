# Proyecto Tecnologías Web — API (Backend)

API REST desarrollada con **Django 5** y **Django REST Framework** para la gestión escolar
de usuarios y materias. Es el backend de la aplicación `proyecto-tecnologias-webapp`
(Angular 16).

Expone endpoints para autenticación por token y para el CRUD de administradores, maestros,
alumnos y materias.

---

## Requerimientos

* Python 3.8 o superior
* pip 3
* MySQL 5.7 o superior
* virtualenv (recomendado)

---

## Instalación

1. Clonar el proyecto y entrar a la carpeta:

   ```bash
   git clone <url-del-repositorio>
   cd proyecto_tecnologias_api
   ```

2. Crear y activar un ambiente virtual:

   ```bash
   python3 -m venv env
   source env/bin/activate
   ```

   En Windows:

   ```bash
   env\Scripts\activate.bat
   ```

3. Instalar las librerías requeridas:

   ```bash
   pip3 install -r requirements.txt
   ```

4. Crear la base de datos en MySQL:

   ```sql
   CREATE DATABASE proyecto_tecnologias_db CHARACTER SET utf8mb4;
   ```

5. Configurar la conexión a la base de datos en el archivo `my.cnf` de la raíz del proyecto:

   ```ini
   [client]
   host=127.0.0.1
   port=3306
   database=proyecto_tecnologias_db
   user=root
   password=
   default-character-set=utf8mb4
   ```

6. Aplicar las migraciones:

   ```bash
   python3 manage.py makemigrations proyecto_tecnologias_api
   python3 manage.py migrate
   ```

7. Crear un superusuario de Django (opcional, útil para consultar los datos desde el shell):

   ```bash
   python3 manage.py createsuperuser --email admin@admin.com --username admin
   ```

8. Correr el servidor:

   ```bash
   python3 manage.py runserver
   ```

   La API queda disponible en `http://127.0.0.1:8000/`.

---

## Endpoints

### Autenticación

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/token/` | Inicia sesión. Recibe `username` (correo) y `password`, y devuelve el token, el rol y los datos del usuario |
| `GET` | `/logout/` | Cierra la sesión y elimina el token del usuario |

Los endpoints protegidos requieren el encabezado:

```
Authorization: Bearer <token>
```

### Administradores

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/admin/` | Registra un nuevo administrador |
| `GET` | `/admin/?id=<id>` | Obtiene un administrador por su ID |
| `GET` | `/lista-admins/` | Lista todos los administradores |
| `GET` | `/admins-edit/?id=<id>` | Obtiene los datos de un administrador para su edición |
| `PUT` | `/admins-edit/` | Actualiza un administrador |
| `DELETE` | `/admins-edit/?id=<id>` | Elimina un administrador |

### Maestros

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/maestro/` | Registra un nuevo maestro |
| `GET` | `/maestro/?id=<id>` | Obtiene un maestro por su ID |
| `GET` | `/lista-maestros/` | Lista todos los maestros |
| `PUT` | `/maestros-edit/` | Actualiza un maestro |
| `DELETE` | `/maestros-edit/?id=<id>` | Elimina un maestro |

### Alumnos

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/alumno/` | Registra un nuevo alumno |
| `GET` | `/alumno/?id=<id>` | Obtiene un alumno por su ID |
| `GET` | `/lista-alumnos/` | Lista todos los alumnos |
| `PUT` | `/alumnos-edit/` | Actualiza un alumno |
| `DELETE` | `/alumnos-edit/?id=<id>` | Elimina un alumno |

### Materias

| Método | Ruta | Descripción |
|--------|------|-------------|
| `POST` | `/materia/` | Registra una nueva materia |
| `GET` | `/materia/?id=<id>` | Obtiene una materia por su ID |
| `GET` | `/lista-materias/` | Lista todas las materias |
| `PUT` | `/materias-edit/` | Actualiza una materia |
| `DELETE` | `/materias-edit/?id=<id>` | Elimina una materia |

### Utilidades

| Método | Ruta | Descripción |
|--------|------|-------------|
| `GET` | `/bootstrap/version` | Devuelve la versión de la API (`1.0.0`) |

---

## Modelos

Todos los perfiles se relacionan con el modelo `User` de Django mediante una llave foránea,
y el rol se maneja con los grupos (`Group`) de Django: `administrador`, `maestro` y `alumno`.

| Modelo | Campos propios |
|--------|----------------|
| `Administradores` | `clave_admin`, `telefono`, `rfc`, `edad`, `ocupacion`, `creation`, `update` |
| `Alumnos` | `matricula`, `fecha_nacimiento`, `curp`, `rfc`, `edad`, `telefono`, `ocupacion`, `creation`, `update` |
| `Maestros` | `id_trabajador`, `fecha_nacimiento`, `telefono`, `rfc`, `cubiculo`, `area_investigacion`, `materias_json` |
| `Materias` | `nrc`, `nombre_materia`, `seccion`, `dias_json`, `hora_inicial`, `hora_final`, `salon`, `carrera`, `profesor`, `creditos` |

También se define `BearerTokenAuthentication`, que sobrescribe el esquema de autenticación
de DRF para usar la palabra clave `Bearer` en lugar de `Token`.

---

## Estructura del proyecto

```
proyecto_tecnologias_api/
├── manage.py
├── main.py                 Punto de entrada para Google App Engine
├── app.yaml                Configuración de despliegue en App Engine
├── deploy.sh               Script de despliegue
├── my.cnf                  Configuración de la conexión a MySQL
├── requirements.txt
├── static/                 Archivos estáticos
└── proyecto_tecnologias_api/
    ├── settings.py
    ├── urls.py             Rutas de la API
    ├── models.py           Administradores, Alumnos, Maestros y Materias
    ├── serializers.py      Serializadores de DRF
    ├── admin.py
    ├── wsgi.py
    ├── migrations/
    ├── views/
    │   ├── auth.py         Login y logout
    │   ├── users.py        CRUD de administradores
    │   ├── maestros.py     CRUD de maestros
    │   ├── alumnos.py      CRUD de alumnos
    │   ├── materias.py     CRUD de materias
    │   └── bootstrap.py    Versión de la API
    ├── file_storage/       Almacenamiento local o en Google Cloud Storage
    ├── puentes/            Envío de correos
    ├── cypher_utils.py
    ├── data_utils.py
    └── utils.py
```

---

## Dependencias principales

| Paquete | Uso |
|---------|-----|
| `Django` | Framework base |
| `djangorestframework` | Construcción de la API REST |
| `django-cors-headers` | Manejo de CORS para permitir peticiones desde Angular |
| `django-filter` | Filtrado de resultados |
| `django-rest-auth` | Utilidades de autenticación |
| `mysqlclient` y `pymysql` | Conector de MySQL |
| `cryptography` | Cifrado de datos |
| `python-dateutil` | Manejo de fechas |
| `google-cloud-storage` | Almacenamiento de archivos en Google Cloud |

---

## CORS

La configuración de `settings.py` permite peticiones desde el frontend de Angular:

```python
CORS_ORIGIN_ALLOW_ALL = True
CORS_ALLOW_CREDENTIALS = True
CORS_ORIGIN_WHITELIST = ['http://localhost:4200']
```

---

## Despliegue

El proyecto incluye la configuración necesaria para desplegarse en **Google App Engine**
(`app.yaml`, `main.py` y `deploy.sh`). Antes de desplegar hay que actualizar el ID del
proyecto en `deploy.sh` y descomentar en `settings.py` el bloque `DATABASES` que apunta
a Google Cloud SQL:

```bash
./deploy.sh
```

---

## Notas

* `SECRET_KEY` y `DEBUG = True` en `settings.py` son valores de desarrollo. Deben cambiarse
  antes de usar el proyecto en producción.
* Las credenciales de la base de datos viven en `my.cnf`; conviene no versionar ese archivo
  con contraseñas reales.

---

## Créditos

Proyecto desarrollado para la materia de **Tecnologías Web**,
Facultad de Ciencias de la Computación — Benemérita Universidad Autónoma de Puebla.
