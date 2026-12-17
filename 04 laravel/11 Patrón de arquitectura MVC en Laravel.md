---
titulo: "Patrón de arquitectura MVC en Laravel"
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
  - "Patrón de arquitectura MVC en Laravel"
---
# Patrón de arquitectura MVC en Laravel

MVC (*Model-View-Controller*) es un patrón arquitectónico que permite organizar una aplicación separando sus responsabilidades en tres componentes: modelo, vista y controlador.

Su objetivo principal es facilitar el mantenimiento, la reutilización y la organización del código.

## Componentes de MVC

### 1. Modelo (Model)

Es el componente encargado de representar y gestionar los datos de la aplicación.

Sus responsabilidades principales son:

- Gestionar la información y su interacción con la base de datos.
- Definir las reglas de negocio relacionadas con los datos.
- Realizar consultas, inserciones, modificaciones y eliminaciones.
- Definir relaciones entre diferentes modelos.

En Laravel, los modelos suelen implementarse mediante Eloquent ORM y se almacenan en el directorio `app/Models`.

### 2. Vista (View)

Es el componente encargado de presentar la información al usuario.

Sus responsabilidades principales son:

- Mostrar los datos recibidos desde el controlador.
- Presentar formularios y elementos de interacción.
- Organizar la interfaz gráfica de la aplicación.

En Laravel, las vistas normalmente se desarrollan utilizando Blade y se almacenan en el directorio `resources/views`.

### 3. Controlador (Controller)

Es el componente encargado de gestionar las solicitudes del usuario y coordinar la interacción entre los modelos y las vistas.

Sus responsabilidades principales son:

- Recibir y procesar las solicitudes.
- Interactuar con los modelos para consultar o modificar información.
- Aplicar las validaciones correspondientes.
- Seleccionar y devolver la vista o respuesta adecuada.

En Laravel, los controladores se almacenan normalmente en `app/Http/Controllers`.

## ¿Cómo interactúan los componentes?

Podemos representar el flujo habitual de una solicitud en Laravel de la siguiente manera:

```mermaid
sequenceDiagram
    actor Usuario
    participant Ruta as Router
    participant Controlador
    participant Modelo
    participant Vista

    Usuario->>Ruta: Realiza una solicitud HTTP
    Ruta->>Controlador: Ejecuta el método correspondiente
    Controlador->>Modelo: Consulta o modifica datos
    Modelo-->>Controlador: Devuelve los resultados
    Controlador->>Vista: Envía los datos
    Vista-->>Usuario: Devuelve la interfaz renderizada
```

El flujo general es el siguiente:

1. El usuario realiza una solicitud desde el navegador.
2. El sistema de rutas identifica qué controlador y método deben ejecutarse.
3. El controlador recibe la solicitud y realiza las operaciones necesarias.
4. Si necesita información, interactúa con el modelo.
5. El modelo consulta o modifica los datos y devuelve el resultado.
6. El controlador envía los datos a una vista.
7. Laravel renderiza la vista y devuelve la respuesta al usuario.

**Importante:** no todas las solicitudes necesitan utilizar los tres componentes. Por ejemplo, una operación de una API puede devolver directamente una respuesta JSON sin utilizar una vista.

## Crear controladores en Laravel

Para crear un controlador utilizamos el comando Artisan:

```bash
php artisan make:controller PostController
```

Por convención, los controladores terminan con el sufijo `Controller` y suelen utilizar el nombre del recurso en singular.

Ejemplos:

- `PostController`
- `UserController`
- `ProductController`
- `CategoryController`

El comando crea el archivo dentro de:

```text
app/Http/Controllers/
```

## Asociar un controlador con una ruta

Una vez creado el controlador, podemos asociarlo con una ruta desde el archivo `routes/web.php`.

Por ejemplo:

```php
use App\Http\Controllers\PostController;

Route::get('/posts', [PostController::class, 'index']);
```

En este caso:

- `PostController::class`: identifica el controlador que atenderá la solicitud.
- `index`: identifica el método que se ejecutará.
- `GET /posts`: define el método HTTP y la URI que activarán esa operación.

## Personalizar rutas de recursos

Cuando utilizamos `Route::resource()`, Laravel genera automáticamente las rutas CRUD. Sin embargo, podemos personalizar sus nombres, URI y parámetros.

### Cambiar la URI y conservar los nombres de las rutas

Supongamos que inicialmente utilizamos el recurso `posts`, pero posteriormente queremos cambiar su URI a `articulos`.

Podemos hacerlo de la siguiente manera:

```php
Route::resource('articulos', PostController::class)
    ->names('posts');
```

En este ejemplo:

- `articulos`: será el segmento utilizado en las URI.
- `PostController::class`: identifica el controlador.
- `names('posts')`: establece `posts` como prefijo de los nombres de las rutas.

De esta manera, aunque cambiemos la URI, podemos seguir utilizando nombres como:

- `posts.index`
- `posts.create`
- `posts.show`
- `posts.edit`

Esto permite mantener las referencias realizadas mediante `route()`.

### Personalizar los parámetros de las rutas

Cuando utilizamos `Route::resource()`, Laravel genera automáticamente los nombres de los parámetros dinámicos a partir del nombre del recurso.

Por ejemplo:

```php
Route::resource('articulos', PostController::class);
```

Laravel utilizará el parámetro `{articulo}` en las rutas correspondientes.

Si queremos utilizar `{post}` en lugar de `{articulo}`, podemos personalizarlo mediante `parameters()`:

```php
Route::resource('articulos', PostController::class)
    ->parameters([
        'articulos' => 'post'
    ])
    ->names('posts');
```

Ahora las rutas utilizarán el parámetro `{post}`.

Por ejemplo:

```text
/articulos/{post}
/articulos/{post}/edit
```

Esto resulta útil cuando queremos utilizar una URI diferente, pero conservar la nomenclatura de los parámetros que espera nuestro controlador.

## Personalizar los verbos de las URI

Laravel utiliza por defecto los segmentos `create` y `edit` para las rutas de creación y edición.

Si queremos utilizar palabras en español, podemos personalizarlas mediante `Route::resourceVerbs()`.

Esta configuración se realiza en el método `boot()` de `AppServiceProvider.php`, ubicado en `app/Providers/`.

```php
use Illuminate\Support\Facades\Route;

public function boot(): void
{
    Route::resourceVerbs([
        'create' => 'crear',
        'edit' => 'editar',
    ]);
}
```

Después de realizar esta configuración, una ruta de recursos como:

```php
Route::resource('articulos', PostController::class);
```

Generará URI como:

```text
/articulos/crear
/articulos/{articulo}/editar
```

**Importante:** esta configuración modifica los segmentos de las URI, pero no los nombres de las rutas. Por ejemplo, el nombre de la ruta de creación seguirá siendo `articulos.create` si no lo personalizamos.