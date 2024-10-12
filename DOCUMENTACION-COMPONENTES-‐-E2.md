| Componente                | SCORES                                          |
|---------------------------|------------------------------------------------|
| Código/id del componente  | scores-management-service                      |
| Tipo                      | Servicio                                       |
| Responsabilidad           | Tiene la responsabilidad de gestionar las operaciones de la nueva entidad Scores. Implementa el almacenamiento de esta entidad, la consulta de sus datos y la eliminacion de los datos existentes. |
| Consideraciones del diseño| 1. Visibilidad: Segun las restricciones dispuestas no es necesario exponer su ruta desde la IP publica <br>2. Latencia: La interacción entre los servicios de autenticacion y los nuevos requerimientos RF003, RF004 y RF005 podrian incrementer la latencia al realizar las distintas operaciones implementadas en este servicio. <br>3. Escalabilidad: El despliegue de este servicion en la nube permite su escalamiento. |
| Integraciones             | Se comunicará con los componentes:<br>1. user-management-services<br>2. rf003-management-service<br>3. rf004-management-service<br>4. rf005-management-service<br>A través del protocolo HTTP entre llamadas entre microservicios. |

| Componente                | RF003                                          |
|---------------------------|------------------------------------------------|
| Código/id del componente  | Rf003-management-service                       |
| Tipo                      | Servicio                                       |
| Responsabilidad           | Tiene la responsabilidad de gestionar la creación de publicaciones para que otros usuarios puedan ofrecer por ellas. Debe validar la existencia del trayecto, asociar la publicación al usuario autenticado, y garantizar que las fechas de viajes y expiración sean válidas. Además, debe impedir que el usuario cree publicaciones duplicadas para el mismo trayecto y manejar errores para mantener la consistencia de la información. |
| Consideraciones del diseño| 1. Latencia: La interacción entre múltiples microservicios (usuarios, rutas, publicaciones) puede aumentar la latencia en la creación de publicaciones.<br>2. Manejo de errores distribuidos: La dependencia de varios servicios aumenta el riesgo de fallos en cadena.<br>3. Consistencia vs. Disponibilidad: Dado que las publicaciones deben validarse con rutas y usuarios, se prioriza la consistencia de los datos, lo que puede impactar la disponibilidad del servicio en caso de errores o alta carga.<br>4. Escalabilidad: La arquitectura distribuida permite escalar, pero también introduce complejidad en el manejo de la comunicación entre servicios, por lo que es necesario garantizar la resiliencia. |
| Integraciones             | Se comunicará con los componentes:<br>1. user-management-services<br>2. route-management-service<br>3. post-management-service<br>A través del protocolo HTTP entre llamadas entre microservicios. |


| Componente                | RF004                                          |
|---------------------------|------------------------------------------------|
| Código/id del componente  | Rf004-management-service                       |
| Tipo                      | Servicio                                       |
| Responsabilidad           | Tiene la responsabilidad de crear un post para una oferta de otro usuario. El servicio se encarga de validar que la oferta exista, sea válida y no pertenezca al mismo usuario que la creó. |
| Consideraciones del diseño| 1. Latencia: La interacción entre múltiples microservicios (usuarios, rutas, publicaciones, score y ofertas), puesto que sigue un patrón de `encadenamiento` o Chaining para hacer los llamados de manera bloqueante y síncrona.<br>2. Manejo de errores distribuidos: Los errores que no sean controlados en cualquiera de los servicios hace que las peticiones fallen y sea difícil encontrar errores.<br>3. Consistencia vs. Disponibilidad vs. Latencia: Para que los datos sean consistentes se hacen llamadas bloqueantes entre microservicios y se espera que las llamadas tengan éxito. Esta decisión mantiene los datos consistentes durante todo el flujo, pues si una llamada a un microservicio falla la petición misma falla. En términos de disponibilidad esta decisión facilita la disponibilidad pues los microservicios de cada una de las responsabilidades son contenedores distintos y escalables. La latencia de las llamadas aumenta, pues se hacen llamados entre microservicios bloqueantes.<br>4. Escalabilidad: Los microservicios se pueden escalar de manera separada |
| Integraciones             | Se comunicará con los componentes:<br>1. user-management-services<br>2. route-management-service<br>3. post-management-service<br>4. score-management-services<br>5. offer-management-services<br>A través del protocolo HTTP entre llamadas entre microservicios. |


| Componente                | RF005                                          |
|---------------------------|------------------------------------------------|
| Código/id del componente  | Rf005-management-service                       |
| Tipo                      | Servicio                                       |
| Responsabilidad           | Tiene la responsabilidad de consultar una publicación y mostrar todas las ofertas asociadas a esa publicación ordenadas de manera descendente según su utilidad. Esto facilita la identificación rápida de la oferta más valiosa, optimizando el proceso de selección de ofertas. |
| Consideraciones del diseño| 1. Latencia: La interacción entre múltiples microservicios (usuarios, publicaciones, rutas, ofertas y utilidad ) puede aumentar la latencia en la consulta de la publicacion.<br>2. Manejo de errores distribuidos: La dependencia de varios servicios aumenta el riesgo de fallos en cadena.<br>3. Consistencia vs. Disponibilidad: Dado que las publicaciones deben validarse con rutas y usuarios, se prioriza la consistencia de los datos, lo que puede impactar la disponibilidad del servicio en caso de errores o alta carga.<br>4. Escalabilidad: La arquitectura distribuida permite escalar, pero también introduce complejidad en el manejo de la comunicación entre servicios, por lo que es necesario garantizar la resiliencia. |
| Integraciones             | Se comunicará con los componentes:<br>1. user-management-services. <br>2. post-management-service<br>3. route-management-service.   <br>4. offers-management-service. <br>4. scores-management-service. <br>A través del protocolo HTTP entre llamadas entre microservicios. |

