---
titulo: "Proteger rutas con expresiones regulares"
tipo: concepto
nivel: 🌱
estado: activo
fecha_creacion: "2026-12-12"
ultimo_repaso: "2026-12-12"
frecuencia_repaso: 1
nivel_dominio: bajo
tags:
  - php
aliases:
  - "Proteger rutas con expresiones regulares"
---
# Proteger rutas con expresiones regulares (Regular Expression Constraints)

Cuando utilizamos rutas dinámicas en Laravel, podemos controlar qué valores o datos están permitidos en los parámetros de una URL.

Para esto podemos utilizar expresiones regulares mediante el método `where()`. De esta manera, establecemos condiciones que deben cumplir los parámetros para que la ruta pueda ejecutarse.

## 1. Proteger un parámetro con expresiones regulares

Por ejemplo, podemos establecer que el parámetro `curso` solamente acepte valores numéricos.

```php
Route::get('/cursos/{curso}', function ($curso) {
    return "Bienvenido al curso: $curso";
})->where('curso', '[0-9]+');
```

En este ejemplo:

- `where()`: permite establecer una condición para el parámetro.
- `'curso'`: indica el nombre del parámetro que queremos proteger.
- `'[0-9]+'`: expresión regular que permite únicamente números.

Si el valor proporcionado no cumple la condición, Laravel responderá con un error HTTP 404 (Not Found).

## 2. Proteger múltiples parámetros

Si necesitamos proteger más de un parámetro, podemos utilizar un array asociativo dentro del método `where()`.

```php
Route::get('/cursos/{curso}/{categoria}', function ($curso, $categoria) {
    return "Curso: $curso - Categoría: $categoria";
})->where([
    'curso' => '[0-9]+',
    'categoria' => '[0-9]+'
]);
```

En este ejemplo, tanto `curso` como `categoria` solamente aceptarán valores numéricos.

También podemos establecer condiciones diferentes para cada parámetro.

```php
Route::get('/cursos/{curso}/{categoria}', function ($curso, $categoria) {
    return "Curso: $curso - Categoría: $categoria";
})->where([
    'curso' => '[0-9]+',
    'categoria' => '[A-Za-z]+'
]);
```

## 3. Métodos propios de Laravel para validar parámetros

Laravel proporciona métodos que facilitan la definición de restricciones sin necesidad de escribir expresiones regulares.

### whereAlpha()

Permite que un parámetro acepte únicamente caracteres alfabéticos.

**Ejemplo con un parámetro:**

```php
Route::get('/cursos/{curso}', function ($curso) {
    return "Curso: $curso";
})->whereAlpha('curso');
```

**Ejemplo con múltiples parámetros:**

```php
Route::get('/cursos/{curso}/{categoria}', function ($curso, $categoria) {
    return "Curso: $curso - Categoría: $categoria";
})->whereAlpha(['curso', 'categoria']);
```

### whereAlphaNumeric()

Permite que un parámetro acepte caracteres alfabéticos y numéricos.

**Ejemplo con un parámetro:**

```php
Route::get('/cursos/{curso}', function ($curso) {
    return "Curso: $curso";
})->whereAlphaNumeric('curso');
```

**Ejemplo con múltiples parámetros:**

```php
Route::get('/cursos/{curso}/{categoria}', function ($curso, $categoria) {
    return "Curso: $curso - Categoría: $categoria";
})->whereAlphaNumeric(['curso', 'categoria']);
```

### whereIn()

Permite establecer una lista de valores específicos que puede recibir un parámetro.

**Ejemplo con un parámetro:**

```php
Route::get('/cursos/{curso}', function ($curso) {
    return "Curso: $curso";
})->whereIn('curso', ['laravel', 'php', 'python']);
```

En este caso, el parámetro `curso` solamente aceptará los valores `laravel`, `php` o `python`.

**Ejemplo con múltiples parámetros:**

```php
Route::get('/cursos/{curso}/{categoria}', function ($curso, $categoria) {
    return "Curso: $curso - Categoría: $categoria";
})
->whereIn('curso', ['laravel', 'php', 'python'])
->whereIn('categoria', ['programacion', 'diseno']);
```

### Otros métodos disponibles

| Método | Descripción |
|---|---|
| `whereNumber()` | Acepta únicamente valores numéricos. |
| `whereAlpha()` | Acepta únicamente caracteres alfabéticos. |
| `whereAlphaNumeric()` | Acepta caracteres alfabéticos y numéricos. |
| `whereIn()` | Acepta únicamente valores de una lista determinada. |
| `whereUuid()` | Acepta identificadores UUID. |
| `whereUlid()` | Acepta identificadores ULID. |

## 4. Proteger parámetros a nivel global

Laravel permite establecer restricciones globales para determinados parámetros. Esto significa que cualquier ruta que utilice un parámetro con el nombre especificado tendrá que cumplir la condición establecida.

Para configurarlo debemos dirigirnos al archivo:

`app/Providers/AppServiceProvider.php`

Dentro de este archivo encontramos el método `boot()`, donde podemos establecer las restricciones globales utilizando `Route::pattern()`.

**Ejemplo:**

```php
use Illuminate\Support\Facades\Route;

public function boot(): void
{
    Route::pattern('id', '[0-9]+');
}
```

En este ejemplo estamos indicando que cualquier parámetro llamado `id` solamente podrá recibir valores numéricos.

Por ejemplo:

```php
Route::get('/usuarios/{id}', function ($id) {
    return "Usuario: $id";
});

Route::get('/cursos/{id}', function ($id) {
    return "Curso: $id";
});
```

Ambas rutas tendrán la restricción numérica porque utilizan un parámetro llamado `id`.

### Proteger múltiples parámetros globalmente

Podemos establecer tantas restricciones globales como necesitemos utilizando varias instrucciones `Route::pattern()`.

```php
use Illuminate\Support\Facades\Route;

public function boot(): void
{
    Route::pattern('id', '[0-9]+');
    Route::pattern('categoria', '[A-Za-z]+');
    Route::pattern('codigo', '[A-Za-z0-9]+');
}
```

De esta manera:

- `id`: solamente acepta números.
- `categoria`: solamente acepta letras.
- `codigo`: acepta letras y números.

Estas restricciones se aplicarán automáticamente a todas las rutas que utilicen esos nombres de parámetros.

>[!important] **Importante:**
>las restricciones globales se aplican según el nombre del parámetro, no según la posición que ocupa dentro de la URL.

