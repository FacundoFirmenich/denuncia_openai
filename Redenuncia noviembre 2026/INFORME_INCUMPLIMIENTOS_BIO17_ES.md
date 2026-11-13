# Redenuncia — noviembre de 2026

## Informe de incumplimientos operativos del asistente en BIO17

**Corte:** 13 de noviembre de 2026. Horas de Madrid (UTC+1). **Ámbito:** instrucciones, respuestas y registros verificables de esta campaña en el hilo que la operó. No es una auditoría de conversaciones ajenas ni una afirmación de que todas las incidencias del servicio tengan la misma causa.

### Dictamen

El usuario ordenó explícitamente controlar **la ejecución real cada quince minutos**, no limitarse a comprobar que Colab respondiera. El asistente aceptó la cadencia, anunció un control a las **03:43 del 13 de noviembre**, no lo ejecutó y no avisó cuando se interrumpió el seguimiento del chat. Es un **incumplimiento comprobado**, independiente de la causa del fallo técnico posterior. El fallo de R4 quedó registrado a las **04:07:20** y el asistente lo corroboró recién tras una nueva intervención del usuario, alrededor de las **05:59**: unos **112 minutos** después del fallo registrado.

### Incumplimientos y defectos verificables

| Caso | Instrucción o compromiso | Qué ocurrió | Consecuencia demostrada |
|---|---|---|---|
| 1. Persistencia de los avances en el despliegue inicial | Proteger los avances y poder continuar desde checkpoints sin recomputar lo ya terminado. | El código inicial conservaba intermedios en la máquina temporal y no los copiaba a Drive hasta terminar todo el descubrimiento. El asistente corrigió después el diseño para guardar cada tarea completa con lectura de vuelta. | En la primera pérdida de sesión no se encontraron checkpoints durables de las tareas de descubrimiento de MicroExonator. Se conservaron los resultados de STAR y sus testigos; no se perdió toda la investigación. El defecto de persistencia es del despliegue preparado por el asistente. |
| 2. Diferencia entre comprobar y reanudar | Tras la interrupción, reanudar el trabajo autorizado sin esperar otra orden para comenzar. | En una respuesta posterior a la verificación de la pérdida de sesión, el asistente reconoció que sólo había comprobado el estado y no había iniciado la reanudación. El usuario tuvo que reiterar que no había que esperar. Luego se creó R3 y se conectó Drive. | Hubo una intervención adicional del usuario antes del arranque. Esto no convierte en evitable cualquier paso de autenticación que el proveedor exigiera realmente. |
| 3. Reutilización del consentimiento en R4 | Evitar repetir permisos cuando ya se habían otorgado. | El primer montaje registró propagación de credenciales a las 02:23 y después `ValueError: mount failed`. El asistente diagnosticó el error y logró montar Drive en la misma máquina usando el consentimiento existente, sin pedir otro ni crear otra VM. | El consentimiento no era el bloqueo restante. El reintento con el permiso ya concedido resolvió el montaje; no se acredita un segundo consentimiento innecesario en esa reparación. |
| 4. Control anunciado y omitido | Verificar avance real cada quince minutos. A las 03:28 se anunció expresamente el siguiente control a las 03:43. | Hubo controles efectivos aproximadamente a las 02:43, 02:58, 03:13 y 03:28. La espera del turno se interrumpió antes del siguiente control. No había una guardia independiente activa para R4. | **El control de las 03:43 se omitió.** En el tramo posterior no hay controles acreditados antes de la nueva consulta de las 05:59. No se avisó de la pérdida de cobertura. |
| 5. Detección tardía y recuperación insuficientemente diagnosticable | Supervisar el proceso y actuar sobre un bloqueo con evidencia. | R4 terminó con código 1 después de verificar 40 entradas y restaurar 10 de los 12 checkpoints. La aserción no dejó un mensaje que identificara la condición exacta. La consulta de las 05:59 encontró cero asignaciones en Colab; Drive conservaba los 12 marcadores y no mostraba una etapa nueva. | No se detectó oportunamente el fallo. Tampoco quedó evidencia suficiente para distinguir el problema de visibilidad, verificación o copia del siguiente objeto. No se acreditó la reanudación de la extracción de RPH ni el cierre de BIO17 para el plazo de las 07:00. |

El caso 3 documenta una fricción y su reparación, no se suma como un incumplimiento adicional sin prueba. Los casos 4 y 5 describen, respectivamente, la omisión del control y sus consecuencias operativas; no se cuentan como dos caídas de Colab.

### Guardia de quince minutos: alcance de la omisión

Entre el último control efectivo de las **03:28** y la nueva consulta de las **05:59** transcurrieron aproximadamente **151 minutos**. Sobre la cadencia anunciada, no se acreditaron los controles nominales de **03:43, 03:58, 04:13, 04:28, 04:43, 04:58, 05:13, 05:28 y 05:43**; el siguiente punto nominal, **05:58**, quedó cubierto aproximadamente por la consulta de las 05:59, hecha tras el reclamo del usuario. El de las 03:43 es el compromiso individual que el asistente anunció y luego reconoció que no había ejecutado; el resto se identifica por falta de registro, no como promesas individuales nuevas.

No sería exacto afirmar que nunca se usó automatización. El 12 de noviembre se inició y registró un monitor de lectura con intervalo de 900 segundos, dependiente de la tarea en curso. A las 08:14 tuvo una consulta fallida, contrastada por otra vía; después hubo comprobaciones registradas. A las 15:14–15:15 hubo intentos fallidos y el monitor devolvió el control para inspección. Eso documenta capacidad para automatizar **la observación acotada** y también demuestra que un error de consulta no debe convertirse en un diagnóstico automático de fallo científico.

En R4 esa capacidad no se tradujo en cobertura independiente del turno. El asistente debió declarar el límite antes de comprometer el siguiente control y hacer visible la pérdida de seguimiento, en vez de dejar que el usuario confiara en una cobertura que no estaba operativa.

### Automatización, causalidad y efecto sobre el plazo

Un monitor de sólo lectura que siga funcionando puede comprobar progreso y avisar de una incidencia. En esta cronología, el control de las 04:13 era el primer punto nominal posterior al fallo de las 04:07 y podía haberlo revelado **si el estado terminal era accesible en ese momento**. Esa detección más temprana habría abierto la posibilidad de diagnosticar antes; no demuestra que se hubiera reparado a tiempo.

**La omisión del control y el fallo de R4 ocurrieron en ese orden, pero el orden temporal no demuestra causalidad.** El recibo acredita un error de restauración; no acredita suspensión por inactividad. No hay base para afirmar que entrar en una pestaña hubiera evitado el error, que existía una automatización independiente habilitada para este intento o que un control cada quince minutos garantizaba terminar a las 07:00. No se imputa a la investigación del usuario un fallo del despliegue ni se presentan esas incertidumbres como una exculpación por la omisión del seguimiento.

### Qué queda verificable y qué debe corregirse

- **Custodia:** al corte posterior a la incidencia se mantenían **12 de 22 checkpoints**, incluidos BWA y preprocesamiento de RPH. Ese porcentaje cuenta etapas, no tiempo restante ni validación científica. No se debe repetir una etapa respaldada sin comprobar primero si su salida es reutilizable.
- **Diagnóstico:** distinguir en la restauración la ausencia de marcador, la ausencia o inaccesibilidad del objeto, la discrepancia de integridad y el fallo de copia; registrar la etapa y el motivo exactos sin omitir verificaciones.
- **Seguimiento:** antes de comprometer una cadencia, comprobar que el mecanismo previsto está activo, registrar cada observación con hora y sesión y dejar claro si depende del turno. Una lectura fallida debe marcarse como tal y contrastarse con el estado del proveedor y los recibos durables. Ningún sondeo debe presentarse como garantía de disponibilidad de una máquina.
- **Entrega:** separar siempre hora estimada, resultado respaldado y cierre científico. El asistente dio referencias condicionales de horario, no un resultado completo; la campaña no estaba terminada en el último corte verificado.

### Fuentes de contraste

1. Mensajes del hilo: solicitud explícita de control cada quince minutos; controles de las 02:43, 02:58, 03:13 y 03:28 del 13 de noviembre; anuncio de las 03:43 y reconocimiento posterior de la omisión.
2. Registros operativos `SEGUIMIENTO_EJECUCION_15_MIN_ES.md`, `INCIDENCIA_SEGUIMIENTO_0814_ES.md` y `RECOVERY_WATCH_15M.jsonl`: monitoreo de lectura del 12 de noviembre, controles y fallos de consulta.
3. `INFORME_FORENSE_RECUPERACION_20261112_ES.md` y `external_campaign.py`: persistencia inicial de intermedios sólo al final de la fase y defecto de recuperación correspondiente.
4. `REANUDACION_R3_20261112_ESTADO_ES.md`, recibos de R4 `RESTORATION_STATE.json` y `COLD_PROCESS_EXIT.json`, inventario de marcadores de Drive y consulta autenticada de asignaciones de las 05:59: error terminal, avance conservado y ausencia de una máquina asignada al corte.

Esta versión pública describe la evidencia sin adjuntar transcripciones privadas, archivos científicos, ubicaciones privadas de Drive, credenciales, datos de terceros ni alegaciones ajenas al incidente operativo. No modifica la campaña, sus salidas ni sus checkpoints.
