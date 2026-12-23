[APG-Lab](../README.md) / 04

# Evolución del laboratorio

| Fecha de 2026 | Necesidad | Cambio o resultado |
| --- | --- | --- |
| Mayo | Gestionar el correo del dominio | Comprobé la entrega local y la consulta del buzón en el servidor Debian |
| Junio | Evitar publicar archivos privados por descuido | Añadí restricciones en Apache para archivos de configuración y copias de seguridad |
| Septiembre | Administrar el laboratorio a distancia | Incorporé Tailscale al acceso remoto |
| 22 de noviembre | Revisar en conjunto los eventos de varios servicios | Activé la versión 3 de la auditoría y amplié la detección de Fail2Ban |
| 7 de diciembre | Mejorar la clasificación de eventos | Instalé la versión 3.1 tras superar 22 pruebas y verificar que una ejecución sin correo conservaba el marcador del último envío |
| 10–11 de diciembre | Explicar dos bloqueos más breves de lo previsto | Compartí las evidencias con el mantenedor de Fail2Ban, que confirmó el fallo y desarrolló la corrección |
| 18 de diciembre | Verificar la recuperación ante un cambio de dirección | Comprobé en los registros la actualización automática de los tres nombres del dominio |
| 23 de diciembre | Detectar dos patrones de peticiones que el filtro dejaba pasar | Probé la ampliación con ejemplos sospechosos y legítimos antes de activarla |

## Próxima etapa · APG-Security-Audit

La herramienta ya funciona en el laboratorio. El siguiente paso es preparar una versión que otras personas puedan estudiar sin tener acceso a mi servidor.

- Separar la configuración específica del laboratorio y el código reutilizable.
- Preparar datos ficticios y un informe de ejemplo para seguir una alerta desde su origen.
- Documentar las pruebas y el modo de ejecución sin envío de correo.
- Revisar los archivos y el historial antes de publicar el código.

Para documentar los siguientes cambios conservaré la misma estructura. Primero describiré el problema, después qué decidí cambiar y, por último, qué evidencia permite comprobar el resultado y qué sigue pendiente.

[← Seguridad y auditoría](03-auditoria.md) · [Volver a la portada](../README.md)
