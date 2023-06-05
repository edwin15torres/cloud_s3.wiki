En este documento se describe como se puede hacer uso de la aplicación TrueNative, la cual simula ser un verificador de identidad, que puede configurar y ejecutar directamente en su cluster. Tenga presente las restricciones y configuraciones que debe cumplir para su ejecución.

## Repositorio

La aplicación la encuentra en el siguiente repositorio: [ghcr.io/misw-4301-desarrollo-apps-en-la-nube/true-native:1.0.0](https://github.com/orgs/MISW-4301-Desarrollo-Apps-en-la-Nube/packages/container/package/true-native)

Haga uso de la URI de la imagen en su configuración de Kubernetes para hacer el despliegue.

## Configuración

La aplicación debe ser configurada con las siguientes variables

| Variable | Tipo | Descripción |
| :---   | :----   | :----   |
| **SECRET_TOKEN** | cadena de caracteres random | Token que debe ser enviado en cada petición por parte de las aplicaciones cliente, con el fin de certificar que la petición la realiza una aplicación certificada. |
| **EXPRESS_RATE** | número mayor o igual a cero, o la palabra "all" | Indica la tasa de usuarios que será verificada por el método express.<br>- El valor "all" indica que todos serán verificados por el método express (default).<br>- El valor 0 indica que todos serán verificados por el método básico. <br>- Otros valores numéricos (n) indica que cada 1 de cada n + 1 usuarios será verificado por el método express. Por ejemplo, si el valor es 2, quiere decir que uno de cada 3 usuarios será verificado por express.|
| **BASIC_DELAY** | número positivo mayor a 30 | Indica los segundos posteriores en que el modelo básico responderá el resultado de la verificación al endpoint definido. El objetivo de esta variable es simular el modelo básico y así pueda realizar pruebas más sencillas.

## Funcionamiento

El servicio de verificación de usuario se encarga de usar la información provista de un individuo y compararla con datos en varias fuentes de información ya recolectadas. La compañía <strong>TrueNative</strong> se compromete a tener la respuesta de la verificación en no más de 30 segundos en su modelo express. En otros casos se compromete a enviar el resultado de la verificación a un endpoint de respuesta definido en la petición inicial en no más de 20 minutos (recuerde que esto es configurable en la aplicación por medio de la variable <strong>BASIC_DELAY</strong>).

A continuación se explica cómo hacer uso del API de TrueNative.

### Endpoint de solicitud de verificación de usuario

Para solicitar una verificación haga uso del siguiente endpoint.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/verify</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td><code>Authorization: Bearer secret_token</code></td>
</tr>
<tr>
<td> Cuerpo </td>
<td>

```json
{
    "user": {
        "email": email del usuario a verificar,
        "dni": opcional,
        "fullName": opcional,
        "phone": opcional
    },
    "transactionIdentifier": Valor único definido por el cliente,
      usado para hacer trazabilidad de la petición.
      Cada petición debe tener uno distinto.
    "userIdentifier": Valor que identifica el usuario en sus sistemas.
    "userWebhook": url del webhook del usuario
      donde la aplicación notificará el resultado
      de la verificación en el caso que la solicitud
      sea ejecutada en el modelo básico.
}
```
</td>
<tr>
<td> Token de autenticación </td>
<td> Usando el token secreto SECRET_TOKEN definido como variable de ambiente.
</tr>
<tr>
<td> Objeto user </td>
<td> El objeto user contiene la información del usuario a verificar, entre más datos contenga este objeto mayor la probabilidad de éxito en la verificación. Los campos que puede contener son "email", "dni", "nombre completo", "teléfono".
</tr>
<tr>
<td> Webhook </td>
<td> Url donde la aplicación <strong>TrueNative</strong> puede notificar la respuesta de la verificación después de los segundos definidos en la variable <strong>BASIC_DELAY</strong>. Ejemplo: /users/verify. Este endpoint será utilizado solo si el usuario es verificado por el modelo básico.
</tr>
</table>

Las posibles respuestas a esta petición son:

#### **Respuestas**

<table>
<tr>
<td> Código </td> <td> Cuerpo </td> <td> Descripción </td>
</tr>
<tr>
<td> 400 </td> <td> N/A </td> <td> En el caso que el objeto de usuario no esté en la petición o esté vacío, falte la url del webhook de los usuarios, falte el userIdentifier, falte el transactionIdentifier, o esté malformada la petición.</td>
</tr>
<tr>
<td> 401 </td> <td> N/A </td> <td> El secret token no corresponde al definido en el servicio.</td>
</tr>
<tr>
<td> 409 </td> <td> N/A </td> <td> Si ya hay una solicitud activa para ese identificador de usuario y id de la transacción.</td>
</tr>
<tr>
<td> 201 </td>
<td>

```json
{
    "RUV": registro único de verificación,
    "userIdentifier": Valor que identifica el usuario en sus sistemas,
    "transactionIdentifier": Valor único definido por el cliente
      para hacer trazabilidad de la petición.
      Cada petición debe tener uno distinto,
    "createdAt": fecha de creación de la solicitud,
    "status": ACCEPTED
}
```
</td>
<td> Si la solicitud de verificación fue creada. Se debe hacer uso de polling en el endpoint de verify/{ruv} para conocer su siguiente estado.</td>
</tr>
</table>

### Endpoint de respuesta de verificación de usuario

Por medio de este endpoint se verifica el estado de la solicitud de verificación de usuario. Haga uso de polling de este endpoint dependiendo del estado que responda.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>verify/{ruv}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td><code>Authorization: Bearer secret_token</code></td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</table>

Las posibles respuestas a esta petición son:

#### **Respuestas**

<table>
<tr>
<td> Código </td> <td> Cuerpo </td> <td> Descripción </td>
</tr>
<tr>
<td> 404 </td> <td> N/A </td> <td> En el caso en que no exista una solicitud de verificación con el RUV brindado.</td>
</tr>
<tr>
<td> 401 </td> <td> N/A </td> <td> El secret token no corresponde al definido en el servicio.</td>
</tr>
<tr>
<td> 200 </td>
<td>

```json
{
    "RUV": registro único de verificación,
    "userIdentifier": identificador definido por el consumidor
    "createdAt": fecha de creación de la solicitud,
    "status": estado de la transacción,
       puede ser PENDING|PROCESSED|ACCEPTED|DELIVERED,
    "score": valor numérico de 0 a 100,
       solo en el caso que el estado sea PROCESSED.
}
```
</td>
<td> Si el estado es <strong>ACCEPTED</strong> indica que está siendo procesado por el sistema, si el estado es <strong>PENDING</strong> indica que la verificación será respondida por medio de webhook, si el estado es <strong>PROCESSED</strong> el resultado de la verificación es entregado en el campo score, si el estado es <strong>DELIVERED</strong> indica que el resultado fue entregado por medio del webhook.</td>
</tr>
</table>

### Callback

En el caso que la respuesta de la verificación del usuario se realice por el método básico, esta será publicada a un webhook definido en la solicitud. Este endpoint debe ser público, procesar la acción POST y responder 200; TrueNative intentará realizar una petición post con el siguiente cuerpo al endpoint definido:

```json
{
    "RUV": registro único de verificación,
    "userIdentifier": identificador definido por el consumidor
    "createdAt": fecha de creación de la solicitud,
    "status": estado de la transacción el cual es DELIVERED
    "score": valor numérico de 0 a 100.
    "verifyToken": token con el que puede verificar que la respuesta es válida
     (proviene de TrueNative y no ha sido alterada en la comunicación).
}
```

Para verificar que el mensaje no ha sido alterado, use el algoritmo SHA256 de los campos SECRET_TOKEN, RUV y SCORE, un código de ejemplo para hacerlo sería:
```python
import hashlib
...
token = f"{SECRET_TOKEN}:{RUV}:{SCORE}"
sha_token = hashlib.sha256(token.encode()).hexdigest()
assert sha_token == response["verifyToken"]
```

### Endpoints de auditoria

Los siguientes endpoints están diseñados para facilitar sus pruebas y desarrollo, no tienen un propósito funcional y no deben ser usados en el flujo que resuelve el requerimiento funcional.

#### Listado de solicitudes

El siguiente endpoint tiene como propósito mostrar el estado de sus solicitudes en el sistema.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>verify/log</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td> N/A </td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</table>

Las posibles respuestas a esta petición son:

##### **Respuestas**

<table>
<tr>
<td> 200 </td>
<td>

```json
[{
    "RUV": registro único de verificación,
    "userIdentifier": identificador definido por el consumidor
    "createdAt": fecha de creación de la solicitud,
    "status": estado actual de la transacción,
        puede ser PENDING|PROCESSED|ACCEPTED|DELIVERED
}]
```
</td>
<td> Si el estado es <strong>ACCEPTED</strong> indica que está siendo procesado por el sistema, si el estado es <strong>PENDING</strong> indica que la verificación será respondida por medio de webhook, si el estado es <strong>PROCESSED</strong> el resultado de la verificación es entregado en el campo score, si el estado es <strong>DELIVERED</strong> indica que el resultado fue entregado por medio del webhook.
</td>
</tr>
</table>

#### Detalle de una solicitud

El siguiente endpoint tiene como propósito mostrar estado de una solicitud con el listado de eventos que ha tenido.

<table>
<tr>
<td> Método </td>
<td> GET </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>verify/log/{ruv}</strong> </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td> N/A </td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</tr>
</table>

Las posibles respuestas a esta petición son:

##### **Respuestas**

<table>
<tr>
<td> 404 </td>
<td> </td>
<td> Si no existe una transacción con el RUV provisto
</td>
</tr>
<tr>
<td> 200 </td>
<td>

```json
{
    "RUV": registro único de verificación,
    "userIdentifier": identificador definido por el consumidor
    "createdAt": fecha de creación de la solicitud,
    "status": estado actual de la transacción,
        puede ser PENDING|PROCESSED|ACCEPTED|DELIVERED,
    "events": [
        describe los eventos que ha tenido una solicitud en la aplicación
    ]
}
```
</td>
<td> Si el estado es <strong>ACCEPTED</strong> indica que está siendo procesado por el sistema, si el estado es <strong>PENDING</strong> indica que la verificación será respondida por medio de webhook, si el estado es <strong>PROCESSED</strong> el resultado de la verificación es entregado en el campo score, si el estado es <strong>DELIVERED</strong> indica que el resultado fue entregado por medio del webhook.
</td>
</tr>
</table>

#### Limpieza de solicitudes

El siguiente endpoint tiene como propósito eliminar todas las solicitudes y registros de auditoría de la aplicación.

<table>
<tr>
<td> Método </td>
<td> DELETE </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>verify/log </td>
</tr>
<tr>
<td> Parámetros </td>
<td> N/A </td>
</tr>
<tr>
<td> Encabezados </td>
<td> N/A </td>
</tr>
<tr>
<td> Cuerpo </td>
<td> N/A </td>
</tr>
</table>

Las posibles respuestas a esta petición son:

##### **Respuestas**

<table>
<tr>
<td> 200 </td><td></td>
<td> Todas las peticiones fueron eliminadas</td>
</tr>
</table>

## Ejecución local y pruebas

Para ejecutar localmente la aplicación, puede hacer uso del siguiente comando, no olvide modificar las variables de ambiente por los valores que desea usar.

````
docker run -p 4000:4000 -e EXPRESS_RATE=<EXPRESS_RATE> -e SECRET_TOKEN=<TOKEN> -e BASIC_DELAY=30 ghcr.io/misw-4301-desarrollo-apps-en-la-nube/true-native:1.0.0
````

Cargue la colección **truenative.postman_collection.json** que se encuentra en la carpeta **truenative/collections** de este repositorio en su postman.

Seleccione Editar > Variables y modifique los valores con los que desea hacer las pruebas, y ejecute cada endpoint para que verifique su funcionamiento siguiendo la documentación indicada y los valores que se especifica en la colección.

## Despliegue

En la carpeta **truenative/k8s** de este repositorio, encontrará dos archivos de k8s para su despliegue en su cluster. El archivo **k8s_service** lo puede usar para desplegar la aplicación junto con sus servicios, el archivo **k8s_ingress** debe completarlo con el que actualmente maneja para ofrecer los endpoints de la aplicación.

No olvide modificar las variables de ambiente en el archivo k8s.
