# Explicación de desarrollo de servicio 

- La idea de este desarrollo es generar la exposición de servicios hacia las empresas.

## Listado de servicios

### Alta de la empresa al servicio api

Este servicio crea un registro en la tabla usuario_api, la cual tiene una FK que la asocia a la tabla usuario_empresa para verificiar si dicha empresa ya tiene el alta en cobromix previamente. 

**URL**
```
  Post xxxxxxxxxxxxxxxxxx
```

### Envío de datos desde el cliente en el body

```json
{
    "nombre_empresa" : { 
      "type": "string",
       "required": true
     },
    "email": { 
      "type": "string",
      "required": true
     },
    "contrasena":{ 
      "type": "string",
      "required": true
    }
}
```
### Ejemplo

```json
{
    "nombre_empresa" : "testintg",
    "email": "test@testing.com",
    "contrasena":"testing123"
}
```

 ### Respuesta desde el servidor para este servicio 

**Respuesta 200 Ok**
```json
{
    "mensaje": "empresa registrada con éxito",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVm5HY1NKOTNyU0pDMGhRU0pzMGVFOVlQRWxmWjRRaW0iLCJuYW1lIjoidGVzdGlu"
}
```

**Respuesta 400 Bad request**

La empresa ya se encuentre dada de alta al servicio api de cobromix con anterioridad

```json

{
    "message": "La empresa testintg ha sido registrada con anterioridad a nuestro servicio api "
}
```
- Si los datos de la empresa no se encuentran como usuario empresa

```json

{
   "message": "No tenemos registro de datos sobre esta \n      empresa, por favor verifica el nombre de la empresa y que sea como se encuentra registrado en cobromix"
}

```
- Caso de un dato faltante en el body

```json

{
    "message": "algun dato en el body no es correcto o no se encuentra",
    "location": "req.body"
}
```

### Servicio de autorización

Este servicio genera un token con los datos de la empresa, servicio el cual debe ser consumido con anterioridad para poder pasar ese token a los servicios que lo requieran

**URL**
```
  Post xxxxxxxx
```

### Datos solicitados al cliente para darse de alta desde el body

- El secret de la empresa se lo proveerá cobromix, el mismo le servirá para acceder a la autorización en conjunto con la contraseña registrada por el cliente a la hora del registro.


```json
{
	"email": {
		"type": "String",
		"required": true
	},
	"contrasena": {
		"type": "String",
		"required": true
	},
	"secret_empresa": {
		"type": "String",
		"required": true
	}
}
```

### Ejemplo

```json

{
    "email": "test@testing.com",
    "contrasena":"testing",
    "secret_empresa": "es un Hash que le genera cobromix en el registro"
}
```
### Respuesta desde el servidor para este servicio 

**Respuesta 200 Ok**

```json
{
    "meesage": "usuario autorizado",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIkMm"
}
```

**Respuesta 400 Bad request**

- Caso de dato faltante en el body

```json
{
    "message": "Faltan datos en el body",
    "param": "email, contraseña, secret",
    "location": "req.body"
}
```
- Caso de secret incorrecto

```json
{
    "message": "secret incorrecto"
}
```

### Asociacion de una empresa a un servicio_api 

Este servicio asociará un servicio_api de la base de datos a un usuario api

**URL**
```
  Post xxxxxxxx
```
### Header Authorization Requerido

```
Authorization: Bearer <token>
```

### Datos solicitados al cliente para darse de alta desde el body

```json
{
	"nombre_empresa": {
		"type": "String",
		"required": true
	},
	"nombre_servicio_api": {
		"type": "String",
		"required": true
	},
	"categoria": {
		"type": "String",
		"required": true
	}
}
```
### Ejemplo
```json
{
    "nombre_empresa":"testintg",
    "nombre_servicio_api": "test",
    "categoria" : "test"
}
```
 ### Respuesta desde el servidor para este servicio 

**Respuesta 200 Ok**

```json

{
    "message": "servicio ${nombre servicio} adherido con èxito a ${nombre empresa}"
}
```

**Respuesta 400 Bad request**

- Token inválido

```json

{
    "message": "Token invalido"
}
```

- En el caso de que falte algun parametro en el body

```json

{
    "message": "los datos ingresados son incorrectos",
    "param": "nombre_empresa, nombre_servicio_api, categoria",
    "location": "req.body"
}

```

### Desasociar un servicio api de una empresa 

Este servicio pasa la columna estado de la tabla servicio api asociado a cero

**URL**
```
  Detele xxxxxxxx
```
### Header Authorization Requerido

```
Authorization: Bearer <token>
```

### Datos solicitados al cliente para darse de alta como parametros en la url

```
{{id_usuario_api}}
{{id_servicio_api}}
```

**Respuesta 200 Ok**

```json

{
    "mensaje": "${nombre servicio} asociado al ${id usuario} eliminado con éxito"
}
```

**Respuesta 206 Partial Content**


```json
{
    "message": "no hay datos asociados"
}
```
### Listado de pagos recibidos

Esta api le facilita a la empresa un listado de los pagos recibidos 


