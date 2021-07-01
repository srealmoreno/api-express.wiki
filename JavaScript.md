# Conocimientos preliminares

## Indíce

- [Desestructuración](#desestructuración)
- [Funciones arrow](#funciones-arrow)
- [Añadir nuevo método a un objeto](#añadir-nuevo-método-a-un-objeto)

---

## Desestructuración

La desestructuración es una característica muy conveniente al desarrollar con javascript, es una expresión que nos permite desempaquetar valores de arrays <kbd>[]</kbd> u objetos <kbd>{}</kbd> en grupos de variables, permitiéndonos simplificar y crear código más legible.

Ejemplo 1: No utilizando desestructuración de objetos <kbd>{}</kbd>

```javascript
var usuario = {
  nombre: "Salvador",
  edad: 22,
}

// Debemos acceder a una propiedad por un '.' y el nombre de la propiedad
var nombre = usuario.nombre 
var edad = usuario.edad
console.log(nombre, edad) // Salvador 22
```

Ejemplo 1: Utilizando desestructuración de objetos <kbd>{}</kbd>

Utilizando desestructuración para el anterior bloque de código sería:

```javascript
var usuario = {
  nombre: "Salvador",
  edad: 22,
}

// Las propiedades usuario.nombre y usuario.edad se asignan a las variables correspondientes sin importar su orden
// Debemos acceder a una propiedad por su nombre
var { nombre, edad } = usuario 

console.log(nombre, edad) // Salvador 22
```

Es importante escribir el nombre de la propiedad correctamente respetando las mayúsculas y minúsculas.

```javascript
var usuario = {
  nombre: "Salvador",
  edad: 22,
}

var { Nombre } = usuario

console.log(Nombre) // undefined ya que la propiedad es 'nombre' en minúscula
```

Ejemplo 2: No utilizando desestructuración de array's <kbd>[]</kbd>

```javascript
var usuario1 = {
  nombre: "Salvador",
  edad: 22,
}

var usuario2 = {
  nombre: "Lester",
  edad: 24,
}

var usuario3 = {
  nombre: "Omar",
  edad: 30,
}

var usuarios = [usuario1, usuario2, usuario3]

var u1 = usuarios[0]
var u3 = usuarios[2]

console.log(u1.nombre) // Salvador
console.log(u3.nombre) // Omar
```

Ejemplo 2: Utilizando desestructuración de array's <kbd>[]</kbd>

Utilizando desestructuración para el anterior bloque de código sería:

```javascript
var usuario1 = {
  nombre: "Salvador",
  edad: 22,
}

var usuario2 = {
  nombre: "Lester",
  edad: 24,
}

var usuario3 = {
  nombre: "Omar",
  edad: 30,
}

var usuarios = [usuario1, usuario2, usuario3]

// Los objetos se asignarán utilizando marcadores ',' de posición, aquí si importa el orden.
var [u1, , u3] = usuarios //Como puede observar para omitir un dato simplemente se escribe una ','

console.log(u1.nombre) // Salvador
console.log(u3.nombre) // Omar
```

Puede omitir asignación a una variable hacia la derecha, pero no hacia la izquierda ya que se utiliza un marcador de posición <kbd>,</kbd>

```javascript
var usuario1 = {
  nombre: "Salvador",
  edad: 22,
}

var usuario2 = {
  nombre: "Lester",
  edad: 24,
}

var usuario3 = {
  nombre: "Omar",
  edad: 30,
}

var usuarios = [usuario1, usuario2, usuario3]

var [u1] = usuarios

console.log(u1.nombre) // Salvador

var [u3] = usuarios // No se utiliza el marcador de posición

console.log(u3.nombre) // Salvador, Debería ser Omar!

var [, , u3] = usuarios // Se utiliza el marcador de posición

console.log(u3.nombre) // Omar
```

---

## Funciones arrow

Con EcmaScript podemos declarar métodos con menos código, utilizando funciones arrow (flecha en inglés ya que su operador es **=>**). e.j

```javascript
var hola = function (nombre) {
  console.log(`Hola ${nombre}!`)
}

var hola = (nombre) => {
  console.log(`Hola ${nombre}!`)
}

// Si la función solo ejecuta una instrucción podemos omitir las llaves
var hola = (nombre) => console.log(`Hola ${nombre}!`)

// Si la función solo recibe un parámetro podemos omitir los paréntesis
var hola = nombre => console.log(`Hola ${nombre}!`)
```

Un dato importante sobre las funciones arrow es que no tienen la referencia this, esto será muy importante para el siguiente punto.

---

## Añadir nuevo método a un objeto

_Monkey patching_ es una técnica para agregar, modificar o suprimir el comportamiento predeterminado de un fragmento de código en tiempo de ejecución sin cambiar su código fuente original. Esto es similar a [funciones de extension en kotlin](https://devexperto.com/funciones-extension-kotlin-android/)

Siguiendo el ejemplo de nuestra función anterior, debíamos de pasar por parámetro un nombre para imprimirlo:

```javascript
var hola = function (nombre) {
  console.log(`Hola ${nombre}!`)
}

var nombre = "Salvador"

hola(nombre) // Hola Salvador!
```

Sería más simple si podemos definir un nuevo método para los **strings** que haga lo mismo.
Para eso debemos definirlo de la siguiente manera:

```javascript
tipo_de_dato.prototype.nombre_funcion = function () {
  ...
}
```

```javascript
String.prototype.hola = function () {
  console.log(`Hola ${this}!`)
}
// Ahora cualquier string tendrá el método "hola"
// y podremos ahorrar pasar la string como parámetro del método

var nombre = "Salvador"

nombre.hola() //Hola Salador!
```

Si tenemos un objeto de **clave**<kbd>:</kbd>**valor** la palabra reservada **prototype** es omitida, en este caso el tipo de dato es **persona**

```javascript
var persona = {
  nombre: "Salvador",
}

persona.hola = function () {
  console.log(`Hola ${this.nombre}!`)
}

persona.hola() //Hola Salador!
```

---

## Referencias

[Destructuring assignment](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment)  
[Arrow Functions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)  
[Monkey patch](https://en.wikipedia.org/wiki/Monkey_patch)

---

## Autor

| ![Srealmoreno](https://github.com/srealmoreno.png?size=115) |  [srealmoreno](https://github.com/srealmoreno) |
| :---: | :--: |

También puedes mirar la lista de todos los [contribuyentes](https://github.com/srealmoreno/api-express/contributors) quíenes han participado en este proyecto.
