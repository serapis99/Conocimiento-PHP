---
titulo: "Rutas en Laravel (Routes)"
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
  - "Rutas en Laravel (Routes)"
---
# Rutas en Laravel (Routes)

Una página web puede estar compuesta por múltiples rutas o páginas que muestran diferente información dependiendo de la dirección URL solicitada.

En Laravel, las rutas permiten definir cómo debe responder nuestra aplicación ante las diferentes solicitudes HTTP que recibe.

Las rutas destinadas a la interfaz web se encuentran, por defecto, en el archivo:

`routes/web.php`

En este archivo podemos definir nuestras rutas utilizando diferentes métodos HTTP.

## 1. Crear rutas utilizando GET

El método **GET** se utiliza principalmente para solicitar y consultar información del servidor.

```php
Route::get('/contacto', function () {
    return "Hola desde la página de contacto usando el método GET";
});
````

En este ejemplo:

- `/contacto`: representa la dirección URL de nuestra ruta.
- `function()`: define la función que se ejecutará cuando se acceda a la ruta.
- `return`: devuelve la respuesta al navegador.

## **2. Crear rutas utilizando POST**

El método **POST** se utiliza principalmente para enviar información al servidor, por ejemplo, cuando un usuario envía un formulario.

```php
Route::post('/contacto', function () {
    return "Hola desde la página de contacto usando el método POST";
});
```

## **3. Utilizar varios métodos HTTP en una misma ruta**

Laravel permite definir una ruta que acepte diferentes métodos HTTP mediante `Route::match()`.

```php
Route::match(['get', 'post'], '/contacto', function () {
    return "Hola desde la página de contacto. Usamos GET o POST";
});
```

En este ejemplo, la ruta `/contacto` acepta solicitudes GET y POST.

## **4. Aceptar cualquier método HTTP**

También podemos utilizar `Route::any()` para permitir que una ruta acepte cualquier método HTTP.

```php
Route::any('/contacto', function () {
    return "Hola desde la página de contacto";
});
```

## **5. Otros métodos HTTP disponibles**

Laravel proporciona otros métodos para definir rutas:

| Método             | Descripción                                         |
| ------------------ | --------------------------------------------------- |
| `Route::get()`     | Consultar o solicitar información.                  |
| `Route::post()`    | Enviar información al servidor.                     |
| `Route::put()`     | Reemplazar completamente un recurso.                |
| `Route::patch()`   | Modificar parcialmente un recurso.                  |
| `Route::delete()`  | Eliminar un recurso.                                |
| `Route::options()` | Consultar las opciones de comunicación disponibles. |

Ejemplo utilizando DELETE:

```php
Route::delete('/contacto', function () {
    return "Solicitud DELETE recibida";
});
```

## **6. Consultar las rutas de nuestra aplicación**

Laravel permite visualizar todas las rutas registradas en nuestra aplicación mediante el siguiente comando:

```
php artisan route:list
```

Este comando muestra información como:

- Método HTTP permitido.
- URI o dirección de la ruta.
- Nombre de la ruta, si tiene uno.
- Controlador o función que gestiona la solicitud.
- Middleware asociado.