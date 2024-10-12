

## Patrones de implementación

### Chain

El patrón de Chain se usa porque se creó un servicio aparte, llamado `create-offer`, que es capaz de acceder a los microservicios de user, post y utilidad y los llama de manera encadendada.

### Service Discovery

Se usó un ingress donde se registraron los microservicios de post, user y utilidad para que puedan ser accedidos por los demás servicios.

### Polling

Se creó un polling con [gorutinas](https://go.dev/tour/concurrency/1) que se encarga de hacer llamados al servicio de true-native cada segundo para cada petición hecha. 

## Diagrama de Secuencia


![image](https://github.com/user-attachments/assets/371218e6-6fbc-42e1-9582-6cb9dfc4d88f)
