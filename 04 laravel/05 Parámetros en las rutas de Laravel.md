---
titulo: "Parámetros en las rutas de Laravel"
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
  - "Parámetros en las rutas de Laravel"
---
# Parámetros en las rutas de Laravel

Laravel permite definir parámetros dinámicos en las rutas para recibir información directamente desde la dirección URL.

Para indicar que una parte de la URL será un parámetro, debemos encerrarla entre llaves `{}`.

## 1. Parámetros obligatorios

Ejemplo:

```php
Route::get('/cursos/{curso}', function ($curso) {
    return "Bienvenido al curso: $curso";
});
```

En este ejemplo:

- `{curso}`: indica que la ruta recibirá un parámetro llamado `curso`.
- `$curso`: es la variable que recibirá el valor capturado desde la URL.

Por ejemplo, si accedemos a:

`http://localhost:8000/cursos/laravel`

Obtendremos:

```text
Bienvenido al curso: laravel
```

>[!important] **Importante:** 
>debemos recordar que en la definición de la ruta no utilizamos el símbolo `$`, mientras que en la función sí debemos utilizarlo para recibir el valor del parámetro.

## 2. Manejo de múltiples parámetros

Podemos definir rutas que reciban varios parámetros. Para ello, simplemente agregamos más segmentos entre llaves.

Ejemplo:

```php
Route::get('/cursos/{curso}/{categoria}', function ($curso, $categoria) {
    return "Curso: $curso - Categoría: $categoria";
});
```

Si accedemos a:

`http://localhost:8000/cursos/laravel/programacion`

Obtendremos:

```text
Curso: laravel - Categoría: programacion
```

Los parámetros deben recibirse en la función siguiendo el mismo orden en el que aparecen en la definición de la ruta.

## 3. Cuidado con el orden de las rutas

Cuando trabajamos con rutas dinámicas, debemos prestar atención al orden en el que las declaramos.

Por ejemplo:

```php
Route::get('/cursos/{curso}', function ($curso) {
    return "Bienvenido al curso: $curso";
});

Route::get('/cursos/informacion', function () {
    return "Aquí tenemos la información del curso";
});
```

**Problema:**

Si accedemos a `/cursos/informacion`, Laravel puede interpretar `informacion` como el valor del parámetro `{curso}`.

Por lo tanto, se ejecutaría la primera ruta y obtendríamos:

```text
Bienvenido al curso: informacion
```

**Solución:**

Debemos declarar primero las rutas estáticas y después las rutas dinámicas.

```php
Route::get('/cursos/informacion', function () {
    return "Aquí tenemos la información del curso";
});

Route::get('/cursos/{curso}', function ($curso) {
    return "Bienvenido al curso: $curso";
});
```

De esta manera, Laravel encontrará primero la ruta específica `/cursos/informacion`.

Otra alternativa es restringir los valores permitidos para un parámetro mediante expresiones regulares.

```php
Route::get('/cursos/{curso}', function ($curso) {
    return "Bienvenido al curso: $curso";
})->where('curso', '[0-9]+');
```

En este caso, el parámetro `curso` solamente aceptará valores numéricos.

## 4. Parámetros opcionales

Laravel también permite definir parámetros opcionales. Para ello, agregamos el símbolo `?` al final del nombre del parámetro dentro de las llaves.

Ejemplo:

```php
Route::get('/curso/{curso}/{categoria?}', function ($curso, $categoria = null) {
    if ($categoria) {
        return "Bienvenido al curso: $curso con la categoría: $categoria";
    } else {
        return "Bienvenido al curso: $curso";
    }
});
```

En este ejemplo:

- `{curso}`: es un parámetro obligatorio.
- `{categoria?}`: es un parámetro opcional.
- `$categoria = null`: establece un valor predeterminado cuando no se proporciona la categoría.

Podemos acceder a la ruta de dos maneras:

**Sin proporcionar la categoría:**

`/curso/laravel`

Resultado:

```text
Bienvenido al curso: laravel
```

**Proporcionando la categoría:**

`/curso/laravel/programacion`

Resultado:

```text
Bienvenido al curso: laravel con la categoría: programacion
```

>[!Important] **Importante:**
>los parámetros opcionales deben tener un valor predeterminado en la función que gestiona la ruta. Además, los parámetros opcionales deben ubicarse después de los parámetros obligatorios.
