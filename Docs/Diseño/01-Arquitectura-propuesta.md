# Arquitectura del SGD PROBOSQUE

Propuesta de implementación derivada de los documentos de Alan y alineada con el catálogo y las historias consolidadas. La primera entrega incluye Capturando Carbono, PSAH, Manejo Forestal Sustentable y Mexbosque. Los servicios, sus momentos y su cobertura se consultan en [módulos](<../Pedidos por el profesor/02-Modulos-y-servicios.md>). Los recorridos se detallan en las [32 historias](<../Pedidos por el profesor/03-Historias-de-usuario.md>) y sus pruebas se organizan en el [plan de entregas](<../Pedidos por el profesor/04-Plan-de-sprints.md>).

## Capas y módulos

El SGD y Mexbosque siguen el mismo esquema de tres capas. El SGD usa un servidor monolítico modular y sus módulos comparten los datos y documentos de los expedientes, incluida la cartografía que usa MOD-09. Mexbosque es una aplicación pública independiente, con su propia interfaz, lógica de consulta y almacenamiento de capas y evidencias.

| Capa | SGD PROBOSQUE | Mexbosque | Herramientas del SGD propuestas por Alan |
| --- | --- | --- | --- |
| Presentación | Mostrar convocatorias, solicitud y seguimiento, trámites internos y apoyos de la persona beneficiaria. | Mostrar el mapa y los resultados de la consulta territorial pública. | React |
| Lógica de negocio | Comprobar permisos, aplicar reglas por programa, modalidad y ejercicio, coordinar el trámite y resolver consultas geográficas. | Consultar y comparar la vegetación, calcular cambios de superficie y recuperar la evidencia de las causas documentadas. | Node.js y Express |
| Persistencia | Conservar personas, solicitudes, expedientes, apoyos, pagos, resultados, datos geográficos y referencias a sus documentos. | Conservar las capas, los periodos y las evidencias de la consulta territorial. | PostgreSQL y almacenamiento privado de archivos. [Selección del almacenamiento privado](03-Decisiones-de-implementacion.md#d-07). |

```mermaid
flowchart TB
    PUBLICO["Público general"]
    SOL["Persona solicitante"]
    BEN["Persona beneficiaria"]
    INT["Personal interno"]

    subgraph PRE["1. Presentación"]
        direction LR
        SGD_WEB["SGD PROBOSQUE<br/>Convocatorias y seguimiento · Apoyos · Portal interno"]
        MEX_WEB["Mexbosque<br/>Mapa y consulta territorial pública"]
    end

    subgraph LOG["2. Lógica de negocio"]
        direction LR
        SGD_LOG["SGD PROBOSQUE · Monolito modular<br/>Permisos y módulos de los programas"]
        MEX_LOG["Mexbosque · MOD-14<br/>Vegetación, comparación, superficies y causas"]
    end

    subgraph DAT["3. Persistencia"]
        direction LR
        SGD_DAT[("SGD PROBOSQUE<br/>Datos de los programas y archivos de expedientes")]
        MEX_DAT[("Mexbosque<br/>Capas y evidencias de la consulta territorial")]
    end

    SOL & BEN & INT --> SGD_WEB
    PUBLICO --> SGD_WEB & MEX_WEB
    SGD_WEB --> SGD_LOG --> SGD_DAT
    MEX_WEB --> MEX_LOG --> MEX_DAT
```

## Roles y permisos

Esta sección define los perfiles y los permisos del SGD. Las consultas públicas de Mexbosque figuran como referencia del alcance de esa aplicación independiente. Cada acción interna se limita a la función asignada y al programa, la delegación, el ejercicio o el expediente que corresponda.

| Perfil | Quién actúa y dónde tiene acceso |
| --- | --- |
| Público general | Quien consulta una convocatoria vigente o los datos públicos de Mexbosque. |
| Persona solicitante | Quien presenta una solicitud. Para recuperar el comprobante, consultar su solicitud o responder a un requerimiento del trámite usa el folio de envío del SGD y la clave privada. |
| Persona beneficiaria | Quien tiene un apoyo autorizado y una cuenta vinculada a ese apoyo, programa y ejercicio. Consulta sus avisos y atiende requerimientos de su expediente. |
| Personal regional | Personal de la Delegación Regional Forestal que atiende los trámites de su región. El cotejo inicial se hace en ventanilla. |
| Personal central | Personal del área central que interviene según su función asignada, por ejemplo Jurídico, dictaminación técnica, archivo o el área responsable del programa. |
| Personal técnico de campo | Personal comisionado para levantamientos y verificaciones en los predios asignados. |
| Coordinador del programa | Personal que prepara y publica convocatorias en el portal. También coordina, registra o consulta resultados dentro del programa a su cargo. |
| Administrador | Personal que gestiona cuentas, permisos y configuración técnica. Para intervenir en un trámite se requiere la función operativa correspondiente. |

La convocatoria y las reglas usan «persona solicitante» para el trámite. El término incluye también los núcleos agrarios y las personas jurídico colectivas en los casos previstos por el programa. [Convocatoria, pp. 4 y 11](<../Fuentes/Programas de apoyo/CONVOCATORIA_2026_Programas_Apoyo.pdf#page=4>) · [Reglas de Manejo Forestal Sustentable, p. 6](<../Fuentes/Programas de apoyo/RO_2026_ManejoForestalSustentable.pdf#page=6>).

El perfil **Coordinador del programa** tiene el permiso de preparar el borrador y publicar en el portal la convocatoria autorizada. Para la convocatoria conjunta se prepara una sola publicación para todos los programas que abarca. Las reglas atribuyen a PROBOSQUE la emisión oficial. El permiso de publicar en el SGD es una decisión del equipo. [Reglas de PSAH, §13.2](<../Fuentes/Programas de apoyo/RO_2026_PagoServiciosAmbientales_Hidrológicos.pdf#page=20>) · [Publicación y recepción](04-Integracion-de-modulos.md#publicación-y-recepción).

### Permisos por historia y servicio

| Historia y servicio | Perfil y función | Acción y ámbito |
| --- | --- | --- |
| HU-01 · SC-02 | Coordinador del programa | Crear, editar, previsualizar o eliminar el borrador de la publicación. |
| HU-02 · SC-50 | Coordinador del programa | Publicar en el portal la convocatoria autorizada y sus documentos para todos los programas que abarca. |
| HU-03 · SC-03 | Público general | Consultar convocatorias vigentes y descargar documentos públicos. |
| HU-04 · SC-04 | Persona solicitante | Presentar su solicitud. Al registrar el envío, el SGD genera el folio de envío y emite el comprobante de recepción. La persona solicitante puede recuperarlo con ese folio y la clave privada. |
| HU-04 · SC-04 | Personal regional · ventanilla | Capturar y registrar una solicitud recibida en su delegación. |
| HU-05 · SC-05 | Personal regional · ventanilla | Cotejar las solicitudes de su delegación y abrir o entregar el expediente en el paso previsto por las reglas del programa. |
| HU-06 · SC-05, SC-55 | Personal central · integración | Revisar e integrar la documentación en la etapa prevista por cada programa, consultar aspirantes, comprobar restricciones y avisar de los documentos faltantes. |
| HU-06 · SC-05 | Personal central · archivo | Reclasificar expedientes en el ámbito de archivo asignado y conservar el historial. |
| HU-06 · SC-55 | Persona solicitante | Consultar el aviso de faltantes de su propia solicitud. La respuesta se entrega mediante SC-07. |
| HU-07 · SC-15 | Personal central · función jurídica | Registrar el dictamen jurídico de la solicitud asignada. |
| HU-08 · SC-16 | Personal central · función técnica | Registrar la evaluación y el dictamen técnico de la solicitud asignada. |
| HU-09 · SC-17, SC-18 | Coordinador del programa | Consultar los dictámenes e informes y preparar las listas de su programa conforme al resultado autorizado. |
| HU-09 · SC-18 | Personal central | Consultar dictámenes e informes de los expedientes a su cargo. La responsabilidad de integrar y entregar el paquete a la instancia correspondiente queda por confirmar en V-A10. |
| HU-10 · SC-19 | Personal central · contratos y apoyos | Usar los datos del expediente para preparar el contrato o convenio y registrar el documento firmado y los cambios autorizados del apoyo asignado. |
| HU-11 · SC-22, SC-23 | Personal central · trámite de ministración | Verificar requisitos, calcular y tramitar la ministración y emitir su aviso. Adjuntar o revisar el comprobante y registrar la confirmación de cobro en el expediente (fecha, monto y evidencia del depósito recibido o del cheque hecho efectivo). Consultar las [verificaciones institucionales](#verificaciones-institucionales) sobre la dispersión y la confirmación de cobro. |
| HU-11 · SC-22, SC-23 | Persona beneficiaria | Consultar el aviso de su propio apoyo y adjuntar el comprobante de cobro a la ministración correspondiente desde su cuenta. |
| HU-12 · SC-25 | Coordinador del programa | Registrar el acuerdo y aplicar la reasignación autorizada en la lista de espera del programa y ejercicio correspondientes. |
| HU-13 · SC-27 | Personal técnico de campo | Registrar la visita de verificación y su evidencia en el predio asignado. |
| HU-14 · SC-47 | Personal técnico de campo | Registrar la evaluación de sobrevivencia y sus evidencias en el predio asignado. |
| HU-15 · SC-28 | Personal central · seguimiento | Revisar las evidencias y los cambios de cobertura de los expedientes asignados. |
| HU-15 · SC-28 | Coordinador del programa | Consultar las evidencias y resultados de seguimiento de su programa. |
| HU-16 · SC-30 | Personal central · seguimiento | Registrar incumplimientos, suspensiones o bajas y emitir el aviso correspondiente en los expedientes asignados. |
| HU-16 · SC-30 | Personal central · función jurídica | Registrar las altas y exclusiones autorizadas del Listado de Incumplidos. |
| HU-16 · SC-30 | Persona beneficiaria | Consultar el aviso de incumplimiento de su propio apoyo. |
| HU-17 · SC-24 | Personal central · función jurídica | Registrar el requerimiento de reintegro, emitir el aviso y adjuntar el comprobante en el expediente asignado. |
| HU-17 · SC-24 | Persona beneficiaria | Consultar el aviso de reintegro de su propio apoyo. |
| HU-18 · SC-29 | Personal central · cierre | Comprobar el cumplimiento y registrar la graduación del apoyo asignado. La función que confirma el cierre por programa queda por confirmar en V-A04. |
| HU-19 · SC-33, SC-34 | Personal central · reportes | Generar cifras e integrar informes para los programas y ejercicios a su cargo. |
| HU-19 · SC-33, SC-34 | Coordinador del programa | Consultar las cifras, los cortes y los informes de su programa. |
| HU-20 · SC-35, SC-37 | Personal central · evaluación | Registrar y dar seguimiento a los requerimientos de información y evaluaciones a su cargo. |
| HU-21 · SC-36 | Personal central · padrón | Integrar, actualizar y consultar el padrón y la lista de espera de los programas y ejercicios asignados. |
| HU-21 · SC-36 | Coordinador del programa | Consultar el padrón y la lista de espera de su programa. |
| HU-22 · SC-38, SC-40 | Personal central · función SIG | Registrar y comparar polígonos de los expedientes asignados y cruzarlos con los mapas de referencia aplicables. |
| HU-23 · SC-51 | Personal técnico de campo | Registrar el levantamiento inicial de la poligonal del predio asignado. |
| HU-24 · SE-01 | Personal regional | Registrar y dar seguimiento al Proyecto Técnico RFI de su delegación. |
| HU-25 · SE-02, SE-03 | Personal central | Registrar los estudios técnicos y documentos de certificación FSC de los expedientes de Manejo Forestal Sustentable que le correspondan. |
| HU-26 · SE-04, SE-05 | Personal regional | Registrar reportes, evaluaciones, bajas y sustituciones de Guardabosques de su delegación. Las bajas y sustituciones requieren la aprobación del CASPEG. |
| HU-26 · SE-04, SE-05 | Personal central | Consultar el seguimiento de Guardabosques a su cargo. |
| HU-27 · SE-06 | Personal técnico de campo | Registrar y consultar la evidencia del inventario de carbono de los predios asignados. |
| HU-28 · SE-07 | Público general | Consultar los tipos de vegetación del territorio seleccionado en Mexbosque. |
| HU-29 · SE-08 | Público general y personal central | Consultar la comparación pública de vegetación entre periodos en Mexbosque. |
| HU-30 · SE-09 | Público general y personal central | Consultar las cifras públicas de cambios de superficie en Mexbosque. |
| HU-31 · SE-10 | Público general y personal central | Consultar la evidencia pública de las causas documentadas en Mexbosque. |
| HU-32 · SC-07 | Persona solicitante | Entregar o corregir documentos solicitados para su propio trámite con el folio de envío y la clave privada. |
| HU-32 · SC-07 | Persona beneficiaria | Entregar o corregir documentos solicitados para el expediente de su propio apoyo en su cuenta. |

## Flujo de datos y documentos

Consulta las [conexiones entre módulos](04-Integracion-de-modulos.md) para ver qué registro se comparte en cada paso y cómo se consulta desde las pantallas del trámite.

| Momento | Entrada y resultado que deben quedar vinculados |
| --- | --- |
| Convocatoria y recepción | La convocatoria autorizada aporta programa, fechas y formatos. SC-04 registra la solicitud y sus anexos. Al registrar el envío, genera el folio de envío del SGD y emite el comprobante de recepción con ese folio, aunque el cotejo esté pendiente. El mismo comprobante se puede recuperar con el folio de envío y la clave privada. El turno parte del municipio del predio y de la relación con la delegación prevista en la convocatoria. |
| Cotejo e integración | En los programas de la convocatoria conjunta, la delegación integra requisitos para abrir el expediente y lo entrega a oficinas centrales. En Guardabosques, la delegación recibe e integra la documentación y la Instancia Ejecutora integra y valida el expediente. SC-07 vincula los documentos corregidos al requerimiento y los devuelve a la revisión de origen. [Apertura e integración del expediente](<../Pedidos por el profesor/02-Modulos-y-servicios.md#apertura-e-integración-del-expediente>). |
| Dictámenes y asignación | Jurídico registra su dictamen y el personal técnico registra el suyo cuando aplica. El coordinador reúne los insumos y organiza las listas de beneficiarios, espera y solicitudes rechazadas conforme al resultado autorizado. El expediente conserva el acuerdo o resultado recibido de la instancia que decide. |
| Formalización y ministración | Se parte de un resultado autorizado y comunicado. El área responsable prepara el contrato con los datos del expediente. El área jurídica interviene en la validación del proyecto y las partes firman. En el SGD se vinculan el documento firmado, los datos bancarios, los requisitos de la ministración y el aviso. La persona beneficiaria o el personal autorizado pueden adjuntar el comprobante a la ministración. El cobro sigue pendiente de confirmar hasta que el personal revise la evidencia y registre la fecha y el monto del depósito recibido o del cheque hecho efectivo. |
| Seguimiento y cierre | La visita inicial, la visita de verificación, los informes y la evidencia de cumplimiento se registran en el momento que les corresponde. Se aplica el documento de cierre exigible por programa y se conservan los acuerdos, avisos y comprobantes de reintegro cuando procede. Los reportes del ejercicio se obtienen de esos movimientos. |
| Reportes y evaluación | Para generar cifras y cortes, SC-33 usa los registros disponibles de M1 a M5, como las solicitudes recibidas, los expedientes integrados, los resultados autorizados, las ministraciones y los cierres. Cada cifra usa el estado y la fecha que corresponden al corte. Los cortes alimentan los informes de M6. [Momentos del trámite](<../Pedidos por el profesor/02-Modulos-y-servicios.md#momentos-del-trámite>). |

## Decisiones de implementación

Las opciones que puede elegir el equipo están en el [listado de decisiones de implementación](03-Decisiones-de-implementacion.md).

## Verificaciones institucionales

Las reglas y decisiones de alcance se aplican en el momento correspondiente. Estas verificaciones sirven para conseguir el documento vigente, comprobar un dato o confirmar la práctica cuando la fuente disponible deja una duda. Los IDs V-A conservan la referencia del análisis de Alan.

| ID o referencia | Qué documento, dato o práctica se verifica | Validación | Entrega afectada |
| --- | --- | --- | --- |
| V-A01 · SC-04 | Cotejar los datos de firma y sello de los formatos institucionales y confirmar la constancia que respalda el comprobante digital. El envío y la apertura del expediente se registran en sus pasos respectivos. | Ventanilla regional y área ejecutora. | Sprint 1 |
| V-A02 · SC-07 | Confirmar plazo y evento de cómputo por etapa y programa. Distinguir el plazo para notificar del plazo para complementar, en particular en la segunda revisión y en Guardabosques. [V-T19](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#V-T19>). | Área ejecutora de cada programa. | Sprints 1 y 2 |
| V-A03 · SC-24 | Confirmar la cuenta de reintegro de PSAH para el caso concreto antes de emitir o registrar el requerimiento. [V-T14](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#V-T14>). | Finanzas y Jurídico. | Sprints 1 y 3 |
| V-A04 · SC-29, NG-067 | Identificar la evidencia de conclusión, quién recibe el aviso y quién confirma la graduación por programa. En FSC, verificar por separado el documento del segundo pago y la evidencia de cierre. [Mapa de formatos](<Análisis de apoyo/Revisiones-y-formatos.md>). | Área responsable del programa y delegación. | Sprints 1 y 2 |
| V-A06 y V-A09 · MOD-09 | Confirmar el acceso a las capas oficiales previstas por programa, su vigencia y el formato en que se pueden consultar. [Tareas geográficas](<Análisis de apoyo/Tareas-geograficas-por-programa.md>). | Personal SIG. | Sprints 1 y 2 |
| V-A07 · SC-04, SC-05 | Confirmar qué folio institucional figura en el comprobante de ventanilla y en los documentos de refrendo. El folio de envío del SGD se genera al registrar el envío. [Pendiente sobre folio](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#pend6>). | Ventanilla regional y archivo. | Sprint 1 |
| V-A08 · SE-05 | Confirmar los documentos con que se registra la sustitución autorizada de una persona de Guardabosques. | Área responsable de Guardabosques. | Sprint 2 |
| V-A10 · SC-18 | Confirmar quién integra y entrega los documentos a la instancia decisora, cuándo y qué acta o acuerdo se devuelve al expediente. | Secretaría técnica de la instancia correspondiente. | Sprints 1 y 2 |
| SC-22, NG-031 y NG-066 | Confirmar quién comprueba los requisitos y restricciones antes de la ministración, quién autoriza o ejecuta el pago y qué constancia queda en el SGD. | Finanzas y área ejecutora. | Sprint 1 |
| SC-23, NG-R06 | Confirmar qué evidencia acredita el cobro y quién la entrega en los casos abiertos de [V-T20(d)](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#V-T20>). En Guardabosques, la delegación recaba el acuse firmado de recibo del depósito. [Reglas de Guardabosques, §10.1 XV](<../Fuentes/Programas de apoyo/RO_2026_ProgramaEstatalGuardabosques.pdf#page=13>). | Finanzas y delegaciones regionales. | Sprint 1 para los programas de la entrega |
| NG-065 | La entrega usa el resultado autorizado que ya se comunicó por los canales institucionales. Queda pendiente cubrir en el SGD la notificación de la resolución final y sus motivos. | Área ejecutora y coordinación. | Sprint 1 |
| V-CMF-03, V-CMF-05 y V-CMF-06 · Mexbosque | Confirmar el acceso a metadatos de las capas, periodos disponibles y evidencias de las causas. [Fuentes de Mexbosque](<Análisis de apoyo/Analisis-de-Mexbosque.md#7-vacíos-y-siguientes-pasos>). | Equipo responsable de Mexbosque. | Sprint 1 |
