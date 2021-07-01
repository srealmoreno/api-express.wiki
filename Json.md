## Indíce

- [Json](#json)
  - [Estructura](#estructura-de-un-json)
  - [JsonAPI](#jsonapi)
- [Referencias](#referencias)

---

## Json

(JavaScript Object Notation - Notación de Objetos de JavaScript) es un formato ligero de intercambio de datos. Leerlo y escribirlo es simple para humanos, mientras que para las máquinas es simple interpretarlo y generarlo.

---

### Estructura de un Json

JSON está constituído por dos estructuras:

1. Una colección de pares de nombre/valor. En varios lenguajes esto es conocido como un objeto, registro estructura, diccionario, tabla hash, lista de claves o un arreglo asociativo.

2. Una lista ordenada de valores. En la mayoría de los lenguajes, esto se implementa como arreglos, vectores, listas o sequencias.

Estas son estructuras universales virtualmente todos los lenguajes de programación las soportan de una forma u otra. Es razonable que un formato de intercambio de datos que es independiente del lenguaje de programación se base en estas estructuras.

En JSON, se presentan de estas formas:

Un objeto comienza con <kbd>{</kbd> y termina con <kbd>}</kbd>. Cada nombre es seguido por <kbd>:</kbd> y los pares nombre/valor están separados por <kbd>,</kbd>

Un valor puede ser una cadena de caracteres con comillas dobles, o un número, o true o false o null, o un objeto o un arreglo.

```json
{
  "nombre": "Salvador",
  "apellido": "Real",
  "edad": 22,
  "correo": null,
  "vivo": true
}
```

Un arreglo comienza con <kbd>[</kbd> y termina con <kbd>]</kbd> Los valores se separan por <kbd>,</kbd>

```json
[
  {
    "nombre": "Salvador",
    "apellido": "Real",
    "edad": 22
  },
  {
    "nombre": "Lester",
    "apellido": "Vega",
    "edad": 23
  },
  {
    "nombre": "Omar",
    "apellido": "Rizo",
    "edad": 30
  }
]
```

---

### JsonApi

Siguiendo el estandar de [JsonApi](https://jsonapi.org/) y tomando de ejemplo la api de [Facebook](https://developers.facebook.com/docs/graph-api/using-graph-api/error-handling/) nuestros mensajes tendrán 2 estructuras principales:

- En caso de **éxito** el formato json será el siguiente

```json
{
  "success": true,
  "status": "success",
  "data": [
    {
      ...
    }
  ]
}
```

**success**: (éxito) es una variable Bolean que indicará si la transacción se ejecutó exitosamente

**status**: (estado) es una variable String que indicará si la transacción se ejecutó exitosamente

**data**: (datos) es un array de Objetos que contendrá los datos devueltos

- En caso de **error** el formato json será el siguiente

```json
{
  "success": false,
  "status": "failed",
  "error": {
    "code": 404,
    "message": "Not found"
  }
}
```

Para los mensajes de error podemos utilizar los [códigos de estado HTTP](#códigos-de-estado-http)

**success**: (éxito) es una variable Bolean que indicará si la transacción se ejecutó exitosamente

**status**: (estado) es una variable String que indicará si la transacción se ejecutó exitosamente

**error**: es un objeto que contendrá el código y mensaje de error

**code**: (código) es una variable numérica que indicará el código de error

**message**:(mensaje) es una variable String que indicará en lenguaje natural la razón del error

---

## Referencias


[Structure of Json](https://www.json.org/json-en.html)  
[JsonAPI](https://jsonapi.org/)  

---

## Autor

| ![Srealmoreno](https://github.com/srealmoreno.png?size=115) |  [srealmoreno](https://github.com/srealmoreno) |
| :---: | :--: |

También puedes mirar la lista de todos los [contribuyentes](https://github.com/srealmoreno/api-express/contributors) quíenes han participado en este proyecto.
