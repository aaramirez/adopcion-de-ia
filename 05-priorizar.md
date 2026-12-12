---
titulo: "Priorizar el portafolio: valor y factibilidad"
curso: "IA en la empresa"
posicion: "Capítulo 05 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Priorizar el portafolio: valor y factibilidad

*Con la lista de casos en la mano, la tentación es hacerlos todos o elegir el que más entusiasma a la dirección. Este capítulo enseña a puntuar cada caso por valor y por factibilidad, a leer la matriz de cuatro cuadrantes y a armar un portafolio corto y equilibrado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html.

El capítulo anterior terminó con una lista. Los cuatro talleres de la empresa ficticia dejaron 62 tareas, y después del filtro de probable frente a exacto quedaron ocho fichas completas, con problema, usuarios, datos, nivel, riesgo y métrica. A la mesa llegan además otras cuatro: la base de conocimiento ordenada que pidió el diagnóstico del capítulo 3, los dos pilotos congelados que quieren volver (el bot de preguntas frecuentes y el resumen de llamadas) y una idea que trajo la dirección, un agente que haga el cierre contable. Doce casos es demasiado para un equipo que recién empieza. Hay que elegir, y elegir bien es la primera decisión de estrategia que se nota en los resultados.

Al conjunto de casos que la empresa decide atacar, con su orden y sus recursos, se le llama **portafolio** (*portfolio*), igual que el conjunto de inversiones de una persona. La palabra no es casual: cada caso es una apuesta con un retorno esperado y un riesgo, y el portafolio sano no pone todo en una sola.

> **Imagínalo así.** Te mudas en un auto pequeño y solo cabe una parte de tus cosas en el primer viaje. Para cada objeto te preguntas dos cosas: cuánto lo vas a necesitar la primera semana y cuánto cuesta cargarlo. La cafetera es imprescindible y liviana: va primero. El sofá es valioso, pero necesita ayuda y otro vehículo: va después, cuando todo esté listo. El adorno pesado que casi nunca miras no va. Priorizar el portafolio es lo mismo, con dos preguntas: ¿cuánto vale? y ¿qué tan fácil es hacerlo bien ahora?

## Valor: horas, ingresos, calidad, riesgo evitado y experiencia del cliente

El **valor** (*value*) de un caso es lo que la empresa gana si funciona. No es una sola cosa, y por eso conviene separarlo en cinco criterios que cualquier área entiende:

1. **Horas liberadas.** Cuánto tiempo de trabajo deja de hacerse a mano: volumen de tareas al mes por minutos ahorrados en cada una.
2. **Ingresos.** Ventas que se cierran antes, clientes que no se van, cobros que entran a tiempo.
3. **Calidad.** Menos errores, menos reprocesos, respuestas más consistentes entre una persona y otra.
4. **Riesgo evitado.** Multas, reclamos ante el regulador o errores caros que se dejan de cometer.
5. **Experiencia del cliente.** Respuestas más rápidas y más claras, que se notan en encuestas como la de **satisfacción del cliente** (*customer satisfaction*, CSAT).

Cada criterio se puntúa de 1 a 5. Lo importante es de dónde salen los números. Una puntuación de valor que sale de la intuición de quien propone el caso siempre es alta. Una que sale de los sistemas es honesta: el volumen de reclamos lo cuenta el **sistema de tickets** (*ticketing system*); la duración de cada llamada, la plataforma de telefonía del centro de atención; los cobros atrasados, el sistema de facturación. Con esos datos se calcula el **tiempo medio de atención** (*average handle time*, AHT), cuánto tarda en promedio resolver un contacto, que es la base de casi cualquier cálculo de horas.

Esta tecnología no se compra para priorizar: ya existe en casi todas las empresas. Lo que hace falta es que alguien con acceso saque un informe por caso y lo adjunte a la ficha. Si un caso no puede mostrar su volumen con un informe del sistema, su puntaje de valor queda en duda, y eso también es información.

## Factibilidad: datos, integración, riesgo, cambio en las personas y tiempo

La **factibilidad** (*feasibility*) es la otra pregunta: ¿qué tan probable es que el caso funcione con lo que la empresa tiene hoy? También se separa en cinco criterios, todos puntuados de 1 a 5, donde 5 es «fácil»:

1. **Datos.** ¿Existen, están ordenados, tienen dueño y permisos claros? Un caso que necesita los manuales técnicos y los manuales están en tres carpetas con versiones repetidas puntúa bajo.
2. **Integración.** ¿El sistema donde vive el proceso tiene una **API** (*Application Programming Interface*, interfaz de programación) por la que la IA pueda leer y, si hace falta, escribir? Leer documentos es más fácil que crear órdenes de trabajo en un sistema antiguo sin API.
3. **Riesgo.** ¿Qué pasa si la IA se equivoca? Un borrador que una persona revisa tiene riesgo bajo; un reembolso automático, alto. Aquí puntúa alto el caso de riesgo bajo.
4. **Cambio en las personas.** ¿Cuánto cambia el trabajo de quienes lo usan y cuánta resistencia se espera?
5. **Tiempo.** ¿Se puede entregar algo útil en semanas o necesita un año?

Los criterios de factibilidad se conectan con la escalera de cinco niveles del capítulo 2. Un caso de nivel 1 (generar con contexto) solo necesita leer documentos; uno de nivel 3 (automatizar con aprobación) necesita escribir en un sistema por API, con registro de auditoría y un plan para deshacer. Por eso, a igual valor, los casos de niveles bajos suelen ser más factibles al principio.

### La puntuación ponderada

Con diez criterios, cada caso queda con dos números: un promedio de valor y uno de factibilidad. No todos los criterios pesan igual: una empresa que pierde clientes le dará más peso a la experiencia, y una con multas recientes, al riesgo evitado. Por eso se usa una **puntuación ponderada** (*weighted scoring*): cada puntaje se multiplica por el peso de su criterio, se suman los productos y se divide por la suma de los pesos.

| Caso | Horas (peso 3) | Ingresos (1) | Calidad (2) | Riesgo evitado (1) | Experiencia (3) | Valor |
|---|---|---|---|---|---|---|
| Borradores de respuesta a reclamos | 4 | 2 | 4 | 2 | 4 | 3,6 |
| Resumen de contratos para legal | 2 | 1 | 3 | 4 | 1 | 2,0 |

El cálculo del primero: (4×3 + 2×1 + 4×2 + 2×1 + 4×3) ÷ (3+1+2+1+3) = 36 ÷ 10 = 3,6. Los pesos los acuerda el comité una vez, antes de puntuar, y se publican. Si se cambian para que gane un caso favorito, el método pierde su sentido.

### Práctica (en el navegador): Tu propia matriz ponderada en una hoja de cálculo

Vas a repetir el cálculo de la tabla con datos inventados, en cualquier hoja de cálculo: Excel, LibreOffice Calc, Google Sheets o la que tengas. No hace falta ningún dato de tu empresa.

Copia este bloque, pégalo en la celda A1 y, si los valores quedan en una sola columna, usa la opción «Dividir texto en columnas» con la coma como separador:

```
Caso,Horas,Ingresos,Calidad,Riesgo,Experiencia
Pesos,3,1,2,1,3
Borradores de reclamos,4,2,4,2,4
Resumen de contratos,2,1,3,4,1
Recordatorios de cobranza,3,4,2,2,3
Búsqueda en manuales,4,1,4,3,3
```

La fórmula del valor ponderado tiene dos versiones: la primera línea es para una hoja en español; la segunda, para una en inglés.

```
=SUMAPRODUCTO(B3:F3;B$2:F$2)/SUMA(B$2:F$2)
=SUMPRODUCT(B3:F3,B$2:F$2)/SUM(B$2:F$2)
```

1. Escribe la fórmula en la celda G3 y cópiala hacia abajo hasta G6.
2. Ordena las filas 3 a 6 por la columna G, de mayor a menor.
3. Cambia el peso de «Ingresos» (celda C2) de 1 a 4 y vuelve a ordenar.

**Qué observar:** con los pesos iniciales gana «Borradores de reclamos»; al subir el peso de los ingresos, «Recordatorios de cobranza» sube en la lista. Los puntajes de los casos no cambiaron: cambió lo que la empresa dice que le importa. Por eso los pesos se fijan antes de puntuar y no después. El signo que separa los argumentos (coma o punto y coma) depende del idioma de la hoja.

## Los cuatro cuadrantes: ganancias rápidas, apuestas, rellenos y trampas

Con valor en un eje y factibilidad en el otro, cada caso es un punto en un plano. Si se traza una línea por la mitad de cada eje, el plano queda en cuatro cuadrantes, y cada uno pide una decisión distinta.

*Diagrama: **La matriz de valor y factibilidad.** La factibilidad crece hacia la derecha y el valor hacia arriba; la línea punteada de cada eje está en el puntaje medio, 3. Arriba a la derecha, las ganancias rápidas: se hacen ya. Arriba a la izquierda, las apuestas: valen mucho, pero esperan a que la base esté lista. Abajo a la derecha, los rellenos: se hacen si sobra capacidad. Abajo a la izquierda, las trampas: no se hacen. Cada punto es un caso de la empresa ficticia, con el color de su nivel en la escalera.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html#05-diagrama-1))

- **Ganancias rápidas** (*quick wins*): mucho valor y mucha factibilidad. Son el primer trimestre. Dan resultados visibles, generan confianza y pagan el aprendizaje.
- **Apuestas** (*big bets*): mucho valor, poca factibilidad hoy. No se descartan: se preparan. Casi siempre les falta un habilitador (datos ordenados, una API, un control) que se puede construir mientras tanto.
- **Rellenos** (*fill-ins*): poco valor, mucha factibilidad. Tentadores porque salen rápido, pero ocupan al equipo. Se hacen si sobra capacidad o si enseñan algo útil.
- **Trampas** (*money pits*): poco valor y poca factibilidad. Suelen llegar con mucho entusiasmo («un agente que haga el cierre contable solo») y consumen meses sin resultado.

La línea del medio no es sagrada. Un caso con valor 2,9 no es una trampa por una décima: la matriz ordena una conversación, no la reemplaza. Lo que sí revela es cuando alguien defiende con fuerza un caso que cae abajo a la izquierda.

> **Laboratorio interactivo: Matriz de priorización**
>
> Doce casos de la empresa ficticia, ya puntuados en los diez criterios. Ajusta los pesos de cada criterio (o elige un perfil de pesos) y mira cómo se mueven los puntos entre cuadrantes y cómo se reordena la lista de los cinco primeros. Toca un punto o una fila para ver sus puntajes.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html#05-lab-1

## Dependencias: casos que habilitan a otros

Algunos casos no valen mucho por sí solos, pero sin ellos otros no pueden empezar. Se les llama **habilitadores** (*enablers*). En la empresa ficticia hay tres claros:

- **La base de conocimiento ordenada**, con manuales, políticas y tarifas sin duplicados, con dueño y fecha de actualización, e indexada para la búsqueda con fuentes. La usan los borradores de reclamos, la búsqueda de los técnicos y el asistente de ventas.
- **La identidad corporativa conectada al asistente**: la empresa ya tiene **inicio de sesión único** (*single sign-on*, SSO) para todos sus empleados, pero falta conectarlo al asistente con permisos por rol, para que sepa quién pregunta y qué puede ver. Sin eso no hay nivel 2 (interacciones personalizadas).
- **La API del sistema de órdenes de trabajo**, que hoy no existe documentada (lo encontró el diagnóstico), para que la IA pueda proponer o mover una visita técnica. Sin eso no hay nivel 3 en operaciones.

> **Imagínalo así.** En una obra no se pinta antes de levantar las paredes, ni se instalan las luces antes de pasar los cables. Nadie aplaude la tubería dentro de la pared, pero el baño no funciona sin ella. Los habilitadores son la tubería del portafolio: invisibles para el usuario y decisivos para el calendario.

*Diagrama: **Las dependencias del portafolio.** A la izquierda, en cajas grises, los tres habilitadores; a la derecha, los casos que dependen de ellos, con el color de su nivel. Cada flecha se lee «habilita a». Fíjate que la base de conocimiento ordenada tiene cuatro flechas que salen: atrasarla atrasa cuatro casos. La API de órdenes de trabajo tiene una sola, pero es la que separa a operaciones del nivel 3.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html#05-diagrama-2))

Las dependencias cambian la lectura de la matriz. Un habilitador puntúa medio en valor, porque su valor llega a través de otros, y por eso a veces cae en «relleno». Si se lo trata como relleno, los casos que dependen de él se atrasan todos. La regla práctica: un habilitador hereda la prioridad del caso más importante que habilita.

> **Laboratorio interactivo: Dependencias en el calendario**
>
> Los tres habilitadores y siete casos candidatos de la empresa ficticia, cada caso con el mes en que su área quisiera empezar. Cambia el mes en que empieza cada habilitador (o quítalo del plan) y mira qué casos se adelantan, cuáles se atrasan y cuáles quedan fuera del año.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html#05-lab-2

## Un portafolio equilibrado: pocos casos, varias áreas y más de un nivel

La matriz dice qué casos son buenos; el portafolio decide cuántos y cuáles a la vez. Tres reglas ayudan a que quede equilibrado:

- **Pocos casos a la vez.** Un equipo que empieza puede llevar bien tres a cinco casos en paralelo. Con diez, todos avanzan despacio y ninguno termina. Es la misma lógica de limitar el trabajo en curso en cualquier equipo: terminar antes de empezar.
- **Varias áreas.** Si todos los casos son de atención al cliente, el resto de la empresa ve la IA como «un proyecto de atención», y cuando llegue su turno no habrá campeones ni aprendizaje propio. Uno o dos casos fuera del área principal cambian eso.
- **Más de un nivel.** La mayoría de los casos del primer año son de nivel 1 y 2, pero conviene preparar desde temprano uno de nivel 3, con sus habilitadores, para que la escalera no se detenga.

### Dónde vive el portafolio

El portafolio no es una presentación: es un registro vivo que se actualiza cada mes. Su tecnología es modesta, pero tiene que existir:

- Un **formulario de entrada** (*intake form*) donde cualquier área propone un caso con los campos de la ficha del capítulo 4. Sirve cualquier herramienta de formularios del mercado.
- Un **registro de casos** con su puntaje, su estado (propuesto, en espera, en piloto, en producción, cerrado), su dueño y sus dependencias. Puede ser una hoja de cálculo compartida al principio o una herramienta de gestión de trabajo del mercado (Jira, Asana, monday.com o Airtable, por ejemplo) cuando el número de casos crece. Este registro es la semilla del inventario de usos del capítulo 9.
- Los **informes de los sistemas** que respaldan cada puntaje de valor: volumen y tiempo medio del sistema de tickets, de telefonía o de facturación.
- Un **tablero** con la matriz y el estado de cada caso, que el comité mira en cada reunión.

*Diagrama: **Cómo entra un caso al portafolio.** Los participantes están arriba y el tiempo corre hacia abajo. ① El área envía la ficha por el formulario; ② el registro la guarda como «propuesto» y avisa al equipo de IA; ③ el informe del sistema de tickets (volumen y tiempo medio de atención) queda adjunto a la ficha; ④ el equipo de IA puntúa la factibilidad y ⑤ el dueño del área, el valor, con los pesos ya publicados; ⑥ el registro lleva la matriz y las fichas al comité, que decide en su reunión mensual; ⑦ la decisión vuelve al registro, que cambia el estado, y ⑧ el área recibe la respuesta con el porqué y lo que haría subir el caso. A la derecha, las fases: proponer, puntuar y decidir.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/05-priorizar.html#05-diagrama-3))

## Qué decir que no y cómo comunicarlo

Priorizar es decir que no a la mayoría de los casos, al menos por ahora. Ese «no» es la parte más delicada, porque detrás de cada ficha hay una persona que pensó en su trabajo y propuso algo. Un «no» mal dado apaga el siguiente taller.

- **«No ahora» no es «no».** La mayoría de los casos rechazados quedan en espera, con la condición que los haría subir: «cuando la base de conocimiento esté ordenada», «cuando el sistema de órdenes tenga API».
- **La razón es el método, no la persona.** El área recibe sus puntajes, los pesos y la posición en la matriz. Si no está de acuerdo con un puntaje, puede traer datos para cambiarlo.
- **El registro es visible.** Todos pueden ver la lista completa y su estado. Lo que se ve no parece arbitrario.
- **Las trampas se cierran con respeto.** Un caso que cae abajo a la izquierda se cierra con una explicación, y se ofrece algo a cambio: muchas veces un relleno parecido del mismo equipo, más pequeño y más factible.

> **En la práctica.** **Cómo se comunica un «no ahora».** Un mensaje que funciona tiene cuatro partes y cabe en un párrafo: qué se decidió («el asistente de propuestas comerciales queda en espera»), por qué con los números («valor 3,1 y factibilidad 2,5: las propuestas viven en documentos sueltos, sin plantilla común»), qué lo haría subir («una plantilla y una carpeta única de propuestas») y cuándo se vuelve a mirar («en la revisión del próximo trimestre»). El área sale con una tarea concreta en lugar de una negativa.

## Las cinco prioridades de la empresa ficticia

Con los pesos acordados por el comité (más peso a las horas liberadas y a la experiencia del cliente, porque la meta del año es atender mejor sin crecer en personal), los doce casos se ordenaron así. Las cinco prioridades del año son:

| # | Caso | Área | Nivel | Cuadrante | Por qué |
|---|---|---|---|---|---|
| 1 | Base de conocimiento ordenada y búsqueda con fuentes | Todas | 1 | Habilitador | Sin ella no arrancan los casos 2, 3 y otros dos |
| 2 | Borradores de respuesta a reclamos escritos | Atención | 1 | Ganancia rápida | Alto volumen, una persona revisa cada borrador |
| 3 | Búsqueda en manuales para técnicos en campo | Operaciones | 1 | Ganancia rápida | Menos llamadas de los técnicos al soporte interno |
| 4 | Recordatorios de cobranza personalizados | Finanzas | 2 | Ganancia rápida | Lleva la IA fuera de atención y toca ingresos |
| 5 | Reprogramación de visitas con aprobación | Operaciones | 3 | Apuesta | Mucho valor; espera la API de órdenes de trabajo, segundo semestre |

Por puntaje puro, el quinto lugar era la clasificación de correos entrantes, otro relleno de atención. El comité lo cambió por la reprogramación de visitas, la única apuesta: sin ella, ningún caso del año pasaba del nivel 2 y operaciones no empezaba a preparar su API. La matriz ordena; el equilibrio lo decide el comité.

Y estas son las decisiones de «no ahora»:

- El **bot de preguntas frecuentes** que llevaba ocho meses en prueba se pausa: volverá como un caso nuevo, apoyado en la base de conocimiento ordenada.
- El **modelo de predicción de atrasos** del analista de finanzas queda en espera hasta que pase de su computadora a la plataforma común, con datos y permisos en regla.
- El **agente que haga el cierre contable** se marca como trampa por ahora: el proceso no está documentado y un error es caro.
- **Ajustar un modelo propio** para clasificar correos, también: los niveles 1 y 2 todavía no se agotaron.

El portafolio tiene cuatro áreas, tres niveles, un habilitador y una sola apuesta. Es la decisión que deja este capítulo; el siguiente le pone números al caso número 2, para presentarlo al comité.

## La idea clave

Empezar por lo valioso y factible; las apuestas grandes esperan a que la base esté lista. La matriz de valor y factibilidad, con pesos publicados y puntajes respaldados por datos de los sistemas, convierte una discusión de opiniones en una decisión que se puede explicar, y los habilitadores se priorizan por lo que permiten hacer, no por lo que lucen.

## Pruébate

### Pruébate

- **¿Qué dos preguntas responde la matriz de priorización?**
  Respuesta: Cuánto vale el caso si funciona (valor) y qué tan probable es que funcione con lo que la empresa tiene hoy (factibilidad).
- **¿Por qué los pesos de los criterios se acuerdan antes de puntuar los casos?**
  Respuesta: Porque si se ajustan después, se pueden acomodar para que gane un caso favorito, y la matriz deja de ser un método para volverse una justificación.
- **Un caso tiene mucho valor y poca factibilidad. ¿Qué se hace con él?**
  Respuesta: Es una apuesta: no se descarta, se prepara. Se identifica lo que le falta (casi siempre un habilitador como datos ordenados o una API) y se construye mientras tanto.
- **¿Qué es un habilitador y por qué no debe tratarse como un relleno?**
  Respuesta: Es un caso que permite que otros empiecen, como ordenar la base de conocimiento. Su valor llega a través de otros casos; si se trata como relleno, se atrasan todos los que dependen de él.
- **¿Por qué conviene que el portafolio tenga casos de varias áreas?**
  Respuesta: Para que la IA no se vea como el proyecto de un área y para que otras áreas formen campeones y aprendizaje propio antes de que llegue su turno.
- **¿De dónde deberían salir los números que respaldan el puntaje de valor?**
  Respuesta: De los sistemas: el volumen y el tiempo medio de atención del sistema de tickets o de telefonía, los cobros del sistema de facturación. No de la intuición de quien propone el caso.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el método RICE (alcance, impacto, confianza y esfuerzo) y en qué se diferencia de la matriz de valor y factibilidad?
   Pista: busca «RICE prioritization framework».
2. ¿Qué es la matriz de Eisenhower y por qué separa lo urgente de lo importante?
3. ¿Qué es el método del camino crítico en gestión de proyectos y qué tiene que ver con las dependencias entre tareas?
   Pista: busca «critical path method».
4. ¿Qué es el proceso analítico jerárquico (AHP) y cómo calcula los pesos de los criterios a partir de comparaciones de a dos?
   Pista: busca «analytic hierarchy process».
5. ¿Qué es la ley de Little y por qué dice que tener más trabajo en curso alarga el tiempo de entrega?
   Pista: busca «Little's law» junto a «work in progress».

## Para saber más

### Para saber más

- [Marco de gestión de riesgos de IA del NIST](https://www.nist.gov/itl/ai-risk-management-framework) · referencia pública, en inglés
- [Manual de IA del gobierno del Reino Unido](https://www.gov.uk/government/publications/ai-playbook-for-the-uk-government) · cómo elegir y llevar casos a producción, en inglés
- [Aplicaciones con IA: cómo se construye cada nivel](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · curso del sitio
