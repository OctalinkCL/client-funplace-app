# Modelo para FunPlace

**Decisión (17 de diciembre de 2026): recursos con dos formas de arrendar, por turnos y por día.** Reemplaza los bloques del repo anterior y la propuesta de bloques con cupo y cruces. La versión anterior de este documento queda en el historial de git.

Es un MVP: partimos con lo mínimo que sirve a las casas y a SweetFood, y mejoramos con lo que aprendamos en el piloto (ver [para después](#para-después)).

## La idea

- **Un negocio** (su página y su slug) tiene uno o más **recursos**: lo que se arrienda. En una casa son los salones; en SweetFood, los carros. En pantalla se usa el nombre que corresponde a cada negocio.
- **Cada recurso tiene su propio calendario** y se reserva por separado.
- **El papá puede pedir uno o varios recursos** del mismo negocio en una sola solicitud.
- **Cada negocio arrienda de una de dos formas:**

| | Por turnos | Por día |
|---|---|---|
| Quién lo usa | Casas de cumpleaños | SweetFood (carros) y centros de eventos que arriendan la jornada |
| Qué configura el negocio | Horario semanal con turnos | Qué días de la semana trabaja |
| Qué elige el papá | Un turno libre ("10:00 a 13:00") | Un día libre |
| Hora del evento | La define el turno | La escribe el papá; es **solo información** |
| Eventos por recurso | 1 por turno | 1 por día |

## Arriendo por turnos

Una casa de cumpleaños no atiende una cita cada 45 minutos, como una consulta. Arrienda **turnos completos**.

Ejemplo: Casa Limón tiene los lunes de 10:00 a 13:00 y de 14:00 a 16:00. Un cumpleaños en la mañana arrienda el turno de 10:00 a 13:00 entero.

- **Un turno va de una hora de inicio a una hora de término**, por día de la semana.
- **Se arrienda completo.** El papá no elige la hora de inicio ni la duración.

### Horario semanal

```
Horario · Salón Principal
[on]  Lunes      10:00 – 13:00  ✕                  [+] [copiar]
                 14:00 – 16:00  ✕
[on]  Martes     10:00 – 13:00  ✕                  [+] [copiar]
                 14:00 – 16:00  ✕
[off] Domingo    No se arrienda                     [+] [copiar]
```

- **Un interruptor por día:** si está apagado, ese día no se arrienda.
- **Uno o más turnos por día**, cada uno con hora de inicio y de término.
- **Los turnos de un mismo día no se cruzan.** El panel no deja guardar 10:00–14:00 junto con 13:00–16:00.
- **El espacio entre turnos** (13:00 a 14:00 en el ejemplo) es el tiempo de limpieza. Lo decide la casa.
- **Botón copiar:** pasa los turnos de un día a otros días.
- **Copiar horario de otro recurso:** sirve porque los salones de una casa suelen tener el mismo horario.
- **Los turnos no llevan nombre.** Se muestran por su hora: "10:00 a 13:00".

### Turnos que pasan la medianoche

Hoy las casas trabajan solo de día, pero el modelo lo permite desde el inicio para sumar salones nocturnos:

- **Si la hora de término es menor que la de inicio** (22:00 a 02:00), el turno termina al día siguiente. El panel lo muestra como "22:00 a 02:00 (+1 día)".
- **El turno pertenece al día en que empieza:** el de 22:00 a 02:00 del sábado se configura y se ve en el sábado.
- **La reserva guarda inicio y término con su fecha,** así que ese turno choca con un turno del domingo que empiece antes de las 02:00.

## Arriendo por día

Ejemplo: SweetFood tiene un carro de hot dog y uno de algodones de azúcar. Hoy publica en Instagram los días libres del mes. Casi siempre hace 1 evento por día, y a veces cada carro va a un evento distinto. Lo normal es que pidan los dos carros, pero a veces piden uno solo.

- **Lo que se reserva es el día completo de un recurso.** El carro de hot dog el sábado 14.
- **El negocio marca qué días de la semana trabaja.** Por defecto, todos. Los días que no puede los cierra con [fechas anuladas](#fechas-anuladas).
- **El papá escribe la hora de su evento** (inicio y término). Es información para coordinar: no cambia la disponibilidad.
- **Máximo 1 evento por día por recurso.** Si a SweetFood le sale un segundo evento el mismo día con el mismo carro, lo coordina por WhatsApp y lo anota desde el panel como **excepción**.
- **El traslado y el montaje no los maneja la plataforma.** Como se reserva el día completo, no hace falta calcularlos: el negocio decide al confirmar.
- **Cada recurso puede mostrar su precio** (informativo), para que el papá lo vea al elegir.

La página reemplaza la publicación mensual de Instagram: los días libres salen solos de las reservas y las fechas anuladas.

## Fechas anuladas

Sirven para los días que no siguen el horario semanal, en las dos formas de arrendar:

- **Cerrar** una fecha o varias seguidas (vacaciones).
- **Cambiar los turnos** de una fecha (solo en arriendo por turnos). Ejemplo: el 24 de diciembre, solo de 10:00 a 13:00.
- **Aplicar a un recurso o a todo el negocio.**

Los festivos son días normales. Si el negocio no trabaja un festivo, lo anula como cualquier otra fecha.

## Bloquear un turno o un día

Sirve para cerrar un turno o un día puntual de un recurso sin tocar el horario. Ejemplo: la casa tiene un evento privado. Lo bloqueado cuenta como ocupado, igual que una reserva confirmada.

## Solicitud con varios recursos

- **El papá marca uno o varios recursos:** ☑ Hot dog ☑ Algodones. Si el negocio tiene un solo recurso, no ve esta elección.
- **Solo ve los turnos o días en que todos los recursos marcados están libres.**
- **Envía una sola solicitud,** y el negocio la confirma o la rechaza completa.
- **Cada recurso queda ocupado por separado.** Si piden los dos carros el sábado, ninguno se puede pedir ese día. Si piden solo el de hot dog, el de algodones sigue libre.
- **Se guarda todo o nada.** Si en el mismo instante otro papá tomó uno de los recursos, la solicitud completa se rechaza con "este horario se acaba de ocupar".
- **También sirve para arrendar dos salones juntos** en una casa.

## Qué ve el papá

Para cada recurso y cada fecha:

1. **Lo que se arrienda ese día:**
   - En arriendo por turnos: los turnos de la fecha anulada, si la hay, o si no los del horario semanal.
   - En arriendo por día: el día, si el negocio trabaja ese día de la semana y no lo anuló.
2. **Se quita lo que ya empezó:** los turnos de hoy que ya partieron. En arriendo por día no se muestra el día de hoy, porque se organiza con tiempo.
3. **Se quita lo ocupado:** lo que se cruza con una reserva confirmada, con una pendiente vigente o con un bloqueo.

En el calendario del mes, un día aparece disponible si tiene algo libre para los recursos marcados.

**Pendiente vigente:** una solicitud sin confirmar, creada hace menos de 48 horas y que todavía no empieza. Ver [solicitudes pendientes](03-solicitudes-pendientes.md).

No hay anticipación mínima ni máxima: si mañana está libre, se puede pedir.

## La reserva

- **Guarda** los recursos, la fecha y el horario reservado: una copia del turno o el día completo. En arriendo por día también guarda la hora del evento que escribió el papá.
- **Cambiar el horario no mueve las reservas.** Si la casa cambia 14:00–16:00 por 14:00–17:00, la reserva de 14:00 a 16:00 sigue ocupando el salón, y el turno nuevo aparece ocupado porque se cruza con ella.
- **Si una reserva queda fuera del horario nuevo**, se mantiene y el panel avisa.
- **Estados:** pendiente, confirmada, rechazada, cancelada y vencida.
- **Vencida:** una pendiente que cumplió 48 horas, o que llegó a su inicio, sin confirmarse. Deja de ocupar el recurso. El negocio todavía la puede confirmar si sigue libre.
- **Las reservas anotadas por el negocio** (las que tomó por WhatsApp o Instagram) se guardan como confirmadas.

## Lo que la plataforma no maneja

| Tema | Cómo se resuelve |
|---|---|
| Llegar antes o irse después | Lo acuerdan el negocio y el papá |
| Limpieza entre eventos | La casa deja espacio entre turnos |
| Traslado y montaje | El negocio decide al confirmar |
| Anticipación mínima o máxima | No hay |
| Feriados | Son días normales; el negocio anula los que no trabaja |
| Duración del evento | La define el turno, o el papá la informa en arriendo por día |
| Paquetes, extras y precios | Van en el texto de la página y en el precio de cada recurso; el sistema no calcula totales |

## Pantallas

### Panel

- **Recursos:** crear, nombrar y ordenar salones o carros, con su precio informativo.
- **Horario de cada recurso:**
  - Por turnos: días con interruptor, turnos y botones para agregar y copiar.
  - Por día: días de la semana con interruptor.
  - En los dos casos, las fechas anuladas abajo.
- **Calendario:**
  - Mes con colores por estado.
  - Al tocar un día se ven los recursos con sus turnos (o el día) y su estado: libre, pendiente, vencida, confirmada o bloqueado.
  - Acciones: bloquear, desbloquear, confirmar, rechazar, cancelar y anotar una reserva.
- **Bandeja de solicitudes:** como la actual, más el botón de WhatsApp.

### Página pública

Recursos (si hay más de uno) → mes → turno o día libre → formulario.

## Para después

Mejoras que se suman si el piloto las pide:

- **Más de 1 evento por día** en un mismo recurso (cupo por día).
- **Recursos iguales con cantidad:** por ejemplo, 2 carros de hot dog idénticos, donde el papá elige cuántos quiere.
- **Aviso de disponibilidad parcial:** "ese día solo está libre el carro de hot dog".
- **Forma de arrendar por recurso:** una casa que arriende sus salones por turno y su quincho por día.
- **Día completo en una casa:** arrendar dos turnos seguidos del mismo salón.
- **Turnos alternativos:** 3 o 4 horas en el mismo horario, como Casa A.

## Descartado

| Opción | Por qué |
|---|---|
| Horas de inicio calculadas (horario + duración + cada cuánto parte un evento, como Cal.com) | Sirve para consultas, no para salones. Además deja huecos que nadie puede arrendar |
| Hora libre con tiempo de traslado para servicios | SweetFood trabaja por días, y el traslado lo decide ella al confirmar |
| Unidades iguales asignadas solas | Los carros de SweetFood son distintos y tienen precios distintos: son recursos que el papá elige |
| Bloques con nombre que se asignan a los días (repo anterior) | Son dos pasos para lo mismo, y al editar los bloques se rompían las reservas |
| Turnos que se cruzan el mismo día | Las casas no trabajan así: cada una elige qué turnos vende |
| Minutos antes y después, anticipación, tabla de feriados, festivos como domingo | No los maneja la plataforma |

## Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-10-31 | Versión inicial: bloques fijos con cupo, cruces, inicio + duración, minutos antes y después, paquetes |
| 2026-12-17 | Se reemplaza por **turnos por salón**: el turno se arrienda completo, horario por salón, fechas anuladas, sin anticipación ni feriados |
| 2026-12-17 | **Recursos con arriendo por turnos o por día**, solicitud con varios recursos, caso SweetFood y turnos que pasan la medianoche (decidido). Lista de mejoras para después del piloto |
