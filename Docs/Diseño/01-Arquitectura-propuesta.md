# Arquitectura del SGD PROBOSQUE

Propuesta de implementación derivada de los documentos de Alan y alineada con el catálogo y las historias consolidadas. La primera entrega incluye Capturando Carbono, PSAH, Manejo Forestal Sustentable y Mexbosque. Los servicios, sus momentos y su cobertura se consultan en [módulos](<../Pedidos por el profesor/02-Modulos-y-servicios.md>). Las acciones y perfiles se detallan en las [32 historias](<../Pedidos por el profesor/03-Historias-de-usuario.md>) y sus pruebas se organizan en el [plan de entregas](<../Pedidos por el profesor/04-Plan-de-sprints.md>).

## Capas y módulos

Una aplicación web con un servidor monolítico modular. Los módulos comparten los datos y documentos del trámite. La consulta territorial de Mexbosque accede a sus productos cartográficos y a la evidencia preparada para consulta pública.

| Capa | Responsabilidad | Herramientas propuestas por Alan |
| --- | --- | --- |
| Presentación | Mostrar convocatorias, solicitud y seguimiento, trámites internos, apoyos de la persona beneficiaria y la consulta pública de Mexbosque. | React |
| Lógica de negocio | Comprobar permisos, aplicar reglas por programa, modalidad y ejercicio, coordinar el trámite y resolver consultas geográficas. | Node.js y Express |
| Persistencia | Conservar personas, solicitudes, expedientes, apoyos, pagos, resultados, datos geográficos y referencias a sus documentos. | PostgreSQL y almacenamiento privado de archivos. La solución de almacenamiento queda por elegir. |

```mermaid
flowchart TB
    PUBLICO["Público y personas solicitantes"]
    BEN["Personas beneficiarias"]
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

La [matriz de historias × roles](<../Pedidos por el profesor/03-Historias-de-usuario.md#matriz-de-historias--roles>) indica el responsable principal, las consultas complementarias y el acceso técnico de administración. La lógica de negocio comprueba el permiso para la acción concreta y su ámbito, con programa, región, función o expediente según corresponda.

| Perfil | Acciones y ámbito |
| --- | --- |
| Público general | Consulta convocatorias vigentes y Mexbosque. Como solicitante, envía los documentos y recupera el comprobante o responde a requerimientos de su propio trámite con folio y clave privada. |
| Personal regional | Captura y coteja solicitudes para su delegación y las turna al área central. Atiende el Proyecto Técnico RFI y los reportes, bajas y sustituciones de Guardabosques conforme a su función y a las autorizaciones. |
| Personal central | Publica convocatorias autorizadas, integra expedientes y revisa restricciones y documentos. Interviene en contratos, evidencias, ministraciones, cierre y reportes según su función. Los permisos de dictaminación jurídica y técnica son distintos. |
| Personal técnico de campo | Levanta poligonales, documenta visitas y sobrevivencia y registra la evidencia del inventario de carbono en los predios asignados, según el programa. |
| Coordinador del programa | Prepara el borrador de la convocatoria, consulta dictámenes y ordena solicitudes para preparar las listas. Registra reasignaciones autorizadas y consulta avances y resultados de su programa. |
| Persona beneficiaria | Accede a sus apoyos y avisos, y responde a requerimientos de documentos de su expediente. La cuenta se vincula a la persona y al apoyo autorizado del programa y ejercicio correspondientes. |
| Administrador | Gestiona usuarios, permisos y configuración técnica. La operación de un trámite requiere la función operativa correspondiente. |

## Flujo de datos y documentos

| Momento | Entrada y resultado que deben quedar vinculados |
| --- | --- |
| Convocatoria y recepción | La convocatoria autorizada aporta programa, fechas y formatos. SC-04 registra la solicitud y sus anexos y emite el acuse al enviar, aunque el cotejo esté pendiente. El turno parte del municipio del predio y de la relación con la delegación prevista en la convocatoria. |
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
| V-A07 · SC-04, SC-05 | Acordar la relación entre folio de solicitud, expediente, programa y ejercicio. Verificar la correspondencia municipio–delegación de la convocatoria. [Pendiente sobre folio](<../Pedidos por el profesor/01-Tabla-de-necesidades.md#pend6>). | Equipo de implementación con ventanilla y archivo. | Sprint 1 |
| V-A08 · Planta y SE-05 | Confirmar qué documentos registran la entrega o reposición de planta y la sustitución de Guardabosques en las variantes del segundo sprint. | Áreas responsables de RHF, Plantaciones y Guardabosques. | Sprint 2 |
| V-A10 · SC-18 | Confirmar quién integra y entrega los documentos a la instancia decisora, cuándo y qué acta o acuerdo se devuelve al expediente. | Secretaría técnica de la instancia correspondiente. | Sprints 1 y 2 |
| V-A11 · SC-04, SC-51 | Confirmar cómo se configura el turno regional y si campo requiere consultar o capturar datos sin conexión. Si se requiere, acordar qué datos debe poder usar y cómo se registra el trabajo al restablecerse la conexión. | Ventanilla regional, personal técnico de campo y equipo de implementación. | Sprint 1 |
| SC-22, NG-031 y NG-066 | Confirmar quién comprueba los requisitos y restricciones antes de la ministración, quién autoriza o ejecuta el pago y qué constancia queda en el SGD. | Finanzas y área ejecutora. | Sprint 1 |
| NG-065 | La entrega usa el resultado autorizado que ya se comunicó por los canales institucionales. Queda pendiente cubrir en el SGD la notificación de la resolución final y sus motivos. | Área ejecutora y coordinación. | Sprint 1 |
| V-CMF-01 a V-CMF-06 · MOD-14 | Confirmar las capas comparables y sus metadatos, el método de superficies y las fuentes de evidencia causal accesibles al equipo. [Vacíos de Mexbosque](<Análisis de apoyo/Analisis-de-Mexbosque.md#7-vacíos-y-siguientes-pasos>). | Personal SIG y equipo de implementación. | Sprint 1 |
