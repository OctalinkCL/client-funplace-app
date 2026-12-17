# Alcance del MVP

Primera versión: **solo link de reservas + panel**. Sin buscador público y sin pagos.

Se construye sobre el [repo anterior](../03-repo-anterior/README.md), siguiendo el [plan de acción](../04-plan-de-accion/README.md).

## Qué entra

### `funplace.cl` · landing

Página simple que explica el producto **a los negocios** (no a los papás), para que se sumen. Incluye un contacto o formulario para pedir acceso.

### `funplace.cl/lugares/slug` y `funplace.cl/servicios/slug` · página pública del negocio

- Fotos, descripción y ubicación (o comunas donde atiende, si es un servicio)
- Capacidad máxima (casas) y precio "desde" informativo, opcional. Los paquetes se describen en el texto de la página
- Calendario con disponibilidad real
- Formulario de solicitud: uno o varios recursos (salones o carros, si hay más de uno), fecha, turno o día, hora del evento (solo en arriendo por día), nombre, teléfono, correo (opcional), niños, adultos (opcional), comuna del evento (solo servicios) y comentario. Es **solo información** para cotizar. Detalle en el [plan de acción](../04-plan-de-accion/README.md#formulario-del-papá)
- Vista previa correcta al compartir en WhatsApp e Instagram (foto, nombre, descripción)

### `funplace.cl/admin` · panel del negocio

Por ahora vive en la misma app. `panel.funplace.cl` queda para más adelante.

- Login (solo por invitación)
- Perfil del negocio: nombre, slug, fotos, descripción, dirección o comunas que cubre, WhatsApp, capacidad máxima
- **Recursos:** lo que se arrienda (salones o carros), cada uno con su calendario y su precio informativo
- **Forma de arrendar, por negocio** (ver [modelo](../02-disponibilidad/02-modelo-para-funplace.md)):
  - **Por turnos:** horario semanal con turnos que se arriendan completos, ej. lunes de 10:00 a 13:00 y de 14:00 a 16:00
  - **Por día:** qué días de la semana trabaja; 1 evento por día por recurso
- **Fechas anuladas:** cerrar días (vacaciones) o cambiar sus turnos
- Bloquear un turno o un día puntual
- **Anotar reservas tomadas por fuera** (WhatsApp, Instagram): cuentan como confirmadas
- Indicar si la casa **acepta proveedores externos**
- **Bandeja de solicitudes:** ver, confirmar o rechazar
  - Botón para abrir WhatsApp con el mensaje listo para el papá (link `wa.me`)

### Avisos por correo

- Al papá (si dejó correo): solicitud recibida, confirmada o rechazada
- Al negocio: nueva solicitud

## Qué no entra (todavía)

| Funcionalidad | Cuándo |
|---|---|
| Buscador público para papás | Con unas 15 a 20 casas activas |
| Paquetes, extras y opciones a elegir dentro del sistema | Después del piloto, si las casas lo piden |
| Más de 1 evento por día, recursos iguales con cantidad y otras mejoras de disponibilidad | Si el piloto las pide ([lista](../02-disponibilidad/02-modelo-para-funplace.md#para-después)) |
| Panel en `panel.funplace.cl` y monorepo | Cuando la app pública necesite quedar más liviana |
| Pagos y abonos en línea | Etapa 3 |
| Reseñas | Junto con el buscador |
| Cobro de planes dentro del sistema | Después del piloto (mientras tanto, se cobra a mano) |
| Recordatorios automáticos por WhatsApp (API de Meta) | Plan Pro, después del piloto |
| Reportes | Plan Pro, después del piloto |
| Varios usuarios por negocio | Plan Pro, después del piloto |
| Proveedores destacados o publicidad | Con el buscador |

## Orden de construcción

Ver el [plan de acción](../04-plan-de-accion/README.md): limpieza, arreglos de lo que hay y cambios nuevos. Después:

1. Piloto con 2 casas
2. Servicios: piloto con SweetFood (carros de hot dog y de algodones, arriendo por día)

## Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-10-31 | Versión inicial |
| 2026-10-31 | Se parte desde el repo anterior. Sin paquetes ni extras en el sistema; formulario solo informativo; reservas manuales; panel en `/admin` |
| 2026-12-17 | Bloques reemplazados por turnos por salón, con fechas anuladas y bloqueo de turnos |
| 2026-12-17 | Recursos con arriendo por turnos o por día, y solicitud con varios recursos (caso SweetFood) |
