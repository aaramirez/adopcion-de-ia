---
titulo: "La escalera de cinco niveles, vista desde el negocio"
curso: "IA en la empresa"
posicion: "Capítulo 02 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La escalera de cinco niveles, vista desde el negocio

*No toda la IA es igual: responder con los documentos de la empresa no exige lo mismo que dejar a un agente actuar en los sistemas. Este capítulo presenta la escalera de cinco niveles con la que el curso ordena cada decisión, qué habilita cada nivel, qué exige y por qué conviene subirla en orden.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html.

En el capítulo anterior la empresa ficticia descubrió que tenía IA, pero ningún proceso cambiado. La pregunta siguiente es obvia: ¿cambiado hacia qué? No es lo mismo un asistente que contesta preguntas sobre el manual de tarifas que uno que reprograma una visita técnica en el sistema de órdenes, y ninguno de los dos se parece a un programa que, solo, detecta una avería masiva y avisa a cinco mil clientes. Cada uno pide datos, sistemas, personas y controles distintos.

> **Imagínalo así.** Piensa en cómo crece la confianza en un empleado nuevo. La primera semana lee los manuales y responde preguntas citando dónde lo leyó. Al mes ya conoce a los clientes y recuerda lo que cada uno pidió. A los tres meses puede hacer trámites en el sistema, pero con la firma de su supervisor. Al año le dan un objetivo, un presupuesto y libertad para organizarse. Y si resulta ser clave, la empresa le paga una especialización. Nadie le da el presupuesto el primer día.

Este curso ordena la IA en la empresa con una **escalera de madurez** (*maturity ladder*) de cinco niveles. Cada nivel agrega una capacidad y se apoya en las anteriores: primero responder bien, después personalizar, después actuar, después perseguir objetivos y, solo si hace falta, especializar el modelo. La escalera no es una regla de la industria: es una forma práctica de ordenar decisiones que coincide con cómo crecen la autonomía de la IA y el riesgo de que se equivoque.

*Diagrama: **La escalera de cinco niveles.** Se lee de abajo a la izquierda hacia arriba a la derecha. Cada peldaño tiene su número, su nombre y el verbo que describe lo que hace la IA en ese nivel; debajo, en gris, la pieza nueva que agrega. La flecha de arriba recuerda que, al subir, crecen a la vez la autonomía de la IA y el costo de un error. La franja de abajo es la base que comparten todos los niveles: identidad, registro, costos y evaluación.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html#02-diagrama-1))

## Nivel 1, generar con contexto

En el nivel 1 la IA **responde y produce contenido con el conocimiento de la empresa**: manuales, políticas, tarifas, contratos, tickets resueltos. No inventa desde su memoria general; busca primero en los documentos y contesta citando la fuente.

> **Imagínalo así.** Un buen bibliotecario no te responde de memoria. Busca en el catálogo, trae los tres libros que tratan tu tema, te muestra la página y, si no encuentra nada, te lo dice. Un mal bibliotecario te da una respuesta segura y convincente que nadie puede comprobar.

Un modelo de lenguaje por sí solo es el mal bibliotecario: aprendió de textos públicos hasta cierta fecha, no conoce las tarifas de tu empresa y, cuando no sabe, igual produce una respuesta plausible. A ese error se le llama **alucinación** (*hallucination*): una respuesta bien escrita y falsa. La técnica que lo convierte en buen bibliotecario es la **generación aumentada con recuperación** (*Retrieval-Augmented Generation*, RAG). Funciona en dos tiempos:

- **Preparar (una vez y cada vez que cambia un documento).** Un **conector** (*connector*) lee las carpetas, el wiki o el sistema de tickets; parte cada documento en **fragmentos** (*chunks*) de uno o dos párrafos; convierte cada fragmento en una **representación vectorial** (*embedding*), una lista de números que captura su significado, y la guarda en una **base de datos vectorial** (*vector database*) junto con sus **metadatos** (*metadata*): de qué documento viene, quién es su dueño, cuándo se actualizó y quién puede verlo.
- **Consultar (en cada pregunta).** La pregunta también se convierte en vector, el índice devuelve los fragmentos de significado más parecido, y el asistente le pasa al modelo la pregunta junto con esos fragmentos y una instrucción del tipo «responde solo con esto, cita la fuente y, si no alcanza, dilo».

*Diagrama: **Una consulta de nivel 1, paso a paso.** Arriba, los participantes; el tiempo corre hacia abajo. La franja punteada de arriba es la preparación, que ocurre antes de cualquier pregunta. ① La persona pregunta; ② el asistente busca por significado en el índice, con la identidad de quien pregunta; ③ el índice devuelve los fragmentos más parecidos, con su fuente; ④ el asistente arma la instrucción para el modelo; ⑤ el modelo responde citando; ⑥ la persona ve la respuesta con enlaces a cada fuente. A la derecha, las fases: recuperar, generar y citar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html#02-diagrama-2))

En el nivel 1 entra también lo **multimodal** (*multimodal*): leer un PDF escaneado con **reconocimiento óptico de caracteres** (*Optical Character Recognition*, OCR), transcribir el audio de una llamada, entender la foto de un equipo instalado, y producir textos, imágenes o presentaciones con el estilo de la marca.

La calidad del nivel 1 no depende tanto del modelo como de los documentos. Si en la carpeta conviven la política de reconexión de 2024 y la de 2026, el índice no sabe cuál vale, salvo que un metadato lo diga. El laboratorio lo muestra.

> **Laboratorio interactivo: Con o sin contexto**
>
> Un cliente pregunta cuánto cuesta la reconexión después de un corte por falta de pago. Activa o no la búsqueda en documentos, decide si el índice guarda versiones vencidas, cambia cuántos fragmentos recibe el modelo y si se le exige citar. Mira qué fragmentos llegan, qué responde y cuántos tokens cuesta.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html#02-lab-3

> **Un caso real.** **Air Canada y la política que no existía.** En 2024, un tribunal de Canadá obligó a la aerolínea Air Canada a pagarle a un pasajero la diferencia de una tarifa: el chatbot de su sitio le había prometido un reembolso con una política que no existía. La empresa alegó que el chatbot era «responsable de sus propios actos»; el tribunal respondió que la empresa responde por todo lo que publica en su sitio. Un asistente sin recuperación ni citas habla en nombre de la empresa con información que nadie verificó. Diseñar y operar un chatbot de cara al cliente es tema de [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html).

## Nivel 2, interacciones personalizadas

En el nivel 2 el asistente **sabe con quién habla**: conoce su rol, sus permisos y su historia, recuerda lo que importa y lo acompaña de un canal a otro.

> **Imagínalo así.** El farmacéutico del barrio te saluda por tu nombre, sabe que eres alérgico a la penicilina y que tu madre toma una pastilla para la presión. No te pregunta todo de nuevo cada vez. Y si un día le escribes por mensaje en lugar de ir, sigue sabiendo quién eres.

Tres piezas técnicas hacen posible el nivel 2:

- **Identidad y permisos.** El asistente sabe quién pregunta porque la persona entró con su cuenta de la empresa por **inicio de sesión único** (*single sign-on*, SSO), y responde según su rol con un **control de acceso basado en roles** (*Role-Based Access Control*, RBAC): un técnico ve las órdenes de su zona; un agente de atención, la ficha del cliente que atiende; un analista de finanzas, la cobranza. Para un cliente, la identidad sale de su sesión en la aplicación o de verificar su número.
- **Memoria con reglas.** La **memoria de corto plazo** (*short-term memory*) es la conversación en curso y se borra al terminar. La **memoria de largo plazo** (*long-term memory*) guarda preferencias y hechos útiles («prefiere que lo llamen en la tarde», «tiene una visita pendiente»), con consentimiento, plazo de retención y una forma de verlos y borrarlos. Y la **memoria de la organización** son las políticas y el conocimiento compartido del nivel 1, con sus permisos.
- **Canales.** El mismo asistente atiende en la web, en la aplicación, en el chat interno de la empresa, por correo o por mensajería, y adapta el formato a cada uno. Cuando no puede resolver, hace un **traspaso a una persona** (*handoff*) que llega con el historial, para que nadie le pida al cliente que repita todo.

Para la empresa ficticia, un ejemplo de nivel 2 es un asistente para los técnicos que, al empezar el día, sabe qué órdenes tiene cada uno, en qué zona trabaja y qué equipos lleva en la camioneta, y le contesta por el chat del teléfono con respuestas cortas que se leen de un vistazo.

El nivel 2 trae un riesgo nuevo: la **privacidad**. Un asistente que recuerda puede recordar de más o mostrarle a una persona lo que no debe ver. Se controla con memoria acotada, retención con plazo, permisos que se heredan de los sistemas y la opción de que cada persona vea qué se recuerda de ella. El **indicador clave de desempeño** (*Key Performance Indicator*, KPI) típico del nivel es la **resolución sin escalar** (*containment*): qué parte de las conversaciones se resuelve sin pasar a una persona. Otra señal útil es el uso repetido: si la gente vuelve, es porque le sirvió.

## Nivel 3, automatizaciones con aprobación

En el nivel 3 la IA **deja de solo hablar y empieza a actuar en los sistemas**: abre un ticket, reprograma una visita, prepara un reembolso, restablece una contraseña. Es el salto más grande de la escalera, porque un error ya no es una respuesta equivocada que alguien lee: es un cambio en un sistema.

> **Imagínalo así.** Una buena asistente de oficina llena el formulario de la transferencia, revisa que la cuenta exista y te lo deja en el escritorio con un papelito: «firma aquí». Ella prepara; tú autorizas; el banco ejecuta y te da un comprobante. Si mañana alguien pregunta quién autorizó, el comprobante tiene tu firma.

La pieza técnica central es la **llamada a herramientas** (*tool calling* o *function calling*). El modelo nunca toca la base de datos directamente. Lo que hace es proponer, en un formato estructurado, qué herramienta usar y con qué datos: por ejemplo, `reprogramar_visita(orden: 4471, fecha: jueves, franja: tarde)`. Un programa normal, sin nada de probabilístico, valida esos datos, revisa si el usuario tiene permiso, y recién entonces llama a la **API** (*Application Programming Interface*, interfaz de programación) del sistema de órdenes.

Para que cualquier asistente pueda usar las herramientas de cualquier sistema sin una integración a medida cada vez, en 2024 apareció un estándar abierto: el **MCP** (*Model Context Protocol*, protocolo de contexto de modelos). Un **servidor MCP** (*MCP server*) publica las herramientas de un sistema con su nombre, su descripción y los datos que piden; el asistente las descubre y las usa. Es parecido a lo que el USB hizo con los periféricos: un enchufe común.

Alrededor de cada acción, el nivel 3 exige una secuencia fija:

1. **Simular.** La herramienta corre en **modo simulación** (*dry run*): calcula qué cambiaría, pero no cambia nada, y devuelve una vista previa.
2. **Aprobar.** Una persona ve la vista previa y aprueba o rechaza. Es el **humano en el bucle** (*human in the loop*).
3. **Ejecutar una sola vez.** La acción lleva una **clave de idempotencia** (*idempotency key*): si por un corte de red se envía dos veces, el sistema la aplica una sola. Sin eso, un reintento puede generar dos reembolsos.
4. **Registrar.** El **registro de auditoría** (*audit log*) guarda quién pidió, qué propuso la IA, quién aprobó y qué cambió, para poder revisarlo o deshacerlo.

*Diagrama: **Reprogramar una visita en el nivel 3.** Los participantes están arriba y el tiempo corre hacia abajo. ① El agente de atención lo pide en lenguaje natural; ② el asistente llama a la herramienta en modo simulación; ③ el sistema de órdenes devuelve qué cambiaría; ④ el asistente muestra la vista previa al supervisor; ⑤ el supervisor aprueba; ⑥ el asistente ejecuta con una clave de idempotencia; ⑦ el sistema confirma; ⑧ todo queda en el registro de auditoría. A la derecha, las cuatro fases: simular, aprobar, ejecutar y registrar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html#02-diagrama-3))

Cuando una tarea tiene varios pasos (verificar el pago, reconectar, avisar al cliente), un **orquestador** (*orchestrator*) los encadena, reintenta los que fallan y, si algo sale mal a mitad de camino, deshace lo hecho. Herramientas de flujos como n8n, Zapier o Power Automate son ejemplos del mercado de esta categoría. Y un **motor de políticas** (*policy engine*) decide qué acciones necesitan aprobación: un reembolso de 5 dólares puede pasar solo; uno de 500, nunca.

### Práctica (en la terminal): Las herramientas de un servidor MCP

Vas a mirar, sin instalar nada, los servidores MCP de referencia que publica el proyecto del estándar en GitHub. Solo lees una lista pública.

```
# Windows (PowerShell)
curl.exe -s https://api.github.com/repos/modelcontextprotocol/servers/contents/src
curl.exe -s https://raw.githubusercontent.com/modelcontextprotocol/servers/main/src/time/README.md

# macOS y Linux
curl -s https://api.github.com/repos/modelcontextprotocol/servers/contents/src
curl -s https://raw.githubusercontent.com/modelcontextprotocol/servers/main/src/time/README.md
```

1. La primera línea lista las carpetas de `src`: cada `"name"` es un servidor de ejemplo. Anota los nombres.
2. La segunda muestra la documentación de uno de ellos, el de la hora. Busca la sección de herramientas (*tools*) y anota el nombre de cada herramienta y los datos que pide.

**Qué observar:** cada servidor expone unas pocas herramientas con nombre, descripción y parámetros. Eso es lo que un asistente de nivel 3 ve de un sistema: no la base de datos entera, sino un menú cerrado de acciones con sus datos de entrada. La empresa decide qué herramientas publica y cuáles piden aprobación. La lista exacta de servidores cambia con el tiempo.

El KPI del nivel 3 es la **tasa de éxito de la automatización** (*automation success rate*): qué parte de las acciones termina bien sin corrección. Las referencias de la industria piden más de 95 % de éxito y menos de 1 % de errores antes de quitar la aprobación humana de una acción, junto con el tiempo que tarda una aprobación y las horas que se liberan al mes.

## Nivel 4, agentes con objetivos

Hasta el nivel 3, cada acción la pide una persona. En el nivel 4 la persona da un **objetivo** y la IA decide los pasos. Un **agente** (*AI agent*) es un programa que, con un modelo de lenguaje, planifica cómo llegar a un objetivo, usa herramientas, mira el resultado, corrige el plan y sigue hasta terminar o hasta que algo lo detiene.

> **Imagínalo así.** Cuando contratas a un maestro de obras para remodelar la cocina no le dictas cada clavo. Le das el objetivo, los planos, un presupuesto y una fecha. Él organiza el trabajo, compra los materiales y coordina al plomero. Pero hay reglas: no tumba una pared sin consultarte, te muestra el avance cada semana y, si el presupuesto se acaba, para y te llama.

El funcionamiento es un ciclo: **planificar** los pasos, **actuar** con las herramientas de los niveles anteriores (buscar con el nivel 1, saber quién es quién con el nivel 2, cambiar sistemas con el nivel 3), **observar** el resultado y **revisar** si se acerca al objetivo. Muchos diseños agregan un **agente revisor** (*reviewer agent*) que critica el trabajo del primero antes de seguir. Para tener contexto, el agente se alimenta de **eventos** (*events*): una alarma de la red, un pago recibido, un ticket nuevo.

*Diagrama: **El ciclo de un agente dentro de sus límites.** En el centro, el objetivo. Alrededor, el ciclo que se recorre en el sentido de las flechas: planificar, actuar, observar y revisar. El marco punteado son los límites que la empresa fija antes de encenderlo: herramientas permitidas, presupuesto de pasos, dinero y tiempo, puntos de control humanos, interruptor de parada y traza completa. A la derecha, las dos únicas salidas: objetivo cumplido o escalar a una persona.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html#02-diagrama-4))

El riesgo del nivel 4 es que los errores se encadenan. Si cada paso sale bien el 95 % de las veces, una tarea de diez pasos sale bien completa solo el 60 % de las veces (0,95 multiplicado por sí mismo diez veces da 0,60). Por eso los agentes en empresa trabajan con **barandas** (*guardrails*): una lista cerrada de herramientas, un **presupuesto** (*budget*) de pasos, dinero y tiempo, puntos de control donde una persona aprueba antes de seguir, un **interruptor de parada** (*kill switch*) y una **traza** (*trace*) completa de cada decisión para revisar y repetir lo que pasó.

Un ejemplo para la empresa ficticia: ante una avería masiva, un agente agrupa los tickets que llegan de la misma zona, confirma con el sistema de red que hay una falla, prepara el aviso a los clientes afectados y propone las visitas necesarias. Las referencias de la industria hablan de más de 70 % de tareas completas con éxito, dentro del presupuesto, como meta razonable para el nivel 4, y de medir cuántas veces hubo que revertir lo que hizo el agente.

## Nivel 5, modelos ajustados

Los cuatro niveles anteriores usan modelos generales tal como vienen del proveedor; lo que cambia es el contexto, la memoria y las herramientas que se les dan. El nivel 5 cambia **el modelo mismo**.

> **Imagínalo así.** La mayoría de la gente compra la ropa en tallas: S, M, L. Casi siempre alcanza. Pero un sastre hace un traje a medida cuando la talla estándar no queda bien, cuando se va a usar todos los días o cuando debe cumplir un requisito especial. Es más caro, pide tomar medidas con cuidado y, si cambias de talla, hay que volver a ajustarlo.

El **ajuste fino** (*fine-tuning*) es seguir entrenando un modelo existente con ejemplos propios de la empresa (miles de pares de entrada y salida correcta) para que aprenda un estilo, un vocabulario o un formato que con instrucciones no se logra de forma confiable. Hoy casi nunca se reentrena el modelo entero: técnicas como **LoRA** (*Low-Rank Adaptation*, adaptación de bajo rango) entrenan solo una capa pequeña que se agrega al modelo, lo que lo hace más barato. Otra variante es la **destilación** (*distillation*): un modelo grande enseña a uno pequeño a hacer una sola tarea, y el pequeño queda más rápido y barato.

El nivel 5 conviene en pocos casos: cuando una tarea se repite millones de veces y el costo por consulta importa, cuando hace falta una salida estructurada siempre igual, o cuando el lenguaje del negocio es tan propio que el modelo general se equivoca. Exige datos etiquetados con permiso y sin datos sensibles, un **conjunto de oro** (*golden set*) de ejemplos con su respuesta correcta para comparar contra el modelo base, versiones de cada entrenamiento y un **enrutamiento** (*routing*) que envía cada tarea al modelo más pequeño que alcanza la calidad y vuelve al modelo general si el ajustado falla. Para la empresa ficticia, un candidato sería un modelo pequeño que clasifica los 40.000 contactos del mes en sus categorías, más barato que mandar cada uno a un modelo grande.

### Práctica (en el navegador): El árbol de un modelo abierto

Vas a ver cuántas versiones ajustadas existen de un modelo de lenguaje abierto. Solo necesitas el navegador; Hugging Face, el sitio donde se publican modelos abiertos, no pide registro para mirar.

1. Abre la [página del modelo Qwen2.5-7B-Instruct](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct) en Hugging Face.
2. En la columna de la derecha busca el recuadro **Model tree**. Anota cuántos modelos hay en **Finetunes** (ajustados), **Adapters** (capas pequeñas tipo LoRA) y **Quantizations** (versiones comprimidas).
3. Entra en **Finetunes** y abre dos o tres de la lista. Lee para qué tarea o idioma se ajustó cada uno.

**Qué observar:** de un solo modelo base salen cientos o miles de variantes, cada una especializada en algo. Eso es el nivel 5: tomar un modelo general y adaptarlo. Fíjate también en cuántas descargas tiene el modelo base frente a las variantes: casi todo el mundo usa el general, y por eso el ajuste se reserva para cuando los otros niveles no alcanzan. Los números cambian cada día.

## Qué exige cada nivel: datos, sistemas, personas y controles

Cada peldaño agrega exigencias a las del anterior; ninguna desaparece al subir. La tabla resume lo nuevo de cada nivel.

| Nivel | Datos | Sistemas | Personas | Controles | KPI típico |
|---|---|---|---|---|---|
| 1 · Generar con contexto | Documentos ordenados, con dueño, fecha y permisos | Proveedor de modelos, conectores, base vectorial | Dueño de producto, experto del área | Citas obligatorias, abstenerse sin evidencia, filtro de datos sensibles | Precisión evaluada por personas, satisfacción |
| 2 · Interacciones personalizadas | Perfiles, permisos, historial de conversaciones con retención | SSO y RBAC, almacén de memoria, canales | Diseñador de la conversación, soporte para el traspaso | Memoria acotada y visible, consentimiento | Resolución sin escalar, uso repetido |
| 3 · Automatizaciones | Datos de prueba, APIs documentadas | Servidores de herramientas (MCP), orquestador, motor de políticas | Ingeniero de integración, aprobadores | Simulación, aprobación, idempotencia, auditoría | Éxito de la automatización, errores, horas liberadas |
| 4 · Agentes | Eventos en tiempo real, relaciones entre datos | Plataforma de agentes, evaluadores | Responsable de operación del agente | Presupuestos, puntos de control, interruptor, trazas | Tareas completas con éxito, reversiones |
| 5 · Modelos ajustados | Ejemplos etiquetados, conjunto de oro | Infraestructura de entrenamiento, registro de modelos, enrutador | Especialista en datos y en aprendizaje automático | Evaluación contra el modelo base, plan de vuelta atrás | Mejora sobre el modelo base, costo por tarea |

El laboratorio permite subir a la empresa ficticia peldaño a peldaño y ver qué se habilita, qué se acumula y qué riesgo nuevo aparece.

> **Laboratorio interactivo: Simulador de la escalera**
>
> Elige un nivel y mira qué se habilita en la empresa ficticia, qué exige (lo nuevo aparece marcado) y qué riesgo aparece. Después activa «Llegar sin pasar por los anteriores» y mira qué queda en el aire.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html#02-lab-1

## Por qué no conviene saltar niveles

La tentación es empezar por arriba: «queremos agentes». Los proveedores muestran demostraciones de agentes que hacen todo solos, y el nivel 1 parece poco ambicioso. Hay tres razones para no saltar.

**La primera es técnica: cada nivel usa al anterior.** Un agente que atiende una avería necesita saber qué dice la política de compensaciones (nivel 1), quién es cada cliente afectado y por qué canal prefiere que le avisen (nivel 2) y cómo crear una orden de visita con aprobación (nivel 3). Si esas piezas no existen, el agente las improvisa, y un agente que improvisa sobre datos inventados actúa sobre ellos.

**La segunda es de datos y de procesos.** Construir el nivel 1 obliga a ordenar los documentos, nombrar dueños y decidir quién ve qué. El nivel 3 obliga a documentar las APIs y los pasos de cada trámite. Ese orden es justamente lo que los niveles superiores dan por hecho.

**La tercera es de confianza.** La gente aprende a confiar en la IA cuando la ve acertar en algo que puede revisar: una respuesta con la fuente al lado. Los aprobadores aprenden a aprobar rápido cuando las vistas previas del nivel 3 salen bien semana tras semana. Una empresa que pone un agente sin ese camino recorrido encuentra la resistencia de quienes deben supervisarlo.

Subir en orden no significa subir lento ni hacerlo igual en toda la empresa. Un área puede estar en el nivel 3 mientras otra empieza el nivel 1. Lo que no conviene es que un caso dependa de un nivel que nadie construyó.

> **Laboratorio interactivo: Clasifica diez iniciativas**
>
> Diez iniciativas de una empresa de servicios genérica. Asígnale a cada una su nivel de la escalera y pulsa «Revisar» para ver cuál corresponde y por qué.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/02-la-escalera.html#02-lab-2

> **En la práctica.** **La empresa ficticia se ubica en la escalera.** Con la escalera en la mano, la directora de operaciones revisó los tres pilotos congelados. El resumen automático de llamadas es nivel 1, pero sin documentos: solo resume lo que se dijo. El bot de preguntas frecuentes de la web quiso ser nivel 2 (conversar con clientes) sin tener nivel 1 debajo: responde con textos escritos a mano hace un año, por eso lleva ocho meses «en prueba». Y el modelo que predice atrasos de pago no está en la escalera: es aprendizaje automático clásico, útil, pero otro tipo de proyecto. La decisión: la empresa no tiene hoy ningún nivel completo, y la meta del año es subir en orden, con una base común en los dos primeros meses, nivel 1 en atención y técnicos, después nivel 2 y nivel 3, y un piloto acotado de nivel 4 al final. Antes, falta saber si está preparada (capítulo 3).

## Cómo se construye cada nivel: otro curso

Este capítulo mira la escalera desde el negocio: qué habilita, qué exige y en qué orden. Cómo se construye cada nivel por dentro (fragmentar y recuperar documentos, diseñar herramientas MCP, evaluar respuestas, armar agentes) está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

## La idea clave

Cada nivel se apoya en el anterior: primero responder bien, después personalizar, después actuar. La escalera ordena las decisiones de todo el curso: el diagnóstico dice hasta qué nivel puede llegar la empresa hoy, el portafolio pone cada caso en su nivel y el plan de doce meses los sube en orden.

## Pruébate

### Pruébate

- **¿Qué agrega el nivel 1 a un modelo de lenguaje usado tal como viene?**
  Respuesta: Que responda con los documentos de la empresa: recupera los fragmentos relevantes, responde con ellos, cita la fuente y se abstiene si no hay evidencia (RAG).
- **¿Por qué el índice de documentos guarda metadatos como el dueño, la fecha y los permisos?**
  Respuesta: Para saber qué versión está vigente, a quién preguntar por ella y qué fragmentos puede ver cada persona. Sin fecha, el índice no distingue una política vencida de la actual.
- **En el nivel 3, ¿quién ejecuta realmente la acción en el sistema: el modelo o un programa?**
  Respuesta: Un programa. El modelo propone una llamada a una herramienta con datos estructurados; un programa la valida, revisa permisos, la simula, espera la aprobación y la ejecuta con una clave de idempotencia.
- **Si cada paso de un agente sale bien el 90 % de las veces, ¿qué tan probable es que una tarea de cinco pasos salga bien completa?**
  Respuesta: 0,9 multiplicado cinco veces da 0,59: un poco más de la mitad. Por eso los agentes llevan puntos de control, revisores y presupuestos.
- **¿Cuándo conviene el nivel 5?**
  Respuesta: Cuando una tarea se repite muchísimo y el costo o la velocidad importan, cuando hace falta un formato siempre igual o un lenguaje muy propio, y los niveles anteriores no alcanzan la calidad. Exige datos etiquetados, un conjunto de oro y un plan de vuelta atrás.
- **Nombra dos razones para no saltar de nivel.**
  Respuesta: Cada nivel usa las piezas del anterior (fuentes, identidad, herramientas con aprobación); construirlo ordena datos y procesos que los niveles superiores dan por hechos; y la confianza de usuarios y aprobadores se gana nivel a nivel.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ventana de contexto de un modelo de lenguaje y por qué limita cuántos fragmentos se le pueden pasar en una consulta?
   Pista: busca «context window» y compara cuántos tokens acepta cada modelo.
2. ¿Qué es la búsqueda híbrida y por qué muchos sistemas combinan la búsqueda por significado con la búsqueda por palabras exactas?
   Pista: busca «hybrid search BM25 embeddings».
3. ¿Qué es la inyección de instrucciones (*prompt injection*) y por qué preocupa más en un asistente que puede usar herramientas?
4. ¿Qué es la cuantización de un modelo y qué se gana y qué se pierde al hacerla?
5. ¿Qué es un grafo de conocimiento (*knowledge graph*) y en qué se diferencia de una base de datos vectorial?

## Para saber más

### Para saber más

- [Model Context Protocol: introducción oficial](https://modelcontextprotocol.io/) · documentación del estándar, en inglés
- [Generación aumentada por recuperación](https://es.wikipedia.org/wiki/Generaci%C3%B3n_aumentada_por_recuperaci%C3%B3n) · artículo de Wikipedia
- [Air Canada y su chatbot: qué decidió el tribunal](https://www.bbc.com/travel/article/20240222-air-canada-chatbot-misinformation-what-travellers-should-know) · BBC, en inglés
- [Aplicaciones con IA: cómo se construye cada nivel](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · curso del sitio
