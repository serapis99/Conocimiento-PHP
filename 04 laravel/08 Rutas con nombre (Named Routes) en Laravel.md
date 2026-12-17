---
titulo: "Rutas con nombre (Named Routes) en Laravel"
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
  - "Rutas con nombre (Named Routes) en Laravel"
---
# Rutas con nombre (Named Routes) en Laravel

En ocasiones, las URI de nuestras rutas pueden cambiar durante el desarrollo de la aplicación. Esto puede ocasionar problemas si hemos utilizado esas direcciones directamente en diferentes partes del proyecto, ya que tendríamos que buscar y actualizar cada referencia.

Para evitar este problema, Laravel permite **asignar nombres a las rutas** (*Named Routes*).

De esta manera, en lugar de utilizar directamente la URI, hacemos referencia al nombre de la ruta. Si posteriormente modificamos su URI, las referencias que utilizan ese nombre seguirán funcionando sin necesidad de modificarlas.

## Definir una ruta con nombre

Para asignar un nombre utilizamos el método `name()` al finalizar la definición de la ruta.

```php
Route::get('/cursos/informacion', function () {
    return "Aquí podrás encontrar toda la información de los cursos";
})->name('cursos.informacion');
```

En este ejemplo, `cursos.informacion` es el nombre que identifica la ruta.

Para generar su URL utilizamos el helper `route()`:

```php
route('cursos.informacion');
```

Si posteriormente modificamos la URI:

```php
Route::get('/informacion/cursos', function () {
    return "Aquí podrás encontrar toda la información de los cursos";
})->name('cursos.informacion');
```

Las referencias que utilicen `route('cursos.informacion')` seguirán generando la nueva dirección.

>[!important] **Importante:**
>los nombres de las rutas deben ser únicos dentro de la aplicación.

## Convenciones para nombrar rutas

Una convención habitual consiste en utilizar el nombre del recurso seguido de un punto y la acción que realiza la ruta.

Por ejemplo:

| Nombre | Propósito |
|---|---|
| `cursos.index` | Mostrar el listado de cursos. |
| `cursos.show` | Mostrar un curso específico. |
| `cursos.create` | Mostrar el formulario para crear un curso. |
| `cursos.store` | Guardar un nuevo curso. |
| `cursos.edit` | Mostrar el formulario de edición. |
| `cursos.update` | Actualizar un curso existente. |
| `cursos.destroy` | Eliminar un curso. |

Esta nomenclatura sigue las convenciones utilizadas por las rutas de recursos de Laravel.

## Utilizar rutas con parámetros

Cuando una ruta contiene parámetros dinámicos, debemos proporcionarlos al utilizar el helper `route()`.

### Un parámetro

Supongamos que tenemos la siguiente ruta:

```php
Route::get('/cursos/{id}', function ($id) {
    return "Bienvenido al curso con id: $id";
})->name('cursos.show');
```

Para generar la URL correspondiente podemos utilizar:

```php
route('cursos.show', 4);
```

También podemos proporcionar el parámetro mediante un arreglo asociativo:

```php
route('cursos.show', ['id' => 4]);
```

Ambas opciones generan la URL:

```text
/cursos/4
```

### Varios parámetros

Cuando una ruta necesita varios parámetros, podemos proporcionarlos mediante un arreglo asociativo.

Por ejemplo:

```php
Route::get('/cursos/{curso}/lecciones/{leccion}', function ($curso, $leccion) {
    return "Curso: $curso - Lección: $leccion";
})->name('cursos.lecciones.show');
```

Para generar su URL:

```php
route('cursos.lecciones.show', [
    'curso' => 4,
    'leccion' => 2
]);
```

El resultado será:

```text
/cursos/4/lecciones/2
```

También podemos utilizar argumentos posicionales:

```php
route('cursos.lecciones.show', [4, 2]);
```

Sin embargo, cuando existen varios parámetros, se recomienda utilizar arreglos asociativos porque permiten identificar claramente a qué parámetro corresponde cada valor.

>[!note] **Nota:** 
>si proporcionamos parámetros adicionales que no corresponden a la definición de la ruta, Laravel los incorpora a la cadena de consulta (*query string*).

