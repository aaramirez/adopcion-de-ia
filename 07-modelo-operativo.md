---
titulo: "El modelo operativo: centro de excelencia, roles y campeones"
curso: "IA en la empresa"
posicion: "Capítulo 07 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El modelo operativo: centro de excelencia, roles y campeones

*Con el portafolio elegido y el primer caso de negocio aprobado, falta decidir quién hace qué. Este capítulo compara los modelos centralizado, federado y de centro con ramas, define el centro de excelencia, los seis roles de cada caso, los campeones por área y el comité que aprueba, pausa y cierra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html.

Hasta aquí la empresa ficticia decidió qué hacer: cinco prioridades y un primer caso de negocio aprobado por etapas. Ahora aparece la pregunta que más discusiones produce en cualquier empresa: ¿quién lo hace? ¿El área de sistemas, porque es tecnología? ¿Atención al cliente, porque es su proceso? ¿Un equipo nuevo? ¿Un proveedor?

La respuesta se llama **modelo operativo** (*operating model*): la forma en que la empresa organiza a las personas, las decisiones y la tecnología compartida para que los casos de IA se construyan, se operen y se mejoren. No es un organigrama nuevo ni un departamento más. Es un acuerdo sobre tres cosas: quién decide qué casos se hacen, quién los construye y quién es dueño de cada uno cuando ya funciona.

## Tres modelos: centralizado, federado y centro con ramas

> **Imagínalo así.** Piensa en una cadena de restaurantes. En el primer modelo, una cocina central prepara todos los platos y los manda a las sucursales: la calidad es pareja, pero si las sucursales crecen, la cocina central no da abasto y los pedidos esperan. En el segundo, cada sucursal cocina lo suyo con su propio chef: es rápido y se adapta a cada barrio, pero el mismo plato sabe distinto en cada local y cada uno compra sus propios hornos. En el tercero, la cocina central prepara las bases, las salsas y las recetas, y entrena a los cocineros; cada sucursal termina los platos con sus ingredientes frescos. Esos son los tres modelos operativos de la IA.

- **Centralizado** (*centralized*). Un solo equipo construye y opera todos los casos de IA para toda la empresa. Funciona bien al principio: pocas personas con las habilidades escasas, reglas parejas y una sola plataforma. Su límite es la capacidad: cuando los casos se multiplican, se forma una fila y las áreas sienten que la IA «es de otros».
- **Federado** (*federated*). Cada área tiene su propio equipo y sus propias herramientas. Es rápido y cercano al negocio, pero duplica plataformas, contratos y personas técnicas, y cada área aplica reglas distintas sobre los datos. Sirve en empresas muy grandes, con unidades de negocio que ya tienen equipos técnicos propios.
- **Centro con ramas** (*hub and spoke*). Un centro pequeño da la plataforma, las reglas, la formación y el acompañamiento; las áreas (las ramas) son dueñas de sus casos y los construyen con apoyo del centro. Es el modelo al que llegan la mayoría de las empresas medianas después del primer año.

*Diagrama: **Tres modelos operativos.** Cada columna es un modelo. En el centralizado, un solo equipo en el centro construye para las cuatro áreas, y las flechas solo salen del centro. En el federado, cada área tiene su propio equipo y su propia plataforma, sin centro. En el centro con ramas, el centro entrega plataforma y reglas, las áreas construyen con sus campeones, y las flechas van y vuelven. Abajo, la ventaja principal y el riesgo principal de cada uno.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html#07-diagrama-1))

Ninguno es «el correcto». Cada uno resuelve un problema y crea otro, y por eso el modelo cambia con el tiempo: lo que conviene con tres casos no conviene con treinta. El final del capítulo vuelve sobre eso con un laboratorio.

## El centro de excelencia: qué hace y qué no

El corazón de los modelos centralizado y de centro con ramas es el **centro de excelencia** (*center of excellence*, CoE): un equipo pequeño y estable que concentra las habilidades de IA y las pone al servicio de toda la empresa. El nombre suena grande; en una empresa de 800 personas suelen ser entre tres y seis personas.

Lo que hace el centro de excelencia:

- **Opera la plataforma común.** La pasarela por la que pasan todas las llamadas a los modelos, con su registro de consumo; la conexión con la identidad corporativa y el **inicio de sesión único** (*single sign-on*, SSO); el índice de la base de conocimiento; el **registro de instrucciones** (*prompt registry*), donde las instrucciones de cada caso se guardan con versión, como cualquier código; y el banco de evaluación con las preguntas de prueba de cada caso.
- **Escribe las reglas.** La política de uso (capítulo 9), las plantillas de ficha y de caso de negocio, los criterios de salida de los pilotos y los controles mínimos que todo caso debe cumplir.
- **Negocia con los proveedores.** Un solo contrato por proveedor de modelos, con las condiciones de datos que la empresa necesita, en vez de diez contratos de diez áreas.
- **Forma y acompaña.** Talleres por área, formación de campeones, horas de consulta y una comunidad interna donde se comparte lo que funciona.
- **Mide el portafolio.** Mantiene el registro de casos y el tablero que el comité mira cada mes.

Lo que el centro de excelencia **no** hace:

- **No es dueño de los casos.** El dueño de los borradores de reclamos es atención al cliente, no el centro. Si el centro es dueño, el área no se compromete y el caso muere cuando el centro cambia de prioridad.
- **No construye todo.** En el modelo de centro con ramas, el centro construye los primeros casos para enseñar y después acompaña a las áreas que construyen.
- **No decide solo qué se hace.** Puntúa la factibilidad, pero el valor lo puntúan las áreas y la decisión es del comité.
- **No es un filtro que dice que no.** Si el centro se vuelve la oficina que bloquea, las áreas vuelven a la IA en la sombra.

## Los roles de cada caso: patrocinador, dueño de producto, experto del área, datos, IA y plataforma

Cada caso, sea cual sea el modelo, necesita seis roles cubiertos. Un rol no es un puesto: una persona puede cubrir dos roles en casos chicos, y un rol puede ocupar solo unas horas por semana.

*Diagrama: **Los seis roles de un caso.** En el centro, el caso. Arriba, del lado del negocio, los tres roles que vienen del área: patrocinador, dueño de producto y experto del área. Abajo, del lado técnico, los tres roles que suelen venir del centro de excelencia o de sistemas: datos, IA y plataforma. Cada rol dice qué aporta y una dedicación típica, en porcentaje de una semana de trabajo, mientras el caso se construye.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html#07-diagrama-2))

1. **Patrocinador** (*sponsor*). Un directivo con autoridad sobre el presupuesto y el proceso. Defiende el caso en el comité, desbloquea decisiones y pone su nombre. Unas pocas horas al mes, pero imprescindibles.
2. **Dueño de producto** (*product owner*). Del área, conoce el proceso y decide qué hace y qué no hace el caso, qué se mide y cuándo está listo. Es quien responde por la métrica. Entre un tercio y la mitad de su semana durante el piloto.
3. **Experto del área** (*subject matter expert*, SME). La persona que hace el trabajo hoy y sabe cuándo una respuesta está bien. Escribe los ejemplos, revisa los resultados y arma el banco de preguntas de prueba. Unas horas por semana.
4. **Datos** (*data engineer*, ingeniero de datos). Prepara las fuentes: conecta los documentos, limpia duplicados, define permisos y mantiene la base de conocimiento al día.
5. **IA** (*AI engineer*, ingeniero de IA). Diseña las instrucciones, conecta el modelo con los sistemas, evalúa la calidad y ajusta. Es el rol más escaso y el que más se sobrecarga.
6. **Plataforma** (*platform engineer*, ingeniero de plataforma). Se ocupa de la identidad, la pasarela, el monitoreo y el despliegue. Suele atender varios casos a la vez con una fracción de su tiempo.

Los tres primeros vienen del negocio y los tres últimos de tecnología. Un caso con solo los roles técnicos es una demostración sin dueño; uno con solo los de negocio es un deseo sin construir. El laboratorio muestra qué pasa cuando se asignan personas a tres casos sin mirar el conjunto.

> **Laboratorio interactivo: Mapa de roles**
>
> Tres casos de la empresa ficticia, cada uno con sus seis roles. Elige quién cubre cada rol de la lista de personas y mira las barras de carga: qué roles quedan vacíos, quién queda sobrecargado y qué reglas se rompen (un patrocinador sin autoridad o un dueño que no es del área).
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html#07-lab-1

### Práctica (en el navegador): Los roles de un equipo de IA en un manual público

Vas a comparar los roles de este capítulo con los de un manual público y gratuito: el manual de IA del gobierno del Reino Unido (*AI Playbook for the UK Government*), en su versión HTML. Solo necesitas el navegador; está en inglés y no pide registro.

1. Abre el [manual de IA del gobierno del Reino Unido](https://www.gov.uk/government/publications/ai-playbook-for-the-uk-government/artificial-intelligence-playbook-for-the-uk-government-html).
2. Busca la sección *Building the team* (armar el equipo). Anota los perfiles que nombra.
3. Une cada perfil con uno de los seis roles del capítulo. Anota los que no encajan en ninguno.
4. Busca con Ctrl+F (Cmd+F en macOS) la expresión *governance board* y lee qué dice que hace ese grupo.

**Qué observar:** el manual pide un equipo multidisciplinario, con perfiles de negocio, técnicos y también legales, de seguridad, de ética y de investigación de usuarios. Los técnicos se reparten entre datos, IA y plataforma; los de negocio, entre patrocinador, dueño y experto. Los legales y de seguridad no son un rol de cada caso: en este curso aparecen en el comité y en la política de uso. El grupo de gobierno que describe se parece mucho al comité de este capítulo. El texto del manual puede cambiar entre versiones.

## Los campeones por área: quiénes son y cuánto tiempo dedican

El centro de excelencia no puede estar en todas las reuniones de todas las áreas. Para eso existen los **campeones de IA** (*AI champions*): personas de cada área, sin cargo técnico, que usan la IA en su trabajo, ayudan a sus compañeros y llevan al centro los problemas y las ideas de su área.

> **Imagínalo así.** En un edificio, cada piso tiene un brigadista de emergencias. No es bombero ni trabaja para la empresa de seguridad: es un vecino del piso que recibió una formación, sabe dónde están los extintores y a quién llamar, y es el primero al que todos le preguntan. Los campeones de IA son los brigadistas de cada área.

Un buen campeón tiene tres rasgos: es respetado por sus compañeros por su trabajo (no por su cargo), tiene curiosidad por la herramienta y sabe explicar. Casi nunca es el jefe del área ni el más técnico.

Lo que hace un campeón, en unas cuatro a ocho horas por semana (entre un 10 % y un 20 % de su tiempo):

- Ayuda a sus compañeros con las herramientas aprobadas y responde las dudas del día a día.
- Detecta casos nuevos en su área y ayuda a escribir la ficha.
- Hace de experto del área en los pilotos de su área.
- Junta comentarios sobre lo que no funciona y los lleva a la comunidad del centro.
- Participa en una reunión mensual de campeones donde se comparte lo que funcionó en cada área.

Ese tiempo tiene que estar **acordado con su jefe y reconocido**. Un campeón que hace todo esto «además de su trabajo», sin que nadie lo cuente, se cansa en tres meses. En la empresa ficticia, el acuerdo es explícito: la meta de cada campeón incluye sus horas de campeón, y su jefe lo sabe.

## El comité: cómo se aprueba, se pausa y se cierra un caso

El **comité de IA** (*AI steering committee*) es el grupo de directivos que decide sobre el portafolio. No es una reunión de presentaciones: es donde los casos cambian de estado. Se reúne una vez al mes, con una agenda fija y el tablero del portafolio en la pantalla.

*Diagrama: **El ciclo de vida de un caso.** Los estados van de izquierda a derecha: propuesto, aprobado, piloto, producción y escala. Cada flecha que avanza pasa por una puerta del comité (el rombo), con su criterio escrito arriba. Desde el piloto y desde producción salen dos caminos más: pausar (el caso espera una condición y puede volver) y cerrar (el caso termina y su equipo se libera). Cada cambio de estado queda en el registro de casos.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html#07-diagrama-3))

Cada cambio de estado tiene su criterio, acordado antes:

- **Propuesto → aprobado.** La ficha está completa, el puntaje está respaldado por datos del sistema, hay patrocinador y dueño, y el caso de negocio cierra en el escenario esperado.
- **Aprobado → piloto.** Los seis roles están cubiertos, los habilitadores están listos y los criterios de salida del piloto están escritos.
- **Piloto → producción.** Se cumplieron los criterios de salida: adopción, calidad y ahorro medidos contra la línea base. Hay soporte y monitoreo.
- **Producción → escala.** El caso se amplía a más usuarios o áreas porque el costo y la calidad se mantienen con más volumen.
- **Pausar.** Falta algo que se puede resolver: un habilitador atrasado, un cambio en el sistema de origen, un dueño de producto que cambió de puesto. El caso guarda su estado y su motivo.
- **Cerrar.** Los criterios no se cumplieron o el problema dejó de existir. Cerrar no es un fracaso: libera al equipo para otro caso y deja lo aprendido escrito.

En el comité de la empresa ficticia se sientan la directora de operaciones (que lo preside y es la patrocinadora del programa), los responsables de atención, de operaciones de campo, de finanzas y de sistemas, una persona de legal y cumplimiento, y el líder del centro de excelencia, que prepara el tablero y lleva el registro. Siete personas, una hora al mes. No reemplaza al comité de dirección que aprobó el diagnóstico (capítulo 3): ese sigue decidiendo el presupuesto del año, y el comité de IA decide caso por caso dentro de él.

La tecnología del comité es la misma del portafolio: el registro de casos con su estado y su historia, el tablero con las métricas de cada caso, y el acta, que se guarda junto a cada decisión. Cuando alguien pregunte dentro de un año por qué se cerró un caso, la respuesta está escrita.

## Cómo evoluciona el modelo a medida que la empresa sube de nivel

El modelo operativo no se elige una vez. Cambia con la cantidad de casos, con la madurez de las áreas y con los niveles de la escalera que la empresa alcanza:

- **Al principio** (nivel 1, pocos casos): centralizado. Pocas personas saben, la plataforma se está armando y conviene que todo pase por el mismo equipo para aprender rápido y fijar las reglas.
- **Cuando los casos se multiplican** (niveles 2 y 3, varias áreas): centro con ramas. El centro ya no da abasto para construir todo; las áreas con campeones formados empiezan a construir sus propios casos sobre la plataforma común, con el centro como acompañante y guardián de las reglas.
- **En empresas muy grandes y maduras**: algunas áreas pasan a un modelo casi federado, con su propio equipo técnico, pero siguen usando la plataforma y las reglas comunes.

Las señales de que hay que cambiar son visibles en el registro de casos: una fila de casos aprobados que esperan al equipo central durante meses, áreas que contratan herramientas por su cuenta, o al revés, áreas que construyen sin reglas y duplican plataformas.

> **Laboratorio interactivo: Centralizado o federado**
>
> Cambia el tamaño de la empresa, los casos activos, las áreas que tienen casos, el nivel de madurez, la exigencia regulatoria y si las áreas tienen equipos técnicos propios. Las barras comparan, para cada modelo, la espera de los casos, el riesgo de reglas distintas y la duplicación de personas y plataformas, y el laboratorio recomienda el que menos sufre.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html#07-lab-2

## El organigrama de IA de la empresa ficticia

Con todo lo anterior, la empresa ficticia arma su modelo operativo para el primer año.

*Diagrama: **El organigrama de IA de la empresa ficticia.** Arriba, el comité de IA, presidido por la directora de operaciones. Debajo, el centro de excelencia, con sus cuatro personas y la plataforma común que opera. Abajo, las áreas con sus campeones (las estrellas), el dueño de cada caso y sus casos; las líneas punteadas son el acompañamiento del centro a cada área. A la derecha, la comunidad de campeones, que reúne a uno por área una vez al mes.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/07-modelo-operativo.html#07-diagrama-4))

- **Comité de IA:** siete personas, una hora al mes, presidido por la directora de operaciones.
- **Centro de excelencia:** cuatro personas. Un líder que viene de operaciones (conoce el negocio y sabe de procesos), una ingeniera de IA contratada, el analista de datos de sistemas, que se está formando en evaluación (la brecha de personas del capítulo 3), y la mitad del tiempo de una de las personas de integraciones de sistemas, como ingeniero de plataforma. Depende de la directora de operaciones, no de sistemas, para que el foco esté en los procesos.
- **Campeones:** diez, uno por cada 60 a 100 personas: tres en atención (por su tamaño), dos entre los técnicos de campo, y uno en finanzas, ventas, legal, recursos humanos y sistemas.
- **Dueños de producto:** cada caso del portafolio tiene uno de su área: la jefa del equipo de reclamos para los borradores de respuesta, el jefe de operaciones de campo para la búsqueda en manuales y la reprogramación de visitas, la gerente de cobranzas para los recordatorios, y el líder del centro para la base de conocimiento, el único caso transversal.

El modelo empieza centralizado: el centro construye los dos primeros casos con las áreas sentadas al lado. A partir del segundo semestre, cuando los campeones estén formados y la plataforma esté estable, las áreas empiezan a construir sus propios casos de nivel 1 con el acompañamiento del centro: el paso a centro con ramas ya está planeado.

> **En la práctica.** **Por qué el centro no depende de sistemas.** En la empresa ficticia, sistemas propuso que el centro de excelencia fuera parte de su área, porque «la IA es tecnología». La directora de operaciones prefirió que dependiera de ella, con un ingeniero de sistemas dentro. La razón: los primeros casos cambian procesos de atención y de campo, y quien decide sobre esos procesos es operaciones. Sistemas no perdió nada: opera la plataforma y la identidad, y tiene un asiento en el comité. No hay una respuesta única; lo que importa es que el centro dependa de quien es dueño de los procesos que se van a cambiar primero.

## La idea clave

Un centro pequeño que da plataforma y reglas, y áreas que son dueñas de sus casos. El centro de excelencia concentra lo escaso (las habilidades, la plataforma, los contratos y las reglas), los seis roles de cada caso garantizan que haya un dueño y un constructor, los campeones llevan la IA a cada área y el comité cambia los casos de estado con criterios escritos. El modelo empieza centralizado y se abre a medida que la empresa sube de nivel.

## Pruébate

### Pruébate

- **¿Cuál es la principal ventaja del modelo centralizado y cuál su principal riesgo?**
  Respuesta: Ventaja: reglas parejas, una sola plataforma y las pocas personas con habilidades escasas en un mismo equipo. Riesgo: cuando los casos se multiplican, se forma una fila y las áreas sienten que la IA es de otros.
- **¿Por qué el centro de excelencia no debe ser dueño de los casos?**
  Respuesta: Porque si el dueño no es el área, el área no se compromete con la métrica ni con el cambio del proceso, y el caso muere cuando el centro cambia de prioridad.
- **Nombra los seis roles de un caso y de qué lado vienen.**
  Respuesta: Del negocio: patrocinador, dueño de producto y experto del área. De tecnología: datos, IA y plataforma.
- **¿Qué hace un campeón de IA y por qué su tiempo debe estar acordado con su jefe?**
  Respuesta: Ayuda a sus compañeros, detecta casos, hace de experto en los pilotos y lleva los problemas al centro. Si lo hace sin tiempo acordado y reconocido, se cansa y deja de hacerlo en pocos meses.
- **¿Por qué cerrar un caso no es un fracaso?**
  Respuesta: Porque libera al equipo para otro caso y deja escrito lo aprendido; mantener vivo un caso que no cumple sus criterios consume personas y presupuesto.
- **¿Qué señales en el registro de casos indican que hay que pasar de un modelo centralizado a uno de centro con ramas?**
  Respuesta: Una fila de casos aprobados que esperan al equipo central durante meses, o áreas que empiezan a contratar herramientas por su cuenta.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una matriz RACI y cómo se usaría para repartir las tareas de un caso de IA entre los seis roles?
   Pista: cada letra es un tipo de participación en una tarea.
2. ¿Qué dice la ley de Conway sobre la relación entre la forma de una organización y los sistemas que construye?
3. ¿Qué es un equipo de plataforma en el libro *Team Topologies* y en qué se parece al centro de excelencia?
4. ¿Qué es un responsable principal de IA (*Chief AI Officer*) y qué le piden las normas del gobierno de Estados Unidos a sus agencias sobre ese cargo?
   Pista: busca el memorando M-24-10 de la Oficina de Gestión y Presupuesto (OMB).
5. ¿Qué son las tribus, escuadras y gremios del llamado modelo Spotify y por qué muchas empresas que lo copiaron lo abandonaron?

## Para saber más

### Para saber más

- [Manual de IA del gobierno del Reino Unido](https://www.gov.uk/government/publications/ai-playbook-for-the-uk-government) · equipo, compras y gobierno de la IA, en inglés
- [Comunidad de práctica de IA del gobierno de Estados Unidos (GSA)](https://coe.gsa.gov/communities/ai.html) · un centro de excelencia público y su comunidad, en inglés
- [IA responsable: riesgos, sesgo y regulación](https://aaramirez.github.io/ia-responsable/temario.html) · curso del sitio
