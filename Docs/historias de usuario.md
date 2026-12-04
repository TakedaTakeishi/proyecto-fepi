# Historias de usuario

## MOD-01 · Convocatorias

| ID de HU | Servicio asociado | Título breve                       | Historia                                                                                                                                                                                                                      |
| -------- | ----------------- | ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HU-01    | SC-02             | Borrador de convocatoria           | Como coordinador del programa, deseo crear y editar el borrador de una convocatoria (título, programa, fechas de inicio y fin, archivo de la convocatoria y documentos adjuntos), a fin de preparar la apertura del programa. |
| HU-02    | SC-50             | Publicación de convocatoria        | Como personal central, deseo publicar la convocatoria autorizada (archivo de la convocatoria, reglas de operación, formatos descargables y fecha de publicación), a fin de ponerla oficialmente a disposición del público.    |
| HU-03    | SC-03             | Consulta de convocatorias vigentes | Como público general, deseo consultar las convocatorias vigentes (sinopsis, fechas de inicio, fin de vigencia y documentos descargables), a fin de conocer los requisitos para participar.                                    |

## MOD-02 · Recepción e integración

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-04 | SC-04 | Envío de solicitud y comprobante | Como público general, deseo enviar mi solicitud con sus documentos (datos del solicitante y segunda persona beneficiaria, municipio del predio y anexos) y recibir el comprobante al registrar el envío, con opción de recuperarlo posteriormente mediante folio y clave privada, a fin de iniciar mi trámite y acreditar la entrega. |
| HU-05 | SC-05 | Revisión inicial en ventanilla | Como personal regional, deseo revisar en ventanilla las solicitudes recibidas (lista de verificación de documentos como identificación, CURP y actas, y coincidencia de datos) y turnarlas al área central, a fin de validar que la entrega inicial corresponda a lo solicitado. |
| HU-06 | SC-05, SC-55 | Integración de expedientes y faltantes | Como personal central, deseo integrar o reclasificar expedientes con su historial, revisar la lista de aspirantes, verificar restricciones activas (Listado de Incumplidos y sanciones) y notificar documentos faltantes, a fin de turnar a evaluación solo los expedientes completos y ordenados. |
| HU-32 | SC-07 | Entrega o corrección de documentos | Como solicitante o beneficiario, quiero agregar o corregir un documento solicitado para atender el requerimiento (por ejemplo, entregar una identificación faltante, reemplazar un acta ilegible o corregir un informe de actividades observado). |

El documento queda asociado al requerimiento y vuelve a la revisión que lo pidió. [SC-07 · Complementación del expediente](Alan/Arquitectura_y_matriz_de_servicios.md#3-catálogo-general-de-servicios)

## MOD-03 · Evaluación y asignación

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-07 | SC-15 | Dictaminación jurídica | Como personal central con función jurídica, deseo registrar el dictamen jurídico de cada solicitud (documentación de propiedad o posesión, representación legal, resultado de procedencia, fundamentos y motivos), a fin de determinar si cumple los requisitos legales del programa. |
| HU-08 | SC-16 | Dictaminación técnica | Como personal central con función técnica, deseo registrar el dictamen técnico de cada solicitud (criterios de elegibilidad, evidencias de campo y gabinete, puntaje normativo cuando aplique y resultado de procedencia), a fin de respaldar la clasificación preliminar del predio como factible o no factible. |
| HU-09 | SC-17, SC-18 | Paquete de dictámenes y listas del programa | Como coordinador del programa, deseo revisar el paquete de dictámenes e informes y ordenar las solicitudes para generar las listas de beneficiarios, de espera y de solicitudes rechazadas, a fin de respaldar la asignación del apoyo conforme al presupuesto disponible. |

## MOD-04 · Contratos y apoyos

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-10 | SC-19 | Registro del contrato | Como personal central, deseo registrar y formalizar los contratos de adhesión (superficie aprobada, validación jurídica, firmas, datos bancarios y cambios o adendos autorizados), a fin de respaldar legalmente el otorgamiento del apoyo. |
| HU-11 | SC-22, SC-23 | Ministraciones y registro de cobro | Como personal central, deseo verificar requisitos previos, calcular y dispersar cada ministración con su aviso y registrar su cobro (fecha, monto y acuse o póliza), a fin de entregar el recurso conforme a las reglas y comprobar su recepción. |
| HU-12 | SC-25 | Reasignación de recursos | Como coordinador del programa, deseo registrar el acuerdo del comité y aplicar las reasignaciones (monto no ejercido y solicitudes factibles de la lista de espera), a fin de aprovechar los recursos disponibles dentro del mismo ejercicio. |

## MOD-05 · Seguimiento y cumplimiento

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-13 | SC-27 | Visita de verificación en campo | Como personal técnico (campo), deseo registrar la visita de verificación en campo (levantamiento o revisión del polígono, fotografías georreferenciadas, fecha, asistentes, observaciones y minuta firmada), a fin de dejar constancia en el expediente del cumplimiento en el predio. |
| HU-14 | SC-47 | Evaluación de sobrevivencia de planta | Como personal técnico (campo), deseo registrar los resultados de la evaluación de sobrevivencia de planta (datos de muestreo, porcentaje obtenido, fotografías y acta firmada), a fin de comprobar el establecimiento y preservación exigidos por el programa. |
| HU-15 | SC-28 | Revisión de evidencias y cobertura | Como personal central, deseo revisar las evidencias de las visitas (polígono, fotografías y minutas) y los cambios de cobertura o uso de suelo al comparar mapas del predio, a fin de verificar el cumplimiento de los compromisos durante el apoyo. |
| HU-16 | SC-30 | Incumplimientos y listado | Como personal central, deseo registrar incumplimientos, suspensiones o bajas (causal, evidencia y aviso con motivos a la persona beneficiaria) y actualizar las altas o exclusiones del Listado de Incumplidos, a fin de sancionar omisiones y evitar nuevos apoyos a personas incumplidas. |

## MOD-06 · Cierre y reintegros

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-17 | SC-24 | Gestión de reintegros | Como personal central, deseo registrar el requerimiento de reintegro (acuerdo del comité, motivo, monto o valor de planta y cuenta bancaria de devolución), emitir el aviso y adjuntar el comprobante del depósito, a fin de dar seguimiento a la recuperación de los recursos. |
| HU-18 | SC-29 | Graduación (cierre del apoyo) | Como personal central, deseo confirmar la graduación de la persona beneficiaria tras verificar los compromisos cumplidos (actividades realizadas, informes finales o minutas, visitas y pagos concluidos), a fin de dar por concluido formalmente el apoyo. |

## MOD-07 · Reportes y evaluación

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-19 | SC-33, SC-34 | Cifras e informe de resultados | Como personal central, deseo generar cifras y cortes fechados de ejecución (beneficiarios, superficies y montos por programa) e integrar los informes periódicos y de cierre, a fin de presentar los avances y resultados del programa. |
| HU-20 | SC-35, SC-37 | Requerimientos y evaluaciones externas | Como personal central, deseo registrar y dar seguimiento a requerimientos institucionales (instancia, fecha límite y constancia de entrega) y a evaluaciones externas (hallazgos y atención), a fin de atenderlos a tiempo y conservar constancia de cumplimiento. |
| HU-21 | SC-36 | Padrón y lista de espera | Como personal central, deseo integrar, actualizar y consultar el padrón de beneficiarios (asignaciones, bajas y sustituciones) y la lista de espera, a fin de mantener vigente el registro oficial de cada ejercicio. |

## MOD-09 · Análisis geográfico

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-22 | SC-38, SC-40 | Polígonos y cruce con mapas | Como personal central, deseo registrar la ubicación y polígonos del predio (formato, superficie y comparación con ejercicios previos en refrendos) y cruzarlos contra mapas de referencia (zonas elegibles, traslapes e incendios), a fin de verificar su validez y elegibilidad. |
| HU-23 | SC-51 | Levantamiento inicial de la poligonal en campo | Como personal técnico (campo), deseo levantar en campo la poligonal del predio (coordenadas de vértices, superficie medida, fotografías georreferenciadas, fecha y firma), a fin de completar el expediente y definir con precisión el área sujeta al apoyo. |

## MOD-10 · Proyectos de restauración integral

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-24 | SE-01 | Seguimiento al Proyecto Técnico RFI | Como personal regional, deseo registrar y dar seguimiento al Proyecto Técnico RFI (modalidad, etapas anuales, cartografía, avances y modificaciones autorizadas), a fin de controlar la ejecución plurianual del predio. |

## MOD-11 · Estudios y certificación forestal

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-25 | SE-02, SE-03 | Estudios técnicos y certificación FSC | Como personal central, deseo registrar y dar seguimiento a los Estudios Técnicos Forestales (prestador, bitácora o autorización) y a los documentos de certificación FSC (solicitud o plan de auditoría y constancias), a fin de verificar el cumplimiento de los requisitos del programa. |

## MOD-12 · Operación de Guardabosques

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-26 | SE-04, SE-05 | Operación de Guardabosques | Como personal regional, deseo registrar los reportes mensuales de actividades (incluyendo Anexo Técnico con fotografías georreferenciadas cuando aplique), las evaluaciones internas y las bajas o sustituciones aprobadas por el CASPEG, a fin de respaldar los pagos y mantener la continuidad de la vigilancia. |

## MOD-13 · Evaluación de carbono del predio

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-27 | SE-06 | Inventario de carbono del predio | Como personal técnico (campo), deseo registrar y consultar el inventario de carbono del predio (sitios de muestreo y variables o reporte correspondiente), a fin de contar con el respaldo técnico requerido por el programa. |

## MOD-14 · Mexbosque

| ID de HU | Servicio asociado | Título breve | Historia |
| -------- | ----------------- | ------------ | -------- |
| HU-28 | SE-07 | Consulta de tipos de vegetación | Como público general, deseo consultar los tipos de vegetación presentes en un territorio seleccionado (zona y especies o estratos registrados), a fin de conocer su composición vegetal. |
| HU-29 | SE-08 | Comparación de vegetación entre periodos | Como público general, deseo comparar la distribución de la vegetación entre periodos identificados (territorio y fechas seleccionadas), a fin de reconocer sus diferencias en el territorio. |
| HU-30 | SE-09 | Cuantificación de cambios de superficie | Como público general, deseo cuantificar los cambios de superficie de la vegetación y los usos del suelo entre periodos seleccionados (superficie inicial, final y variación), a fin de conocer cuánto aumentó o disminuyó cada cobertura. |
| HU-31 | SE-10 | Consulta de causas documentadas | Como público general, deseo consultar las causas documentadas de los cambios de superficie observados (área, periodo y evidencia registrada), a fin de comprender los motivos de esas variaciones. |

Las historias HU-28 a HU-31 corresponden, en ese orden, a las [necesidades C-01 a C-04](modulos.md#necesidades-del-módulo-mexbosque).

## Matriz de historias × servicios

| Historia | SC-02 | SC-03 | SC-50 | SC-04 | SC-05 | SC-55 | SC-07 | SC-15 | SC-16 | SC-17 | SC-18 | SC-19 | SC-22 | SC-23 | SC-25 | SC-27 | SC-28 | SC-30 | SC-47 | SC-24 | SC-29 | SC-33 | SC-34 | SC-35 | SC-36 | SC-37 | SC-38 | SC-40 | SC-51 | SE-01 | SE-02 | SE-03 | SE-04 | SE-05 | SE-06 | SE-07 | SE-08 | SE-09 | SE-10 |
| -------- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- |
| HU-01 | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-02 | | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-03 | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-04 | | | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-05 | | | | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-06 | | | | | X | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-07 | | | | | | | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-08 | | | | | | | | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-09 | | | | | | | | | | X | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-10 | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-11 | | | | | | | | | | | | | X | X | | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-12 | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | | | | | | | |
| HU-13 | | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | | | | | | |
| HU-14 | | | | | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | | | |
| HU-15 | | | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | | | | | |
| HU-16 | | | | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | | | | |
| HU-17 | | | | | | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | | |
| HU-18 | | | | | | | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | | | | | |
| HU-19 | | | | | | | | | | | | | | | | | | | | | | X | X | | | | | | | | | | | | | | | | |
| HU-20 | | | | | | | | | | | | | | | | | | | | | | | | X | | X | | | | | | | | | | | | | |
| HU-21 | | | | | | | | | | | | | | | | | | | | | | | | | X | | | | | | | | | | | | | | |
| HU-22 | | | | | | | | | | | | | | | | | | | | | | | | | | | X | X | | | | | | | | | | | |
| HU-23 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | | | | | | | | | | |
| HU-24 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | | | | | | | | | |
| HU-25 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | X | | | | | | | |
| HU-26 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | X | | | | | |
| HU-27 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | | | | |
| HU-28 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | | | |
| HU-29 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | | |
| HU-30 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X | |
| HU-31 | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | X |
| HU-32 | | | | | | | X | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | | |

## Matriz de historias × roles

**P** indica el rol principal. **C** indica acceso complementario o de consulta. **A** indica acceso técnico de administración. El personal regional atiende los trámites en las delegaciones; el personal central realiza la gestión institucional y de gabinete; el personal técnico (campo) efectúa los levantamientos y verificaciones en campo. En HU-07 y HU-08, el acceso principal corresponde a personal central con funciones de dictaminación jurídica y técnica, respectivamente. En HU-32, el acceso de Público general corresponde a la persona solicitante para su propio trámite.

| Historia | Administrador | Personal regional | Personal central | Personal técnico (campo) | Coordinador del programa | Beneficiario | Público general |
| -------- | ------------- | ----------------- | ---------------- | ------------------------ | ------------------------ | ------------ | --------------- |
| HU-01 | A | | | | P | | |
| HU-02 | A | | P | | | | |
| HU-03 | A | | | | | | P |
| HU-04 | A | | | | | | P |
| HU-05 | A | P | | | | | |
| HU-06 | A | | P | | | | C |
| HU-07 | A | | P | | | | |
| HU-08 | A | | P | | | | |
| HU-09 | A | | C | | P | | |
| HU-10 | A | | P | | | | |
| HU-11 | A | | P | | | C | |
| HU-12 | A | | | | P | | |
| HU-13 | A | | | P | | | |
| HU-14 | A | | | P | | | |
| HU-15 | A | | P | | C | | |
| HU-16 | A | | P | | | C | |
| HU-17 | A | | P | | | C | |
| HU-18 | A | | P | | | | |
| HU-19 | A | | P | | C | | |
| HU-20 | A | | P | | | | |
| HU-21 | A | | P | | C | | |
| HU-22 | A | | P | | | | |
| HU-23 | A | | | P | | | |
| HU-24 | A | P | | | | | |
| HU-25 | A | | P | | | | |
| HU-26 | A | P | C | | | | |
| HU-27 | A | | | P | | | |
| HU-28 | A | | | | | | P |
| HU-29 | A | | C | | | | P |
| HU-30 | A | | C | | | | P |
| HU-31 | A | | C | | | | P |
| HU-32 | A | | | | | P | P |
