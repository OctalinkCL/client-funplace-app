# Cuidados técnicos

Cómo se construye el [modelo de recursos con arriendo por turnos o por día](02-modelo-para-funplace.md) para que la disponibilidad sea exacta. Completa los cuidados del [stack técnico](../01-decisiones-base/03-stack-tecnico.md#cuidados-técnicos-desde-el-día-uno).

## Un solo motor para las dos formas de arrendar

**Por dentro, un día es un turno de 00:00 a 00:00 del día siguiente.** Así, el arriendo por turnos y el arriendo por día usan las mismas tablas, el mismo cálculo y la misma protección contra reservas dobles. La diferencia queda solo en las pantallas:

- En arriendo por día, el panel no muestra horas.
- En arriendo por día, el formulario pide la hora del evento, que se guarda solo como información.

## Una sola fuente de verdad

La disponibilidad **se calcula, no se guarda**. Solo se guardan el horario, las fechas anuladas y las reservas.

El cálculo vive en **una función de Postgres**. La usan:

- el calendario público (mes y día),
- el calendario del panel, y
- la función que crea solicitudes.

Así, lo que ve el papá y lo que revisa la base de datos al guardar nunca se contradicen. El navegador no calcula disponibilidad, solo la muestra.

## Reservas dobles

Una **solicitud** tiene una o más **ocupaciones**: una por recurso pedido, todas con el mismo horario.

**La base de datos impide que dos ocupaciones del mismo recurso se crucen**, con una restricción de exclusión de Postgres (`EXCLUDE USING gist`) sobre el horario `[inicio, término)` de cada ocupación.

- **Aplica a las ocupaciones que ocupan el recurso:** pendientes, confirmadas y bloqueos.
- **No aplica a las rechazadas, canceladas ni vencidas,** ni a las anotadas como **excepción** (el segundo evento del día de SweetFood).
- **Cada ocupación lleva una copia del estado de su solicitud**, porque la restricción solo puede mirar su propia fila. Las funciones mantienen esa copia al día.
- **Los bloqueos son solicitudes de tipo `bloqueo`**, sin datos del papá. Así la misma restricción los cubre.
- **Una solicitud con varios recursos se guarda en un solo paso.** Si una ocupación choca, no se guarda ninguna.
- **Funciona aunque lleguen dos solicitudes al mismo tiempo:** Postgres rechaza la segunda y la pantalla muestra "este horario se acaba de ocupar".
- **El rango es medio abierto,** así que de 10:00 a 13:00 y de 13:00 a 16:00 no chocan.

### Pendientes vencidas

La restricción no puede mirar la hora actual, así que una pendiente vieja seguiría ocupando el recurso. Lo resuelve la función que crea solicitudes:

1. Revisa que cada recurso pedido se arriende en ese horario (horario semanal o fecha anulada) y que no haya empezado.
2. Marca como `vencida` las pendientes de esos recursos que se cruzan con lo pedido y que ya cumplieron 48 horas o llegaron a su inicio.
3. Revisa el límite de 2 pendientes por teléfono en el negocio.
4. Guarda la solicitud como `pendiente`, con una ocupación por recurso.

Todo en un solo paso. No hacen falta tareas programadas. El paso 2 también se hace al bloquear y al anotar una reserva desde el panel. El panel muestra como vencida cualquier pendiente que cumpla la condición, aunque todavía no se haya marcado.

**Confirmar una vencida** pasa por otra función: la vuelve a `confirmada` solo si la restricción lo permite, es decir, si nadie ocupó el recurso entretanto.

## Zona horaria

- **Los turnos del horario se guardan en hora local:** día de la semana, inicio y término como `time`. Si el término es menor o igual que el inicio, el turno termina al día siguiente (00:00 a 00:00 es un día completo).
- **Las ocupaciones guardan inicio y término como `timestamp` local** (fecha y hora, sin zona), porque pueden terminar al día siguiente.
- **La zona del negocio queda explícita:** `America/Santiago`. Solo se convierte a instante cuando hay que comparar con "ahora": si ya empezó, o si pasaron las 48 horas.
- **No se guardan los turnos en UTC.** "10:00 en Chile" es otra hora UTC en verano y en invierno.
- **Cambio de hora:** pasa a la medianoche de un sábado. Un turno nocturno esa noche dura una hora más o menos de lo que muestra. Se acepta como caso borde.

## Consultas del calendario público

| Consulta | Para qué | Devuelve |
|---|---|---|
| **Mes** | Pintar el calendario | Por cada día del mes, si tiene algo libre para los recursos marcados |
| **Día** | Al tocar una fecha | Los turnos (o el día) libres para todos los recursos marcados |

Ambas salen de la misma función. **El público nunca lee las solicitudes:** solo recibe lo que está libre, sin nombres, teléfonos ni correos de los papás.

## Datos que se necesitan

| Tabla | Campos clave |
|---|---|
| Negocios | Slug, tipo (`lugar` o `servicio`), forma de arrendar (`turnos` o `dia`), zona horaria |
| Recursos | Negocio, nombre, precio informativo, capacidad de personas (opcional), orden, activo |
| Turnos semanales | Recurso, día de la semana (0 = domingo), inicio, término. En arriendo por día: 00:00 a 00:00 |
| Fechas anuladas | Negocio, recurso (vacío = todo el negocio), desde, hasta, cerrada o con turnos propios |
| Turnos de fecha anulada | Fecha anulada, inicio, término |
| Solicitudes | Negocio, tipo (`solicitud`, `manual`, `bloqueo`), estado, datos del papá, hora del evento (arriendo por día), comuna, niños, adultos, comentario, número de solicitud, fecha de creación |
| Ocupaciones | Solicitud, recurso, inicio, término, estado (copia), excepción |

**Estados de una solicitud:** `pendiente`, `confirmada`, `rechazada`, `cancelada` y `vencida`.

## Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-10-31 | Versión inicial: bloquear la fila del espacio y contar cupos |
| 2026-12-17 | Turnos por salón: restricción de exclusión por salón, bloqueos en la tabla de reservas y vencidas marcadas al crear una solicitud |
| 2026-12-17 | Recursos y arriendo por día (un día = turno de 00:00 a 00:00), solicitudes con varias ocupaciones y excepciones fuera de la restricción |
