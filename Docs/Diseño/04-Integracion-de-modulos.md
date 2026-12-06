# Integración de módulos del SGD

Las pantallas del trámite consultan los registros producidos por otros módulos. La [arquitectura](01-Arquitectura-propuesta.md#roles-y-permisos) define quién puede verlos o modificarlos. El [catálogo](<../Pedidos por el profesor/02-Modulos-y-servicios.md>) indica los servicios que intervienen en cada momento.

## Publicación y recepción

1. En **Convocatorias** (MOD-01), el coordinador del programa prepara una sola publicación con el título, la imagen de portada, la descripción, los programas, las fechas y los documentos descargables. En la misma pantalla puede guardar el borrador, previsualizarlo, editarlo o eliminarlo antes de publicar. Cuando el documento oficial está autorizado, pulsa «Publicar» para que el público vea la publicación y pueda abrir su detalle y descargar los documentos. [HU-01 a HU-03](<../Pedidos por el profesor/03-Historias-de-usuario.md#mod-01--convocatorias>).
2. Si hay que corregir una publicación visible, el coordinador prepara la corrección en un borrador y la hace visible al publicarla. Las solicitudes ya recibidas conservan la referencia a la versión que les correspondía al enviarse.
3. Al iniciar el trámite en **Recepción e integración** (MOD-02), la persona elige uno de los programas de la convocatoria y consulta sus requisitos, fechas y formatos. Al enviar, la solicitud queda vinculada a esa convocatoria y al programa elegido. En 2026, la convocatoria conjunta reúne cinco programas y Guardabosques tiene convocatoria propia. [Convocatoria conjunta](<../Fuentes/Programas de apoyo/CONVOCATORIA_2026_Programas_Apoyo.pdf#page=1>) · [Convocatoria de Guardabosques](<../Fuentes/Programas de apoyo/CONVOCATORIA_2026_ProgramaEstatalGuardabosques.pdf#page=4>).

## Recepción, evaluación y seguimiento

| Conexión | Qué se comparte y cómo se usa |
| --- | --- |
| **Recepción e integración (MOD-02) → Evaluación y asignación (MOD-03)** | Al turnar el trámite, el personal de evaluación consulta el expediente integrado con la solicitud, sus anexos y el resultado de la revisión previa. Si se requieren documentos, SC-07 vincula la respuesta al requerimiento y la devuelve a la revisión que la pidió. |
| **Análisis geográfico (MOD-09) → Evaluación y asignación (MOD-03)** | Desde **Evaluación → Expediente → Análisis geográfico**, el personal con función SIG trabaja sobre el polígono del predio vinculado al expediente y registra el resultado de compararlo con los mapas aplicables al programa (SC-38 y SC-40). El personal que prepara el dictamen técnico (SC-16) consulta el polígono, la capa de referencia y el resultado del cruce como evidencia. El mismo polígono se consulta al integrar la solicitud, al formalizar el apoyo o durante el seguimiento, según el programa. |
| **Evaluación y asignación (MOD-03) → Contratos y apoyos (MOD-04)** | Tras el resultado autorizado y comunicado, el área responsable usa los datos del expediente y la superficie aprobada para preparar el contrato. El expediente conserva los dictámenes, el resultado y el documento firmado por las partes. La lista de espera se consulta si procede una reasignación autorizada. |
| **Contratos y apoyos (MOD-04) ↔ Seguimiento y cumplimiento (MOD-05)** | El personal de seguimiento consulta los compromisos del apoyo y registra visitas, informes y evidencias. Cuando una ministración exige comprobar el cumplimiento, el personal que la tramita consulta esa evidencia en el mismo expediente. |
| **Contratos y apoyos (MOD-04) y Seguimiento y cumplimiento (MOD-05) → Cierre y reintegros (MOD-06)** | El personal autorizado consulta el contrato, las ministraciones con sus confirmaciones de cobro y las evidencias de cumplimiento para documentar el cierre. Si procede un reintegro, vincula al expediente el requerimiento, el aviso y el comprobante correspondientes. |
| **Registros de M1 a M5 → Reportes y evaluación (MOD-07)** | Los reportes usan los registros de recepción, integración, asignación, pagos, seguimiento y cierre. Cada corte usa el programa, el ejercicio, la fecha y el estado aplicables. El padrón se integra a partir de las asignaciones autorizadas. |

Los registros específicos de cada programa se vinculan al mismo expediente. El Proyecto Técnico RFI (MOD-10) aporta documentos y cartografía a la revisión y al seguimiento. Los estudios y las auditorías ETF/FSC (MOD-11) se consultan para comprobar los requisitos de formalización, ministración o cierre que correspondan. Los reportes, evaluaciones y sustituciones de Guardabosques (MOD-12) se relacionan con el seguimiento y, cuando corresponde, con la ministración. El inventario de carbono (MOD-13) aporta evidencia a la evaluación y al seguimiento de Capturando Carbono. [Variantes por programa](<Análisis de apoyo/Variantes-por-programa.md>).

Mexbosque (MOD-14) sigue el mismo esquema de tres capas y funciona como aplicación pública independiente con su propia interfaz, lógica de consulta y almacenamiento. [Arquitectura](01-Arquitectura-propuesta.md#capas-y-módulos).

## Sugerencia de interfaz para solicitudes y expedientes

Una bandeja interna de trámites puede ofrecer búsqueda por folio de envío y filtros de solicitudes recibidas y expedientes integrados. La bandeja muestra los datos y las acciones disponibles según el perfil y la etapa. Desde una solicitud devuelta se puede consultar su comprobante y el resultado del cotejo. Desde una solicitud integrada se puede abrir el expediente vinculado. La sugerencia funciona con cualquiera de las opciones de [D-09](03-Decisiones-de-implementacion.md#d-09).
