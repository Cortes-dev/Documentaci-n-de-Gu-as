
# Guía de Laravel para Principiantes

Laravel es un "framework" (conjunto de herramientas y reglas) para programar en PHP. Te ayuda a crear páginas web y aplicaciones de forma más rápida, ordenada y segura. Si nunca has usado Laravel, aquí aprenderás a identificar cada parte y para qué sirve.

---


## ¿Para qué sirve Laravel?

- Crear sitios web, APIs (servicios para apps), paneles de administración, tiendas en línea y más.
- Organizar el código usando el patrón MVC (Modelo-Vista-Controlador):
   - **Modelo:** Se encarga de los datos y la base de datos.
   - **Vista:** Es lo que ve el usuario (HTML, plantillas Blade).
   - **Controlador:** Recibe las peticiones, decide qué hacer y conecta modelo y vista.
- Incluye herramientas para:
   - Autenticación (login, registro)
   - Manejo de base de datos
   - Definir rutas (URLs)
   - Validar formularios
   - Enviar correos, colas, pruebas y más

---


## ¿Cómo instalar Laravel?

1. Instala Composer (es un programa que descarga y gestiona librerías de PHP): https://getcomposer.org/
2. Abre la terminal y ejecuta:
   ```bash
   composer create-project laravel/laravel nombre-proyecto
   ```
   Esto crea una carpeta con todo lo necesario para empezar.
3. Entra a la carpeta y ejecuta el servidor de desarrollo:
   ```bash
   cd nombre-proyecto
   php artisan serve
   ```
   Ve a http://localhost:8000 en tu navegador. Si ves la página de Laravel, ¡ya está funcionando!

---


## ¿Cómo está organizado un proyecto Laravel? (Carpetas principales)

- **app/**: Aquí van los modelos y controladores (la lógica principal de tu app).
- **routes/**: Aquí defines las rutas, es decir, qué pasa cuando alguien entra a una URL.
- **resources/views/**: Aquí están las vistas, o sea, los archivos HTML que ve el usuario (usando Blade).
- **database/**: Aquí están las migraciones (código para crear/modificar tablas) y seeds (datos de prueba).
- **public/**: Archivos públicos como imágenes, CSS y JS. El archivo index.php arranca la app.
- **.env**: Archivo oculto con configuraciones importantes (base de datos, correo, etc.).

---


## ¿Qué es una Ruta en Laravel?

Una ruta es una instrucción que le dice a Laravel qué hacer cuando alguien visita una URL específica.

- Las rutas web (para páginas HTML) están en `routes/web.php`.
- Las rutas API (para apps o servicios) están en `routes/api.php`.

Ejemplo básico:
```php
// routes/web.php
Route::get('/', function () {
   return view('welcome'); // Muestra la vista welcome.blade.php
});

Route::get('/saludo', function () {
   return '¡Hola desde Laravel!'; // Muestra texto simple
});
```
Cuando visitas `/saludo` en tu navegador, verás el mensaje.


## ¿Qué es un Controlador?

Un controlador es una clase que organiza la lógica de tu aplicación. Sirve para no poner todo el código en las rutas.

¿Cómo crear uno?
```bash
php artisan make:controller MiControlador
```
Esto crea un archivo en `app/Http/Controllers/`.

Ejemplo:
```php
// app/Http/Controllers/MiControlador.php
namespace App\Http\Controllers;
use Illuminate\Http\Request;

class MiControlador extends Controller {
   public function saludo() {
      return 'Hola desde el controlador';
   }
}
```
Para usarlo en una ruta:
```php
Route::get('/saludo', [MiControlador::class, 'saludo']);
```
Así separas la lógica de la ruta y puedes tener código más limpio y ordenado.


## ¿Qué es una Vista (Blade)?

Una vista es un archivo HTML que puede tener variables y lógica sencilla. Laravel usa Blade, un motor de plantillas que permite escribir código PHP dentro del HTML de forma fácil.

Ejemplo de vista:
```php
// resources/views/bienvenida.blade.php
<h1>Bienvenido, {{ $nombre }}</h1>
```
Para mostrar esta vista desde un controlador o ruta:
```php
return view('bienvenida', ['nombre' => 'Ana']);
```
Así puedes mostrar datos dinámicos en la página.


## ¿Qué es un Modelo y cómo se conecta a la base de datos?

Un modelo es una clase que representa una tabla de la base de datos. Laravel usa Eloquent, un sistema que hace fácil trabajar con datos.

¿Cómo crear un modelo?
```bash
php artisan make:model Producto
```
Esto crea `app/Models/Producto.php`.

Para obtener todos los productos:
```php
$productos = App\Models\Producto::all();
```
Así puedes leer, crear, actualizar y borrar datos fácilmente.


## ¿Qué es una Migración?

Una migración es un archivo PHP que describe cómo crear o modificar una tabla en la base de datos. Así puedes compartir y versionar los cambios de la base de datos con tu equipo.

¿Cómo crear una migración?
```bash
php artisan make:migration create_productos_table
```
Edita el archivo generado en `database/migrations/` para definir los campos de la tabla. Luego ejecuta:
```bash
php artisan migrate
```
Esto crea o actualiza la tabla en la base de datos.


## ¿Cómo validar formularios en Laravel?

Laravel hace fácil revisar que los datos que envía el usuario sean correctos antes de guardarlos.

Ejemplo:
```php
$request->validate([
   'nombre' => 'required|min:3', // obligatorio y mínimo 3 letras
   'email' => 'required|email'   // obligatorio y debe ser email
]);
```
Si los datos no cumplen las reglas, Laravel muestra errores automáticamente.

---


---

## Ejemplo paso a paso: Crear una página web simple

1. **Ruta:** En `routes/web.php` agrega:
   ```php
   Route::get('/contacto', function () {
      return view('contacto');
   });
   ```
   Esto muestra la vista `contacto` cuando visitas `/contacto`.
2. **Vista:** Crea el archivo `resources/views/contacto.blade.php`:
   ```html
   <h1>Contacto</h1>
   <form method="POST" action="/enviar">
      @csrf <!-- Protección contra ataques -->
      <input type="text" name="nombre" placeholder="Tu nombre">
      <button type="submit">Enviar</button>
   </form>
   ```
3. **Procesar el formulario:** En `routes/web.php` agrega:
   ```php
   Route::post('/enviar', function (Illuminate\Http\Request $request) {
      $nombre = $request->input('nombre');
      return "Gracias, $nombre";
   });
   ```
   Así recibes el dato y respondes al usuario.

---


---

## Ejemplo paso a paso: Crear una API REST

1. **Modelo y migración:**
   ```bash
   php artisan make:model Tarea -m
   ```
   En la migración (`database/migrations/`), agrega los campos:
   ```php
   $table->string('titulo');
   $table->boolean('completada')->default(false);
   ```
   Ejecuta:
   ```bash
   php artisan migrate
   ```
2. **Controlador de API:**
   ```bash
   php artisan make:controller Api/TareaController --api
   ```
   Esto crea un controlador especial para APIs.
3. **Rutas de la API:** En `routes/api.php` agrega:
   ```php
   Route::apiResource('tareas', App\Http\Controllers\Api\TareaController::class);
   ```
   Esto crea automáticamente rutas para listar, crear, ver, actualizar y borrar tareas.
4. **Métodos en el controlador:**
   ```php
   public function index() {
      return Tarea::all(); // Lista todas las tareas
   }
   public function store(Request $request) {
      return Tarea::create($request->all()); // Crea una nueva tarea
   }
   public function show($id) {
      return Tarea::find($id); // Muestra una tarea
   }
   public function update(Request $request, $id) {
      $tarea = Tarea::find($id);
      $tarea->update($request->all());
      return $tarea; // Actualiza una tarea
   }
   public function destroy($id) {
      Tarea::destroy($id);
      return response()->json(['mensaje' => 'Eliminado']); // Borra una tarea
   }
   ```
   Así tienes una API lista para usar con apps, JavaScript, etc.

---


---

## Buenas Prácticas y Recursos

- Usa migraciones para la base de datos, nunca edites tablas manualmente.
- Valida siempre los datos del usuario antes de guardar.
- Usa controladores para organizar la lógica y no mezcles todo en las rutas.
- Lee la [documentación oficial de Laravel](https://laravel.com/docs) y busca tutoriales en YouTube.
- Prueba tus rutas y APIs con herramientas como Postman.

---

¡Ahora sí, ya puedes identificar cada parte de Laravel y para qué sirve! Practica creando rutas, controladores, vistas y APIs para dominarlo.
