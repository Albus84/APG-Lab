[APG-Lab](../README.md) / 01

# Arquitectura y servicios

El laboratorio funciona sobre un servidor Debian 12 con 2 GB de memoria y un disco de 80 GB. Concentrar los servicios en un equipo me permite seguir una petición desde que llega hasta que aparece en los registros. También supone un riesgo compartido. Si el equipo se avería, la web y el correo pueden quedar fuera de servicio a la vez.

## Una visita a la web

1. El navegador consulta el sistema de nombres de dominio (DNS) para averiguar a qué dirección corresponde el dominio.
2. La conexión llega a la red doméstica. El router de acceso y el MikroTik encaminan el tráfico permitido hacia la red del servidor.
3. Apache redirige las visitas HTTP a HTTPS. El certificado de Let's Encrypt permite al navegador verificar la identidad del sitio y establecer una conexión cifrada.
4. Apache deja constancia de la solicitud y de la respuesta. Los registros de acceso y de errores permiten investigar comportamientos inesperados.

## Un mensaje de correo

El servidor del remitente consulta el registro MX del dominio para localizar el equipo que recibe los mensajes. Postfix gestiona el transporte del correo y Dovecot permite consultar el buzón desde un cliente. Roundcube ofrece acceso desde el navegador. OpenDKIM firma los mensajes salientes para que otros servidores puedan comprobar la firma del dominio.

Que la web responda no garantiza que el correo funcione. Para comprobar el recorrido completo hace falta verificar la entrega de un mensaje y su lectura desde el buzón.

## Separación de redes

| Zona | Finalidad | Decisión de diseño |
| --- | --- | --- |
| Administración | Gestionar los equipos | Reservar servicios internos a la red de gestión |
| Servidor | Alojar la web y el correo | Separar los servicios publicados de los dispositivos domésticos |
| Uso doméstico | Conectar los equipos de casa | Dar acceso a recursos internos concretos cuando se necesitan |

El MikroTik organiza el tráfico entre redes. En el propio servidor, UFW filtra las conexiones entrantes. Tailscale permite acceder al entorno de administración a distancia. La separación depende de las reglas que controlan el paso entre redes y conviene revisarlas al añadir un servicio.

[Siguiente · Continuidad del servicio →](02-continuidad.md)
