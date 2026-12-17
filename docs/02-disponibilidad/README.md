# 02 · Disponibilidad y agendamiento

Cómo calcula FunPlace qué puede reservar un papá, y cómo se ocupa con las solicitudes.

**Estado:** decisión (17 de diciembre de 2026): **recursos con arriendo por turnos o por día**. El detalle está en el [modelo para FunPlace](02-modelo-para-funplace.md). Es un MVP: partimos simple y mejoramos con el piloto.

## Índice

1. [Cómo lo hacen otros](01-como-lo-hacen-otros.md): los 3 modelos de disponibilidad más comunes (referencia)
2. [Modelo para FunPlace](02-modelo-para-funplace.md): recursos, arriendo por turnos y por día, varios recursos por solicitud y pantallas
3. [Solicitudes pendientes](03-solicitudes-pendientes.md): por qué una solicitud aparta lo pedido 48 horas
4. [Cuidados técnicos](04-cuidados-tecnicos.md): reservas dobles, vencidas, zona horaria y datos
5. [Casos reales](05-casos-reales.md): afiches de casas reales (referencia del modelo anterior)

## Resumen

- **Un negocio tiene recursos:** lo que se arrienda (salones en una casa, carros en SweetFood). Cada recurso tiene su calendario.
- **Dos formas de arrendar, por negocio:**
  - **Por turnos (casas):** horario semanal con turnos que se arriendan completos, como lunes de 10:00 a 13:00 y de 14:00 a 16:00. Los turnos de un día no se cruzan y pueden pasar la medianoche.
  - **Por día (SweetFood, centros de eventos):** se arrienda el día completo, con 1 evento por día por recurso. El papá informa la hora de su evento.
- **El papá puede pedir uno o varios recursos en una sola solicitud.** Se guarda todo o nada.
- **Fechas anuladas:** cerrar días o cambiar sus turnos. Los festivos son días normales.
- **El negocio puede bloquear** un turno o un día puntual.
- **Libre =** lo que se arrienda ese día − lo que ya empezó − lo ocupado por confirmadas, pendientes vigentes o bloqueos.
- **Una solicitud aparta lo pedido 48 horas.** Si nadie la confirma, vence sola, sin tareas programadas.
- **Cambiar el horario no mueve las reservas.**
- **La base de datos impide que dos reservas del mismo recurso se crucen**, aunque lleguen al mismo tiempo.
- **No los maneja la plataforma:** limpieza, traslado, llegar antes, anticipación, feriados, paquetes y precios totales.

## Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-10-31 | Versión inicial (propuesta) |
| 2026-10-31 | Ajustes con 4 casas reales: cruces entre bloques, inicio + duración, medianoche, minutos antes y después, festivos, paquetes con duración y opciones, precios informativos |
| 2026-10-31 | Pasa a referencia. Para el piloto, modelo simple del repo anterior: 1 bloque = 1 reserva, pendientes con 48 horas y sin paquetes |
| 2026-12-17 | Decisión: **turnos por salón**. Reemplaza los bloques |
| 2026-12-17 | **Recursos con arriendo por turnos o por día** y solicitudes con varios recursos (caso SweetFood) |
