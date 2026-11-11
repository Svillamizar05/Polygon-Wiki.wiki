# Acta de reunión — Seguimiento con el cliente (Sprint 3)

**Proyecto:** Polygon — Sistema de producción para Sumicolor S. A.
**Tipo de reunión:** Seguimiento de avance con el cliente
**Fecha:** Viernes, 16 de octubre
**Hora:** hora inicio: 2pm hora fin: 4pm
**Lugar / modalidad:** instalaciones de Sumicolor

## Asistentes

| Nombre | Rol | Organización |
|---|---|---|
| Edisson Vladimir Benjumea González | Product Owner | Sumicolor S. A. |
| Guillermo Alejandro Carvajal Serna | Jefe de Ingeniería de Procesos | Sumicolor S. A. |
| Samuel - Simon - Alejandro - Santiago | Equipo de desarrollo | Polygon |

## Objetivo de la reunión

Presentar al cliente el avance del Sprint 3 de Polygon, alinear prioridades y confirmar el alcance comprometido para el cierre del proyecto (empaque, finalización de la OP, consulta de estado e historial, y reportes de producción).

## Temas tratados

1. **Repaso del estado del producto.** Se mostró el recorrido de la Orden de Producción implementado hasta el momento, desde Producción hasta las etapas de Calidad, y el trabajo en curso para cerrar el ciclo en Empaque.
2. **Alcance del Sprint 3.** Se revisaron las historias de usuario comprometidas: gestión de Empaque, finalización de la OP, consulta de estado, historial y trazabilidad, generación y exportación de reportes, y el cierre de la gestión de catálogos que venía pendiente.
3. **Prioridades del cliente.** El cliente reiteró la importancia de la trazabilidad completa de la OP y del registro de responsables y tiempos en cada etapa.
4. **Despliegue.** Se acordó que la aplicación se instalaría en el servidor propio de Sumicolor, dentro de su red, por política de la empresa sobre el manejo de su información.
5. **Pendientes de evolución.** Se conversó sobre la integración futura con Visual (SQL Server) y la ampliación de reportes como fases posteriores.

## Acuerdos y compromisos

| # | Compromiso | Responsable | Fecha |
|---|---|---|---|
| 1 | Cerrar las historias de usuario del Sprint 3 | Equipo de desarrollo | 5 de noviembre |
| 2 | Coordinar la sesión de despliegue en el servidor de Sumicolor | Equipo de desarrollo / TI Sumicolor | viernes, 6 de noviembre |
| 3 | Coordinar las pruebas de usabilidad con operarios en planta | Equipo de desarrollo / Jefatura de procesos | miércoles, 4 de noviembre |

## Observaciones

Fue una sesión muy productiva en la cual se trato diferentes aspectos de la aplicación y se logró llegar a un acuerdo de las fechas mas importantes para el sprint 3 como el despliegue y las pruebas de usabilidad.

## Firmas / aprobación

| Nombre | Rol | Firma |
|---|---|---|
| Edisson Vladimir Benjumea González | Product Owner | |
| Simon Castro Valencia | Representante del equipo | |


# Acta de reunión — Sprint Review con el cliente (Sprint 3)

**Proyecto:** Polygon — Sistema de producción para Sumicolor S. A.
**Tipo de reunión:** Sprint Review (revisión de la entrega con el cliente)
**Fecha:** Miércoles, 21 de octubre
**Hora:** hora inicio: 2pm hora fin: 4pm
**Lugar / modalidad:** instalaciones de Sumicolor

## Asistentes

| Nombre | Rol | Organización |
|---|---|---|
| Edisson Vladimir Benjumea González | Product Owner | Sumicolor S. A. |
| Guillermo Alejandro Carvajal Serna | Jefe de Ingeniería de Procesos | Sumicolor S. A. |
| Samuel - Simon - Alejandro - Santiago | Equipo de desarrollo | Polygon |

## Objetivo de la reunión

Demostrar al cliente las funcionalidades del Sprint 3 (producto final) y obtener la aceptación formal del Product Owner sobre la entrega.

## Demostración realizada

Se mostró en vivo el funcionamiento de Polygon sobre el ambiente del cliente:

1. **Recorrido completo de una Orden de Producción**, con inicio de sesión por rol y avance entre estaciones: Producción → Picking → Pesaje → Mezcla → Extrusión → Calidad → Empaque.
2. **Cierre de la OP en Empaque**, con el registro de pesos por tanda, la revisión del supervisor y la generación del resumen de lote en PDF.
3. **Variante de Calidad** con ajuste/reproceso, mostrando cómo la OP cambia a novedad de calidad y se reenruta.
4. **Acompañamiento de Ingeniería de Producción** (hoja azul) sobre una OP clasificada para ese seguimiento.
5. **Consulta de estado e historial** de la OP y los reportes de producción disponibles.

## Historias de usuario presentadas

| HU | Descripción | Estado |
|---|---|---|
| HU-09 | Gestionar catálogos | Aceptada |
| HU-28 | Gestionar Empaque | Aceptada |
| HU-29 | Finalizar Orden de Producción | Aceptada |
| HU-30 | Consultar estado de una OP | Aceptada |
| HU-31 | Consultar historial y trazabilidad | Aceptada |
| HU-32 | Generar reportes de producción | Aceptada |
| HU-33 | Exportar reportes | Aceptada |

## Decisión del Product Owner

Acepta el sprint, menciona que esta muy bueno y muy adaptado a la realidad de la empresa.

## Pendientes y evolución futura acordada

- Integración automática con Visual (SQL Server de Sumicolor).
- Ampliación de reportes e indicadores.
- Habilitación de HTTPS cuando TI de Sumicolor entregue un certificado.

## Firmas / aprobación

| Nombre | Rol | Firma |
|---|---|---|
| Edisson Vladimir Benjumea González | Product Owner | |
| Simon Castro Valencia | Representante del equipo | |


# Acta de reunión — Sprint Review con el cliente (Sprint 3)

**Proyecto:** Polygon — Sistema de producción para Sumicolor S. A.
**Tipo de reunión:** Sprint Review (revisión de la entrega con el cliente)
**Fecha:** Miércoles, 21 de octubre
**Hora:** hora inicio: 2pm hora fin: 4pm
**Lugar / modalidad:** instalaciones de Sumicolor

## Asistentes

| Nombre | Rol | Organización |
|---|---|---|
| Edisson Vladimir Benjumea González | Product Owner | Sumicolor S. A. |
| Guillermo Alejandro Carvajal Serna | Jefe de Ingeniería de Procesos | Sumicolor S. A. |
| Samuel - Simon - Alejandro - Santiago | Equipo de desarrollo | Polygon |

## Objetivo de la reunión

Demostrar al cliente las funcionalidades del Sprint 3 (producto final) y obtener la aceptación formal del Product Owner sobre la entrega.

## Demostración realizada

Se mostró en vivo el funcionamiento de Polygon sobre el ambiente del cliente:

1. **Recorrido completo de una Orden de Producción**, con inicio de sesión por rol y avance entre estaciones: Producción → Picking → Pesaje → Mezcla → Extrusión → Calidad → Empaque.
2. **Cierre de la OP en Empaque**, con el registro de pesos por tanda, la revisión del supervisor y la generación del resumen de lote en PDF.
3. **Variante de Calidad** con ajuste/reproceso, mostrando cómo la OP cambia a novedad de calidad y se reenruta.
4. **Acompañamiento de Ingeniería de Producción** (hoja azul) sobre una OP clasificada para ese seguimiento.
5. **Consulta de estado e historial** de la OP y los reportes de producción disponibles.

## Historias de usuario presentadas

| HU | Descripción | Estado |
|---|---|---|
| HU-09 | Gestionar catálogos | Aceptada |
| HU-28 | Gestionar Empaque | Aceptada |
| HU-29 | Finalizar Orden de Producción | Aceptada |
| HU-30 | Consultar estado de una OP | Aceptada |
| HU-31 | Consultar historial y trazabilidad | Aceptada |
| HU-32 | Generar reportes de producción | Aceptada |
| HU-33 | Exportar reportes | Aceptada |

## Decisión del Product Owner

Acepta el sprint, menciona que esta muy bueno y muy adaptado a la realidad de la empresa.

## Pendientes y evolución futura acordada

- Integración automática con Visual (SQL Server de Sumicolor).
- Ampliación de reportes e indicadores.
- Habilitación de HTTPS cuando TI de Sumicolor entregue un certificado.

## Firmas / aprobación

| Nombre | Rol | Firma |
|---|---|---|
| Edisson Vladimir Benjumea González | Product Owner | |
| Simon Castro Valencia | Representante del equipo | |
