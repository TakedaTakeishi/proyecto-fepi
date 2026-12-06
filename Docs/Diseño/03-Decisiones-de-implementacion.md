# Decisiones de implementación

Este listado reúne las opciones que el equipo puede elegir al construir el proyecto. Los requisitos expresos de las reglas de operación y el alcance acordado con el profesor se aplican como restricciones. Las dudas sobre documentos, permisos o datos institucionales se consultan en [Verificaciones institucionales](01-Arquitectura-propuesta.md#verificaciones-institucionales).

## Decisiones por tomar

<a id="d-01"></a>

### D-01 · Inventario de carbono

*En Capturando Carbono, el personal técnico registra el inventario del predio en SE-06. Quien revisa el expediente necesita consultar el resultado y su respaldo técnico.*

**Decisión.** Capturar las variables y los sitios de muestreo en el SGD o adjuntar el reporte existente para su consulta y revisión.

**Restricciones.** Vincular el inventario al predio y conservar su respaldo. Las reglas definen el inventario como un reporte o evaluación de existencias obtenido mediante variables dasométricas en sitios de muestreo. [RO de Capturando Carbono, p. 4](<../Fuentes/Programas de apoyo/RO_2026_CapturandoCarbono.pdf#page=4>).

**Entrega.** Sprint 1.

<a id="d-02"></a>

### D-02 · Alcance inicial del SIG de los programas

*Durante la evaluación, el personal técnico revisa el polígono, la superficie y, cuando corresponde, su relación con capas de referencia. La disponibilidad de esas capas determina qué puede calcular o verificar el SGD.*

**Decisión.** Elegir qué comprobaciones de SC-38 y SC-40 se automatizarán y cuáles se apoyarán con cartografía y evidencia para revisión del personal técnico.

**Restricciones.** Aplicar las capas y criterios que corresponden al programa. Identificar los insumos disponibles y las comprobaciones que seguirá realizando el personal. Relacionar el resultado con el expediente del predio. [Tareas geográficas por programa](<Análisis de apoyo/Tareas-geograficas-por-programa.md>).

**Entrega.** Sprints 1 y 2.

<a id="d-03"></a>

### D-03 · Consulta y captura en campo

*El personal técnico consulta información del predio durante la visita. Si realiza el levantamiento inicial en SC-51, sus datos y evidencias deben quedar disponibles para la revisión posterior.*

**Decisión.** Elegir cómo consultar información y registrar el levantamiento en el predio según la conectividad disponible.

**Restricciones.** Vincular los datos y las evidencias al predio, al expediente y a la persona responsable. Probar la forma de trabajo en las condiciones de conexión que el equipo pueda sostener. [Historias de análisis geográfico](<../Pedidos por el profesor/03-Historias-de-usuario.md#mod-09--análisis-geográfico>).

**Entrega.** Sprint 1.

<a id="d-04"></a>

### D-04 · Formato del folio de envío

*Al enviar la solicitud, SC-04 emite un comprobante de recepción. La persona solicitante necesita recuperarlo mientras el trámite aún puede estar pendiente de cotejo o integración.*

**Decisión.** Elegir la estructura del folio de envío del SGD y cómo vincularlo al expediente y al folio institucional cuando corresponda.

**Restricciones.** Generar el folio de envío al registrar el envío. Usar ese mismo folio y la clave privada para recuperar el comprobante. Verificar cómo se relaciona con los folios de PROBOSQUE en V-A07. [Folios documentados y decisión del SGD](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#pend6>).

**Entrega.** Sprint 1.

<a id="d-05"></a>

### D-05 · Cobertura inicial de Mexbosque

*En el primer recorrido, el público elige un territorio y compara su vegetación entre periodos. Las capas disponibles determinan qué comparaciones son válidas y dónde se dispone de evidencia para explicar los cambios.*

**Decisión.** Elegir el territorio y los periodos que se podrán consultar y comparar en la primera entrega, y definir el método de cálculo de superficies.

**Restricciones.** Operar desde la aplicación independiente de Mexbosque. Usar capas comparables y documentar sus fechas y el método de cálculo. Mostrar causas cuando exista evidencia asociada al área y periodo. [Fuentes, cálculos y vacíos de Mexbosque](<Análisis de apoyo/Analisis-de-Mexbosque.md>).

**Entrega.** Sprint 1.

<a id="d-06"></a>

### D-06 · Consulta de requisitos antes de ministrar

*Antes de tramitar una ministración, el personal responsable revisa las restricciones registradas y los documentos que acreditan los requisitos del programa.*

**Decisión.** Elegir en qué parte del trámite se muestran las restricciones y los documentos recibidos o faltantes de NG-031 y NG-066.

**Restricciones.** Aplicar los requisitos del programa y vincularlos con la evidencia del expediente. Respetar las atribuciones de la instancia que autoriza y ejecuta el pago. [Roles y permisos](01-Arquitectura-propuesta.md#roles-y-permisos).

**Entrega.** Sprint 1.

<a id="d-07"></a>

### D-07 · Almacenamiento de documentos

*La solicitud inicia con anexos. Cuando se integra el expediente, se incorporan dictámenes, contratos, comprobantes y otras evidencias que deben seguir consultables durante el trámite.*

**Decisión.** Elegir el almacenamiento privado de archivos del SGD y cómo vincularlo a los registros del expediente.

**Restricciones.** Conservar la integridad, la ubicación y la relación de cada documento con su trámite. Limitar la consulta a los permisos y al ámbito de cada perfil. [Capas y módulos](01-Arquitectura-propuesta.md#capas-y-módulos).

**Entrega.** Sprint 1.

<a id="d-08"></a>

### D-08 · Documentos recibidos durante el apoyo

*Después de formalizar el apoyo pueden recibirse avisos o documentos sin un requerimiento previo. SC-07 atiende las respuestas a requerimientos y SC-19 registra los cambios de titular o representante que corresponden al contrato.*

**Decisión.** Elegir dónde se registran y consultan los avisos y documentos adicionales cuando se atienda esa parte de NG-064.

**Restricciones.** Conservar el tipo de documento, la fecha y los datos exigidos por el programa. Vincular el documento al expediente del apoyo y mantener identificable cómo se recibió. [Tabla de necesidades](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#3-tabla-maestra>).

**Entrega.** Según la variante del programa.

<a id="d-09"></a>

### D-09 · Relación entre la entrega y el expediente digital

*Ventanilla empieza revisando la solicitud que se recibió. Si el trámite avanza, el expediente reúne la solicitud, los anexos y los documentos que se incorporan más adelante, como dictámenes y contrato. En la revisión del 30 de noviembre de 2026, el profesor planteó el caso de una solicitud devuelta y dejó al equipo decidir si el SGD conserva solo el registro de entrega o le crea también un expediente digital (11:45–13:25). La revisión del 3 de diciembre distinguió el cotejo inicial de la integración y reclasificación en central (14:49–15:37).*

**Decisión.** Elegir si la entrega será la primera parte de un expediente digital desde la recepción o si se guardará como un registro independiente que se vincula a un expediente cuando se integra. Definir cómo se consulta una solicitud devuelta y cómo se conserva el expediente de una solicitud que llegó a dictaminación y resultó improcedente.

**Restricciones.** Emitir el comprobante con folio de envío al enviar, incluso si luego se devuelve la solicitud. Conservar lo recibido, el resultado del cotejo y el motivo de la devolución. Registrar la apertura institucional en el paso previsto por las reglas de cada programa. Mantener la distinción entre solicitudes recibidas, expedientes integrados y apoyos autorizados para las cifras de MOD-07. [Apertura e integración](<../Pedidos por el profesor/02-Modulos-y-servicios.md#apertura-e-integración-del-expediente>).

**Entrega.** Sprint 1.

<a id="d-10"></a>

### D-10 · Seguimiento de requerimientos de información y evaluaciones externas

*En M6, el personal central atiende los requerimientos que recibe de instancias estatales o de fiscalización y guarda constancia de la información entregada (SC-35). Cuando se realiza una evaluación externa, el personal conserva el informe de la instancia evaluadora y da seguimiento a sus hallazgos y compromisos (SC-37).* [Ciclo estatal de evaluación, E-02](<../Pedidos por el profesor/Operación de PROBOSQUE/Estadística/E-02_ESTADISTICA_EVALUACION_TEMPORADA.md#proceso-b--ciclo-estatal-de-evaluación-pp-03020201>).

**Decisión.** Elegir si se usa una sola bandeja con un filtro por tipo de registro o dos vistas, una para requerimientos de información y otra para evaluaciones externas. Definir cómo se turna cada caso al personal responsable y cómo se consultan las entregas, los plazos y los compromisos pendientes.

**Restricciones.** Cada requerimiento debe quedar vinculado a la instancia que lo formuló, al programa y ejercicio correspondientes, a la fecha límite cuando esté indicada y a la información entregada con su constancia. En una evaluación externa, conservar el informe, los hallazgos y el respaldo de las acciones de atención. Vincular el convenio para la mejora del desempeño y el acta de cumplimiento de hallazgos cuando existan. Usar los cortes y los informes del ejercicio que corresponda a cada caso. [Reglas de Capturando Carbono, §§16–17](<../Fuentes/Programas de apoyo/RO_2026_CapturandoCarbono.pdf#page=19>) · [Ejemplo de evaluación de desempeño](<../Fuentes/Masa forestal/2023-CONAC-Desarrollo-forestal-PROBOSQUE.pdf#page=1>).

**Entrega.** El Sprint 3 prevé verificar los requerimientos de HU-20. El alcance del seguimiento de evaluaciones externas en esa entrega queda por acordar. [Plan de sprints](<../Pedidos por el profesor/04-Plan-de-sprints.md#sprint-3--jueves-17-de-diciembre-de-2026>).

<a id="d-11"></a>

### D-11 · Registro y seguimiento del Proyecto Técnico de Restauración Forestal Integral

*El personal de la Delegación Regional Forestal registra en SE-01 el Proyecto Técnico de Restauración Forestal Integral (PTRFI) presentado para un predio. El proyecto contiene la cartografía y el cronograma de actividades. Durante el seguimiento, la delegación necesita consultar qué etapa corresponde al ejercicio y qué avances o modificaciones quedaron registrados.* [Guía del PTRFI](<../Fuentes/Programas de apoyo/GUÍA_ProyectoTécnico_RestauraciónForestalIntegral_2026.pdf>).

**Decisión.** Elegir qué parte del PTRFI se captura en el SGD. Una opción es adjuntar el documento y registrar la modalidad, las etapas anuales, sus avances y las modificaciones autorizadas. Otra es capturar también el cronograma y las actividades de cada etapa para poder consultarlos directamente. Definir cómo se vincula la cartografía del predio que ya está disponible en MOD-09.

**Restricciones.** En la modalidad uno, el PTRFI cubre cinco años y se divide en etapas anuales. En la modalidad dos, se presenta el PTRFI actualizado cuando la superficie beneficiada el año inmediato anterior difiere de la establecida en el proyecto o cambian las actividades respecto del proyecto del año anterior. Vincular cada etapa con el predio, el ejercicio y la versión del proyecto que le corresponde. El apoyo de cada etapa depende de la convocatoria del ejercicio y de la disponibilidad presupuestal. [Reglas de Restauración Hidrológico-Forestal, §8.1.1.2, inciso i)](<../Fuentes/Programas de apoyo/RO_2026_Restauración_Hidrológico-Forestal.pdf#page=9>).

**Entrega.** Sprint 2. [Plan de sprints](<../Pedidos por el profesor/04-Plan-de-sprints.md#sprint-2--lunes-14-de-diciembre-de-2026>).

<a id="d-12"></a>

### D-12 · Consulta del seguimiento del Programa Estatal de Guardabosques

*Las Delegaciones Regionales Forestales reciben los reportes mensuales de actividades. La Dirección de Protección Forestal realiza la evaluación interna y la Instancia Ejecutora solicita el recurso después de esa evaluación. El personal central necesita consultar los reportes, sus evaluaciones y los acuerdos de baja o sustitución que correspondan a los casos a su cargo (HU-26).* [Evaluación interna, p. 5](<../Fuentes/Programas de apoyo/RO_2026_ProgramaEstatalGuardabosques.pdf#page=5>).

**Decisión.** Elegir si el personal central consulta el historial mensual dentro de cada expediente o si entra por una vista mensual por delegación con acceso a los expedientes. Definir cómo identificar los meses con reporte pendiente o recibido y consultar la evaluación interna y el historial de bajas o sustituciones.

**Restricciones.** Relacionar cada reporte con la persona beneficiaria y el mes correspondiente. Incluir el Reporte de Integridad Territorial (Anexo Técnico) cuando las reglas lo exijan. Vincular la evaluación interna con la ministración correspondiente. Su consulta se rige por los permisos de SC-22 y SC-23. En una baja o sustitución, conservar el historial de la persona saliente, el acuerdo del CASPEG y la fecha de incorporación de la nueva persona cuando proceda. Los documentos para registrar la sustitución se verifican en V-A08. [Obligaciones de las personas beneficiarias](<../Fuentes/Programas de apoyo/RO_2026_ProgramaEstatalGuardabosques.pdf#page=10>) · [Ministraciones, bajas y sustituciones, §§10.1–10.2](<../Fuentes/Programas de apoyo/RO_2026_ProgramaEstatalGuardabosques.pdf#page=13>).

**Entrega.** Sprint 2. [Plan de sprints](<../Pedidos por el profesor/04-Plan-de-sprints.md#sprint-2--lunes-14-de-diciembre-de-2026>).

## Acuerdos que ya orientan la implementación

- El SGD emite el comprobante de recepción con el folio de envío al registrar el envío, aunque el cotejo siga pendiente. La apertura institucional del expediente se registra en el paso que indica cada regla. [Apertura e integración](<../Pedidos por el profesor/02-Modulos-y-servicios.md#apertura-e-integración-del-expediente>).
- Mexbosque es una aplicación pública independiente. El análisis geográfico de los programas pertenece a MOD-09 del SGD y trabaja con la cartografía del predio de cada expediente. [Arquitectura](01-Arquitectura-propuesta.md#capas-y-módulos).
- El alcance y el orden de entrega se consultan en el [plan de sprints](<../Pedidos por el profesor/04-Plan-de-sprints.md>). Las pruebas de las decisiones se documentan en el [checklist](02-Checklist-de-implementacion.md).
