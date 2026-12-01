# Qué pidió el profesor para la próxima revisión de arquitectura

**Revisión del 30 de noviembre de 2026 · SGD PROBOSQUE**

El profesor quiere poder tomar una necesidad, ver qué servicios la atienden y encontrar las historias que implementan cada servicio. Para revisar una entrega también necesita identificar quién usa esos servicios y qué historias y pantallas se le van a presentar. Las marcas de tiempo remiten a la [transcripción corregida](</mnt/data/Programas/Speech to text/Transcripción de retroalimentación/salida/2026-11-30 16.57.30 Revisión nueva/transcripcion_corregida.md>).

## De qué partimos

| Avance del equipo | Qué falta para presentarlo |
|---|---|
| La [tabla de necesidades](../TABLA_NECESIDADES.md) identifica necesidades y responsables. La [tabla 2.3](../modulos.md) organiza los servicios por módulo y momento. | Usar los identificadores vigentes en todos los cruces y precisar qué necesidades entran en el alcance de la solución. |
| La [matriz de Alan del 27 de noviembre](../Alan/Arquitectura_y_matriz_de_servicios.md) relaciona 34 necesidades seleccionadas con 57 servicios de esa versión. Distingue el servicio que una necesidad genera (G) del que utiliza (U). | Actualizar sus columnas y cruces después de las fusiones de servicios. La [bitácora de la tabla 2.3](BITACORA_TABLA_2.3_2026-11-27.md) ayuda a rastrear esos cambios. |
| En la rama de Joni están las historias de [Octavio](<../Octavio/Historias de usuario.md>) y [Karina](../Karina/Historias_de_usuario_Karina.md). En la sesión se menciona también la entrega de Leonardo (01:47–02:12). | Reunir las entregas, comprobar los identificadores y revisar el conjunto antes de cerrar el conteo. |
| El equipo cuenta con un [diagrama de arquitectura](<../Octavio/Diagrama de Arquitectura Simplificado.png>) y ya hay [mockups identificados por historia](Mockups/). | Explicar las decisiones de arquitectura y preparar las pantallas correspondientes a las historias que entren en cada entrega. |

## Entregables que pidió o retomó durante la revisión

| Entregable | Qué debe permitir comprobar | Minuto |
|---|---|---|
| **Detalle de arquitectura** | Explicar qué propuestas se consideraron y por qué se eligió la actual. El profesor recordó que esa comparación debió presentarse antes y pasó a las historias por falta de tiempo. Al detallar la propuesta, aclarar quién recibe y distribuye las peticiones y cómo intervienen los servicios comunes. El orquestador fue una interpretación suya del diseño que vio. | 00:00–00:18, 24:18–24:35 |
| **Matriz de necesidades × servicios** | Retomar la matriz que ya había pedido. Poner las NG del alcance en las filas y los servicios vigentes en las columnas. Leer cada fila para comprobar si queda cubierta y señalar los huecos que requieran una decisión. | 00:30–01:15 |
| **Matriz de servicios × historias** | Hacer un segundo cruce, con los ID de servicio y de HU. Debe poder leerse en ambos sentidos y mostrar cuántas historias implementan cada servicio. Por ejemplo, en el borrador de Octavio, SC-04 comprende tanto el envío de la solicitud (HU-04) como la recuperación del comprobante (HU-05). | 03:32–05:21 |
| **Perfiles de usuario y matriz de accesos** | Recuperar los roles por los que se habían agrupado las necesidades. Describir qué hace cada actor del sistema, con qué rol de origen se corresponde y a qué servicios o módulos accede. Agrupar también los servicios por rol. Si se propone un perfil adicional, explicar qué necesidad y servicio justifican su participación. El profesor pidió esa explicación para el responsable del archivo de trámite. | 16:57–19:45, 24:40–24:58 |
| **Historias consolidadas y corregidas** | Agrupar por módulo e identificar en campos distintos el ID de HU, su título breve y el servicio asociado. En el texto deben reconocerse el rol, lo que quiere hacer y para qué. Agregar solo los datos esenciales para entender la acción. Revisar las casi 60 historias comentadas y justificar las complementarias con la matriz. Las cifras de 30 y 40–45 fueron referencias para discutir el volumen. Se pueden conservar más si tienen justificación. | 03:32–04:39, 16:32–16:52, 20:19–21:04, 23:30–24:35 |
| **Contenido de cada sprint y mockups** | Entregar una lista por iteración con los títulos de las historias, sus ID, servicios y módulos, para que el profesor pueda escoger la entrega y revisar sus historias a fondo. También recordó que falta presentar los mockups. Al cierre se propuso mostrarlos por sprint, sin que quedara confirmada la modalidad exacta. | 09:36–09:46, 16:07–16:28, 19:47–20:05, 24:05–24:15, 25:09–25:28 |

## Correcciones concretas para aplicar a las historias

| Historia o tema revisado | Qué cambiar o decidir |
|---|---|
| **Publicación y consulta de convocatorias** (02:25–03:26, 05:31–07:04) | Distinguir el borrador que se edita de la convocatoria autorizada que se publica. Nombrar convocatoria, reglas de operación y formatos disponibles. Para la consulta pública propuso mostrar sinopsis, inicio y fin de vigencia y documentos descargables. Los requisitos por régimen y las oficinas se pueden consultar en los documentos. Si se adopta esta propuesta, conciliarla con la descripción de SC-03. |
| **Captura y comprobante** (07:26–09:19) | Agrupar los datos de la segunda persona en el apartado del solicitante según el formato. Expresar qué envía la persona (solicitud y documentos) y qué recibe (comprobante). La emisión forma parte de la entrega. Para recuperar el comprobante basta indicar el folio como dato de búsqueda. |
| **Turno regional** (09:22–10:56) | Verificar qué municipio corresponde a cada oficina y qué domicilio determina el turno. El profesor propuso enviar la solicitud automáticamente a la bandeja de la ventanilla correspondiente. SC-04 ya incluye la asignación. Revisar si HU-06, dedicada a asignar o corregir la oficina manualmente, tiene un caso propio que justifique conservarla. |
| **Revisión inicial e integración del expediente** (10:58–14:22) | En ventanilla se revisan la solicitud y sus adjuntos. El expediente reúne esos documentos y va incorporando dictámenes, comprobantes y contratos. El profesor sugirió integrarlo al pasar al área central y conservar constancia de una solicitud devuelta. Dejó al equipo decidir en qué momento se abre. Acordarlo y usar el mismo término en SC-05, las HU y las pantallas. Distinguir el documento recibido del resultado del cotejo y dejar el diseño de la lista de verificación para el mockup. |
| **Clasificación y antecedentes** (14:37–16:07) | Aclarar a qué documento o ejercicio pertenece el «folio previo» en un refrendo. Precisar si «ubicación física» designa dónde se archiva el expediente. El municipio o la dirección del predio son datos contenidos en él. Contrastar el significado con NG-005 antes de cambiar la historia. |
| **Estudio técnico forestal y certificación** (20:05–23:30) | Revisar los campos copiados de otras historias. Identificar el programa, el entregable y la etapa en que corresponde la bitácora. Volver a la solicitud y a las reglas del programa para determinar si se tramita una certificación o si únicamente se consigna una certificación previa y su folio. La conversación dejó esa comprobación pendiente. |

**Orden de trabajo sugerido para el equipo.** Actualizar primero el cruce NG–servicio con la tabla 2.3. Reunir las HU y construir el cruce servicio–HU para detectar duplicados, servicios sin historia y actores sin definir. Con esos resultados se pueden corregir las historias, cerrar los perfiles y preparar la lista y los mockups de la primera entrega.
