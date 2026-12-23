[APG-Lab](../README.md) / 02

# Cuando el servidor sigue encendido y la web deja de responder

El proveedor de Internet asigna una dirección pública que puede cambiar al reconectar el router. Para que el dominio siga apuntando a casa, una tarea programada con systemd comprueba periódicamente esa dirección y actualiza los registros de Cloudflare cuando detecta un cambio. Es lo que se conoce como DNS dinámico o DDNS.

## Qué ocurrió el 18 de diciembre de 2026

Durante un corte de luz, el actualizador dejó constancia de un fallo. Al revisar las ejecuciones anteriores y posteriores pude reconstruir la recuperación.

| Hora local | Evidencia | Interpretación |
| --- | --- | --- |
| 20:30:15 | El proceso no pudo resolver el nombre del servicio que consulta la IP pública | En ese intento no pudo averiguar la dirección |
| 20:40:30–34 | El proceso cambió los registros del dominio principal, la web con www y el correo | Detectó que la dirección pública había cambiado |
| 20:51:19–21 | Los tres registros coincidían con la nueva dirección | La siguiente comprobación terminó sin cambios |

Entre el primer error y la última actualización transcurrieron **10 minutos y 19 segundos**. Es el intervalo que muestran los registros. Para medir la duración exacta de una interrupción habría hecho falta una comprobación externa continua.

## Cómo distingo las causas

- **Energía.** El sistema de alimentación ininterrumpida (SAI) puede mantener el servidor encendido durante un corte breve. La conexión a Internet depende también del router y del operador.
- **Resolución de nombres.** Comparo la dirección pública con la que devuelve un servidor DNS externo para cada nombre. Una respuesta antigua puede permanecer en caché durante un tiempo.
- **Aplicación.** Compruebo desde otra red que la web responde por HTTPS y que el correo se puede entregar y consultar.

El 20 de diciembre observé otro fallo aislado. Una consulta devolvió HTTP 502 y en la ejecución siguiente los tres registros seguían siendo correctos. Ese día no hizo falta cambiar la dirección. El mismo aviso de tarea fallida puede requerir respuestas distintas.

[← Arquitectura](01-arquitectura.md) · [Siguiente · Seguridad y auditoría →](03-auditoria.md)
