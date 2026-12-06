# Arquitectura del SGD PROBOSQUE

Propuesta de implementación derivada de los documentos de Alan y alineada con el catálogo y las historias consolidadas. La primera entrega incluye Capturando Carbono, PSAH, Manejo Forestal Sustentable y Mexbosque. Los servicios, sus momentos y su cobertura se consultan en [módulos](<../Pedidos por el profesor/02-Modulos-y-servicios.md>). Los recorridos se detallan en las [32 historias](<../Pedidos por el profesor/03-Historias-de-usuario.md>) y sus pruebas se organizan en el [plan de entregas](<../Pedidos por el profesor/04-Plan-de-sprints.md>).

## Capas y módulos

Una aplicación web con un servidor monolítico modular. Los módulos comparten los datos y documentos del trámite. La consulta territorial de Mexbosque accede a sus productos cartográficos y a la evidencia preparada para consulta pública.

| Capa | Responsabilidad | Herramientas propuestas por Alan |
| --- | --- | --- |
| Presentación | Mostrar convocatorias, solicitud y seguimiento, trámites internos, apoyos de la persona beneficiaria y la consulta pública de Mexbosque. | React |
| Lógica de negocio | Comprobar permisos, aplicar reglas por programa, modalidad y ejercicio, coordinar el trámite y resolver consultas geográficas. | Node.js y Express |
| Persistencia | Conservar personas, solicitudes, expedientes, apoyos, pagos, resultados, datos geográficos y referencias a sus documentos. | PostgreSQL y almacenamiento privado de archivos. La solución de almacenamiento queda por elegir. |

```mermaid
flowchart TB
    PUBLICO["Público general"]
    SOL["Persona solicitante"]
    BEN["Persona beneficiaria"]
    INT["Personal interno"]

    subgraph APP["Monolito modular"]
        subgraph PRE["1. Presentación"]
            PORTAL["Convocatorias y seguimiento"]
            CUENTA["Portal de apoyos"]
            BANDEJA["Portal interno"]
            CONSULTA["Consulta pública territorial"]
        end

        subgraph LOG["2. Lógica de negocio"]
            ACCESO["Acceso y permisos<br/>Trámite propio o función asignada"]
            CONV["MOD-01 · Convocatorias"]
            CICLO["MOD-02 a MOD-06<br/>Recepción, evaluación, formalización, seguimiento y cierre"]
            TRANS["MOD-07 · Reportes y evaluación<br/>MOD-09 · Análisis geográfico del predio"]
            VAR["MOD-10 a MOD-13<br/>RFI, estudios y certificación, Guardabosques y carbono"]
            MEX["MOD-14 · Mexbosque<br/>Vegetación, comparación, superficies y evidencia"]
        end

        subgraph DAT["3. Persistencia"]
            BD[("Datos de los programas")]
            DOC[("Archivos de los expedientes")]
            CAPAS[("Capas, fechas y fuentes de Mexbosque")]
        end
    end

    PUBLICO --> PORTAL & CONSULTA
    SOL --> PORTAL
    BEN --> CUENTA
    INT --> BANDEJA
    PORTAL -->|Convocatorias vigentes| CONV
    PORTAL -->|Envío y seguimiento propio| ACCESO
    CUENTA & BANDEJA --> ACCESO
    ACCESO --> CONV & CICLO & TRANS & VAR
    CONSULTA --> MEX
    CONV --> CICLO
    CICLO <--> TRANS
    CICLO <--> VAR
    CONV & CICLO & TRANS & VAR --> BD
    CICLO & TRANS & VAR --> DOC
    MEX --> CAPAS
```

## Roles y permisos

Esta sección define los perfiles y los permisos que se usan en todo el SGD. Cada acción interna se limita a la función asignada y al programa, la delegación, el ejercicio o el expediente que corresponda.

| Perfil | Quién actúa y dónde tiene acceso |
| --- | --- |
| Público general | Quien consulta una convocatoria vigente o los datos públicos de Mexbosque. |
| Persona solicitante | Quien presenta una solicitud. Para recuperar el comprobante, consultar su solicitud o responder a un requerimiento del trámite usa el folio de envío del SGD y la clave privada. |
| Persona beneficiaria | Quien tiene un apoyo autorizado y una cuenta vinculada a ese apoyo, programa y ejercicio. Consulta sus avisos y atiende requerimientos de su expediente. |
| Personal regional | Personal de la Delegación Regional Forestal que atiende los trámites de su región. El cotejo inicial se hace en ventanilla. |
| Personal central | Personal del área central que interviene según su función asignada, por ejemplo Jurídico, dictaminación técnica, archivo o el área responsable del programa. |
| Personal técnico de campo | Personal comisionado para levantamientos y verificaciones en los predios asignados. |
| Coordinador del programa | Personal que prepara la convocatoria y coordina, registra o consulta resultados dentro del programa a su cargo. |
| Administrador | Personal que gestiona cuentas, permisos y configuración técnica. Para intervenir en un trámite se requiere la función operativa correspondiente. |

La convocatoria y las reglas usan «persona solicitante» para el trámite. El término incluye también los núcleos agrarios y las personas jurídico colectivas en los casos previstos por el programa. [Convocatoria, pp. 4 y 11](<../Fuentes/Programas de apoyo/CONVOCATORIA_2026_Programas_Apoyo.pdf#page=4>) · [Reglas de Manejo Forestal Sustentable, p. 6](<../Fuentes/Programas de apoyo/RO_2026_ManejoForestalSustentable.pdf#page=6>).

### Permisos por historia y servicio

| Historia y servicio | Perfil y función | Acción y ámbito |
| --- | --- | --- |
| HU-01 · SC-02 | Coordinador del programa | Crear y editar el borrador de la convocatoria de su programa. |
| HU-02 · SC-50 | Personal central · publicación | Publicar la convocatoria autorizada de los programas asignados. |
| HU-03 · SC-03 | Público general | Consultar convocatorias vigentes y descargar documentos públicos. |
| HU-04 · SC-04 | Persona solicitante | Presentar su solicitud. Al registrar el envío, el SGD genera el folio de envío y emite el comprobante de recepción. La persona solicitante puede recuperarlo con ese folio y la clave privada. |
| HU-04 · SC-04 | Personal regional · ventanilla | Capturar y registrar una solicitud recibida en su delegación. |
| HU-05 · SC-05 | Personal regional · ventanilla | Cotejar las solicitudes de su delegación y turnarlas al área central. |
| HU-06 · SC-05, SC-55 | Personal central · integración | Integrar expedientes asignados, consultar aspirantes, comprobar restricciones y avisar de los documentos faltantes. |
| HU-06 · SC-05 | Personal central · archivo | Reclasificar expedientes en el ámbito de archivo asignado y conservar el historial. |
| HU-06 · SC-55 | Persona solicitante | Consultar el aviso de faltantes de su propia solicitud. La respuesta se entrega mediante SC-07. |
| HU-07 · SC-15 | Personal central · función jurídica | Registrar el dictamen jurídico de la solicitud asignada. |
| HU-08 · SC-16 | Personal central · función técnica | Registrar la evaluación y el dictamen técnico de la solicitud asignada. |
| HU-09 · SC-17, SC-18 | Coordinador del programa | Consultar los dictámenes e informes y preparar las listas de su programa conforme al resultado autorizado. |
| HU-09 · SC-18 | Personal central | Consultar dictámenes e informes de los expedientes a su cargo. La responsabilidad de integrar y entregar el paquete a la instancia correspondiente queda por confirmar en V-A10. |
| HU-10 · SC-19 | Personal central · formalización | Registrar el contrato, su formalización y los cambios autorizados del apoyo asignado. |
| HU-11 · SC-22, SC-23 | Personal central · trámite de ministración | Verificar requisitos, calcular y tramitar la ministración, emitir su aviso y registrar el cobro con su comprobante. La autorización y la ejecución de la dispersión quedan [por confirmar](#decisiones-pendientes). |
| HU-11 · SC-22 | Persona beneficiaria | Consultar el aviso de ministración de su propio apoyo. |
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

| Momento | Entrada y resultado que deben quedar vinculados |
| --- | --- |
| Convocatoria y recepción | La convocatoria autorizada aporta programa, fechas y formatos. SC-04 registra la solicitud y sus anexos. Al registrar el envío, genera el folio de envío del SGD y emite el comprobante de recepción con ese folio, aunque el cotejo esté pendiente. El mismo comprobante se puede recuperar con el folio de envío y la clave privada. El turno parte del municipio del predio y de la relación con la delegación prevista en la convocatoria. |
| Cotejo e integración | Ventanilla deja el resultado del cotejo de la solicitud. El área central integra los documentos, registra su validación y las restricciones y emite el aviso de faltantes que corresponda. SC-07 conserva el documento entregado o corregido asociado al requerimiento y lo devuelve a la revisión que lo pidió, también durante el seguimiento. |
| Dictámenes y asignación | Jurídico registra su dictamen y el personal técnico registra el suyo cuando aplica. El coordinador reúne los insumos y organiza las listas de beneficiarios, espera y solicitudes rechazadas conforme al resultado autorizado. El expediente conserva el acuerdo o resultado recibido de la instancia que decide. |
| Formalización y ministración | Se parte de un resultado autorizado y comunicado. Se vinculan el contrato firmado, los datos bancarios, los requisitos de la ministración, el aviso y el acuse o póliza de cobro. El trámite conserva la evidencia de la autorización o ejecución emitida por quien tenga esa atribución. |
| Seguimiento y cierre | La visita inicial, la visita de verificación, los informes y la evidencia de cumplimiento se registran en el momento que les corresponde. Se aplica el documento de cierre exigible por programa y se conservan los acuerdos, avisos y comprobantes de reintegro cuando procede. Los reportes del ejercicio se obtienen de esos movimientos. |
| Mexbosque | Una consulta usa el territorio, las capas y los periodos elegidos. La comparación y las cifras se calculan sobre el área común comparable. Cada causa presentada incluye la evidencia asociada a su lugar y periodo. En ausencia de respaldo se muestra «causa no determinada». [Fuentes y criterios de cálculo](<Análisis de apoyo/Analisis-de-Mexbosque.md>). |

## Decisiones pendientes

Los IDs V-A conservan la referencia del análisis de Alan. Las personas o áreas de la tabla indican a quién corresponde validar el dato o la decisión antes de dar por cubierta la función. Las pruebas se siguen en el [checklist de implementación](02-Checklist-de-implementacion.md).

| ID o referencia | Decisión y evidencia para cerrarla | Validación | Entrega afectada |
| --- | --- | --- | --- |
| V-A01 · SC-04, SC-05 | Cotejar el acuse web con el comprobante de la convocatoria. Confirmar firma y sello, momento de apertura del expediente y asiento de una solicitud devuelta. | Equipo de implementación con ventanilla regional y área ejecutora. | Sprint 1 |
| V-A02 · SC-07 | Confirmar plazo y evento de cómputo por etapa y programa. Distinguir el plazo para notificar del plazo para complementar, en particular en la segunda revisión y en Guardabosques. [V-T19](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#V-T19>). | Área ejecutora de cada programa. | Sprints 1 y 2 |
| V-A03 · SC-24 | Confirmar la cuenta de reintegro de PSAH para el caso concreto antes de emitir o registrar el requerimiento. [V-T14](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#V-T14>). | Finanzas y Jurídico. | Sprints 1 y 3 |
| V-A04 · SC-29, NG-067 | Identificar la evidencia de conclusión, quién recibe el aviso y quién confirma la graduación por programa. En FSC, verificar por separado el documento del segundo pago y la evidencia de cierre. [Mapa de formatos](<Análisis de apoyo/Revisiones-y-formatos.md>). | Área responsable del programa y delegación. | Sprints 1 y 2 |
| V-A05 · SE-06 | Acordar si el inventario de CC se captura por variables y sitios de muestreo o se adjunta como reporte. | Área técnica de Capturando Carbono. | Sprint 1 |
| V-A06 y V-A09 · MOD-09 | Confirmar capas autorizadas, formatos, responsable de actualización y mecanismo de consulta o intercambio. Verificar el acceso al expediente durante una visita. [Tareas GIS](<Análisis de apoyo/Tareas-geograficas-por-programa.md>). | Personal SIG y personal de campo. | Sprints 1 y 2 |
| V-A07 · SC-04, SC-05 | Acordar la correspondencia del folio de envío del SGD con el folio institucional de solicitud, el expediente, el programa y el ejercicio. El folio de envío se genera al registrar el envío. Verificar la correspondencia municipio–delegación de la convocatoria. [Pendiente sobre folio](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#pend6>). | Equipo de implementación con ventanilla y archivo. | Sprint 1 |
| V-A08 · SE-05 | Confirmar los documentos con que se registra la sustitución autorizada de una persona de Guardabosques. | Área responsable de Guardabosques. | Sprint 2 |
| V-A10 · SC-18 | Confirmar quién integra y entrega los documentos a la instancia decisora, cuándo y qué acta o acuerdo se devuelve al expediente. | Secretaría técnica de la instancia correspondiente. | Sprints 1 y 2 |
| V-A11 · SC-04, SC-51 | Confirmar cómo se configura el turno regional y si campo requiere consultar o capturar datos sin conexión. Si se requiere, acordar qué datos debe poder usar y cómo se registra el trabajo al restablecerse la conexión. | Ventanilla regional, personal técnico de campo y equipo de implementación. | Sprint 1 |
| SC-22, NG-031 y NG-066 | Confirmar quién comprueba los requisitos y restricciones antes de la ministración, quién autoriza o ejecuta el pago y qué constancia queda en el SGD. | Finanzas y área ejecutora. | Sprint 1 |
| NG-065 | La entrega usa el resultado autorizado que ya se comunicó por los canales institucionales. Queda pendiente cubrir en el SGD la notificación de la resolución final y sus motivos. | Área ejecutora y coordinación. | Sprint 1 |
| V-CMF-01 a V-CMF-06 · MOD-14 | Confirmar las capas comparables y sus metadatos, el método de superficies y las fuentes de evidencia causal accesibles al equipo. [Vacíos de Mexbosque](<Análisis de apoyo/Analisis-de-Mexbosque.md#7-vacíos-y-siguientes-pasos>). | Personal SIG y equipo de implementación. | Sprint 1 |
