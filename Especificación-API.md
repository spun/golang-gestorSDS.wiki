
Especificación del formato de las peticiones y respuestas de cliente y servidor.

- [Registro de un nuevo usuario](#registro-de-un-nuevo-usuario)
- [Login de un usuario](#login-de-un-usuario)
- [Desbloqueo con 2FA](#desbloqueo-con-2fa)
- [Listar entradas del usuario](#listar-entradas-del-usuario)
- [Crear una nueva entrada](#crear-una-nueva-entrada)
- [Detalles de una entrada](#detalles-de-una-entrada)
- [Eliminar una entrada](#eliminar-una-entrada)
- [Detalles de un usuario](#detalles-de-un-usuario)
- [Activar 2FA al usuario](#activar-2fa-al-usuario)
- [Desactivar 2FA para el usuario](#desactivar-2fa-al-usuario)
- [Eliminar el usuario](#eliminar-el-usuario)

## Registro de un nuevo usuario
Dar de alta un usuario nuevo en el gestor

### Petición del cliente
> url: `/usuario/registro`
```
POST:
    email = sds@sds.com
    pass  = [hash de la segunda parte del pass]
```
_Un primer hash de la segunda parte de la contraseña se realiza en cliente_

### Respuestas del servidor

- `201 (OK) - Registro correcto`
- `409 (Conflict) - Ya existe un usuario con ese correo`
- `500 (Internal Server Error) - Error al crear el usuario`
  
***

## Login de un usuario
Comprueba si existe un usuario en la BD

### Petición  del cliente
> url: `/usuario/registro`
```
POST:
    email = sds@sds.com
    pass  = [hash de la segunda parte del pass]
```
_Un primer hash de la segunda parte de la contraseña se realiza en cliente_

### Respuestas del servidor

- `200 (OK) - Usuario identificao correctamente`
- `404 (Not found) - No se ha encontrado el usuario`
- `400 (Bad request) - La contraseña idicada no es correcta`
- `500 (Internal Server Error) - Error al intentar identificar el usuario`

  
***

## Desbloqueo con 2FA
Desbloqueo de sesión con auntenticación en dos pasos

### Petición  del cliente
> url: `/a2f/desbloquear`
```
POST:
    token   = [token de la sesión]
    a2fcode = [código recibido por email]
```

### Respuestas del servidor

- `200 (OK) - Reto 2FA superado`
- `400 (Bad request) - El código indicado no es correcto`
- `304 (- )Not Modified) - El reto 2FA ya estaba superado para esta sesión`
- `404 (Not found) - No se ha encontrado el usuario o la sesión`
- `408 (Request Timeout) - El código 2FA ha caducado`
- `500 (Internal Server Error) - Error desbloquear la sesión`


***

## Listar entradas del usuario
Recupera las cuentas de servicio de un usuario de la BD

### Petición  del cliente
> url: `/vault`
```
POST:
    token = [token de la sesión]
```

### Respuestas del servidor

- `200 (OK) - Devulve el listado`
- `401 (Unauthorized) - La sesión ha caducado`
- `500 (Internal Server Error) - Error al recuperar las entradas`


***

## Crear una nueva entrada
Añade una entrada a un usuario de la BD

### Petición  del cliente
> url: `/vault/nueva`

Para añadir una entrada de tipo cuenta de usuario.
```
POST:
    token          = [token de la sesión]
    mode           = 1   // Cuenta de usuario
    tituloEntrada  = "twitter"
    usuarioCuenta  = "@sds"
    passwordCuenta = "demo"
```

Para añadir una entrada de tipo texto.
```
POST:
    token         = [token de la sesión]
    mode          = 0   // Texto
    tituloEntrada = "memoria"
    textoEntrada  = "texto privado"
```

### Respuestas del servidor

- `201 (Created) - Se ha creado correctamente`
- `401 (Unauthorized) - La sesión ha caducado`
- `404 (Not found) - No se ha encontrado el usuario`
- `409 (Conflict) - El usuario ya tiene una entrada con ese título`
- `500 (Internal Server Error) - Error al intentar guardar la entrada`

***

## Detalles de una entrada
Recupera los detalles de una entrada concreta

### Petición  del cliente
> url: `/vault/detalles`

```
POST:
    token          = [token de la sesión]
    tituloEntrada  = "twitter"
```

### Respuestas del servidor

- `200 (OK) - Responde con los detalles de la entrada`
- `401 (Unauthorized) - La sesión ha caducado`
- `404 (Not found) - No se ha encontrado el usuario o la entrada`
- `500 (Internal Server Error) - Error al intentar recuperar la entrada`


***

## Eliminar una entrada
Elimina una entrada de un usuario de la BD

### Petición  del cliente
> url: `/vault/eliminar`

```
POST:
    token          = [token de la sesión]
    tituloEntrada  = "twitter"
```

### Respuestas del servidor

- `200 (OK) - Se ha eliminado correctamente`
- `401 (Unauthorized) - La sesión ha caducado`
- `404 (Not found) - No se ha encontrado el usuario o la entrada`
- `500 (Internal Server Error) - Error al intentar eliminar la entrada`


***

## Detalles de un usuario
Recupera los detalles del usuario

### Petición  del cliente
> url: `/usuario/detalles`

```
POST:
    token          = [token de la sesión]
```

### Respuestas del servidor

- `200 (OK) - Responde con los detalles del usuario`
- `401 (Unauthorized) - La sesión ha caducado`
- `404 (Not found) - No se ha encontrado el usuario`
- `500 (Internal Server Error) - Error al intentar recuperar el usuario`


***

## Activar 2FA al usuario
Activa la funcionalidad de auntenticación en dos pasos al usuario

### Petición  del cliente
> url: `/a2f/activar`

```
POST:
    token = [token de la sesión]
```

### Respuestas del servidor

- `200 (OK) - 2FA Activado correctamente`
- `401 (Unauthorized) - La sesión ha caducado`
- `404 (Not found) - No se ha encontrado el usuario`
- `500 (Internal Server Error) - Error al intentar activar 2FA al usuario`


***

## Desactivar 2FA al usuario
Desactiva la funcionalidad de auntenticación en dos pasos al usuario

### Petición  del cliente
> url: `/a2f/desactivar`

```
POST:
    token = [token de la sesión]
```

### Respuestas del servidor

- `200 (OK) - 2FA Desactivado correctamente`
- `401 (Unauthorized) - La sesión ha caducado`
- `404 (Not found) - No se ha encontrado el usuario`
- `500 (Internal Server Error) - Error al intentar desactivar 2FA al usuario`


***

## Eliminar el usuario
Elimina el usuario de la BD

### Petición  del cliente
> url: `/usuario/eliminar`

```
POST:
    token = [token de la sesión]
```

### Respuestas del servidor

- `200 (OK) - Usuario eliminado correctamente`
- `401 (Unauthorized) - La sesión ha caducado`
- `404 (Not found) - No se ha encontrado el usuario`
- `500 (Internal Server Error) - Error al intentar eliminar el usuario`
