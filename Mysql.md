## Indíce

- [Mysql](#mysql)
  - [Insert Set](#insert-set)
  - [SQL Injection](#sql-injection)
- [Referencias](#referencias)

---

## Mysql

### INSERT SET

Probablemente la sintaxis que utilizas para insertar datos en una tabla es la siguiente:

```sql
INSERT INTO usuarios (nombre, apellido, correo) VALUES ("Salvador", "Real","salvador@ejemplo.com")
```

En este tutorial utilizaremos con **SET**

```sql
INSERT INTO usuarios SET nombre="Salvador", apellido="Real", correo="salvador@ejemplo.com"
```

Dado que cuando se envían datos a tráves del protocolo HTTP, se [codifica](#http-request) como **clave**=**valor** y **express** nos devolverá respetando esa sintaxis

![Codificación de formulario](https://raw.githubusercontent.com/srealmoreno/api-express/master/assets/form_data.png)

Si estamos seguros de recibir los campos correctamente (cantidad de los campos) podemos utilizar la siguiente sintaxis

```javascript
app.use(urlencoded({ extended: false }))

// Obtenemos la misma consulta de arriba
query("INSERT INTO usuarios SET ?", [req.body])
// Pero si nos envían un dato que no esperamos recibir, obtendremos una excepción
// e.j Si nos envían:
// "nombre"  : "Salvador"
// "apellido": "Real"
// "correo"  : "salvador@ejemplo.com"
// "edad"    : 22
// "edad" no es una atributo/columna de nuestra base de datos.
// se ejecutaría la siguiente consulta:
//  INSERT INTO usuarios SET nombre="Salvador", apellido="Real", correo="salvador@ejemplo.com", edad=22
//  Obtendremos la siguiente excepción: "Unknown column 'edad' in 'field list'"
```

Si **no** estamos seguros de recibir los campos correctamente podemos utilizar la siguiente sintaxis

```javascript
app.use(urlencoded({ extended: false }))

const { nombre, apellido, correo } = req.body

// De esta manera solo introduciremos los datos específicos
query("INSERT INTO usuarios SET nombre = ?, apellido = ?, correo = ?", [
  nombre,
  apellido,
  correo,
])
```

Si no entiendes que significa **'?'** lee el siguiente punto.

---

### SQL Injection

La inyección de SQL es un tipo de ciberataque en el cual un usuario malicioso inserta o "inyecta" código SQL invasor dentro del código SQL programado, con el fin de quebrantar las medidas de seguridad y acceder a datos protegidos.

Por ejemplo tenemos la siguiente consulta SQL elimina un usuario por un ID

```javascript
query("DELETE FROM usuarios WHERE id=" + req.body.id)
```

Ejecutar la consulta de esa manera tiene un gran problema ya que la variable **id** puede tener cualquier valor que es enviado por un usuario. e.j

¿Que pasaría si la variable **id** tuviese el valor "**1**"?

Esta es la consulta que se ejecutaría en la base de datos

```sql
DELETE FROM usuarios WHERE id=1
-- Solo se eliminaría el usuario con id igual a 1
-- Nuestra consulta funciona perfectamente como lo esperado
```

¿Que pasaría si la variable **id** tuviese el valor "**1 or 1 = 1**"?

Esta es la consulta que se ejecutaría en la base de datos

```sql
DELETE FROM usuarios WHERE id=1 or 1 = 1
-- Se inyectó el código 'or 1 = 1'
-- ya que es un or y "1 = 1" siempre es True
-- Se eliminarían todos los registros de la tabla usuario
-- Nuestra consulta no funciona como lo esperado, debído a un comportamiento
-- malintencionado
```

La solución es sencilla. Debemos modificar el código para que cualquier entrada del usuario se escape automáticamente antes de ejecutarse.

Tiene dos opciones para solucionar este problema:

- Marcadores de posición **"?"**

Puede asignar valores en la matriz a marcadores de posición (los signos de interrogación) en el mismo orden en que se pasan.

```javascript
query("DELETE FROM usuarios WHERE id = ?", [req.body.id])

//Por ejemplo que elimine si el id y el nombre concuerdan
query("DELETE FROM usuarios WHERE id = ? AND nombre = ?", [
  req.body.id,
  req.body.nombre,
])
```

- Marcadores de posición con nombre

Esto es casi idéntico al ejemplo anterior, sin embargo, los nombres de los atributos dentro del objeto se convierten en marcadores de posición en la consulta SQL.

```javascript
query("DELETE FROM usuarios WHERE id = :id", { id: req.body.id })

//Por ejemplo que elimine si el id y el nombre concuerdan
query("DELETE FROM usuarios WHERE id = :id AND nombre = :nombre", {
  id: req.body.id,
  nombre: req.body.nombre,
})
```

---

## Referencias

[Express mysql](https://expressjs.com/es/guide/database-integration.html#mysql)  
[Pool Connection](https://es.wikipedia.org/wiki/Connection_pool)  
[Mysql pool](https://github.com/mysqljs/mysql#pooling-connections)  
[Promisify in Node](https://medium.com/@suyashmohan/util-promisify-in-node-js-v8-d07ef4ea8c53)  
[Mysql error codes](https://github.com/sambrmg/mysql-error-codes)  
[Sql Injection](https://en.wikipedia.org/wiki/SQL_injection)  
[Sql Injection in Nodejs](https://www.veracode.com/blog/secure-development/how-prevent-sql-injection-nodejs)

---

## Autor

| ![Srealmoreno](https://github.com/srealmoreno.png?size=115) |  [srealmoreno](https://github.com/srealmoreno) |
| :---: | :--: |

También puedes mirar la lista de todos los [contribuyentes](https://github.com/srealmoreno/api-express/contributors) quíenes han participado en este proyecto.
