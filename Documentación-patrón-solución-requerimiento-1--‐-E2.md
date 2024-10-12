

| Requerimiento             | RF003                                         |
|---------------------------|-----------------------------------------------|
| Patrón utilizado          | 1. Patrón Microservicios<br>2. API Gateway/Ingress |
| Justificación             | 1. **Patrón Microservicios:** Cada funcionalidad está separada en servicios independientes (como user-management-service, route-management-service, post-management-service, etc.), cada uno con su propio pod, manejado por Kubernetes. Esto facilita la escalabilidad, la resiliencia, y el despliegue independiente. Al dividir las responsabilidades, se mejora la capacidad para hacer cambios o escalar un servicio específico sin afectar el resto de la aplicación, lo que es crucial en entornos de producción con alta carga o cambios frecuentes.<br>2. **API Gateway/Ingress:** Esto centraliza la gestión del tráfico externo y simplifica la exposición de los servicios. Usar Kubernetes Ingress permite controlar de manera eficiente las rutas y garantizar que cada servicio reciba las peticiones correctas, proporcionando una capa adicional de seguridad y control de acceso. Además, facilita la administración de servicios en entornos distribuidos al encapsular la lógica de enrutamiento. |
| AC favorecidos            | 1. Rendimiento<br>2. Disponibilidad<br>3. Seguridad<br>4. Modificabilidad<br>5. Estabilidad |
| AC desfavorecidos         | 1. Desplegabilidad<br>2. Integrabilidad<br>3. Latencia |
| Componentes involucrados  | 1. user-management-services<br>2. route-management-service<br>3. post-management-service |
