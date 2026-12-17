---
titulo: "Controladores de una sola acción"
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
  - "Controladores de una sola acción"
---
# Controladores de una sola acción (Single Action Controllers) en Laravel

Existen casos en los que únicamente necesitamos una ruta y, por lo tanto, una sola función dentro del controlador.

Para estos escenarios, Laravel permite utilizar los **controladores de una sola acción** (*Single Action Controllers*).

Estos controladores utilizan el método mágico `__invoke()` de PHP, que permite ejecutar un objeto como si fuera una función.

## Crear un controlador de una sola acción

Podemos crear un controlador utilizando el siguiente comando de Artisan:

```bash
php artisan make:controller HomeController --invokable
```

Esto genera un controlador que contiene el método `__invoke()`.

## Definir la ruta

En nuestro archivo `routes/web.php` podemos registrar el controlador de la siguiente manera:

```php
use App\Http\Controllers\HomeController;

Route::get('/', HomeController::class);
```

Observa que no necesitamos especificar el nombre del método que queremos ejecutar. Laravel identifica automáticamente que debe utilizar `__invoke()`.

## Implementar el controlador

En `HomeController.php` escribimos:

```php
class HomeController extends Controller
{
    public function __invoke()
    {
        return "Hola desde la página principal";
    }
}
```

Cuando un usuario acceda a la URI `/`, Laravel ejecutará automáticamente el método `__invoke()` y devolverá el mensaje.

**Importante:** los controladores de una sola acción son útiles cuando queremos mantener una responsabilidad específica en un controlador, evitando crear controladores con múltiples métodos que no necesitamos.