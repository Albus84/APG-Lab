[APG-Lab](../README.md) / 03

# De los registros a la auditoría diaria

Cada madrugada, a las 04:00, systemd ejecuta una herramienta en Python que reúne en un informe la actividad de varios servicios. Al revisarlo busco respuestas a tres preguntas. ¿Qué ocurrió? ¿Qué hizo el servidor? ¿Hay algo que deba cambiar?

## Cómo interpreto una alerta

| Evidencia | Qué permite comprobar | Qué queda por contrastar |
| --- | --- | --- |
| Registro de Apache | Qué se pidió y qué respuesta HTTP se devolvió | Si la petición tuvo algún efecto en el sistema |
| Evento de Fail2Ban | Qué regla reconoció la actividad y si ordenó un bloqueo | Cuánto duró y si se aplicó correctamente |
| Estado del cortafuegos | Qué reglas están presentes y qué tráfico han contado | Si coinciden con la política prevista |
| Historial de systemd | Cuándo se ejecutó una tarea y cómo terminó | Si el servicio era accesible desde fuera |

## Un bloqueo que duró menos de lo previsto

Había configurado Fail2Ban para aumentar el tiempo de bloqueo cuando un mismo origen reincidía. En una revisión vi que un segundo bloqueo había durado aproximadamente una hora, aunque le correspondían 24.

Comparé los registros con el historial de la base de datos. De 15 bloqueos por reincidencia revisados, 13 tenían la duración prevista y dos se quedaban en 3 601 segundos. La muestra justificaba investigar esos dos casos. Por sí sola no permite estimar la frecuencia del fallo en otras instalaciones.

Aislé el comportamiento en una prueba local y compartí los resultados con el mantenedor. Confirmó una condición de carrera, un fallo que depende del orden en que se procesan dos operaciones. El mantenedor incorporó una [corrección y una prueba de regresión](https://github.com/fail2ban/fail2ban/commit/fa46f2c5e6c6577da097c2d9efdfe9c4f1b66ec0) para comprobar que el problema no reaparezca.

## Cómo validé una mejora del filtro web

En otra revisión encontré peticiones sospechosas que el filtro web existente no identificaba. Comparé el filtro original con una versión ampliada usando las mismas entradas guardadas, sin volver a enviar peticiones al servidor.

| Prueba | Resultado |
| --- | --- |
| Filtro original sobre 11 peticiones seleccionadas | 0 coincidencias |
| Filtro ampliado sobre las mismas 11 peticiones | 11 coincidencias |
| Filtro ampliado sobre 8 ejemplos legítimos | 0 coincidencias |
| Nuevas detecciones al ampliar la revisión histórica | 45 peticiones de 33 direcciones distintas |

Esas 45 coincidencias son retrospectivas. No equivalen a 45 bloqueos ejecutados. Tampoco basta una muestra de ocho controles para descartar falsos positivos en el futuro.

Guardé una copia del filtro anterior, validé la configuración y recargué únicamente la regla afectada. Los 14 bloqueos activos se conservaron. La siguiente comprobación es observar qué ocurre con tráfico nuevo.

[← Continuidad](02-continuidad.md) · [Siguiente · Evolución →](04-evolucion.md)
