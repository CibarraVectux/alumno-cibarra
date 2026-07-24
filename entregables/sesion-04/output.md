He localizado y leído el PRD completo (docs/PRD.md) del repositorio. A continuación las user stories del MVP, ancladas exclusivamente en él y agrupadas según
  sus propias secciones de requisitos funcionales (3.1–3.5).
  ---
  Épica: Autenticación y gestión de cuenta (PRD §3.1)
  US-01 – Registro de usuario
  Como visitante, quiero crear una cuenta con mi email y contraseña, para tener mi espacio propio en FlowSync.
  Criterios de aceptación (Given/When/Then):
  - Dado que estoy en el registro, cuando ingreso un email válido y una contraseña de al menos 8 caracteres, entonces se crea la cuenta.
  - Dado que el email ya está registrado, cuando envío el formulario, entonces el sistema lo indica y me ofrece ir al inicio de sesión.
  - Dado que la contraseña tiene menos de 8 caracteres, cuando envío el formulario, entonces veo un error de validación comprensible (no un error técnico) y no
  se crea la cuenta.
  - Dado que el registro es exitoso, cuando se crea la cuenta, entonces llego a una pantalla de bienvenida que explica en una frase qué hace FlowSync y me
  invita a crear mi primera tarea.

  US-02 – Inicio de sesión
  Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder a mis tareas.

  Criterios de aceptación (Given/When/Then):
  - Dado que tengo una cuenta, cuando ingreso email y contraseña correctos, entonces accedo y la sesión se mantiene mediante tokens de acceso.
  - Dado que ingreso credenciales incorrectas, cuando envío el formulario, entonces veo un mensaje de error comprensible y no accedo.
  - Dado que el email tiene formato inválido, cuando envío el formulario, entonces veo un error de validación claro.

  ▎ Nota: el PRD indica que la sesión se mantiene con tokens de acceso, pero no especifica duración/expiración del token ni comportamiento al caducar. Falta
  ▎ definirlo en refinamiento.

  US-03 – Cierre de sesión
  Como usuario autenticado, quiero cerrar sesión, para dejar mi cuenta inaccesible en ese dispositivo.

  Criterios de aceptación (Given/When/Then):
  - Dado que estoy autenticado, cuando cierro sesión, entonces la sesión finaliza.
  - Dado que cerré sesión, cuando intento acceder a mis tareas, entonces se me exige volver a autenticarme.

  US-04 – Aislamiento de datos entre usuarios
  Como usuario, quiero que mis tareas y mi conexión de Google solo sean visibles para mí, para garantizar la privacidad de mi cuenta.

  Criterios de aceptación (Given/When/Then):
  - Dado que existen los usuarios A y B, cuando el usuario A está autenticado, entonces solo ve sus propias tareas y nunca las del usuario B.
  - Dado que el usuario A tiene Google conectado, cuando el usuario B accede, entonces no puede ver ni usar los tokens de Google de A.

  ---
  Épica: Gestión de tareas — CRUD (PRD §3.2)

  US-01 – Crear tarea
  Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar un pendiente.

  Criterios de aceptación (Given/When/Then):
  - Dado el formulario de nueva tarea, cuando indico al menos un título y guardo, entonces la tarea se crea con estado pending.
  - Dado que intento guardar sin título, cuando envío el formulario, entonces veo un error de campo obligatorio y no se crea la tarea.
  - Dado que no relleno descripción ni fecha límite, cuando guardo, entonces la tarea se crea igualmente (ambos campos son opcionales).

  US-02 – Ver listado de tareas
  Como usuario autenticado, quiero ver el listado de mis tareas, para saber qué tengo pendiente.

  Criterios de aceptación (Given/When/Then):
  - Dado que tengo tareas creadas, cuando abro el listado, entonces veo mis tareas con su título, estado y fecha límite (si la tienen).
  - Dado un usuario con hasta 200 tareas, cuando abro el listado, entonces carga en menos de 1 segundo.

  US-03 – Editar tarea
  Como usuario autenticado, quiero editar cualquier campo de una tarea existente, para mantenerla actualizada.

  Criterios de aceptación (Given/When/Then):
  - Dado que abro una tarea existente, cuando modifico su título, descripción o fecha límite y guardo, entonces los cambios quedan persistidos.
  - Dado que borro el título en la edición, cuando guardo, entonces veo un error de campo obligatorio y no se guarda el cambio.

  US-04 – Borrar tarea
  Como usuario autenticado, quiero borrar una tarea, para eliminar lo que ya no necesito.

  Criterios de aceptación (Given/When/Then):
  - Dado que selecciono una tarea, cuando confirmo su borrado, entonces desaparece de mi listado.
  - Dado que borré una tarea, cuando vuelvo a abrir el listado, entonces la tarea ya no aparece.

  ▎ Nota: el PRD no especifica si el borrado pide confirmación. El paso de confirmación es (asumido).

  US-05 – Cambiar el estado de una tarea
  Como usuario autenticado, quiero cambiar el estado de una tarea entre pending, completed y archived, para reflejar su situación.

  Criterios de aceptación (Given/When/Then):
  - Dado que una tarea está en pending, cuando la marco como completada, entonces su estado pasa a completed.
  - Dado que una tarea está en completed, cuando la archivo, entonces su estado pasa a archived.
  - Dado que consulto una tarea recién creada, cuando reviso su estado, entonces está en pending.

  ---
  Épica: Organización y filtrado (PRD §3.3)

  US-01 – Filtrar tareas por estado
  Como usuario autenticado, quiero filtrar mis tareas por estado, para centrarme en un subconjunto.

  Criterios de aceptación (Given/When/Then):
  - Dado que tengo tareas en varios estados, cuando filtro por pending, entonces solo veo las pendientes.
  - Dado que filtro por completed, cuando aplico el filtro, entonces solo veo las completadas.
  - Dado que quito el filtro, cuando vuelvo al listado, entonces veo de nuevo todas las tareas según el orden por defecto.

  US-02 – Orden por defecto priorizando "hoy"
  Como usuario autenticado, quiero que el listado muestre primero lo más relevante para hoy, para ver de un vistazo qué hacer.

  Criterios de aceptación (Given/When/Then):
  - Dado que abro el listado sin aplicar filtros, cuando se carga, entonces las tareas más relevantes para "hoy" se muestran primero.

  ▎ Nota: el PRD deja explícitamente el criterio exacto de ordenación "a decisión del equipo durante el refinamiento". Falta definir la regla precisa para
  ▎ escribir ACs verificables adicionales.

  US-03 – Estado vacío
  Como usuario sin tareas, quiero ver un estado vacío con una invitación, para saber cómo empezar.

  Criterios de aceptación (Given/When/Then):
  - Dado que soy una cuenta nueva sin tareas, cuando abro el listado, entonces veo un estado vacío que me invita a crear la primera tarea.
  - Dado que todas mis tareas están archivadas y el listado queda sin resultados visibles, cuando lo abro, entonces veo el estado vacío con la invitación a
  crear una tarea.

  ---
  Épica: Exportación (PRD §3.4)

  US-01 – Exportar tareas a CSV
  Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para llevarme mis datos.

  Criterios de aceptación (Given/When/Then):
  - Dado que tengo tareas, cuando solicito la exportación, entonces descargo un archivo CSV.
  - Dado el CSV descargado, cuando lo abro, entonces cada tarea incluye al menos título, descripción, estado y fecha límite.

  ---
  Épica: Sincronización con Google Calendar (PRD §3.5)

  US-01 – Conectar cuenta de Google
  Como usuario autenticado, quiero conectar mi cuenta de Google mediante OAuth, para que mis tareas se reflejen en mi calendario.

  Criterios de aceptación (Given/When/Then):
  - Dado que no tengo Google conectado, cuando inicio la autorización OAuth y la completo, entonces mi cuenta de Google queda conectada a FlowSync.
  - Dado que la autorización OAuth se cancela o falla, cuando vuelvo a FlowSync, entonces mi cuenta sigue sin estar conectada y veo que no hay conexión activa.
  - Dado que la conexión es exitosa, cuando se almacenan los tokens de Google, entonces se guardan de forma segura y no son accesibles por otros usuarios.

  US-02 – Reflejar tareas con fecha como eventos
  Como usuario con Google conectado, quiero que mis tareas con fecha límite aparezcan como eventos en Google Calendar, para no copiarlas a mano.

  Criterios de aceptación (Given/When/Then):
  - Dado que tengo Google conectado, cuando creo una tarea con fecha límite, entonces se crea el evento correspondiente en mi Google Calendar.
  - Dado que creo una tarea sin fecha límite, cuando se guarda, entonces no se crea ningún evento en el calendario.

  ▎ Nota: el PRD no define cómo se traduce la fecha límite de la tarea a la hora del evento (§7 marca las zonas horarias y los eventos de todo el día como
  ▎ riesgo abierto pendiente de un spike). Faltan reglas de hora/zona horaria para ACs más precisos.

  US-03 – Actualizar evento al cambiar la fecha de la tarea
  Como usuario con Google conectado, quiero que al cambiar la fecha de una tarea se actualice su evento, para mantener el calendario alineado.

  Criterios de aceptación (Given/When/Then):
  - Dado que una tarea con fecha ya tiene evento, cuando cambio su fecha límite en FlowSync, entonces el evento correspondiente en Google Calendar se actualiza
  a la nueva fecha.

  US-04 – Eliminar/marcar evento al completar o borrar la tarea
  Como usuario con Google conectado, quiero que al completar o borrar una tarea su evento se elimine o marque, para que el calendario no muestre pendientes ya
  resueltos.

  Criterios de aceptación (Given/When/Then):
  - Dado que una tarea con evento está en pending, cuando la borro en FlowSync, entonces el evento correspondiente se elimina de Google Calendar.
  - Dado que una tarea con evento está en pending, cuando la marco como completada, entonces el evento correspondiente se elimina o se marca según corresponda.

  ▎ Nota: el PRD dice "se elimina o se marca según corresponda" para el caso de completar; no fija cuál de las dos. Falta decidir la conducta exacta al
  ▎ completar.

  US-05 – Desconectar cuenta de Google
  Como usuario con Google conectado, quiero poder desconectar mi cuenta en cualquier momento, para dejar de sincronizar sin perder mis tareas.

  Criterios de aceptación (Given/When/Then):
  - Dado que tengo Google conectado, cuando desconecto mi cuenta, entonces FlowSync deja de sincronizar tareas con el calendario.
  - Dado que acabo de desconectar Google, cuando reviso mi listado, entonces mis tareas ya creadas siguen existiendo en FlowSync.

  US-06 – Sincronización resistente a errores de la API de Google
  Como usuario con Google conectado, quiero que un fallo de la API de Google no me haga perder la tarea, para poder seguir trabajando aunque la sincronización
  falle temporalmente.

  Criterios de aceptación (Given/When/Then):
  - Dado que la API de Google no está disponible o devuelve error, cuando creo o modifico una tarea, entonces la tarea se guarda en FlowSync aunque la
  sincronización falle.
  - Dado que una sincronización falló, cuando el sistema reintenta más tarde, entonces vuelve a intentar la operación de forma controlada.
  - Dado que ocurre una operación de sincronización, cuando se ejecuta, entonces queda registrada en logs para poder diagnosticar fallos.

  ▎ Nota: el PRD (§3.5 y §7) señala que la sincronización inversa completa (editar un evento en Google y que se refleje en la tarea) es deseable pero no está
  ▎ comprometida para el MVP hasta validarla con un spike técnico. Por eso no se redacta como user story del MVP.

  ---
  Alcance excluido conscientemente (PRD §1 "Qué NO incluye el MVP"): equipos/tareas compartidas, calendarios no-Google, notificaciones push o email, app móvil
  nativa, etiquetas/proyectos/subtareas, y recordatorios configurables más allá de los de Google Calendar. No se han generado stories para ellos.
