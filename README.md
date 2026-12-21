# Desafío · Programador Junior · Optimus Equipment

Gracias por postular al puesto de **Programador Junior**.

Este desafío es pequeño a propósito. No buscamos un sistema grande ni muchas funciones: queremos ver cómo trabaja con los fundamentos (base de datos, API, validación, Git y documentación).

**Plazo: desde el lunes 21 de diciembre de 2026 a las 6:00 p. m. hasta el miércoles 23 de diciembre de 2026 a las 2:00 p. m. (hora de Lima).** Lo que se suba después de esa hora no se considera.

## Contexto

Hoy las áreas de la empresa (Almacén, Planta, Mantenimiento y Seguridad) piden materiales por WhatsApp y correo. Las solicitudes se pierden y nadie sabe cuáles se aprobaron. Se necesita un sistema mínimo donde un área registre su pedido y Logística lo apruebe o rechace.

## Lo que se pide

| Ticket | Qué se pide | Cuándo está listo |
|---|---|---|
| **DES-1** | Registrar una solicitud: área (elegida de una lista), solicitante, producto, cantidad y fecha requerida. | La solicitud se guarda como `pendiente`. Si la cantidad es cero o negativa, la fecha ya pasó o falta un dato, se rechaza con un mensaje claro. |
| **DES-2** | Listar las solicitudes, con filtro por estado, y ver el detalle de una. | Cada solicitud muestra un código legible (por ejemplo `SOL-0001`), su área, fecha y estado. |
| **DES-3** | Aprobar o rechazar una solicitud. | Solo se aprueba o rechaza una solicitud `pendiente`; el rechazo exige un motivo. Si se intenta sobre una ya resuelta, responde con un error y no la cambia. |

Las tres funciones se exponen como una **API REST en JSON** y se usan desde **una pantalla sencilla** (Blade, o HTML con CSS y JavaScript). No se evalúa el diseño visual ni se pide inicio de sesión: quien aprueba puede enviarse como un dato más.

### Condiciones técnicas

- **Framework:** Laravel, que es el que usamos. Si prefiere otro framework o una variante, puede usarlo justificando la elección en el README.
- **Base de datos:** PostgreSQL. Las tablas se crean con **migraciones** y las cuatro áreas con un **seeder**.
- **Docker:** `docker compose up` debe levantar la aplicación y la base de datos. Si hace falta un paso previo, indíquelo en el README.
- **README:** cómo levantar el proyecto, qué endpoints tiene y las decisiones que tomó.
- **Proceso:** en `docs/proceso.md`, describa en pasos o con un diagrama simple cómo queda el flujo, desde que el área pide hasta que Logística aprueba o rechaza.

Si no llega a terminar todo, entregue lo que funcione y anote en el README qué faltó y cómo lo haría.

## Uso de herramientas de IA

Puede usar herramientas de IA. Solo indique en [`USO-DE-IA.md`](USO-DE-IA.md) cuáles usó y para qué.

## Entrega

1. Pulse **Use this template → Create a new repository** (no haga fork) y cree el repositorio en su cuenta de GitHub como **privado**, con el nombre `desafio-optimus-<nombre-apellido>`.
2. En **Settings → Collaborators**, invite al usuario **`devCcori`**.
3. Antes del plazo, responda el correo con el enlace del repositorio.
4. Coordinaremos una entrevista: levantará el proyecto, nos explicará su código y hará un cambio pequeño en vivo.

Ante cualquier duda sobre el enunciado, decida un supuesto razonable y anótelo en el README.

¡Suerte!
