![APG-Lab · Sistemas, seguridad y automatización](assets/apg-lab.svg)

# APG-Lab · Arquitectura y evolución del laboratorio

Monté APG-Lab en casa para poner en práctica lo que aprendía en Administración de Sistemas Informáticos en Red (ASIR). Empecé con un servidor Debian y un objetivo concreto, alojar [mi web](https://apglab.es/) y gestionar el correo de mi propio dominio. El laboratorio acabó convirtiéndose en mi proyecto de fin de ciclo.

Al abrir la web y el correo a Internet, quise saber qué ocurría cuando alguien intentaba acceder sin permiso. Para seguir cada intento desde la primera petición hasta el bloqueo, desarrollé una herramienta en Python que reúne la actividad de los servicios, las alertas y los bloqueos en un informe diario.

Uno de esos informes me llevó a investigar por qué un bloqueo había durado **una hora en lugar de las 24 previstas**. Fail2Ban, la herramienta que uso para bloquear accesos sospechosos, había registrado la reincidencia sin aplicar la penalización completa. Reproduje el fallo en una prueba aislada y compartí los resultados con el mantenedor de Fail2Ban, que confirmó la causa e incorporó una [corrección al proyecto](https://github.com/fail2ban/fail2ban/commit/fa46f2c5e6c6577da097c2d9efdfe9c4f1b66ec0).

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
