![APG-Lab · Sistemas, seguridad y automatización](assets/apg-lab.svg)

# APG-Lab · Arquitectura y evolución del laboratorio

Monté APG-Lab en casa para poner en práctica lo que aprendía en Administración de Sistemas Informáticos en Red (ASIR). Empecé con un servidor Debian y un objetivo concreto, alojar [mi web](https://apglab.es/) y gestionar el correo de mi propio dominio. El laboratorio acabó convirtiéndose en mi proyecto de fin de ciclo.

Una de las primeras lecciones fue que **un servidor puede estar encendido y la web seguir inaccesible**. Después de un corte de luz, el servidor seguía funcionando gracias a la batería de respaldo. El router, en cambio, se había reiniciado y la dirección de Internet había cambiado. Hasta que se actualizaron los registros del dominio, la web seguía apuntando a la dirección anterior.

Aquí documento cómo se relacionan los servicios, qué decisiones tomé y cómo compruebo si una mejora funciona.

## Cómo encaja cada pieza

```mermaid
flowchart TD
    C["Visitantes y clientes de correo"] -. Consultan el dominio .-> D["DNS en Cloudflare"]
    C --> R["Router de acceso"]
    R --> M["MikroTik · separación de redes"]
    M --> S["Servidor Debian"]
    S --> W["Web · Apache"]
    S --> E["Correo · Postfix y Dovecot"]
    S -. Actualiza la dirección .-> D
    W --> L["Registros de actividad"]
    E --> L
    L --> F["Fail2Ban · respuesta automática"]
    L --> A["Auditoría diaria · Python"]
    F -. Registra los bloqueos .-> A
```

El esquema muestra relaciones lógicas. Las líneas discontinuas representan consultas, actualizaciones y datos de seguimiento. Cloudflare gestiona los nombres del dominio. La web y el correo se alojan en el laboratorio.

## Recorrido por el proyecto

| Pregunta | Documentación |
| --- | --- |
| ¿Qué ocurre al visitar la web o enviar un correo? | [01 · Arquitectura y servicios](docs/01-arquitectura.md) |
| ¿Cómo se recupera el acceso cuando cambia la dirección? | [02 · Una incidencia de conectividad](docs/02-continuidad.md) |
| ¿Cómo compruebo que los bloqueos funcionan? | [03 · Seguridad y auditoría](docs/03-auditoria.md) |
| ¿Qué cambió en cada etapa y qué queda pendiente? | [04 · Evolución del laboratorio](docs/04-evolucion.md) |

## El siguiente proyecto

Al principio revisaba los registros de cada servicio por separado. Para saber qué había ocurrido durante la noche necesitaba relacionar las peticiones recibidas, las alertas y los bloqueos. De ahí nació **APG-Security-Audit**, la herramienta en Python que prepara mi informe diario. Su código y sus pruebas tendrán un repositorio propio.

Esta documentación describe el diseño a diciembre de 2026. He omitido las direcciones internas, las credenciales y los registros originales.

[Alberto · @Albus84](https://github.com/Albus84) · [apglab.es](https://apglab.es/)
