# Historias de usuario — Seguimiento, cierre, reportes y análisis geográfico

**Responsable:** Karina · **Alcance:** MOD-05 (sin SC-47), MOD-06, MOD-07 y MOD-09 · **14 historias** (antes 19)

**Base:** `Docs/modulos.md` en `main`, commit `c4e10c8` (1-dic-2026): tabla 2.3, roles y accesos, y matriz de necesidades × servicios.

**Formato:** «Como [rol], deseo [acción], a fin de [finalidad]», con los datos esenciales dentro de la acción (revisión del 30-nov, `Docs/Joni/REVISION_ARQUITECTURA_2026-11-30.md`).

**Roles:** todas las historias usan el perfil *Personal operativo* de la tabla «Roles y accesos» de `Docs/modulos.md`, que tiene acceso a los 13 servicios de este bloque. Entre paréntesis va la función, y solo se usan funciones que `modulos.md` ya define dentro de ese perfil: personal de campo, personal técnico, Jurídico, personal SIG y área responsable. `modulos.md` asigna expresamente a Jurídico el reintegro (SC-24) y el Listado de Incumplidos (SC-30), al personal SIG los servicios SC-38 y SC-40, y al personal de campo la captura de la poligonal (SC-51). En SC-27, SC-28, SC-29 y SC-30 (registro del incumplimiento) se usa la función más cercana de esa lista. Para SC-33 a SC-37, `modulos.md` dice que «cada acción se limita al personal responsable de la información», así que la historia no agrega función.

**IDs:** se conservan los IDs originales para no perder la relación con los mockups de `Docs/Joni/Mockups/`. Cuando una historia absorbió a otra, se indica entre paréntesis.

---

## MOD-05 · Seguimiento y cumplimiento

| ID de HU | Servicio asociado | Título breve | Historia |
|---|---|---|---|
| HU-K01 | SC-27 | Registrar la visita de verificación en campo | Como personal operativo (personal de campo), deseo registrar la visita de verificación de un predio con su fecha, asistentes, observaciones, fotografías georreferenciadas y la minuta o el formato firmado, a fin de dejar constancia en el expediente de lo que se verificó. |
| HU-K02 (incluye K03) | SC-28 | Revisar la evidencia de las visitas y los cambios de cobertura | Como personal operativo (personal técnico), deseo consultar mis pendientes de revisión, revisar la evidencia de cada visita y los cambios de cobertura o de uso del suelo del predio durante el apoyo, y registrar el resultado de mi revisión, a fin de validar la verificación y detectar si se alteró la cobertura comprometida. |
| HU-K04 | SC-30 | Registrar un incumplimiento y notificar sus motivos | Como personal operativo (personal técnico), deseo registrar un incumplimiento, suspensión o baja con su causal, evidencia y medida aplicada, y emitir el aviso con sus motivos a la persona beneficiaria, a fin de asentarlo en el expediente y que la persona conozca sus motivos. |
| HU-K05 | SC-30 | Dar de alta o excluir a una persona del Listado de Incumplidos | Como personal operativo (Jurídico), deseo dar de alta en el Listado de Incumplidos a quien fue dado de baja por incumplimiento y excluir a quien compruebe que cumplió sus obligaciones, a fin de que no se otorguen recursos a quien figura en el listado. |

## MOD-06 · Cierre y reintegros

| ID de HU | Servicio asociado | Título breve | Historia |
|---|---|---|---|
| HU-K06 (incluye K07) | SC-24 | Gestionar el reintegro de un apoyo | Como personal operativo (Jurídico), deseo registrar el requerimiento de reintegro con su motivo, monto o valor de la planta no establecida y la cuenta que indique Finanzas, emitir el aviso a la persona beneficiaria y adjuntar el comprobante cuando reintegre, a fin de dar por atendido el reintegro con su soporte. |
| HU-K09 | SC-29 | Confirmar el cierre del apoyo | Como personal operativo (área responsable del programa), deseo registrar la fecha del aviso de término y el informe final o la minuta cuando el programa los pida, y confirmar el cierre del apoyo cuando se cumplieron los compromisos o el ajuste autorizado, a fin de dejar constancia del cierre para el refrendo y las convocatorias siguientes. |

## MOD-07 · Reportes y evaluación

| ID de HU | Servicio asociado | Título breve | Historia |
|---|---|---|---|
| HU-K10 | SC-33 | Generar las cifras de ejecución del ejercicio | Como personal operativo, deseo generar las cifras de ejecución por ejercicio y programa con su fecha de corte, a fin de reunir cifras confiables para los informes. |
| HU-K11 | SC-34 | Integrar los informes de resultados | Como personal operativo, deseo integrar y revisar los informes periódicos y de cierre de resultados a partir de los cortes de cifras, a fin de presentar los avances y resultados de los programas a la Dirección General. |
| HU-K12 | SC-35 | Controlar las entregas de información | Como personal operativo, deseo registrar cada requerimiento de información de una instancia estatal o de fiscalización con su área responsable y fecha límite, y darle seguimiento hasta su constancia de entrega, a fin de controlar qué se entregó, a quién y cuándo. |
| HU-K13 (incluye K14) | SC-36 | Integrar y consultar el padrón | Como personal operativo, deseo integrar y actualizar el padrón de personas beneficiarias de cada programa a partir de las asignaciones autorizadas, con sus bajas y sustituciones, y consultarlo junto con la lista de espera, a fin de integrar el padrón final y saber quién podría recibir recursos reasignados. |
| HU-K15 | SC-37 | Dar seguimiento a una evaluación externa | Como personal operativo, deseo registrar cada evaluación externa con su instancia evaluadora, la información entregada y sus hallazgos, y dar seguimiento a su atención, a fin de atender los hallazgos de cada evaluación. |

## MOD-09 · Análisis geográfico

| ID de HU | Servicio asociado | Título breve | Historia |
|---|---|---|---|
| HU-K16 (incluye K17) | SC-38 | Registrar el polígono y la cartografía del predio | Como personal operativo (personal SIG), deseo registrar la ubicación, el polígono y la cartografía del predio en su expediente, comprobando formato, sistema de referencia y rangos de superficie del programa, y en los refrendos ver la comparación con el polígono del ejercicio anterior, a fin de que la geometría del predio sea un dato confiable del expediente. |
| HU-K18 (incluye K19) | SC-40 | Revisar zonas, traslapes e incendios | Como personal operativo (personal SIG), deseo comparar el polígono del predio con los mapas de referencia de su programa para saber si está en zona elegible o prioritaria y, cuando el programa lo pida, si se traslapa con otros apoyos o con áreas afectadas por incendios, a fin de compulsar el polígono con la información geoespacial institucional. |
| HU-K20 | SC-51 | Levantar la poligonal en campo | Como personal operativo (personal de campo), deseo capturar en campo los vértices del polígono con GPS, fotografías georreferenciadas y la superficie medida, a fin de contar con la superficie verificada en campo y georreferenciada como dato definitivo. |

---

## Matriz servicios × historias (este bloque)

El profesor pidió esta segunda matriz para ver qué historias implementan cada servicio. Cada servicio del bloque tiene al menos una historia y ninguna historia queda sin servicio.

| Servicio | Módulo | Historias | Total |
|---|---|---|---|
| SC-27 Registrar visitas | MOD-05 | HU-K01 | 1 |
| SC-28 Revisar evidencias | MOD-05 | HU-K02 | 1 |
| SC-30 Incumplimientos y Listado | MOD-05 | HU-K04, HU-K05 | 2 |
| SC-24 Reintegros | MOD-06 | HU-K06 | 1 |
| SC-29 Cierre | MOD-06 | HU-K09 | 1 |
| SC-33 Cifras | MOD-07 | HU-K10 | 1 |
| SC-34 Informes | MOD-07 | HU-K11 | 1 |
| SC-35 Entregas de información | MOD-07 | HU-K12 | 1 |
| SC-36 Padrón | MOD-07 | HU-K13 | 1 |
| SC-37 Evaluaciones externas | MOD-07 | HU-K15 | 1 |
| SC-38 Ubicación y polígono | MOD-09 | HU-K16 | 1 |
| SC-40 Cruce con mapas | MOD-09 | HU-K18 | 1 |
| SC-51 Levantamiento en campo | MOD-09 | HU-K20 | 1 |
| **13 servicios** | | | **14 historias** |

**Única historia complementaria:** SC-30 tiene dos historias porque las hacen dos funciones distintas. El registro del incumplimiento lo hace el personal técnico (HU-K04). Las altas y exclusiones del Listado las hace Jurídico, según la tabla de roles y accesos de `modulos.md` (HU-K05).