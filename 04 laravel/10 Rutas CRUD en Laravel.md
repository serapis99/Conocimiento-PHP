---
titulo: "Rutas CRUD en Laravel"
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: "2026-12-16"
ultimo_repaso: "2026-12-16"
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - php
aliases:
  - "Rutas CRUD en Laravel"
---
# Rutas CRUD en Laravel (Resource Routes)

Cuando trabajamos con operaciones CRUD (*Create, Read, Update, Delete*), normalmente necesitamos siete rutas para gestionar un recurso.

Tomando como ejemplo el recurso `posts`, estas son las rutas que Laravel proporciona:

| Método HTTP | URI | Acción | Nombre de la ruta |
|---|---|---|---|
| GET | `/posts` | Mostrar el listado | `posts.index` |
| GET | `/posts/create` | Mostrar formulario de creación | `posts.create` |
| POST | `/posts` | Guardar un registro | `posts.store` |
| GET | `/posts/{post}` | Mostrar un registro | `posts.show` |
| GET | `/posts/{post}/edit` | Mostrar formulario de edición | `posts.edit` |
| PUT/PATCH | `/posts/{post}` | Actualizar un registro | `posts.update` |
| DELETE | `/posts/{post}` | Eliminar un registro | `posts.destroy` |

## Crear rutas CRUD automáticamente

Laravel permite registrar las siete rutas anteriores mediante el método `Route::resource()`.

En nuestro archivo `routes/web.php` escribimos:

```php
use App\Http\Controllers\PostController;

Route::resource('posts', PostController::class);
```

Con una sola declaración, Laravel registra las siete rutas y las asocia con los métodos correspondientes del controlador.

### 1. `only()`: Registrar únicamente determinadas rutas

Si no necesitamos todas las rutas CRUD, podemos utilizar `only()` para indicar cuáles queremos registrar.

Por ejemplo, si solo necesitamos listar, mostrar y crear publicaciones:

```php
use App\Http\Controllers\PostController;

Route::resource('posts', PostController::class)->only([
    'index',
    'show',
    'create',
    'store'
]);
```

Laravel registrará únicamente estas cuatro rutas.

### 2. `except()`: Excluir determinadas rutas

Si queremos registrar todas las rutas excepto algunas específicas, podemos utilizar `except()`.

Por ejemplo, si queremos excluir las rutas de actualización y eliminación:

```php
Route::resource('posts', PostController::class)->except([
    'update',
    'destroy'
]);
```

Laravel registrará las cinco rutas restantes.

>[!important] **Importante:**
> `only()` y `except()` controlan las rutas que Laravel registra, pero no eliminan los métodos correspondientes del controlador.

## Rutas para API

Cuando desarrollamos una API, normalmente no necesitamos las rutas `create` y `edit`, porque estas se utilizan para mostrar formularios HTML.

Para estos casos, Laravel proporciona `Route::apiResource()`:

```php
use App\Http\Controllers\PostController;

Route::apiResource('posts', PostController::class);
```

Este método registra únicamente cinco rutas:

- `index`: listar registros.
- `store`: guardar un registro.
- `show`: mostrar un registro.
- `update`: actualizar un registro.
- `destroy`: eliminar un registro.

También podemos generar un controlador preparado para trabajar con estas operaciones mediante Artisan:

```bash
php artisan make:controller PostController --api
```

## Crear un controlador CRUD desde Artisan

Para generar un controlador que incluya los métodos necesarios para gestionar las operaciones CRUD, ejecutamos:

```bash
php artisan make:controller PostController --resource
```

Esto crea el archivo `PostController.php` dentro de `app/Http/Controllers/`, con los siguientes métodos:

| Método | Función |
|---|---|
| `index()` | Mostrar todos los registros. |
| `create()` | Mostrar el formulario de creación. |
| `store()` | Guardar un nuevo registro. |
| `show()` | Mostrar un registro específico. |
| `edit()` | Mostrar el formulario de edición. |
| `update()` | Actualizar un registro. |
| `destroy()` | Eliminar un registro. |

**Importante:** `Route::resource()` registra las rutas y `make:controller --resource` genera el controlador con sus métodos. Son operaciones complementarias.

Para comprobar las rutas generadas podemos ejecutar:

```bash
php artisan route:list
```