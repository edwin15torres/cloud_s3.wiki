En este documento se especifica el endpoint para ejecución manual del proceso de verificación:

## API

### **Descripción**

La siguiente es la definición del endpoint que permite ejecutar manualmente el proceso de verificación de un usuario del sistema.

<table>
<tr>
<td> Método </td>
<td> POST </td>
</tr>
<tr>
<td> Ruta </td>
<td> <strong>/users/manual-verification</strong> </td>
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
<td>

```json
{
    "email": Correo electrónico del usuario almacenado que se desea verificar.
}
```
</td>
</tr>
</table>

### **Respuestas**

<table>
<tr>
<td> Código </td> <td> Cuerpo </td> <td> Descripción </td>
</tr>
<tr>
<td> 400 </td> <td> N/A </td> <td> En el caso que alguno que el correo no esté en la solicitud o que el cuerpo esté malformado.</td>
</tr>
<tr>
<td> 409 </td> <td> N/A </td> <td> El usuario ya está verificado con un puntaje superior o igual a 80.</td>
</tr>
<tr>
<td> 404 </td> <td> N/A </td> <td> No existe un usuario con ese correo electrónico. </td>
</tr>
<tr>
<td> 200 </td>
<td>

```json
{
    "msg": Resumen de la operación *.
}
```
<td> Si la solicitud fue procesada con éxito y la petición fue enviada a TrueNative, este endpoint solo crea la solicitud y no espera el resultado.</td>
</td>
</tr>
</table>
