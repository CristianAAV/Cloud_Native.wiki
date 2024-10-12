## Patrones de implementación

### Chain

El patrón de Chain se usa porque se creó un servicio aparte, llamado `create-offer`, que es capaz de acceder a los microservicios de user, post y utilidad y los llama de manera encadendada.

### Service Discovery

Se usó un ingress donde se registraron los microservicios de post, user y utilidad para que puedan ser accedidos por los demás servicios.

### Polling

Se creó un polling con [gorutinas](https://go.dev/tour/concurrency/1) que se encarga de hacer llamados al servicio de true-native cada segundo para cada petición hecha. 

## Diagrama de Sequencia

```mermaid
sequenceDiagram
    actor Usuario
    participant User
    participant True Native
    participant RF006
    participant Datastore
    Usuario->>RF006: POST /rf006/credi-cards + body de tarjeta de crédito
    RF006->>+User: GET /users/me con el token del usuario
    alt el token no es válido
        User-->>RF006: 401
        RF006-->>Usuario: error code
    else el token no está en el encabezado
        User-->>RF006: 403
        RF006-->>Usuario: error code
    else el token es válido
        User-->>-RF006: GET 200 + body
    end
        RF006->>RF006: valida si el body para crear la tarjeta es válido
    alt el post no es válido
        RF006->>Usuario: 412
    end
    RF006->>+True Native: /cards/{ruv} + body tarjeta de credito
    RF006->>Datastore: crea tarjeta en la base de datos credit-cards
    True Native->>RF006: crea la tarjeta y responde con body de los datos específicos de la misma
    loop cada segundo en otro hilo hasta que la tarjeta sea Aprobada o Rechazada
      RF006->>+True Native: GET /cards/{ruv}
      RF006->>Datastore: actualiza la tarjeta y su estado
    end
    RF006->>Usuario: body tarjeta
```