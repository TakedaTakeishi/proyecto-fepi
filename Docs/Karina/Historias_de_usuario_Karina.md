# Historias de usuario — Seguimiento, cierre, reportes y análisis geográfico

**Responsable:** Karina · **Alcance:** MOD-05 (sin SC-47), MOD-06, MOD-07 y MOD-09 · **20 historias**

**Formato** (ejemplo del profesor): «Como **[rol]**, deseo **[acción]**, considerando al menos **[elementos]**, a fin de **[para qué]**».

## Bases

Todas de la rama `main`, commit `cbf911f` (29-nov-2026):

- **Servicios:** tabla 2.3 de `Docs/modulos.md`.
- **Necesidades que atiende cada historia:** matriz §4 de `Docs/Alan/Arquitectura_y_matriz_de_servicios.md`, solo las marcas **G** (la necesidad generó el servicio). Cuando un servicio de la matriz se fusionó en otro de la tabla 2.3, se indica según `Docs/Joni/BITACORA_TABLA_2.3_2026-11-27.md` o según el texto de la tabla 2.3.
- **Roles:** columna *Stakeholder* de `Docs/TABLA_NECESIDADES.md`. Se nombra el cargo o el área, no a la persona.
- **Reglas por programa:** Reglas de Operación 2026 en `Docs/Comun/Programas de apoyo/`. Las páginas son las del PDF.

Los ID **HU-K01 a HU-K20** son provisionales. Se renumeran al juntar las historias de todo el equipo.

---

## MOD-05 · Seguimiento y cumplimiento (M4)

### HU-K01 · Registrar la visita de verificación en campo
**Servicio:** SC-27 · **Necesidad:** NG-008

> Como **técnico de campo comisionado por PROBOSQUE**, deseo **registrar la visita de verificación en campo de un predio**, considerando al menos **la fecha, las personas asistentes, las observaciones, las fotografías georreferenciadas y la minuta o el formato firmado**, a fin de **dejar constancia en el expediente de lo que se verificó en el predio**.

### HU-K02 · Revisar el resultado y la evidencia de las verificaciones
**Servicio:** SC-28 · **Necesidades:** NG-018, NG-068

> Como **Coordinación de Delegaciones Regionales**, deseo **consultar mis pendientes de revisión y revisar la evidencia de cada visita de verificación**, considerando al menos **el predio, la fecha de la visita, el personal que la realizó, las fotografías, la minuta y el resultado de mi revisión**, a fin de **validar el resultado de la verificación antes de continuar con el trámite**.

### HU-K03 · Consultar los cambios de cobertura del predio durante el apoyo
**Servicio:** SC-28 · **Necesidad:** NG-014 (de SC-42, fusionado en SC-28 según la bitácora)

> Como **personal técnico de la Delegación Regional Forestal**, deseo **consultar los cambios de cobertura o de uso del suelo de un predio durante el apoyo**, considerando al menos **el polígono del predio, la comparación de sus mapas en dos fechas y la superficie que cambió, con su porcentaje respecto a la superficie beneficiada**, a fin de **detectar si se alteró la cobertura del predio comprometida en el contrato**.

*Nota: en PSAH, una alteración de la cobertura arbolada o de la superficie mayor al 10 % de la superficie beneficiada, por cambio de uso del suelo, es causa de baja (RO-PSAH p. 17, §8.1.9.2 II). En CC es obligación no cambiar el uso del suelo ni la cobertura forestal durante el plazo del contrato (RO-CC p. 14, fr. VIII).*

### HU-K04 · Registrar un incumplimiento y notificar sus motivos
**Servicio:** SC-30 · **Necesidades:** NG-030, NG-R08

> Como **personal de la Delegación Regional Forestal o de la Subdirección de Servicios Ambientales (SSA/MIF)**, deseo **registrar un incumplimiento, suspensión o baja de una persona beneficiaria y emitirle el aviso correspondiente**, considerando al menos **la causal según las reglas del programa, la evidencia, la medida aplicada y los motivos que se le notifican**, a fin de **asentar el incumplimiento en el expediente y que la persona conozca sus motivos**.

*Nota: en PSAH, a la persona se le informan los motivos para que pueda subsanarlos antes de la baja (RO-PSAH p. 17). En PEG, el CASPEG aprueba la suspensión y la baja (RO-PEG p. 12, §9.4.3 c y d).*

### HU-K05 · Dar de alta o excluir a una persona del Listado de Incumplidos
**Servicio:** SC-30 · **Necesidades:** NG-R13, NG-031 (de SC-31 *Listado de incumplidos*, integrado en SC-30 en la tabla 2.3)

> Como **Unidad Jurídica, de Igualdad de Género y Erradicación de la Violencia (UJIGEV)**, deseo **dar de alta en el Listado de Incumplidos a quien fue dado de baja por incumplimiento, y excluir a quien compruebe que cumplió sus obligaciones**, considerando al menos **la persona, el programa, la causa de la baja, la fecha de alta y, para la exclusión, la comprobación de cumplimiento presentada**, a fin de **que no se otorguen recursos a quien figura en el listado**.

*Nota: el listado aparece en las reglas de PSAH, RHF, CC, PS y MFS; las de PEG no lo mencionan. En PSAH, la persona puede solicitar su exclusión si comprueba que cumplió las obligaciones de su año de asignación (RO-PSAH p. 17, fr. VI). La revisión del listado al recibir una solicitud está en SC-55, del bloque de Octavio.*

---

## MOD-06 · Cierre y reintegros (M5; M4 para reintegros)

### HU-K06 · Requerir el reintegro de un apoyo
**Servicio:** SC-24 · **Necesidades:** NG-032, NG-R13

> Como **Unidad Jurídica (UJIGEV)**, deseo **registrar el requerimiento de reintegro y emitir el aviso a la persona beneficiaria**, considerando al menos **el motivo, el monto de las ministraciones o, en su caso, el valor de la planta no establecida, y la cuenta bancaria que proporcione la Dirección de Administración, Finanzas y de Gestión Documental (DAFGD)**, a fin de **que la persona sepa qué debe reintegrar y a qué cuenta**.

*Nota: los seis programas contemplan reintegros. El valor de la planta no establecida se reintegra en RHF (RO-RHF p. 14) y PS (RO-PS p. 16). En PEG, la DAFGD proporciona la cuenta y el depósito es inmediato a partir de la notificación (RO-PEG p. 11, §8.1.9.3). En PSAH, la regla nombra una cuenta en la p. 16 (fr. XIV) y otra, la del fideicomiso, en la p. 17 (§8.1.9.3); queda como vacío V-A03 de la arquitectura.*

### HU-K07 · Adjuntar el comprobante del reintegro
**Servicio:** SC-24 · **Necesidades:** NG-032, NG-R13

> Como **Unidad Jurídica (UJIGEV)**, deseo **adjuntar al expediente el comprobante del reintegro**, considerando al menos **el requerimiento al que corresponde, el monto devuelto, la fecha del depósito y el archivo del comprobante**, a fin de **dar por atendido el reintegro y dejar el soporte que permite solicitar la exclusión del Listado de Incumplidos**.

### HU-K08 · Informar la conclusión de las actividades comprometidas
**Servicio:** ninguno en la tabla 2.3 (ver nota) · **Necesidad:** NG-067

> Como **persona beneficiaria**, deseo **informar a mi Delegación Regional Forestal la conclusión de mis actividades comprometidas y entregar el informe que pida mi programa**, considerando al menos **la fecha de conclusión, los trabajos ejecutados y finalizados y, cuando el programa lo pida, el informe final de actividades con la comprobación de gastos**, a fin de **que PROBOSQUE programe la verificación y pueda cerrar mi apoyo**.

*Nota: el aviso de término a la Delegación Regional Forestal está en CC (por correo electrónico, teléfono o en persona; RO-CC p. 8, fr. VII), RHF (por cualquier medio; RO-RHF p. 17) y PS (por cualquier vía; RO-PS p. 8). El informe final de actividades está en PSAH, con la comprobación de gastos y a más tardar el último día de la vigencia del contrato (RO-PSAH p. 16, fr. XVII), y en CC, en el formato FO-PB-509-A firmado por la persona beneficiaria y el personal comisionado (RO-CC p. 7).*

***Hueco en la tabla 2.3:** la matriz asigna esta necesidad a SC-26 *Aviso e informe de conclusión*, pero ese servicio ya no aparece en la tabla 2.3 y ningún otro dice que recibe el aviso. Hay que pedir que se agregue, por ejemplo a SC-27 o a SC-29.*

### HU-K09 · Confirmar el cierre del apoyo de una persona beneficiaria
**Servicio:** SC-29 · **Necesidad:** NG-068

> Como **área responsable del programa**, deseo **confirmar el cierre del apoyo de una persona beneficiaria tras comprobar el cumplimiento de sus compromisos**, considerando al menos **el resultado de la visita de campo y de la evaluación documental, y si cumplió el total de lo comprometido o el ajuste autorizado**, a fin de **dar por concluido su apoyo y que el resultado quede consultable para el refrendo y para convocatorias siguientes**.

*Nota: las cinco reglas con predio tienen el apartado §8.2 «Graduación de las personas beneficiarias» (RO-PSAH p. 18, RO-RHF p. 15, RO-CC p. 16, RO-PS p. 16, RO-MFS p. 23). Los compromisos de varios años se cierran hasta que terminan. En PEG, el cierre del programa en el ejercicio lo acuerda el CASPEG (RO-PEG p. 11).*

---

## MOD-07 · Reportes y evaluación (transversal)

### HU-K10 · Generar las cifras de ejecución del ejercicio
**Servicio:** SC-33 · **Necesidades:** NG-034, NG-069

> Como **Unidad de Información, Planeación, Programación y Evaluación (UIPPE)**, deseo **consultar y generar las cifras estadísticas de ejecución del ejercicio con un corte fechado**, considerando al menos **el ejercicio, el programa, la fecha de corte y las cifras de personas beneficiarias, superficie y montos**, a fin de **reunir las cifras de ejecución de cada ejercicio para los informes**.

### HU-K11 · Integrar los informes de resultados
**Servicio:** SC-34 · **Necesidades:** NG-037, NG-034

> Como **Dirección de Restauración y Fomento Forestal (DRFF)**, deseo **integrar y revisar los informes periódicos y de cierre de resultados de los programas**, considerando al menos **el periodo que cubre, las cifras del corte correspondiente y la revisión antes de su entrega**, a fin de **presentar los avances y resultados de los programas a la Dirección General**.

### HU-K12 · Controlar las entregas de información a instancias estatales o de fiscalización
**Servicio:** SC-35 · **Necesidades:** NG-038, NG-036, NG-039

> Como **Unidad de Información, Planeación, Programación y Evaluación (UIPPE)**, deseo **registrar cada requerimiento de información de una instancia estatal o de fiscalización y darle seguimiento hasta su entrega**, considerando al menos **la instancia que lo pide, qué se pidió, el área responsable, la fecha límite y la constancia de entrega**, a fin de **controlar qué se entregó, a quién y cuándo**.

### HU-K13 · Integrar y actualizar el padrón de personas beneficiarias
**Servicio:** SC-36 · **Necesidad:** NG-069

> Como **Dirección de Restauración y Fomento Forestal (DRFF)**, deseo **integrar y actualizar el padrón de personas beneficiarias de cada programa a partir de las asignaciones autorizadas**, considerando al menos **el ejercicio, el programa, la persona beneficiaria, el apoyo asignado y los cambios por bajas o sustituciones**, a fin de **integrar el padrón final de personas beneficiarias de cada programa**.

### HU-K14 · Consultar el padrón y la lista de espera
**Servicio:** SC-36 · **Necesidad:** NG-069

> Como **Dirección de Restauración y Fomento Forestal (DRFF)**, deseo **consultar el padrón de personas beneficiarias y la lista de espera de un programa**, considerando al menos **el ejercicio, el programa y si cada persona es beneficiaria o está en lista de espera**, a fin de **conocer a quién se apoya y quién podría recibir recursos reasignados**.

*Nota: la lista de espera se forma y actualiza en SC-17 y la reasignación se aplica en SC-25, ambos del bloque de Leonardo.*

### HU-K15 · Dar seguimiento a una evaluación externa
**Servicio:** SC-37 · **Necesidad:** NG-036

> Como **Unidad de Información, Planeación, Programación y Evaluación (UIPPE)**, deseo **registrar y dar seguimiento a cada evaluación externa**, considerando al menos **el ejercicio evaluado, la instancia evaluadora, la información entregada, los hallazgos y su atención**, a fin de **dar seguimiento a cada evaluación externa hasta atender sus hallazgos**.

---

## MOD-09 · Análisis geográfico (transversal M1–M4)

### HU-K16 · Registrar la ubicación y el polígono del predio
**Servicio:** SC-38 · **Necesidad:** NG-011

> Como **Especialista SIG**, deseo **registrar la ubicación, el polígono y la cartografía del predio en su expediente y comprobar que sean válidos**, considerando al menos **el formato del archivo o croquis recibido, su sistema de referencia y que la superficie esté dentro de los rangos del programa**, a fin de **que la geometría del polígono forme parte del expediente**.

*Nota: el formato cambia por programa. PSAH y CC piden plano, croquis o captura de Google Earth con al menos una coordenada (RO-PSAH p. 11, RO-CC p. 10); MFS, polígono georreferenciado en shapefile (RO-MFS pp. 11–12); RFI, shapefile en EPSG 32614 que no difiera más de ±5 % de la superficie propuesta (Guía RFI p. 7). Ver tareas 1, 2 y 5 de `Tareas_GIS_por_programa.md`. La cartografía del Proyecto Técnico RFI está en SE-01, del bloque de Leonardo.*

### HU-K17 · Comparar el polígono del refrendo con el del ejercicio anterior
**Servicio:** SC-38 · **Necesidades:** NG-011, NG-014 (de SC-42, fusionado en SC-38 para refrendos según la bitácora)

> Como **Especialista SIG**, deseo **comparar el polígono de un refrendo con el del ejercicio anterior**, considerando al menos **los dos polígonos, la diferencia de superficie y si el programa permite que el polígono cambie**, a fin de **confirmar que el refrendo cumple la regla de su programa**.

*Nota: en PSAH, el refrendo es para predios que «mantienen el mismo polígono» (RO-PSAH p. 6); en CC, el polígono «puede variar de un año al siguiente» (RO-CC p. 5).*

### HU-K18 · Revisar si el predio está en una zona elegible o prioritaria
**Servicio:** SC-40 · **Necesidad:** NG-013

> Como **Especialista SIG**, deseo **comparar el polígono del predio con los mapas de referencia de su programa**, considerando al menos **las capas que aplican al programa, la superficie del predio dentro de cada zona y el resultado de la revisión**, a fin de **compulsar el polígono levantado con la información geoespacial institucional**.

*Nota: las capas cambian por programa; por ejemplo, Zonas de Recarga Hídrica en PSAH (RO-PSAH pp. 7–8) o partes altas de cuencas en CC (RO-CC p. 12). Ver tarea 9 de `Tareas_GIS_por_programa.md`.*

### HU-K19 · Revisar traslapes y áreas afectadas por incendios
**Servicio:** SC-40 · **Necesidades:** NG-013, NG-014 (de SC-42, fusionado en SC-40 para incendios según la bitácora)

> Como **Especialista SIG**, deseo **revisar si el polígono del predio se traslapa con otros apoyos o con áreas afectadas por incendios, según lo pida su programa**, considerando al menos **los polígonos de otros apoyos, las áreas afectadas por incendios y la superficie traslapada**, a fin de **identificar la superficie que las reglas del programa no permiten apoyar**.

*Nota: traslapes en CC (RO-CC p. 9), MFS (RO-MFS pp. 14–15) y RFI (Guía RFI p. 8); incendios en PSAH (RO-PSAH p. 9), CC (RO-CC p. 8) y PS (RO-PS p. 12). Ver tareas 10 y 11 de `Tareas_GIS_por_programa.md`.*

### HU-K20 · Levantar la poligonal del predio en campo
**Servicio:** SC-51 · **Necesidades:** NG-008, NG-011, NG-013

> Como **técnico de campo comisionado por PROBOSQUE**, deseo **capturar en campo los vértices del polígono del predio**, considerando al menos **las coordenadas GPS de cada vértice, las fotografías georreferenciadas y la superficie medida**, a fin de **contar con la superficie verificada en campo y georreferenciada como dato definitivo**.

*Nota: PSAH, RHF, CC y PS aceptan como dato definitivo la superficie «verificada en campo, georreferenciada» (tarea 4 de `Tareas_GIS_por_programa.md`). En MFS, para los Estudios Técnicos Forestales, el polígono lo levanta la persona solicitante con un técnico externo a PROBOSQUE (RO-MFS p. 21).*