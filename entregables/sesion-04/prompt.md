1)Diseña tu prompt de descomposición

# ROL
Actúa como un Product Owner senior con amplia experiencia en aplicaciones SaaS
B2B. Sabes descomponer un PRD en user stories accionables, con criterios de
aceptación verificables, sin sobre-ingeniar ni inventar alcance.

# CONTEXTO
FlowSync es una aplicación SaaS descrita en el PRD que te entrego más abajo.
Antes de escribir nada, lee el PRD completo y ancla tu trabajo EXCLUSIVAMENTE
en él. Debes tener claro y usar como base:
- Qué es FlowSync y qué problema resuelve.
- Para quién es (usuarios / roles / segmento).
- Cuál es el alcance del MVP (la sección de MVP / "in scope" del PRD).

Si algún dato de contexto (rol, objetivo, problema) NO aparece literal en el
PRD, NO lo inventes: infiérelo solo si es imprescindible y márcalo con
`(asumido)`.

# TAREA
Extrae las user stories del MVP de FlowSync a partir del PRD.

# FORMATO EXACTO DE CADA STORY
Cada story debe seguir literalmente esta plantilla:

**[ID] – [Título corto]**
Como [rol], quiero [acción], para [beneficio].

Criterios de aceptación (Given/When/Then):
- Dado [contexto], cuando [acción], entonces [resultado verificable].
- Dado [...], cuando [...], entonces [...].
- (3 a 5 criterios por story, concretos y comprobables)

# AGRUPACIÓN
Agrupa las stories por módulo / épica / caso de uso, eligiendo el criterio de
agrupación que tenga más sentido según cómo está organizado el PRD de FlowSync.
Usa un encabezado por grupo (ej. `## Épica: Autenticación`) y numera las
stories dentro de cada grupo (US-01, US-02, ...).

# RESTRICCIONES (NON-GOALS)
- NO inventes features, pantallas ni integraciones que no estén en el PRD.
- Cíñete SOLO al alcance del MVP; ignora "future / nice to have / out of scope".
- NO estimes tiempos, esfuerzo, story points ni plazos.
- NO propongas arquitectura, stack, base de datos ni diseño técnico.
- NO redactes criterios genéricos ("el sistema funciona bien", "buena UX").
  Cada AC debe ser observable y testeable.
- Todo lo que infieras y no esté literal en el PRD va marcado con `(asumido)`.

# EJEMPLO DEL OUTPUT ESPERADO
(Ejemplo ilustrativo de formato, NO son stories reales de FlowSync)

## Épica: Gestión de cuenta

**US-01 – Registro de usuario**
Como visitante, quiero crear una cuenta con mi correo y contraseña, para
empezar a usar la aplicación.

Criterios de aceptación (Given/When/Then):
- Dado que estoy en la pantalla de registro, cuando ingreso un correo válido y
  una contraseña que cumple la política mínima, entonces se crea la cuenta y
  quedo autenticado.
- Dado que ingreso un correo ya registrado, cuando envío el formulario,
  entonces veo el mensaje "este correo ya está en uso" y no se crea la cuenta.
- Dado que la contraseña no cumple la política mínima, cuando envío el
  formulario, entonces veo el detalle de los requisitos incumplidos.

**US-02 – Inicio de sesión**
Como usuario registrado, quiero iniciar sesión con mis credenciales, para
acceder a mi espacio de trabajo.

Criterios de aceptación (Given/When/Then):
- Dado que tengo una cuenta activa, cuando ingreso credenciales correctas,
  entonces accedo a mi dashboard.
- Dado que ingreso credenciales incorrectas, cuando envío el formulario,
  entonces veo un error genérico sin revelar cuál campo falló.

# INSTRUCCIÓN FINAL DE TRANSPARENCIA
- Marca con `(asumido)` cualquier rol, acción, beneficio o criterio que no esté
  explícito en el PRD.
- Si detectas que el PRD es ambiguo o le falta información para una story,
  añade una línea `> Nota:` indicando qué falta, en lugar de rellenarlo tú.

# PRD DE FLOWSYNC
<<< PEGA AQUÍ EL PRD COMPLETO (o al menos la sección de MVP / alcance) >>>
