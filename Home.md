## Contexto

La descripción general del proyecto la puede encontrar en:

**Semana 1 > Proyecto > Lectura: Descripción del proyecto.**

## Objetivo

El objetivo de este documento es guiar al estudiante en cuales son los entregables esperados para la entrega 3 del proyecto así como sus lineamientos.

## Glosario

Para el desarrollo de este proyecto, tenga presente las siguientes definiciones.

- **Trayecto**: especifica el punto de inicio y el punto final de un viaje. Un trayecto tiene una vigencia de 30 días y un costo asociado al envío de una maleta
- **Publicación**: es un aviso digital que indica que un usuario tiene disponibilidad para llevar un encargo en un trayecto en unas fechas en específico.
- **Oferta**: es la solicitud por parte de un usuario para hacer el envío de un encargo en el equipaje de otro usuario en la publicación de otro usuario. La oferta contiene una descripción del producto, un tamaño (voluminoso|pequeño|mediano), si es delicado o no y un monto en dólares que se propone por su envío.
- **Utilidad ó Score**: es una ganancia aproximada sobre una oferta realizada. Esta se calcula de la forma
> utilidad = monto oferta - (porcentaje de ocupación de una maleta * valor de la maleta en el trayecto)
>   * El porcentaje de la maleta se define por la siguiente tabla

| Tamaño paquete | Porcentaje maleta |
| :---   | :----   |
| VOLUMINOSO | 100% |
| PEQUEÑO | 25% |
| MEDIANO | 50% |

## Requerimientos

Como parte de la primera versión del sistema nos enfocaremos en la construcción de una aplicación backend que responde a los siguientes requerimientos funcionales.

> Este es un listado de todos los requerimientos funcionales esperados al finalizar el curso, no la primera entrega. Por lo que algunos de estos requerimientos funcionales se implementarán en entregas posteriores.

| Código | Historia |
| :---   | :----   |
| RF-001 | Como usuario deseo crear una cuenta en la aplicación y así poder acceder posteriormente. |
| RF-002 | Como usuario deseo autenticarme en la aplicación con mi nombre de usuario y contraseña, y así crear una sesión para hacer uso de los servicios. |
| RF-003 | Como usuario deseo crear publicaciones para que otros usuarios puedan ofertar por ellas. |
| RF-004 | Como usuario deseo ofertar sobre alguna publicación de otro usuario para poder contratar un servicio. |
| RF-005 | Como usuario deseo que cuando consulte una de mis publicaciones, estás contenga manera ordenada descendente por utilidad, las ofertas que han realizado otros usuarios, para no invertir tiempo innecesario eligiendo la mejor. |
| RF-006 | Como usuario deseo ver cuales publicaciones activas existen para un trayecto en específico de manera que pueda ofertar por ellas. |
| RF-007 | Como usuario deseo ver cuales publicaciones activas existen para un trayecto y una fecha en específico de manera que pueda ofertar por ellas. |
| RF-008 | Como usuario deseo ser notificado cuando otros usuarios hacen ofertas sobre una publicación que yo he realizado para poder evaluarlas con prontitud. |
| RF-009 | Como usuario deseo crear alertas cuando un usuario realiza una publicación que hace match con unos parámetros de mi interés, de manera que pueda ofertar más fácilmente. |
| RF-010 | Como administrador del sistema deseo verificar la identidad de un usuario cuando es creado, de manera que pueda certificar que solo usuarios verificados pueden realizar publicaciones y ofertas en la plataforma. |

En esta tercera entrega nos enfocaremos en construir nuevos componentes que junto con los que hicimos en la entrega anterior nos permitan cumplir con algunos de los requerimientos planteados. En la página del enunciado encontrará el detalle de los componentes que debe entregar.
