  Aquí tienes esta user story con sus criterios de aceptación:
  US-01 – Crear tarea
  Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar un pendiente.
  Criterios de aceptación (Given/When/Then):
  - Dado el formulario de nueva tarea, cuando indico al menos un título y guardo, entonces la tarea se crea con estado pending.
  - Dado que intento guardar sin título, cuando envío el formulario, entonces veo un error de campo obligatorio y no se crea la tarea.
  - Dado que no relleno descripción ni fecha límite, cuando guardo, entonces la tarea se crea igualmente (ambos campos son opcionales).
Tu tarea: identifica edge cases, supuestos implícitos, escenarios faltantes, y dependencias o riesgos no mencionados. No reescribas la story, solo lista lo que falta o lo que asumiste.
Edge cases (casos límite no cubiertos)
  Sobre el título
  - Título con solo espacios en blanco ("   "): ¿cuenta como "título indicado" o como vacío? El AC de campo obligatorio no lo distingue.
  - Título muy largo: el PRD no fija longitud máxima → no hay AC para límite ni truncado.
  - Título con caracteres especiales / emojis / saltos de línea: comportamiento indefinido (relevante además para la exportación CSV, ver riesgos).
  - Títulos duplicados: ¿se permite crear dos tareas con el mismo título? El PRD no lo prohíbe, pero no hay AC que lo confirme.
  Sobre la fecha límite
  - Fecha en el pasado: ¿se permite? Impacta directamente en la sincronización (crearía un evento en el pasado en Google Calendar).
  - Formato / fecha inválida (ej. 31 de febrero): no hay AC de validación de fecha.
  - Fecha sin hora vs. con hora: el PRD habla de "fecha límite" pero la sincronización necesita una hora → zona gris (§7 del PRD marca zonas horarias y eventos
  de todo el día como riesgo).
  - Zona horaria del usuario al introducir la fecha: no definida.

  Sobre la descripción
  - Longitud máxima de la descripción: no especificada.
  Supuestos implícitos (asumidos, no literales en el PRD)
  - La creación es siempre síncrona y local a FlowSync: el AC 1 dice "la tarea se crea con estado pending" sin mencionar sincronización. Se asume que crear una  tarea con fecha conectado a Google también dispara el alta del evento (US-02 de la épica de sync), pero esta story no lo enlaza.
  - Se asume que solo un usuario autenticado llega a este formulario (el rol lo dice), pero no hay AC que verifique el rechazo si la sesión expiró justo antes de guardar.
  - Se asume que "guardar" es un botón/acción explícita y no autosave.
  - Se asume que el estado inicial pending es automático y no seleccionable por el usuario al crear (coherente con PRD §3.2, pero conviene hacerlo explícito).
  - Se asume que la tarea recién creada aparece inmediatamente en el listado (§3.3) — no hay AC que lo verifique.
  Escenarios faltantes
  - Feedback de éxito: qué ve el usuario tras crear (confirmación, redirección al listado, foco en la nueva tarea). No hay AC.
  - Creación con fecha estando Google conectado vs. desconectado: dos rutas distintas, ninguna cubierta aquí.
  - Fallo de guardado por error del backend (no de validación): la tarea no se crea, ¿qué mensaje ve el usuario? El PRD §4 exige "errores claros", pero no hay
  AC.
  - Doble envío / doble clic: ¿se crea una tarea duplicada? No cubierto.
  - Cancelar la creación: descartar el formulario sin guardar. No cubierto.
  - Límite de rendimiento: PRD §4 garantiza <1s hasta 200 tareas para el listado; no se dice nada del comportamiento al crear más allá de ese volumen.
  - Estado vacío → primera tarea: la story no conecta con el onboarding (§3.1) ni con el empty state (§3.3), que es precisamente el flujo del usuario nuevo que
  el PRD prioriza.
  Dependencias y riesgos no mencionados
  - Dependencia de autenticación: crear una tarea depende de una sesión válida (tokens de acceso, §3.1). Si el token caducó, el guardado debe fallar de forma
  controlada — no contemplado.
  - Dependencia con la sincronización (§3.5): crear una tarea con fecha es el disparador natural del alta de evento en Google Calendar. Riesgo: la lógica de
  "crear tarea" y "crear evento" quedan acopladas y el PRD marca la sync como el mayor riesgo técnico del MVP (§7). Esta story la ignora por completo.
  - Zonas horarias (§7): si la fecha límite genera un evento, la ausencia de definición de hora/zona horaria en esta story propaga el riesgo aguas abajo.
  - Exportación CSV (§3.4): el título/descripción sin sanear (comas, comillas, saltos de línea) puede romper el CSV. Riesgo introducido en la creación,
  materializado en otra épica.
  - Privacidad (§4): no hay AC que verifique que la tarea creada queda asociada exclusivamente al usuario autenticado y no es visible por otros (el PRD lo exige
  explícitamente).

  ▎ Nota: varios de estos puntos (longitudes máximas, fecha en pasado, hora/zona horaria, comportamiento con Google conectado) no están definidos en el PRD y
  ▎ requieren refinamiento antes de poder escribir ACs verificables; no deben inventarse.
