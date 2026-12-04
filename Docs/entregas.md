# Entregas de historias de usuario

Las primeras dos entregas cubren el flujo de **Pago por Servicios Ambientales Hidrológicos (PSAH)** y **Capturando Carbono (CC)** y presentan **Mexbosque** en la primera entrega. El tercer sprint adapta el flujo compartido a **Plantaciones Sustentables** y **Restauración Hidrológico-Forestal (RHF)**. [Historias de usuario](<historias de usuario.md>) · [Acuerdo de revisión con el profesor](Joni/Revisiones/REVISION_ARQUITECTURA_2026-11-30.md#pendientes-en-orden-de-trabajo)

## Alcance mínimo propuesto

**24 historias en total**. De ellas, 19 cubren el flujo que comparten ambos programas, una (HU-24) cubre el inventario de carbono y cuatro (HU-25 a HU-28) cubren Mexbosque. PSAH y CC comparten la recepción con acuse, el análisis cartográfico del predio, los dictámenes, la asignación, el contrato y la verificación con evidencia para el cierre. Se conservan las reglas de pago de cada programa. En PSAH se aplica el esquema 70/30. En CC se hace un pago único si la superficie aprobada es de hasta 5 ha, y dos ministraciones si la supera. [Funcionalidades por programa, §§2–3](<Joni/Programas de apoyo/FUNCIONALIDADES_por_programa.md#2-lo-que-hacen-todos-núcleo-común>) · [Tareas GIS, §3](Karina/Tareas_GIS_por_programa.md) · [Reglas de PSAH, p. 7](<Comun/Programas de apoyo/RO_2026_PagoServiciosAmbientales_Hidrológicos.pdf#page=7>) · [Reglas de CC, p. 7](<Comun/Programas de apoyo/RO_2026_CapturandoCarbono.pdf#page=7>)

El tercer sprint reutiliza las historias del flujo compartido y adapta sus reglas y formatos a los dos programas adicionales. El alcance se mantiene en 24 historias numeradas. [Funcionalidades por programa, §§3–4](<Joni/Programas de apoyo/FUNCIONALIDADES_por_programa.md#3-qué-piden-igual-y-qué-piden-diferente>) · [Catálogo de módulos](modulos.md)

## Entrega 1 · Lunes 7 de diciembre de 2026

**15 historias.** Recorrer un caso de PSAH desde la convocatoria hasta el registro del primer pago. La entrega incluye el expediente, el polígono, los dictámenes, la asignación y el contrato. Este recorrido sirve de base para Capturando Carbono en la segunda entrega. También se presentan las cuatro historias de Mexbosque: consulta de tipos de vegetación, comparación entre periodos, cuantificación de cambios de superficie y consulta de sus causas documentadas.

| ID de HU | Título                                      | Servicio     | Módulo |
| -------- | -------------------------------------------- | ------------ | ------- |
| HU-01    | Borrador de convocatoria                     | SC-02        | MOD-01  |
| HU-02    | Publicación de convocatoria                 | SC-50        | MOD-01  |
| HU-03    | Consulta de convocatorias vigentes           | SC-03        | MOD-01  |
| HU-04    | Envío de solicitud y comprobante            | SC-04        | MOD-02  |
| HU-05    | Revisión, expediente y faltantes            | SC-05, SC-55 | MOD-02  |
| HU-19    | Polígonos y cruce con mapas                 | SC-38, SC-40 | MOD-09  |
| HU-20    | Levantamiento del poligonal en campo         | SC-51        | MOD-09  |
| HU-06    | Dictaminación jurídica y técnica          | SC-15, SC-16 | MOD-03  |
| HU-07    | Paquete de dictámenes y listas del programa | SC-17, SC-18 | MOD-03  |
| HU-08    | Formalización del contrato                  | SC-19        | MOD-04  |
| HU-09    | Ministraciones y registro de cobro           | SC-22, SC-23 | MOD-04  |
| HU-25    | Consulta de tipos de vegetación              | SE-07        | MOD-14  |
| HU-26    | Comparación de vegetación entre periodos     | SE-08        | MOD-14  |
| HU-27    | Cuantificación de cambios de superficie      | SE-09        | MOD-14  |
| HU-28    | Consulta de causas documentadas              | SE-10        | MOD-14  |

### Pantallas para la primera entrega

[Lista de pantallas y referencias](Joni/Mockups/ENTREGA_1_PANTALLAS.md).

## Entrega 2 · Jueves 10 de diciembre de 2026

**9 historias adicionales.** Completar el seguimiento y cierre de PSAH y CC. Revisar las visitas y evidencias, el pago final cuando corresponda, el cierre, el padrón y el informe de resultados. Presentar un caso de incumplimiento con reintegro y reasignación. En CC, incorporar el inventario del predio como parte de la revisión técnica.

| ID de HU | Título                             | Servicio     | Módulo |
| -------- | ----------------------------------- | ------------ | ------- |
| HU-24    | Inventario de carbono del predio    | SE-06        | MOD-13  |
| HU-11    | Visitas en campo y sobrevivencia    | SC-27, SC-47 | MOD-05  |
| HU-12    | Revisión de evidencias y cobertura | SC-28        | MOD-05  |
| HU-13    | Incumplimientos y listado           | SC-30        | MOD-05  |
| HU-14    | Gestión de reintegros              | SC-24        | MOD-06  |
| HU-10    | Reasignación de recursos           | SC-25        | MOD-04  |
| HU-15    | Cierre del apoyo                    | SC-29        | MOD-06  |
| HU-16    | Cifras e informe de resultados      | SC-33, SC-34 | MOD-07  |
| HU-18    | Padrón y lista de espera           | SC-36        | MOD-07  |

## Entrega 3 · Lunes 14 de diciembre de 2026

**Plantaciones Sustentables y Restauración Hidrológico-Forestal (modalidad general).** Presentar un expediente de cada programa desde la convocatoria hasta el cierre del apoyo, con sus requisitos, reglas de pago, verificación de sobrevivencia y comprobantes de conclusión.

- **Plantaciones Sustentables.** Ajustar la elegibilidad y los polígonos (HU-06, HU-19 y HU-20). Incorporar la entrega de planta, el aviso de término, la verificación de al menos 50 % de sobrevivencia para mantenimiento y el formato de cumplimiento para el cierre (HU-09, HU-11 y HU-15).
- **Restauración Hidrológico-Forestal.** Ajustar la elegibilidad y los polígonos (HU-06, HU-19 y HU-20). Incorporar los vales de planta y registrar su recepción para el primer pago. Aplicar los umbrales de sobrevivencia por zona climática y usar el formato de verificación de conclusión (HU-09, HU-11 y HU-15).
- **Ambos programas.** Contemplar el reintegro por planta no establecida cuando corresponda (HU-14).

[Funcionalidades por programa, §3](<Joni/Programas de apoyo/FUNCIONALIDADES_por_programa.md#3-qué-piden-igual-y-qué-piden-diferente>) · [Tareas GIS, §3](Karina/Tareas_GIS_por_programa.md#3-qué-piden-igual-y-qué-piden-diferente)

## A tomar en cuenta

- **Resultado de la asignación.** HU-07 cubre el paquete de dictámenes y las listas. Falta ubicar en las historias la publicación de resultados antes de pasar al contrato. [Funcionalidades por programa, fila 1](<Joni/Programas de apoyo/FUNCIONALIDADES_por_programa.md#1-matriz-de-funcionalidades--programa>)
- **Aviso e informe de conclusión.** HU-15 cubre confirmar el cierre. Falta ubicar la recepción del aviso y del informe de actividades o la minuta que corresponda. [Cobertura de NG-067](modulos.md#cobertura-de-los-servicios) · [Funcionalidades por programa, §3](<Joni/Programas de apoyo/FUNCIONALIDADES_por_programa.md#3-qué-piden-igual-y-qué-piden-diferente>)
- **Alcance de HU-11.** Para PSAH y CC se presenta el registro de la visita de verificación (SC-27). La evaluación de sobrevivencia de planta (SC-47) se presenta en la tercera entrega con Plantaciones Sustentables y RHF. [Historias de usuario, MOD-05](<historias de usuario.md#mod-05--seguimiento-y-cumplimiento>)

Quedan para otra revisión HU-17 (requerimientos y evaluaciones externas), HU-21 (proyecto técnico RFI), HU-22 (estudios y certificación FSC) y HU-23 (Guardabosques). [Historias de usuario](<historias de usuario.md>)
