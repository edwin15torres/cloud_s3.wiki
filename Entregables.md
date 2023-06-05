Con la información del enunciado usted junto a su equipo deben completar los siguientes entregables:

## Entregable 1 - Diseño

Haciendo uso de la información de la historia de usuario y la implementación de TrueNative, su equipo de trabajo debe construir un documento de arquitectura donde se describen los componentes de la solución.

Tenga en cuenta los siguientes lineamientos para el diseño de su solución.

* Las funcionalidades actuales deben continuar funcionando sin ser alteradas, a excepción del microservicio de usuarios que ahora dependerá de la verificación para generar y validar tokens de autenticación.
* La solución debe contemplar una alta demanda de usuarios, que se incrementará con el tiempo.
* Para la ejecución manual de la verificación del usuario no es necesario contemplar la autenticación del administrador. Puede ser manejado como un endpoint público.

### Modelo de componentes

Implementar un diagrama de componentes de la vista funcional en el que se describen los componentes necesarios (tanto nuevos como anteriormente implementados) para cumplir con el requerimiento. El diagrama debe contener convenciones.

Junto con el modelo usted debe:

1. Documentar cada componente **NUEVO** con la siguiente información:

|||
-- | --
**Componente** | Nombre del componente
**Código/Id del componente** | Debe aparecer en el diagrama
**Tipo** | Tipo de componente: base de datos, servicio, almacenamiento, etc
**Responsabilidad** | Responsabilidad del componente dentro del sistema/aplicación
**Consideraciones de diseño** | Tradeoffs, impacto en el sistema actual, puntos de dolor, etc.
**Integración** | Con cuales componentes se comunica, protocolos, verbos, tipo de comunicación

2. Documentar los patrones con los que resolverá el requerimiento:

|||
-- | --
**Requerimiento** | Nombre del requerimiento
**Patrón utilizado** | Nombre del patrón utilizado
**Justificación** | Justificación de por qué este patrón puede ser utilizado y para qué se debe usar
**AC favorecidos** | Lista de atributos de calidad que se favorecen al utilizar este patrón en este contexto.
**AC desfavorecidos** | Lista de atributos de calidad que se desfavorecen al utilizar este patrón en este contexto.
**Componentes involucrados** | Lista de los componentes involucrados del modelo para resolver el requerimiento (nombre, código)

Nota: Sea conciso y práctico con su documentación.

### Modelo de despliegue

Implementar un modelo de despliegue de la vista de despliegue donde se describa sobre que infraestructura se despliega cada uno de los componentes descritos en el punto anterior. Este diagrama debe contener convenciones donde se especifican claramente los servicios utilizados (colas, funciones, contenedores, etc).

### Formato de Entrega:

Un documento PDF con el nombre **diseno_patrones.pdf**, que contenga los puntos antes mencionados en el siguiente orden:

* Modelo de componentes.
* Descripción de nuevos componentes.
* Documentación patrones usados en la solución.
* Modelo de despliegue.

## Entregable 2 - Código y despliegue

Basado en el diseño del entregable anterior, debe realizar una implementación funcional de los componentes incluidos en el diseño. Para la implementación de los componentes tenga en cuenta los siguientes lineamientos:

1. Este proyecto se trabajará única y exclusivamente en los repositorios brindados por la dirección del curso. Si no ha sido agregado, favor comuníquese con el tutor por medio de slack.
2. Utilice un nuevo repositorio de GitHub para almacenar el código fuente de todos los componentes, no utilice el de la primera o segunda entrega, se le brindará un tercer repositorio. Todo el código debe quedar sobre la rama master/main.
3. Puede hacer uso de contenedores o de funciones como servicio para la solución.
4. Cada microservicio puede ser construido en el lenguaje de su preferencia. Valide con su tutor la tecnología que desea usar en el caso que no use la recomendada por el curso (flask).
5. Continue con la misma estructura de carpetas que veníamos trabajando en la entrega anterior, en la que cada componente está en una carpeta independiente.
6. Cada componente está formado por el código fuente, un archivo README.md con la descripción del componente y el archivo Dockerfile si lo requiere.
- Para esta entrega los nuevos componentes no requieren de pruebas unitarias obligatoriamente.
7. Debe haber un archivo README.md en la raíz que indique la estructura de las carpetas y cómo hacer el despliegue de **TODOS** los componentes.
8. En la raíz del proyecto se deben encontrar una carpeta con el nombre deployment. Dentro de la carpeta se deben encontrar los archivos yaml para el despliegue de Kubernetes, use los mismos tres de la entrega anterior, y agregue al menos uno nuevo para el despliegue de la aplicación **TrueNative**:
  - **k8s-true-native-deployment.yaml** que despliega la aplicación **TrueNative**.
  - **k8s-componentes-entrega-3.yaml** donde se almacenan los componentes de la tercera entrega en el caso que haga uso de contenedores para esos componentes.
9. En la raíz del proyecto se debe encontrar un archivo yaml con el nombre config.yaml con la siguiente estructura. (Este archivo es necesario para las pruebas por parte del equipo calificador y su entrega es obligatoria).
```
team: <nombre del equipo>
board: <link al dashboard de tareas del equipo>
url: <url del ingress de la aplicación>
user-management:
  folder: <nombre de la carpeta>
  type: <contenedor o función>
  authors:
    - <usuario uniandes>
post-management:
  folder: <nombre de la carpeta>
  type: <contenedor o función>
  authors:
    - <usuario uniandes>
offer-management:
  folder: <nombre de la carpeta>
  type: <contenedor o función>
  authors:
    - <usuario uniandes>
route-management:
  folder: <nombre de la carpeta>
  type: <contenedor o función>
  authors:
    - <usuario uniandes>
... otros componentes
```
10. En la raíz del proyecto se debe encontrar un archivo de colección de postman <collection-api.json> con el que se prueban los endpoints actuales con un usuario sin verificar y uno verificado.
11. El repositorio cuenta con el release "Entrega 3" sobre la rama master/main. La calificación será única y exclusivamente sobre este release.
13. En el ingress deben estar publicados los endpoints que corresponden al servicio de usuarios y los endpoints de la aplicación TrueNative. Se validarán que todas las rutas sean posibles de acceder, sin excepción.
```
../users/*
../verify/* (TrueNative)
```
14. El correo electrónico de verificación debe llegar a la dirección de correo del usuario que se verificó. El formato del correo es decisión del equipo, pero el contenido debe ser el acordado en la sección de enunciado.
> Importante: para la calificación se evaluará el despliegue del proyecto sobre otro ambiente y sé comparará con el que esté en ejecución por parte del equipo (campo url del config.yaml). Por lo tanto, si no es posible alcanzar su endpoint no será posible efectuar la calificación, esto implica que debe dejar encendido su ambiente con todos sus componentes durante el periodo de calificación. A los equipos se les comunicará cuando ya pueden dar de baja a sus componentes.

### Formato de Entrega:

Link del release Entrega 3 del repositorio.

## Entregable 3 - Showcase

Se debe entregar un video donde se presente al equipo que trabajó en la entrega, una descripción del repositorio y un demo de cómo funciona el flujo de verificación de usuario en conjunto con la ejecución de pruebas con postman. La duración del video debe estar entre cinco y diez minutos.

### Formato de Entrega:

Un solo archivo mp4 con el nombre sustentacion.mp4 donde describa los puntos antes mencionados. En caso de encontrarse más archivos, se tomará únicamente el que cumpla con el nombre como la entrega.

## Bono de entrega

Se aplicará un bono del 5% sobre la nota de esta entrega si se aplica el Patrón Publicador-Suscriptor en el envío de notificaciones. Se espera que un suscriptor haga el envío de la notificación por correo electrónico y otro suscriptor almacene el resultado de la verificación en un archivo dentro un bucket de Cloud Storage.

Para poder evaluar este punto es necesario:
1. El código debe estar en otro componente
2. Su funcionamiento debe estar explícito y explicado en detalle en el video de entrega (puede aumentar el video en 3 minutos para este punto).
3. La prueba debe ser reproducible. Indique en la documentación y video cómo se forma el link para que el tutor pueda verificarlo por sí mismo sin tener que acceder a su cuenta de google.
4. Se verificará que efectivamente el contenido del bucket sea el mismo que el recibido por correo.