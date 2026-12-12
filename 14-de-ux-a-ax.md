---
titulo: "De UX a AX: cómo cambia la experiencia de clientes y empleados"
curso: "IA en la empresa"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# De UX a AX: cómo cambia la experiencia de clientes y empleados

*Durante treinta años, usar un sistema fue llenar pantallas. Con la IA dentro de los procesos aparece otra forma de trabajar: se pide en una conversación, la IA prepara el cambio, la persona lo ve antes de aplicarlo y puede deshacerlo. Este capítulo recorre esa transición, de la experiencia de usuario a la experiencia agéntica, y cierra el año de la empresa ficticia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html.

Es el mes 12 en la empresa ficticia. Una clienta escribe por mensajería que el jueves no estará en casa y pregunta si el técnico puede ir el viernes. Hace un año, ese pedido pasaba por tres sistemas y cinco minutos de una coordinadora. Hoy, el asistente encuentra un hueco el viernes a las nueve con un técnico de la misma zona, prepara el cambio y, como es una reprogramación simple, la aplica dentro de la muestra que revisa la coordinadora. Si fuera una reprogramación difícil, a la coordinadora le llegaría una tarjeta al chat con dos botones: «Aprobar» y «Cambiar».

Lo que cambió no es solo la velocidad. Cambió la forma en que una persona trabaja con los sistemas. A esa forma se le está llamando **experiencia agéntica** (*agentic experience*, AX), en contraste con la **experiencia de usuario** (*user experience*, UX) de siempre, la de pantallas, menús y formularios. Este capítulo explica qué significa ese paso, qué tecnología lo sostiene y qué reglas lo hacen seguro.

> **Imagínalo así.** Piensa en cómo llegas a un lugar desconocido. Primero, con un mapa de papel: tú buscas, tú decides cada esquina. Después, con un GPS que sugiere la ruta, pero tú manejas. Después, con un chofer a quien le dices la dirección y que te pregunta antes de tomar la autopista con peaje. Y al final, con un chofer que conoce tu agenda, ve el tráfico y te avisa: «si salimos ahora llegas a tiempo; ¿salimos?». En los cuatro casos llegas al mismo lugar. Lo que cambia es quién hace el trabajo, quién decide y cuándo te preguntan.

## Cuatro etapas: pantallas, copiloto, conversación con acciones y agentes con objetivos

La transición de UX a AX no ocurre de golpe. Pasa por cuatro etapas, y en una misma empresa conviven todas: un proceso puede estar en la cuarta mientras otro sigue en la primera.

1. **Pantallas.** La persona navega menús, llena formularios y copia datos de un sistema a otro. La ayuda es estática: un manual o una página de preguntas frecuentes. Todo el contexto lo lleva la persona en la cabeza.
2. **Copiloto** (*copilot*). Un panel de asistente vive dentro de la aplicación, al costado de la pantalla. Conoce lo que la persona está mirando, responde con fuentes, sugiere el paso siguiente y prepara borradores, pero no aplica nada. Los borradores de reclamos de la empresa ficticia son un copiloto.
3. **Conversación con acciones.** La persona pide en palabras y el asistente actúa en los sistemas mediante **herramientas** (*tools*): funciones con nombre, entradas y salidas definidas que el modelo puede invocar, por ejemplo «consultar agenda» o «reprogramar orden». Antes de aplicar, muestra qué va a cambiar. Es el nivel 3 de la escalera del capítulo 2.
4. **Agentes con objetivos.** La persona fija un objetivo («que ninguna visita de la zona norte se pierda por ausencia del cliente») y el agente planifica, actúa dentro de sus límites y avisa en los puntos de control. La iniciativa ya no es solo de la persona: el agente propone antes de que se lo pidan.

*Diagrama: **Las cuatro etapas de UX a AX.** Cada columna es una etapa, de izquierda a derecha. Las filas responden lo mismo en todas: quién inicia el trabajo, quién lo ejecuta, qué ve la persona y dónde está el control. La franja de abajo muestra cómo se mueve el esfuerzo: en pantallas, casi todo es de la persona; en la etapa de agentes, la persona fija el objetivo y aprueba en los puntos de control. La fila del control, con borde más grueso, recuerda que el control nunca desaparece: cambia de lugar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html#14-diagrama-1))

Fíjate en que ninguna etapa elimina a la persona. Lo que cambia es dónde pone su atención: en la primera, en encontrar y copiar datos; en la última, en decidir. El laboratorio pone el mismo trámite en las cuatro etapas para que veas la diferencia paso a paso.

> **Laboratorio interactivo: El mismo trámite en las cuatro etapas**
>
> Una clienta pide pasar su visita técnica del jueves al viernes en la mañana. Elige una etapa y avanza paso a paso: verás quién hace cada paso (la persona, la IA o un sistema), cuántas pantallas se abren y cuánto tiempo pone la persona. Las barras comparan las cuatro etapas. Fíjate en dónde queda la decisión en cada una.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html#14-lab-1

## La conversación cambia la pantalla y la pantalla cambia la conversación

Un error común al llevar la IA a una aplicación es pegar un chat al costado que no sabe nada de la pantalla. La persona pregunta «¿qué visitas tengo mañana?», el chat responde con una lista en texto, y la pantalla sigue mostrando otra cosa. Son dos mundos que no se hablan, y la persona vuelve a copiar y pegar, ahora entre el chat y el sistema.

En una buena experiencia agéntica, la conversación y la pantalla están **sincronizadas**:

- **De la conversación a la pantalla.** Si la coordinadora escribe «muéstrame las visitas de la zona 3 con tickets abiertos esta semana», la tabla de la pantalla se filtra sola: zona 3, esta semana, tickets abiertos. El asistente no describe el resultado; lo pone donde la persona ya trabaja.
- **De la pantalla a la conversación.** Si la coordinadora selecciona tres órdenes en la tabla, el asistente ya sabe de qué se habla: «reprograma estas tres al lunes» funciona sin repetir los números. Las selecciones aparecen como **fichas de contexto** (*context chips*) junto a la caja de texto, y se pueden quitar con un clic.

Por debajo, la tecnología tiene tres piezas. Un **orquestador** (*orchestrator*) recibe el pedido, arma las instrucciones para el modelo y decide qué herramienta llamar. Las herramientas se publican con un **esquema** (*schema*), una descripción formal de qué datos piden y qué devuelven, casi siempre en el formato **JSON Schema**; con ese esquema el orquestador valida los datos y la pantalla puede dibujar un formulario automático cuando falta algo. Y un **bus de eventos** (*event bus*), un canal por el que las partes de la aplicación se avisan cosas, mantiene juntas la conversación y la pantalla: cuando una herramienta cambia una orden, publica un evento y la tabla se actualiza sin recargar.

Para conectar el asistente con los sistemas sin programar cada integración desde cero, se usa cada vez más el **MCP** (*Model Context Protocol*, protocolo de contexto para modelos), un estándar abierto con el que un sistema expone sus herramientas y datos a cualquier asistente compatible. El sistema de órdenes de la empresa ficticia publica, por ejemplo, `ordenes.consultar`, `agenda.huecos` y `ordenes.reprogramar`, cada una con su esquema y con el permiso que exige. Cómo se construye un servidor MCP está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

## Vista previa y deshacer: ninguna acción automática escondida

> **Imagínalo así.** Las tiendas en línea no cobran cuando tocas «comprar»: primero muestran el carrito con el total, la dirección y la fecha de entrega, y solo después confirmas. Y muchos servicios de correo dan unos segundos para «deshacer el envío». Nadie siente que eso lo frene; al contrario, es lo que da confianza para comprar o enviar rápido.

La regla de oro de la experiencia agéntica es que **ninguna acción automática queda escondida**. Antes de cambiar algo en un sistema, el asistente muestra una **vista previa** (*preview*) del cambio: qué dato tenía, qué dato tendrá y a quién le llega el aviso. En la pantalla, el cambio aparece como un **cambio fantasma** (*ghost change*): la orden del jueves tachada y la del viernes resaltada, todavía sin aplicar. La persona elige «Aplicar», «Cambiar» o «Cancelar».

Detrás de esa pantalla hay tres mecanismos:

- **Ejecución de prueba** (*dry run*). La herramienta corre en modo «solo calcular»: valida el cambio, detecta conflictos (el técnico ya tiene otra visita) y devuelve el resultado sin aplicarlo.
- **Clave de idempotencia** (*idempotency key*). Cada acción lleva un identificador único. Si la persona pulsa «Aplicar» dos veces, o la red repite el pedido, el sistema reconoce la clave y no crea dos reprogramaciones.
- **Acción de compensación** (*compensating action*). «Deshacer» no borra la historia: ejecuta la acción inversa (devolver la visita al jueves, avisar al técnico) y deja las dos en el registro. Por eso cada herramienta que cambia algo se diseña junto con su forma de deshacerse, y el botón «Deshacer» tiene un plazo claro.

*Diagrama: **Pedir, ver antes, aplicar y deshacer.** Los participantes están arriba y el tiempo corre hacia abajo. ① La coordinadora pide el cambio en el chat; ② el orquestador llama a la herramienta `ordenes.reprogramar` en modo de prueba; ③ el sistema de órdenes devuelve el cambio calculado, sin aplicarlo; ④ la pantalla muestra el cambio fantasma; ⑤ la coordinadora pulsa «Aplicar»; ⑥ el orquestador ejecuta con la clave de idempotencia; ⑦ el sistema publica el evento, el registro guarda quién aprobó y la pantalla se actualiza; ⑧ si la coordinadora pulsa «Deshacer» dentro del plazo, corre la acción de compensación. A la derecha, las fases: pedir, ver antes, aplicar y poder volver.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html#14-diagrama-2))

Las acciones automáticas también se **etiquetan**: en la ficha del cliente se lee «reprogramado por el asistente, aprobado por la coordinadora, 9:12», no un cambio anónimo. Y cada herramienta tiene el **mínimo privilegio** (*least privilege*): el asistente de reprogramación puede mover visitas, pero no cancelar servicios ni tocar la facturación, aunque el modelo «quiera».

## Humano en el bucle por mensajería: aprobar desde el correo, el chat o el teléfono

El capítulo 9 fijó que una persona aprueba hasta que la automatización demuestra que es segura. Pero si para aprobar hay que entrar a un sistema, buscar la solicitud y llenar un formulario, la aprobación se vuelve el cuello de botella. La experiencia agéntica lleva la aprobación a donde está la persona: el chat interno, el correo, una notificación en el celular o, si es urgente, una llamada.

La aprobación llega como una **tarjeta interactiva**: un mensaje con el resumen del cambio, la razón y dos o tres botones. Los formatos más conocidos son las **tarjetas adaptables** (*Adaptive Cards*), un formato abierto en JSON que se muestra igual en varias aplicaciones de chat y correo, y los mensajes interactivos de las plataformas de mensajería. La práctica de esta sección construye una.

Para que aprobar desde un mensaje sea seguro, la tecnología pone varias condiciones:

- **Enlaces firmados que expiran** (*signed, expiring links*). El botón lleva un código que prueba que el mensaje lo generó la empresa, para esa persona y esa solicitud, y que deja de servir después de un plazo. Un correo reenviado o viejo no aprueba nada.
- **Verificación al aplicar.** Al recibir el «Aprobar», el orquestador comprueba otra vez la identidad y el permiso de quien aprueba, y que el cambio siga siendo válido (el hueco del viernes podría haberse ocupado).
- **Preferencias y consentimiento.** Cada persona elige su canal preferido, su horario de silencio y su suplente. Los mensajes a clientes, además, respetan el consentimiento que dieron: si un cliente no aceptó mensajes por una aplicación, no se le escribe por ella.
- **Escalamiento** (*escalation*). Si nadie responde, la solicitud no se queda esperando para siempre: pasa al canal secundario, después al suplente y después a quien supervisa, con tiempos acordados. Todo en el mismo hilo, para que nadie apruebe dos veces.

*Diagrama: **Una aprobación que nadie responde.** Los participantes están arriba y el tiempo corre hacia abajo; a la izquierda, los minutos. ① El orquestador de mensajes envía la tarjeta al chat de la coordinadora titular, con un enlace firmado que vence en dos horas; ② a los 15 minutos sin respuesta, le envía un mensaje corto al celular; ③ a los 30 minutos, la solicitud pasa al coordinador suplente; ④ el suplente aprueba desde el chat; ⑤ el orquestador verifica firma, identidad y vigencia del hueco, y aplica; ⑥ avisa a la titular en el mismo hilo que ya está resuelto, y el registro guarda quién aprobó y por qué canal.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html#14-diagrama-3))

> **Laboratorio interactivo: Aprobaciones en el canal**
>
> Una reprogramación espera aprobación. Elige el canal preferido de la coordinadora, cuánto se espera antes de escalar y qué pasa con las personas (responde la titular, está en el campo o nadie responde). La línea de tiempo muestra cada mensaje enviado, quién aprueba y en qué minuto, comparado con la meta de aprobar en menos de 30 minutos y con el vencimiento del enlace.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html#14-lab-2

### Práctica (en el navegador): Una tarjeta de aprobación con dos botones

Vas a armar una tarjeta de aprobación en el diseñador público de tarjetas adaptables. Es gratuito, funciona en el navegador y no pide registro; está en inglés.

1. Abre el [diseñador de Adaptive Cards](https://adaptivecards.io/designer). A la izquierda verás los elementos, al centro la tarjeta y abajo su JSON (*Card Payload Editor*).
2. Arrastra un *TextBlock* y escribe «Reprogramar visita: jueves → viernes 9:00». Agrega otro con «Técnico de la zona norte · traslado 20 min».
3. Arrastra un *ActionSet* debajo y deja dos acciones: llama a la primera «Aprobar» y a la segunda «Cambiar».
4. Mira el JSON de abajo: busca el tipo de cada acción (`Action.Submit` o `Action.Execute`) y los textos que escribiste.
5. Cambia, arriba, la aplicación anfitriona (*Select host app*) y mira cómo la misma tarjeta se dibuja con otro estilo.

**Qué observar:** la tarjeta es solo datos, un JSON con textos y acciones; cada aplicación la dibuja a su manera. Por eso la misma aprobación puede llegar por chat o por correo sin rediseñarla. Fíjate en lo que el JSON no tiene: ni la firma del enlace ni la verificación de quién aprueba. Eso lo pone el servicio que envía y recibe la tarjeta, como explica esta sección. Los nombres del diseñador pueden cambiar con las versiones.

## Los procesos como flujos que la IA ayuda a mejorar, con revisión antes de cambiar

Toda empresa repite procesos: instalar, reprogramar, cobrar, atender una avería. Cuando un proceso se describe como un **flujo** (*workflow*) explícito, con sus estados, sus transiciones y sus excepciones, se puede ejecutar siempre igual, medir y mejorar. Ese flujo corre en un **orquestador de flujos** (*workflow orchestrator*): hay herramientas visuales del mercado como n8n, y motores para procesos largos y críticos como Temporal, entre otros ejemplos.

> **Imagínalo así.** Un restaurante con varias sucursales tiene una receta escrita para cada plato. Si un cocinero descubre que el arroz sale mejor con cinco minutos menos de fuego, no lo cambia por su cuenta en una sucursal: lo propone, el jefe de cocina lo prueba, y si funciona se cambia la receta en todas, con fecha. La receta mejora sin que cada cocina invente la suya.

La IA ayuda en un flujo de tres maneras. **Hace pasos**: redacta el aviso, clasifica el caso, propone la visita. **Revisa el flujo**: compara el diseño con buenas prácticas y avisa, por ejemplo, que un paso que cambia datos no tiene forma de deshacerse. Y **propone mejoras**: con el registro de miles de ejecuciones, encuentra dónde se atasca el proceso y sugiere un cambio.

Esto último es lo más nuevo, y la regla es la misma de todo el curso: **la IA propone, una persona decide**. El ciclo es así: el flujo registra cada paso, con tiempos, aprobaciones y resultados; la IA analiza el registro y propone una diferencia concreta sobre la definición del flujo; el cambio se prueba con datos históricos o en modo sombra; el dueño del proceso lo aprueba en el comité de cambios; y se publica como una versión nueva, con la anterior guardada para volver atrás, igual que las instrucciones del capítulo 9.

> **En la práctica.** **Una mejora que propuso el registro.** En el mes 10, el análisis del flujo de reprogramación de la empresa ficticia mostró que una de cada cuatro reprogramaciones aprobadas terminaba en una segunda reprogramación, porque el técnico asignado no llevaba el equipo necesario. La IA propuso agregar un paso: verificar el inventario de la camioneta antes de ofrecer el hueco. El jefe de operaciones de campo lo probó un mes con datos históricos, vio que las segundas reprogramaciones caían a la mitad y lo aprobó como versión nueva del flujo. Nadie cambió el proceso en producción a ciegas.

## De la lista de pendientes a «haz esto»: tareas con pasos, porqué y acción

La lista de pendientes tradicional dice qué falta, pero no cómo ni por qué ahora. «Llamar a clientes con visita fallida» puede ser una tarea de cinco minutos o de una tarde, y no dice por dónde empezar. La experiencia agéntica convierte cada pendiente en una tarjeta «**haz esto**» (*do this*): una tarea con contexto, pasos y una acción a un toque.

*Diagrama: **La anatomía de una tarjeta «haz esto».** Al centro, la tarjeta que recibe un técnico al empezar el día; alrededor, sus partes señaladas: el objetivo en una línea y el indicador que mueve; por qué ahora (las señales que la originaron); las condiciones previas que ya se comprobaron; los pasos con su tiempo estimado; el botón de acción con «Simular» al lado; y el criterio de éxito que el sistema verifica solo. Abajo, de dónde salen los datos: órdenes, inventario, base de conocimiento y registro.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html#14-diagrama-4))

Una tarjeta «haz esto» tiene siempre las mismas partes:

- **Qué y para qué**: el objetivo en una línea, conectado con un indicador del área («la visita de la cuenta 48213 está en riesgo: el cliente no confirmó»).
- **Por qué ahora**: las señales que la originaron, visibles, para que la persona pueda no estar de acuerdo.
- **Pasos**: la secuencia sacada del procedimiento del área, con el tiempo estimado de cada uno.
- **Acción**: los botones que ejecutan las herramientas permitidas, con «Simular» o «Aprobar» cuando corresponde.
- **Criterio de éxito**: lo que el sistema comprueba para dar la tarea por terminada, sin que nadie tenga que marcarla.

La lista se ordena por el impacto en los objetivos del área y por la urgencia, y no por el orden de llegada. Para el técnico de la empresa ficticia, el día empieza con tres o cuatro tarjetas en el celular, no con una lista de quince órdenes. Es la evolución natural del asistente de nivel 2 del mes 8: además de saber qué órdenes tiene, le dice cuál atender primero y por qué.

## La memoria: qué recuerda el asistente, quién lo ve y cómo se borra

Un asistente que recuerda es más útil: no vuelve a preguntar la zona del técnico ni el canal preferido de la clienta. Pero recordar es guardar datos de personas, y eso tiene reglas. Conviene separar cuatro tipos de **memoria** (*memory*):

| Tipo | Qué guarda | Cuánto dura | Quién la ve |
|---|---|---|---|
| De la conversación | Lo dicho en la sesión y los resultados de las herramientas, dentro de la ventana de contexto del modelo | Lo que dura la sesión | La persona y el asistente |
| De la tarea | Un resumen de decisiones y compromisos que sobrevive al cambio de canal | Horas o pocos días | La persona y quien hereda la tarea |
| Del perfil | Preferencias, rol, zona, canal preferido, horario de silencio | Mientras la persona lo acepte | La persona, que puede ver y editar |
| De la organización | Manuales, políticas y casos resueltos: la base de conocimiento | Según la vigencia de cada documento | Según los permisos de cada documento |

La memoria de la organización es la base de conocimiento con búsqueda con fuentes del nivel 1: se consulta con **RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación), respetando los permisos de cada documento. Las otras tres son de personas, y la política de la empresa ficticia fija para ellas cuatro reglas: la memoria de perfil se activa con **consentimiento** (*consent*) explícito; la persona puede ver lo que el asistente recuerda de ella y borrarlo; cada tipo tiene un plazo de **retención** (*retention*) después del cual se borra solo; y nada de la memoria de un empleado se usa para evaluarlo. Para los clientes rige además la ley de protección de datos de cada país, con su derecho a pedir que se borren sus datos.

### Práctica (en el navegador): Lo que recuerda un asistente de ti

Vas a mirar, sin cambiar nada, la memoria de un asistente de IA gratuito que ya uses (cualquiera de los públicos sirve; casi todos tienen una sección de memoria o personalización en su configuración).

1. Abre la configuración del asistente y busca la sección de memoria, personalización o datos (*Memory*, *Personalization* o *Data controls*).
2. Anota si la memoria está activada y si la activaste tú o venía activada.
3. Si hay una lista de lo que recuerda, léela y clasifica cada elemento en los tipos de la tabla: conversación, tarea, perfil u organización.
4. Busca cómo se borra un recuerdo y cómo se apaga la memoria, y anota cuántos clics toma. No borres nada si no quieres.

**Qué observar:** los asistentes públicos guardan sobre todo memoria de perfil (tu trabajo, tus preferencias, tu forma de escribir), y la mayoría permite verla y borrarla. Compara con las cuatro reglas de la sección: ¿te pidió permiso?, ¿lo puedes ver?, ¿tiene plazo?, ¿sabes para qué se usa? Un asistente de empresa debería responder que sí a las cuatro. Las opciones y sus nombres cambian según el asistente y el país.

## El año completo de la empresa ficticia en una página

Hace doce meses, la empresa ficticia tenía IA, pero ningún proceso cambiado: un tercio de las personas usando asistentes con cuentas propias, 50 licencias de las que 18 se usaban cada semana y tres pilotos sueltos. La primera decisión fue no comprar más: nombrar patrocinadora a la directora de operaciones, congelar los pilotos y diagnosticar.

*Diagrama: **El año en una página.** A la izquierda, el mes 0: personas con IA por su cuenta, tres pilotos sueltos y ningún proceso cambiado. Al centro, la línea de los doce meses con sus cuatro tramos: base (meses 1 y 2), nivel 1 (meses 3 a 6), niveles 2 y 3 (meses 5 a 9) y piloto de nivel 4 (meses 10 a 12). A la derecha, el mes 12: cinco procesos cambiados en producción, un piloto de nivel 4 y las cifras que los respaldan, cada una comparada con su línea base.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/14-de-ux-a-ax.html#14-diagrama-5))

|  | Mes 0 | Mes 12 |
|---|---|---|
| Procesos cambiados | 0 | 5 en producción y 1 piloto de nivel 4 |
| Uso semanal de la IA aprobada | 18 personas | 72 % del personal, unas 580 de 800 |
| Campeones | 0 | 24, uno por equipo |
| Minutos por respuesta a un reclamo escrito | 11 | 7,4 |
| Espera de un reclamo escrito | hasta 3 días | 1 día |
| Horas liberadas al mes en reclamos | — | unas 290 |
| Llamadas de los técnicos al soporte interno | línea base | −35 % |
| Lugar en la escalera | uso individual y pilotos sueltos | nivel 3 en un proceso y piloto de nivel 4 |

Los cinco procesos son la respuesta a reclamos escritos (borradores con fuentes), la consulta técnica en campo (búsqueda en manuales desde el celular), los recordatorios de cobranza (ajustados en el mes 6 y en producción desde el mes 9), la reprogramación de visitas (de la simulación en el mes 7 a la aprobación por muestra en el mes 9) y el inicio del día del técnico (el asistente que conoce sus órdenes). El agente de avería masiva sigue en piloto, aprobando cada acción. El bot de la web volverá en el año 2, esta vez sobre la base de conocimiento, y el modelo de mora pasará a la plataforma común.

Y la experiencia cambió para los dos lados. Para la clienta, reprogramar es un mensaje y una confirmación. Para la coordinadora, es aprobar desde el chat lo que antes eran cinco minutos entre tres pantallas, con la posibilidad de deshacer. Ninguno de los dos ve la pasarela, el registro ni los conjuntos de oro, pero sin ellos nada de esto sería seguro.

> **En la práctica.** **La última decisión del año.** En el comité del mes 12, alguien propuso pasar la reprogramación de visitas a «automático con vigilancia» en todas las zonas. La directora de operaciones pidió lo mismo que en el mes 1: los números. La reprogramación simple llevaba tres meses por encima del criterio y pasó al peldaño siguiente; la compleja siguió con aprobación de cada una. El plan del año 2 empezó como empezó el primero: con el diagnóstico repetido, el portafolio revisado y la pregunta de siempre, qué proceso cambia y cómo se mide.

## La idea clave

La experiencia agéntica muestra antes de hacer y deja deshacer. La persona pide en palabras o fija un objetivo; la IA prepara el cambio con herramientas que tienen esquema y permisos; la pantalla lo muestra antes de aplicarlo; la aprobación llega al canal donde está la persona; todo queda registrado y se puede revertir; y lo que el asistente recuerda, la persona lo puede ver y borrar.

Con eso termina el recorrido del curso: diagnosticar, elegir los casos, organizarse, llevarlos a la gente, medir y escalar. La empresa ficticia no compró su adopción: la construyó proceso por proceso, con una métrica en cada uno. El año 2 empieza con la misma ruta y con una ventaja: ahora la empresa sabe recorrerla.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre un copiloto y una conversación con acciones?**
  Respuesta: El copiloto conoce el contexto, responde y prepara borradores, pero no aplica nada: la persona hace el cambio. En la conversación con acciones, el asistente llama a herramientas que cambian los sistemas, después de mostrar una vista previa y con la aprobación de la persona.
- **¿Para qué sirve una clave de idempotencia?**
  Respuesta: Para que una misma acción no se ejecute dos veces si la persona pulsa dos veces o la red repite el pedido: el sistema reconoce la clave y no duplica el cambio.
- **¿Por qué «deshacer» se implementa como una acción de compensación y no como un borrado?**
  Respuesta: Porque el cambio ya tuvo efectos (avisos, agendas) que hay que revertir con la acción inversa, y porque el registro debe conservar las dos acciones para saber qué pasó.
- **¿Qué impide que un correo reenviado o viejo apruebe una reprogramación?**
  Respuesta: El enlace firmado que expira: solo vale para esa persona, esa solicitud y un plazo. Además, al aplicar, el orquestador verifica de nuevo identidad, permiso y que el cambio siga siendo válido.
- **¿Qué partes tiene una tarjeta «haz esto»?**
  Respuesta: El objetivo y el indicador que mueve, por qué ahora, los pasos con su tiempo, la acción (con simular o aprobar) y el criterio de éxito que el sistema verifica.
- **¿Qué cuatro reglas pone la empresa ficticia a la memoria de personas?**
  Respuesta: Se activa con consentimiento, la persona puede verla y borrarla, cada tipo tiene un plazo de retención y no se usa para evaluar a los empleados.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es OAuth 2.0 y cómo permite que un asistente actúe en un sistema en nombre de una persona sin conocer su contraseña?
   Pista: busca «OAuth delegated authorization» y «on-behalf-of».
2. ¿Cómo se firma un enlace con HMAC y por qué no se puede falsificar sin la llave?
   Pista: busca «signed URL HMAC expiration».
3. ¿Qué es el patrón saga en sistemas distribuidos y qué relación tiene con las acciones de compensación?
4. ¿Qué es BPMN y para qué se usa al describir procesos de negocio?
   Pista: busca «Business Process Model and Notation».
5. ¿Qué diferencia hay entre RCS y SMS para los mensajes de una empresa a sus clientes?

## Para saber más

### Para saber más

- [Model Context Protocol](https://modelcontextprotocol.io) · el estándar abierto para conectar asistentes con sistemas, en inglés
- [AI: First New UI Paradigm in 60 Years, Nielsen Norman Group](https://www.nngroup.com/articles/ai-paradigm/) · la interfaz por intención, en inglés
- [Adaptive Cards](https://adaptivecards.io) · el formato abierto de tarjetas interactivas, en inglés
- [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html) · curso del sitio
