
# Guía Completa de PHP para Principiantes


PHP es un lenguaje de programación muy usado para crear páginas web dinámicas. Se ejecuta en el servidor y genera el contenido que ve el usuario en su navegador. Es fácil de aprender y tiene una gran comunidad.

---

## ¿Para qué sirve PHP?

- Crear sitios web y aplicaciones web.
- Procesar formularios y guardar datos en bases de datos.
- Generar contenido dinámico (por ejemplo, mostrar diferentes mensajes según el usuario).
- Trabajar con archivos, imágenes y correos electrónicos.

---

## ¿Cómo se usa PHP?

1. Se escribe el código PHP en archivos con extensión `.php`.
2. El código PHP va entre las etiquetas `<?php` y `?>`.
3. Se necesita un servidor (como XAMPP, WAMP, MAMP o un servidor web real) para ejecutar los archivos PHP.

---


## Conceptos Básicos



### 1. Imprimir en pantalla
Para mostrar información en la pantalla (o en la web), se usa la función `echo`. Es como decirle a PHP: "escribe esto para el usuario".

```php
<?php
echo "¡Hola, mundo!"; // Muestra el texto en la página
// También puedes imprimir variables
$nombre = "Ana";
echo "Hola, $nombre"; // Muestra: Hola, Ana
?>
```



### 2. Variables y Tipos de Datos
Las variables en PHP sirven para guardar información que puedes usar o cambiar después. Siempre empiezan con el símbolo `$` (por ejemplo, `$nombre`).

**Tipos de datos más comunes:**
- **String (texto):** Cadenas de letras, por ejemplo, `"Hola"`.
- **Integer (entero):** Números sin decimales, por ejemplo, `10`.
- **Float (decimal):** Números con decimales, por ejemplo, `3.14`.
- **Boolean (booleano):** Solo puede ser `true` (verdadero) o `false` (falso).

Ejemplo:
```php
<?php
$nombre = "Juan"; // string
$edad = 25; // integer
$precio = 10.5; // float
$activo = true; // boolean
?>
```
Puedes usar las variables para guardar datos del usuario, resultados de operaciones, etc.



### 3. Condicionales
Las condicionales permiten que el programa tome decisiones. Usan la palabra `if` (si), y puedes agregar `else` (si no) o `elseif` (si no, pero si...).

Ejemplo:
```php
<?php
if ($edad >= 18) {
	echo "Eres mayor de edad";
} elseif ($edad >= 13) {
	echo "Eres adolescente";
} else {
	echo "Eres menor de edad";
}
?>
```
Así puedes mostrar mensajes diferentes según el valor de una variable.



### 4. Ciclos
Los ciclos (o bucles) sirven para repetir acciones varias veces sin escribir el mismo código muchas veces.

- **for:** Se usa cuando sabes cuántas veces quieres repetir algo.
- **while:** Se usa cuando repites hasta que se cumpla una condición.
- **foreach:** Se usa para recorrer todos los elementos de un arreglo.

Ejemplo:
```php
<?php
// Ciclo for: muestra los números del 1 al 5
for ($i = 1; $i <= 5; $i++) {
	echo $i . "<br>";
}

// Ciclo while: repite mientras $j sea menor o igual a 3
$j = 1;
while ($j <= 3) {
	echo "Número: $j <br>";
	$j++;
}

// foreach: recorre cada elemento de un arreglo
$frutas = ["manzana", "banana", "naranja"];
foreach ($frutas as $fruta) {
	echo $fruta . "<br>";
}
?>
```



### 5. Arreglos (Arrays)
Un arreglo es una variable que puede guardar varios valores a la vez. Es como una lista.

- **Arreglo indexado:** Cada elemento tiene un número (índice) empezando desde 0.
- **Arreglo asociativo:** Cada elemento tiene un nombre (clave).

Ejemplo:
```php
<?php
$colores = array("rojo", "verde", "azul"); // arreglo indexado
echo $colores[1]; // verde

// Arreglo asociativo
$persona = [
	"nombre" => "Luis",
	"edad" => 22
];
echo $persona["nombre"];
?>
```
Puedes usar arreglos para guardar listas de datos, como nombres, productos, etc.



### 6. Funciones
Las funciones son bloques de código que puedes reutilizar. Sirven para organizar tu programa y evitar repetir código.

Ejemplo:
```php
<?php
function saludar($nombre) {
	return "Hola, $nombre";
}
echo saludar("Ana"); // Llama a la función y muestra el saludo
?>
```
Puedes crear funciones para tareas que repites mucho, como sumar números, mostrar mensajes, etc.


### 7. Manejo de Formularios y Validación
PHP puede recibir datos de formularios HTML. Es importante validar los datos para evitar errores o problemas de seguridad.

Ejemplo:
```php
<?php
if ($_SERVER["REQUEST_METHOD"] == "POST") {
	$nombre = $_POST["nombre"] ?? "";
	if (empty($nombre)) {
		echo "Por favor, escribe tu nombre.";
	} else {
		echo "Hola, $nombre";
	}
}
?>
```
Así puedes pedir datos al usuario y responder según lo que escriba.

---


## Ejemplo de formulario simple

<!-- archivo formulario.html -->
```html
<form action="procesar.php" method="post">
	Nombre: <input type="text" name="nombre">
	<input type="submit" value="Enviar">
</form>
```

// archivo procesar.php
```php
<?php
if (isset($_POST["nombre"])) {
	$nombre = $_POST["nombre"];
	echo "Hola, $nombre";
}
?>
```

---

## Ejercicios para Practicar

1. Crea un archivo PHP que muestre los números del 1 al 10 usando un ciclo.
2. Haz un formulario que pida el nombre y la edad, y muestre un mensaje diferente si la persona es mayor o menor de edad.
3. Crea un arreglo de 5 colores y muestra cada uno en una línea diferente.
4. Escribe una función que reciba dos números y devuelva su suma.
5. Haz un formulario que permita subir una imagen y la guarde en una carpeta del servidor (busca ejemplos de "PHP subir archivo").

---

---


## Recursos útiles y más ejemplos

- [Documentación oficial de PHP](https://www.php.net/manual/es/)
- [Tutorial PHP para principiantes (YouTube)](https://www.youtube.com/results?search_query=php+para+principiantes)
- [Ejercicios resueltos de PHP](https://www.mclibre.org/consultar/php/ejercicios/)
- [PHP: Subir archivos](https://www.php.net/manual/es/features.file-upload.php)

---

¡Con esto tienes una base sólida para empezar a programar en PHP, practicar y crear tus propias páginas dinámicas!
