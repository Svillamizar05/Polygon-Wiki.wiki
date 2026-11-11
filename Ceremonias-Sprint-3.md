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

# Acta de reunión — Sesión de pruebas de usabilidad (Sprint 3)

**Proyecto:** Polygon — Sistema de producción para Sumicolor S. A.
**Tipo de reunión:** Sesión de pruebas de usabilidad con usuarios finales
**Fecha:** Miércoles, 4 de noviembre
**Hora:** hora inicio: 2pm hora fin: 4pm 
**Lugar:** Instalaciones de Sumicolor S. A. (estaciones de trabajo de la planta)

## Asistentes

| Rol | Organización |
|---|---|
| Operarios participantes (uno por proceso) | Sumicolor S. A. |
| Jefe de Ingeniería de Procesos (apoyo) | Sumicolor S. A. |
| Moderador y observador | Equipo de desarrollo Polygon |

> Los nombres de los operarios se omiten por privacidad; se identifican por su proceso (Producción, Picking, Pesaje, Mezcla, Extrusión, Calidad, Empaque y Supervisor).

## Objetivo de la reunión

Evaluar la usabilidad de Polygon con usuarios reales de la planta, verificando que cada operario pueda completar la tarea de su rol con la menor asistencia posible, según el protocolo planeado en el Sprint 2.

## Desarrollo de la sesión

1. Se explicó a cada participante el objetivo de la prueba, aclarando que se evalúa el sistema y no a la persona, y se solicitó su consentimiento para tomar notas y fotografías.
2. Cada participante ejecutó, en su estación, la tarea correspondiente a su rol sobre una Orden de Producción de prueba con datos ficticios.
3. El observador registró si la tarea se completó con o sin ayuda, los puntos de duda y los comentarios espontáneos.
4. Al finalizar cada tarea se hicieron preguntas de seguimiento y una calificación de facilidad de uso de 1 a 5.

## Hallazgos principales

| # | Observación | Proceso | Tipo |
|---|---|---|---|
| H1 | La leyenda de colores de las OP (normal/urgente/hoja azul) se entendió de inmediato | Varios roles | Positivo |
| H2 | Los mensajes de validación que impiden avanzar con datos incompletos se consideraron claros | Pesaje / Mezcla | Positivo |
| H3 | El historial y la visibilidad del estado de la OP facilitaron el seguimiento | Varios roles | Positivo |
| H4 | El despeje de línea y el registro de pesos por tanda en Empaque resultaron comprensibles | Empaque | Positivo |
| H5 | Algunos usuarios pidieron una indicación la primera vez para ubicar el botón de envío | Varios roles | Mejora menor |
| H6 | Se sugirió que los botones de acción fueran más visibles en tabletas | Varios roles | Mejora menor |

## Conclusiones y acciones

- Los participantes completaron la tarea de su rol y valoraron positivamente la digitalización del proceso.
- Las mejoras detectadas son de interfaz y acompañamiento, no de funcionalidad: H5 se atiende con el manual e inducción; H6 queda registrada como ajuste de interfaz para una iteración futura.

## Observaciones

Ver sección 7 de la wiki

## Evidencia asociada

Evidencia 1

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/b12bc45d-e791-4190-94d2-74ed7e146df7" />

Evidencia 2

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/4dc8367e-5046-49ec-ad01-361ccd91a36f" />

Evidencia 3

<img width="1600" height="1200" alt="image" src="https://github.com/user-attachments/assets/8371234b-98c0-477f-b088-09af411afa3c" />

# Acta de reunión — Sesión de despliegue en Sumicolor (Sprint 3)

**Proyecto:** Polygon — Sistema de producción para Sumicolor S. A.
**Tipo de reunión:** Sesión de trabajo para el despliegue en producción
**Fecha:** Viernes, 6 de noviembre
**Hora:** hora inicio: 2pm hora fin: 4pm
**Lugar:** Instalaciones de Sumicolor S. A. (servidor de la planta)

## Asistentes

| Nombre | Rol | Organización |
|---|---|---|
| Edisson Vladimir Benjumea González | Product Owner | Sumicolor S. A. |
| Guillermo Alejandro Carvajal Serna | Jefe de Ingeniería de Procesos | Sumicolor S. A. |
| Samuel - Simon - Alejandro - Santiago | Equipo de desarrollo | Polygon |

## Objetivo de la reunión

Instalar y poner en marcha Polygon en el servidor propio de Sumicolor, dejando la aplicación accesible para los usuarios dentro de la red de la planta.

## Trabajo realizado

1. Instalación de las herramientas base en el servidor de la planta (entorno de ejecución del backend, base de datos, servidor web y de aplicación).
2. Creación de la base de datos de Polygon y carga de la configuración del entorno directamente en el servidor, sin exponer credenciales fuera de él.
3. Aplicación de las migraciones, recopilación de archivos estáticos y creación del usuario administrador.
4. Compilación y publicación del frontend, con el reenvío de las llamadas de la API hacia el backend.
5. Registro de la aplicación como servicio para que arranque automáticamente al reiniciar el servidor.
6. Apertura del puerto de la aplicación en la red interna y ajuste de permisos.
7. Carga de los catálogos y las cartas de proceso de Sumicolor, y creación de las cuentas por rol.
8. Verificación del funcionamiento con el recorrido de una Orden de Producción de prueba desde otro equipo de la red.

## Resultado

La aplicación quedó **desplegada y en operación** en el servidor de Sumicolor, accesible desde la red de la planta en la dirección `http://10.1.1.199:8080`. El endpoint de salud `/api/health/` respondió correctamente y se completó un recorrido de prueba de una OP.

## Pendientes acordados

- Programar los respaldos periódicos de la base de datos y de las fotografías de autorización.
- Habilitar HTTPS cuando TI de Sumicolor entregue un certificado.
- Integración futura con Visual (SQL Server).

## Observaciones

Todo ocurrio segun lo esperado y el despligue fue exitoso.

## Evidencia asociada

<img width="1600" height="812" alt="image" src="https://github.com/user-attachments/assets/d2672a32-b813-4193-bede-af14aaad6c07" />
