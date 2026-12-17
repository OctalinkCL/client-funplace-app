# 04 · Plan de acción

Cómo pasamos del [repo anterior](../03-repo-anterior/README.md) a lo que necesita el piloto. Tres fases en orden: **limpiar**, **arreglar lo que hay** y **agregar lo nuevo**. Lo estético queda para después del piloto.

**Estado:** propuesta (31 de octubre de 2026).

## Definiciones que guían el plan

- **Simple y de bajo costo.** Es un agendamiento con disponibilidad, no un sistema de cotización.
- **Recursos con arriendo por turnos o por día:** cada recurso (salón o carro) tiene su calendario. Las casas arriendan turnos completos (ej. lunes de 10:00 a 13:00); SweetFood arrienda días. El papá puede pedir uno o varios recursos. Ver [modelo](../02-disponibilidad/02-modelo-para-funplace.md).
- **Es un MVP:** partimos con lo mínimo y mejoramos con lo que pida el piloto.
- **Una sola app** con `/admin` para el panel. El monorepo y `panel.funplace.cl` quedan para más adelante.
- **Flujo:** la solicitud aparta el turno 48 horas, la casa confirma cuando recibe el abono, y si no confirma se libera sola, sin correos ni tareas programadas. Detalle en el [repo anterior](../03-repo-anterior/README.md#flujo-acordado-revisión-del-31-de-octubre).
- **Lo que ingresa el papá es solo información** para que el negocio cotice. No calcula precios ni cambia la disponibilidad. Ver [formulario del papá](#formulario-del-papá).

## Infraestructura

**Decisión (8 de noviembre de 2026): nos quedamos en Supabase.**

- **La base de datos anterior se perdió.** Lo más probable es que el proyecto gratis se haya pausado por inactividad y después ya no se pudiera restaurar. El problema de fondo fue que el esquema no estaba en el repo. Desde ahora, **todo cambio a la base de datos va como migración** en `supabase/migrations/`.
- **Desarrollo:** proyecto gratis. Si se pausa o se pierde, se crea otro y se aplican las migraciones.
- **Piloto con datos reales:** pasar a Supabase Pro (US$25 al mes), que no se pausa y tiene respaldos diarios. Alternativa a $0: seguir gratis con un respaldo nocturno propio desde GitHub.
- **Descartado: otra plataforma** (Firebase, Appwrite, PocketBase, Neon). Habría que reescribir el login, las fotos y la seguridad.
- **Descartado: máquina virtual propia.** Ahorra unos US$20 al mes, pero tendríamos que hacer nosotros los respaldos, las actualizaciones, el monitoreo y la recuperación ante caídas. No vale la pena para un equipo chico.

## Fase 1 · Limpieza

Ordenar la base sin cambiar cómo funciona.

| # | Tarea | Detalle |
|---|---|---|
| 1.1 | **Reconstruir el esquema como migraciones** | La base de datos anterior se perdió. Se reconstruye desde el código en `supabase/migrations/`, con los arreglos de la fase 2 incluidos desde el principio. Proyecto nuevo y gratis en Supabase (región São Paulo) para desarrollo. Generar los tipos de TypeScript desde la base. Ver [infraestructura](#infraestructura) |
| 1.2 | **Marcar el punto de partida** | Tag `v0-marketplace` en `main` antes de borrar nada, para recuperar el código de la etapa 2 cuando llegue |
| 1.3 | **Quitar lo que no es de esta etapa** | Home tipo buscador, listado `/espacios` con filtros, destacados (`is_featured`) y sección de planes del home. Queda en el historial de git |
| 1.4 | **Ordenar la documentación** | `CLAUDE.md` corto que apunte a `docs/`. Borrar `PENDIENTES.md` (todo resuelto) y `RESERVAS_VISTA.md` (ya implementado) |
| 1.5 | **Rama de trabajo** | Trabajar en `develop` y pasar a `main` por pull request, como antes |

## Fase 2 · Arreglar lo que hay

Bugs y seguridad del código actual. **Todo es obligatorio para el piloto.**

| # | Tarea | Por qué |
|---|---|---|
| 2.1 | **Reemplazar los bloques por recursos con arriendo por turnos o por día** | Hoy guardar los bloques borra el horario completo y lo crea de nuevo con identificadores nuevos: las reservas futuras dejan de ocupar su bloque y se pierden los bloqueos. Se reemplaza el modelo completo: negocio con recursos, forma de arrendar, horario semanal por recurso, fechas anuladas, solicitudes con una ocupación por recurso y bloqueos como solicitudes. Las ocupaciones guardan inicio y término y ya no dependen del horario. Se quitan `weekly_schedules`, `time_blocks`, `day_schedule_configs`, `day_block_assignments`, `blocked_slots` y sus pantallas. Ver [modelo](../02-disponibilidad/02-modelo-para-funplace.md) y [cuidados técnicos](../02-disponibilidad/04-cuidados-tecnicos.md) |
| 2.2 | **Crear solicitudes con una función de Postgres** | Hoy el navegador inserta directo y la base de datos no valida casi nada. La función revisa que cada recurso pedido se arriende en ese turno o día y que no haya empezado, marca como vencidas las pendientes viejas que se cruzan, limita a 2 pendientes por teléfono y guarda siempre como pendiente, todo o nada. Una restricción de exclusión impide que dos ocupaciones del mismo recurso se crucen. Se quita el insert público directo |
| 2.3 | **Cambiar de estado con una función de Postgres** | Confirmar, cancelar y reactivar revisan conflictos desde el navegador, en pasos separados. Pasan a la base de datos en un solo paso |
| 2.4 | **Disponibilidad pública sin datos de los papás** | La página pública lee la tabla de reservas. Una función devuelve solo los turnos o días libres por recurso y se quita cualquier lectura pública de reservas |
| 2.5 | **Correos desde el servidor** | `VITE_INTERNAL_SECRET` queda a la vista en el navegador. Los correos se disparan desde la base de datos (webhook o trigger) y se quita esa variable |
| 2.6 | **Revisar todas las reglas RLS** | Con el esquema ya exportado (1.1), confirmar que cada negocio solo ve lo suyo y que lo público solo muestra lo publicado |
| 2.7 | **"Vencida" = 48 horas sin confirmar** | Hoy "vencida" significa que la fecha ya pasó. Ajustar el panel al nuevo significado |

**Prueba antes de cerrar la fase:**
- [ ] Dos pestañas piden el mismo turno casi al mismo tiempo: la segunda recibe "ya no está disponible".
- [ ] La casa cambia el horario teniendo una reserva futura: la reserva sigue ocupando su horario y el turno nuevo que se cruza aparece ocupado.
- [ ] Una pendiente de más de 48 horas: el turno aparece libre y otro papá lo puede pedir.
- [ ] Un turno de hoy que ya empezó no aparece en la página pública.
- [ ] Una reserva en el Salón 1 no ocupa el Salón 2.
- [ ] SweetFood: un papá pide los dos carros el sábado; otro papá ve el sábado ocupado para cualquiera de los dos.
- [ ] SweetFood: un papá pide solo el carro de hot dog; otro papá puede pedir el de algodones ese mismo día.
- [ ] Dos papás piden casi al mismo tiempo "los dos carros" y "solo el de hot dog": uno de los dos recibe "ya no está disponible" y no queda nada a medias.
- [ ] Un tercer pendiente con el mismo teléfono en el mismo negocio: se rechaza.
- [ ] Desde la consola del navegador no se puede crear una reserva confirmada ni leer datos de papás.

## Fase 3 · Agregar lo nuevo

Lo que pide lo decidido y no existe en el repo.

### Obligatorio para el piloto

| # | Tarea | Detalle |
|---|---|---|
| 3.1 | **Links por tipo** | `/lugares/slug` y `/servicios/slug`. Si alguien entra con el prefijo equivocado, se redirige al correcto. `?fecha=2026-11-14` abre el calendario en ese día. Ver [slugs y links](../01-decisiones-base/04-slugs-y-links.md) |
| 3.2 | **Slugs limpios y editables** | Hoy se generan con un código al final (`casa-limon-lq2x3k`) y no se pueden editar. Generarlos sin código; si está ocupado, sugerir con la comuna. El negocio lo puede editar y el anterior sigue redirigiendo (tabla `slugs_anteriores`) |
| 3.3 | **Formulario del papá** | Ver [formulario del papá](#formulario-del-papá) |
| 3.4 | **Botón de WhatsApp en la bandeja** | Abre la conversación con el papá (`wa.me`) con un mensaje listo: negocio, recursos, fecha, turno (o hora del evento) e invitados |
| 3.5 | **Vista previa en WhatsApp e Instagram** | Función de Vercel para `/lugares/*` y `/servicios/*` que devuelve el `index.html` con título, descripción y foto en las etiquetas Open Graph. Ver [stack técnico](../01-decisiones-base/03-stack-tecnico.md#vista-previa-en-whatsapp-e-instagram-sin-nuxt) |
| 3.6 | **Captcha** | Cloudflare Turnstile en el formulario, validado en el servidor. Se mantiene el honeypot que ya existe |
| 3.7 | **Landing simple para negocios** | Reemplaza el home tipo buscador: qué es FunPlace y un contacto para pedir acceso |

### Recomendado si alcanza el tiempo

| # | Tarea | Detalle |
|---|---|---|
| 3.8 | **Copiar horario de otro recurso** | Los salones de una casa suelen tener el mismo horario |
| 3.9 | **Turnos que pasan la medianoche en pantalla** | Los datos lo soportan desde la tarea 2.1; falta mostrarlo como "(+1 día)" en el panel. Ver [modelo](../02-disponibilidad/02-modelo-para-funplace.md#turnos-que-pasan-la-medianoche) |
| 3.10 | **Título de la pestaña** | El nombre del lugar o servicio en vez de "Funplace" |
| 3.11 | **Calendario en una sola consulta** | El mes y el día salen de la misma función de Postgres de la tarea 2.4 |

## Después del piloto · Estética

- Marca y textos: "FunPlace" (hoy dice "Funplace"), "casa de cumpleaños" en los títulos.
- Esqueletos de carga en vez de "Cargando...", mejores mensajes vacíos.
- Panel cómodo en el celular.
- Dividir `AdminCalendarView.vue` (928 líneas) cuando haya que tocarlo.

### Estilos fuera de shadcn-vue y Tailwind

Revisión del 31 de octubre de 2026. Casi todo usa shadcn-vue y Tailwind. `src/style.css` es el tema estándar de shadcn-vue (color base `neutral`) más las fuentes. No hay archivos CSS ni SCSS aparte.

| Qué | Dónde | Qué hacer | Cuándo |
|---|---|---|---|
| Ventanas hechas a mano (`Teleport` + CSS propio para la animación) | `SpaceCreateModal.vue`, `ServiceCreateModal.vue` | Instalar `Dialog` de shadcn-vue y reemplazarlas: suma foco atrapado, cierre con Esc y accesibilidad | Junto con la limpieza (1.3) |
| Colores de estado escritos a mano (verde, naranja, ámbar, rojo) | `AdminCalendarView.vue` (23 usos), `BookingCard.vue`, `AdminBookingsView.vue`, `AvailabilityCalendar.vue` | Un solo mapa de colores por estado (pendiente, confirmada, vencida, bloqueada) o tokens `--success` y `--warning` en `style.css` | Con la tarea 2.7 (vencida = 48 horas) |
| Campos de hora con `<input>` y las clases del `Input` copiadas | `BlocksManager.vue`, `TimeBlockForm.vue` | Se borran con la tarea 2.1. La pantalla nueva de horario usa `Input` de shadcn-vue | Con la tarea 2.1 (turnos por salón) |
| `<textarea>` sueltos | `BookingFormView.vue`, `AdminCalendarView.vue` | Usar `Textarea` de shadcn-vue (ya está instalado) | Con la tarea 3.3 (formulario) |
| Botones sueltos con flechas de texto ("→") | Calendarios, `MonthNavigator.vue` | `Button` con `variant="ghost"` e íconos de Lucide | Estética |
| Calendarios hechos a mano | `AvailabilityCalendar.vue`, `AdminCalendarView.vue` | Evaluar el `Calendar` de shadcn-vue. Opcional: los actuales funcionan | Estética |
| Colores de marca fuera del tema (violeta, lima, negro) y utilidad propia `.container-wrap` | Home, planes, header público | Se van casi todos al quitar el home (1.3). La marca de FunPlace se define después en el tema | Limpieza y estética |
| Tamaños fijos (`text-[9px]`, `text-[10px]`, `w-[220px]`) | `AdminCalendarView.vue`, `BookingStats.vue` | Pasar a la escala de Tailwind | Estética |
| Color fijo `#ef4444` del marcador del mapa | `LocationMapPicker.vue` | Aceptable: MapLibre necesita un color en texto | No hace falta |

Los estilos en línea que quedan son dinámicos (altura de barras, tamaño del avatar, logo) y están bien.

## Formulario del papá

Lo que ingresa el papá **es solo información** para que el negocio cotice. No calcula precios ni cambia la disponibilidad.

| Campo | Casas | Servicios |
|---|---|---|
| Recursos, fecha y turno o día (desde el calendario) | Obligatorio | Obligatorio |
| Hora del evento (inicio y término) | No: la define el turno | Obligatoria en arriendo por día (solo información) |
| Nombre | Obligatorio | Obligatorio |
| Teléfono | Obligatorio | Obligatorio |
| Correo | Opcional (si está, recibe los avisos) | Opcional |
| Niños | Obligatorio | Obligatorio |
| Adultos | Opcional | Opcional |
| Comuna del evento | No | Obligatorio (el traslado cambia la cotización) |
| Comentario | Opcional (temática, qué le interesa, dudas) | Opcional |

- **Niños y adultos por separado:** las casas ponen su capacidad en personas, la animación cotiza por niños y la comida por el total.
- **Capacidad máxima:** la casa la indica en su perfil (campo `capacity`, ya existe). Si niños + adultos la superan, se muestra un aviso ("esta casa recibe hasta 50 personas"), pero se deja enviar. La casa decide.
- **Servicios:** no tienen capacidad. Los invitados solo sirven para cotizar (no es lo mismo completos para 10 que para 50).
- **Precios:** la casa puede mostrar un "desde $X" informativo (campo `price_from`, ya existe) y describir sus paquetes en el texto de su página. El sistema no calcula nada.
- **No hay** paquetes, extras ni grupos de opciones en el sistema para el piloto.

## Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-10-31 | Versión inicial |
| 2026-10-31 | Revisión de estilos fuera de shadcn-vue y Tailwind |
| 2026-11-08 | Se perdió la base de datos: la tarea 1.1 pasa a reconstruir el esquema. Decisión de infraestructura: seguir en Supabase |
| 2026-12-17 | Turnos por salón: la tarea 2.1 reemplaza los bloques; se quita la anticipación mínima; nuevas tareas para copiar horario entre salones y turnos que pasan la medianoche |
| 2026-12-17 | Recursos con arriendo por turnos o por día y solicitudes con varios recursos (caso SweetFood). Pruebas nuevas para la fase 2 |
