## Indíce

- [Protocolo HTTP](#protocolo-http)
  - [Tipos de mensaje](#tipos-de-mensaje-http)
  - [Estructura de un mensaje](#estructura-de-un-mensaje-http)
    - [Request](#http-request)
    - [Response](#http-response)
  - [Tipos de métodos](#tipos-de-métodos-http)
  - [Códigos de estado](#códigos-de-estado-http)

---

## Protocolo HTTP

HTTP, de sus siglas en inglés: "Hypertext Transfer Protocol", es el nombre de un protocolo el cual nos permite realizar una petición de datos y recursos, como pueden ser documentos HTML. Es la base de cualquier intercambio de datos en la Web, y un protocolo de estructura cliente-servidor, esto quiere decir que una petición de datos es iniciada por el elemento que recibirá los datos (el cliente)

---

### Tipos de mensaje HTTP

1. **request** (solicitud en español) es el mensaje que envía el **_cliente_**
2. **response** (respuesta en español) es el mensaje que envía el **_servidor_**

A menudo veremos estos mensajes abreviados como **req** y **res** respectivamente

![Tipos de mensajes http](https://raw.githubusercontent.com/srealmoreno/api-express/master/assets/http_messages.png)

---

### Estructura de un mensaje HTTP

#### HTTP **request**

Los elementos principales de un mensaje HTTP **request** son

- HTTP HEADER
  - METHOD
  - URI
- HTTP BODY
  - DATA

**Method**: (Método en español) Indica la acción que se desea realizar para un recurso determinado (lo veremos detalladamente en el siguiente punto). e.j _GET_

**URI**: (Identificador Uniforme de Recursos de sus siglas en inglés: Uniform Resource Identifier) es una cadena que se refiere a un recurso. Los más comunes son URLs, que identifican el recurso dando su ubicación en la Web. e.j /_api/usuarios_

**DATA**: (Datos en español) como su nombre lo indica, generalmente los datos enviados se codifican en HTTP BODY, si no hay ningún dato que enviar, es omitido. e.j cuando se envía un formulario HTML POST

#### HTTP **response**

Los elementos principales de un mensaje HTTP **response** son

- HTTP HEADER
  - STATUS CODE
  - CONTENT TYPE
- HTTP BODY
  - DATA

**STATUS CODE**: (Código de estado en español) Indica si se ha completado satisfactoriamente una solicitud (lo veremos detalladamente en el siguiente punto). e.j 200

**CONTENT TYPE**: (Tipo de contenido) Indica el tipo de contenido y codificación que esta enviando el servidor, e.j _text/html; charset=utf8_ indica que es una página web

**DATA**: Son los datos con los que responde el servidor, e.j una página web codificada en _UTF-8_

![Estructura http](https://raw.githubusercontent.com/srealmoreno/api-express/master/assets/http_structure.png)

En esta imagen podemos observar que la estructura de los mensajes es la siguiente:

**request**:

- HTTP HEADER
  - METHOD = GET
  - URI = /home.html

**response**:

- HTTP HEADER
  - STATUS CODE = 200
  - CONTENT TYPE = text/html
- HTTP BODY
  - DATA = \<html>....\</html>

---

### Tipos de métodos HTTP

El tipo de método determinará la acción o la operación CRUD que debemos hacer.

| Método     | Operación SQL | Descripción      |
| ---------- | ------------- | ---------------- |
| **GET**    | SELECT        | Leer datos       |
| **POST**   | INSERT        | Guardar datos    |
| **PUT**    | UPDATE        | Actualizar datos |
| **DELETE** | DELETE        | Eliminar datos   |

---

### Códigos de estado HTTP

Todo mensaje **response** debe de llevar un código de estado que describa el resultado de la solicitud.

- Respuestas informativas (100–199)
- Respuestas satisfactorias (200–299)
- Redirecciones (300–399)
- Errores de los clientes (400–499)
- y errores de los servidores (500–599)

En este tutorial solo utilizaremos los siguientes

| Código | Nombre                | Descripción                               |
| ------ | --------------------- | ----------------------------------------- |
| 200    | Ok                    | La solicitud tuvo éxito                   |
| 400    | Bad Request           | La solicitud es incorrecta                |
| 404    | Not Found             | El recurso solicitado no existe           |
| 409    | Conflict              | Hay un conflicto al procesar la solicitud |
| 500    | Internal Server Error | Error interno en el servidor              |

---

## Referencias

[HTTP Messages and Structure](https://developer.mozilla.org/es/docs/Web/HTTP/Messages)  
[HTTP Request Methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods)  
[HTTP Status Codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)  

---

## Autor

| ![Srealmoreno](https://github.com/srealmoreno.png?size=115) |  [srealmoreno](https://github.com/srealmoreno) |
| :---: | :--: |

También puedes mirar la lista de todos los [contribuyentes](https://github.com/srealmoreno/api-express/contributors) quíenes han participado en este proyecto.
