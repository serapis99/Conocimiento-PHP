---
titulo: "Agrupación de rutas por controlador en Larave"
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
  - "Agrupación de rutas por controlador en Larave"
---
# Agrupación de rutas por controlador en Laravel

En ocasiones necesitamos definir rutas adicionales a las que proporciona `Route::resource()`. Si varias de estas rutas utilizan el mismo controlador, podemos agruparlas para evitar repetir su referencia.

Para esto, Laravel proporciona el método `Route::controller()`, combinado con `group()`.

## Agrupar rutas por controlador

Por ejemplo, si queremos agregar una ruta adicional al controlador `PostController`, podemos hacerlo de la siguiente manera:

```php
use App\Http\Controllers\PostController;

Route::controller(PostController::class)->group(function () {
    Route::get('/posts/pruebas', 'pruebas')
        ->name('posts.pruebas');

    Route::get('/posts/estadisticas', 'estadisticas')
        ->name('posts.estadisticas');
});
```

En este ejemplo:

- `Route::controller(PostController::class)`: establece el controlador que utilizarán las rutas del grupo.
- `group()`: permite definir varias rutas dentro del grupo.
- `pruebas` y `estadisticas`: son los métodos que se ejecutarán dentro de `PostController`.

Por lo tanto, no necesitamos especificar el controlador en cada ruta, únicamente indicamos el método que queremos ejecutar.

## Ejemplo del controlador

En `PostController.php` debemos tener definidos los métodos correspondientes:

```php
class PostController extends Controller
{
    public function pruebas()
    {
        return "Página de pruebas";
    }

    public function estadisticas()
    {
        return "Estadísticas de publicaciones";
    }
}
```

**Importante:** podemos combinar `Route::controller()` con otros mecanismos de agrupación, como prefijos de URI y prefijos de nombres de rutas, para organizar mejor nuestras definiciones.