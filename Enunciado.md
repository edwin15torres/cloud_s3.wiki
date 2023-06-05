La fecha límite de esta entrega es el sábado 19 de marzo 11:59 PM GMT - 5. Siga las instrucciones a continuación para crear los entregables que serán calificados en el proceso de evaluación.

## Objetivo

- Evaluar el conocimiento de los estudiantes para resolver problemas de negocio haciendo uso de servicios serverless y arquitectura dirigida por eventos, siguiendo buenas prácticas de desarrollo y calidad de código.

## Prerrequisitos

Para cumplir con las actividades del proyecto es necesario que cuente con ciertas y tecnologías y accesos.

* [Postman](https://www.postman.com/)
* [Git](https://git-scm.com/). No olvide configurar su usuario de git para que las entregas estén marcadas con este.
* Docker
* Cuenta GCP con el bono asignado para el curso. Recuerde configurar las alertas para evitar cobros adicionales.
* Gcloud y Kubectl instalado en su máquina, para ello debió haber completado los tutoriales de Kubernetes de la semana 3.
* Un registro de contenedores para el proyecto.

**Nota**: les recomendamos definir una estrategia de ambientes con su equipo. De esa forma pueden aprovechar mejor los cupones.

## Trabajo a realizar

El equipo fundador se ha reunido nuevamente con el equipo de ingeniería, para definir los nuevos requerimientos a cubrir en la plataforma. De esta reunión se ha llegado a la conclusión de la necesidad de acelerar el desarrollo de un requerimiento que se considera de suma relevancia y sería un diferenciador frente a los competidores; la verificación de usuario.

El equipo desea que los usuarios en la plataforma se les verifique la identidad antes de que puedan acceder a los servicios. La verificación de identidad se refiere al proceso de corroborar que el usuario que se registra sea real y no un usuario falso. Para la plataforma, la identidad de sus clientes es de suma importancia por las características y el servicio que se brinda.

El alcance de este entregable está definido por el siguiente requerimiento:

|||
| :---   | :---- |
| Código | RF-010 |
| Historia | Como administrador del sistema deseo verificar la identidad de un usuario cuando es creado, de manera que pueda certificar que solo usuarios verificados pueden realizar publicaciones y ofertas en la plataforma. |
|Criterios de aceptación |- Cuando el usuario es creado, el usuario se crea con estado **POR_VERIFICAR**.<br>- Mientras el usuario tenga el estado **POR_VERIFICAR** no podrá acceder al sistema.<br>- Nuestro sistema se comunica con un proveedor de verificación de identidad para verificar el usuario.<br>- El proveedor de identidad provee un puntaje de 1 a 100 sobre el análisis de identidad dependiendo de los datos brindados. Un puntaje igual o mayor de 80 indica que el usuario fue verificado, y menor, que no pudo serlo.<br>- La respuesta del proveedor debe actualizar el estado del usuario, el resultado podría ser **VERIFICADO** o **NO_VERIFICADO**. <br>- Sin importar el resultado del análisis, al usuario se le notifica la novedad. Esta notificación debe contener el registro único de verificación (RUV) que brinda el proveedor, el estado de su proceso de verificación y los datos con los que se realizó el proceso. <br>- Si el usuario mantiene el estado **NO_VERIFICADO** no podrá ingresar a la plataforma.<br>- Si el usuario queda en estado **VERIFICADO**, puede acceder a la plataforma para utilizar sus servicios.<br>- En caso de fallas en el sistema, el proceso de verificación puede ser ejecutado nuevamente de manera manual.|

### Proveedor de verificación de identidad

Para cumplir con este requerimiento, la compañía ha decidido contratar a la empresa **TrueNative**, la cual es una empresa de servicios de tecnología que ofrece productos anti-fraude, entre ellos el de verificación de identidad. El equipo se ha reunido con su par de ingeniería de **TrueNative** para entender el funcionamiento, limitantes y mecanismos de integración con esta plataforma, el cual puede ser consultado en su documentación.

La principal característica de **TrueNative** es realizar este procedimiento de verificación de identidad en tiempos muy cortos, pero dependiendo de la prontitud con la que realiza esta verificación el costo del servicio se puede incrementar.

* En el modelo básico, la plataforma recibe los datos del usuario por medio de un endpoint, realiza el proceso y entrega el resultado por medio de un webhook que se debe disponibilizar para recibir el resultado. Este proceso puede tardar hasta 20 minutos.
* En el modelo express, la plataforma recibe los datos del usuario por medio de un endpoint, y entrega el resultado de la verificación por medio de otro endpoint. Este proceso puede tardar 30 segundos, pero tiene un costo significativamente mayor.

Para entender el funcionamiento de TrueNative en detalle, puede consultar [la documentación brindada por el proveedor](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-3-proyecto-202311/wiki/TrueNative).

#### Sobre el uso del servicio de TrueNative

La compañía ha decidido que en una primera iteración se hará uso del modelo básico para la mayoría de los usuarios, y del modelo express para un subconjunto. Esto permitirá que la compañía evalúe la pertinencia de tener todos los usuarios en un modelo o en el otro.

La decisión sobre qué modelo se utilizará con un usuario u otro está determinado por una tasa que será configurable en la plataforma.

### Descripción del proceso

Con la información del funcionamiento del servicio del proveedor y nuestro sistema actual, se ha definido un proceso para la verificación de la identidad, el cual está descrito por medio de los siguientes diagramas.

En el primero se tiene en cuenta tres actores: el usuario, nuestro sistema y TrueNative. Donde el usuario inicia la solicitud cuando crea su cuenta.

![proceso_entrega_3-creacion](https://user-images.githubusercontent.com/4722693/222641154-b1f305a1-0979-4013-8ca5-f3ded51d3c29.png)

En el segundo el proceso es iniciado por el administrador del sistema, quién solicita que se verifique nuevamente una cuenta que no pudo ser verificada.

![proceso_entrega_3-manual](https://user-images.githubusercontent.com/4722693/222641205-6d5a4766-41a1-4159-852b-9dc264d1f649.png)

### Su objetivo como equipo

El objetivo de su equipo en esta entrega es documentar, diseñar, implementar y desplegar los componentes necesarios para cumplir con este requerimiento, haciendo uso **del conjunto de microservicios ya implementados y los patrones de diseño vistos durante estas semanas.**

Para esta entrega contará con una aplicación contenerizada que simulará ser el proveedor de verificación de identidad. Usted junto con su equipo, debe desplegar esta aplicación sobre su cluster e interactuar con ella siguiendo la documentación de la misma. Le recomendamos tener muy presente su funcionamiento y limitaciones para lograr con éxito el desarrollo.
 
### Restricciones/Recomendaciones para el desarrollo

- Todos los microservicios construidos al momento deben estar en el repositorio, pero solo el microservicio de usuarios es necesario que esté desplegado. Esto con el fin de evitar costos injustificados debido a componentes que no serán probados en la entrega.
- La aplicación **TrueNative** debe ser desplegada dentro de su cluster de kubernetes.
- La entidad usuario debe ser modificada y tener un campo de estado el cuál puede ser **VERIFICADO**, **NO_VERIFICADO**, **POR_VERIFICAR**, por lo tanto, el microservicio de usuarios debe ser modificado para soportar este cambio.
- El microservicio de usuarios **NO** debe ser responsable del envío de correos electrónicos, este no es algo que le corresponda en su diseño. Para el envío de correo debe de hacer uso de otro componente.
- El microservicio de usuarios debe ser modificado para responder el código HTTP 401 si el usuario está en estado **NO_VERIFICADO** o **POR_VERIFICAR** cuando deseamos obtener un token de la plataforma.
- El microservicio de usuarios puede ser modificado para almacenar mayor información del usuario. Revise la documentación del servicio para determinar cual información puede ser agregada.
  * Si usted agrega esta información a la entidad, documéntelo y utilice los mismos nombres de campos para modificar el endpoint de creación de usuario `/users`: "dni", "fullName", "phone". Todos estos campos deberían mantenerse como opcionales.
- El desempeño del microservicio de usuarios no se puede ver afectado, por lo tanto, la latencia en sus endpoints no debe superar el tiempo actual de 1seg como máximo (este valor es aproximado, realice pruebas iniciales para determinar el valor real).
- Con respecto a la notificación de correo electrónico:
  * El correo electrónico debe ser enviado a la dirección de correo electrónico del usuario registrado.
  * Para hacer envío del correo electrónico puede hacer uso del servicio de correo que prefiera, por ejemplo de [Cloud Messaging](https://cloud.google.com/appengine/docs/legacy/standard/python/mail/sending-mail-with-mail-api?hl=es-419).
  * El mensaje debe contener el RUV (Registro Único de Verificación), la información del usuario que se está verificando (toda la información que esté en la entidad), y el resultado de la verificación.
- Su implementación debe soportar:
  * El modelo express y modelo básico del servicio de verificación con una tasa de uno de cada dos usuarios verificado por el modelo express.
  * La verificación del usuario puede ser ejecutada manualmente por medio de un endpoint, el cual debe corresponder a la [documentación descrita para tal fin](https://github.com/MISW-4301-Desarrollo-Apps-en-la-Nube/entrega-3-proyecto-202311/wiki/Endpoint-de-ejecución-manual). No hay necesidad de asegurar este endpoint para la entrega, es decir que puede ser público.

Los entregables esperados los encontrará detallados en la página Entregables.