---
titulo: "Casos por área en cada nivel de la escalera"
curso: "IA en la empresa"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Casos por área en cada nivel de la escalera

*Al terminar el primer año, todas las áreas de la empresa ficticia quieren su caso de IA. Este capítulo es el catálogo: qué hace la IA en dirección, red y operaciones, sistemas, producto, ventas, atención, finanzas, legal, personas, compras y comunicación, nivel por nivel, con los datos que pide cada caso, su riesgo y su KPI.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html.

Al cierre del primer año, la empresa ficticia tiene cinco procesos cambiados, casi todos en atención, operaciones de campo y cobranzas. Las demás áreas miraron desde el costado y ahora llegan al comité con la misma pregunta: «¿y nosotros qué?». Legal quiere revisar contratos más rápido, compras quiere comparar ofertas, la gerencia general quiere un informe para el directorio que no tome una semana.

El capítulo 4 enseñó el método para encontrar casos: talleres, dolores, el recorrido de un proceso y el filtro de probable frente a exacto. Este capítulo es lo que se recomendaba leer después de los talleres: un catálogo de casos típicos por área y por nivel de la escalera, para comparar la lista propia con lo que hacen otras empresas y descubrir lo que faltó.

> **Imagínalo así.** Un catálogo de casos es como el mapa de senderos de un parque nacional. Muestra todos los caminos, del paseo de una hora a la travesía de tres días, con su dificultad y lo que hay que llevar. Nadie recorre todos los senderos el primer día: cada grupo elige según su estado físico y su equipo. El mapa no decide por ti; te evita caminar a ciegas.

## El mapa: once áreas por cinco niveles

Repasemos la escalera del capítulo 2 en una línea por nivel:

1. **Generar con contexto**: respuestas y documentos apoyados en los documentos de la empresa, con su fuente. La técnica es **RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación): el sistema busca primero los fragmentos relevantes y el modelo responde con ellos.
2. **Interacciones personalizadas**: un asistente que sabe quién eres, qué rol tienes y qué pasó antes, y que puede cambiar de canal.
3. **Automatizaciones con aprobación**: la IA actúa en un sistema (crea, cambia o cierra algo) y una persona aprueba antes.
4. **Agentes con objetivos**: un **agente** (*agent*) recibe una meta, planifica los pasos, usa varias herramientas y se revisa, dentro de límites de presupuesto y permisos.
5. **Modelos ajustados**: un modelo entrenado con ejemplos propios, solo cuando los otros niveles no alcanzan.

Cruzar esos cinco niveles con las áreas de una empresa de servicios da una matriz de unos cincuenta casos típicos. El diagrama la muestra completa; el laboratorio la abre caso por caso.

*Diagrama: **La matriz de casos por área y nivel.** Cada fila es un área y cada columna, un nivel de la escalera, del 1 a la izquierda al 5 a la derecha. En cada celda, un caso típico. Las celdas rellenas de color son los casos que la empresa ficticia llevó a producción o a piloto en su primer año; las punteadas de la columna 5 son casos que rara vez compensan. Fíjate en la forma: la columna 1 está llena en todas las áreas, y cuanto más a la derecha, más casos dependen de sistemas con API y de un historial de aprobaciones.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html#13-diagrama-1))

Tres patrones se repiten en todas las filas, y conviene tenerlos presentes antes de entrar área por área:

- **El nivel 1 casi siempre es buscar y redactar con fuentes.** Cambian los documentos (manuales, contratos, políticas, informes), no la técnica.
- **El nivel 3 pide una API.** Si el sistema donde vive el proceso no tiene una **API** (*Application Programming Interface*, interfaz de programación) documentada, el caso espera, como esperó la reprogramación de visitas de la empresa ficticia hasta que estuvo lista la API de órdenes de trabajo.
- **El riesgo crece hacia la derecha y hacia lo regulado.** Un borrador interno es barato de corregir; una nota de crédito, un aviso a cinco mil clientes o un reporte al regulador no lo son.

> **Laboratorio interactivo: Mapa área por nivel**
>
> Toca una celda de la matriz (o elige el área y el nivel) y mira el caso típico, los datos que necesita, su riesgo y el KPI con que se mide. Activa «Marcar la empresa ficticia» para ver qué celdas ya ocupó en su primer año, y recorre una misma fila de izquierda a derecha para ver cómo crecen los datos y el riesgo.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html#13-lab-1

### Práctica (en la terminal): Un inventario público de usos de IA, área por área

El gobierno del Reino Unido publica los registros de transparencia de las herramientas algorítmicas y de IA que usan sus organismos, con una API de búsqueda pública que no pide cuenta. Vas a traer los títulos más recientes y clasificarlos con la matriz de este capítulo. Ejecuta una línea a la vez.

```
# Windows (PowerShell)
(Invoke-RestMethod "https://www.gov.uk/api/search.json?filter_format=algorithmic_transparency_record&count=0").total
(Invoke-RestMethod "https://www.gov.uk/api/search.json?filter_format=algorithmic_transparency_record&count=30&order=-public_timestamp&fields=title").results.title

# macOS y Linux
curl -s "https://www.gov.uk/api/search.json?filter_format=algorithmic_transparency_record&count=0" | python3 -c "import json,sys; print(json.load(sys.stdin)['total'])"
curl -s "https://www.gov.uk/api/search.json?filter_format=algorithmic_transparency_record&count=30&order=-public_timestamp&fields=title" | python3 -c "import json,sys; [print(r['title']) for r in json.load(sys.stdin)['results']]"
```

1. La primera línea dice cuántos registros hay publicados. La segunda lista los treinta más recientes, con el organismo al principio del título.
2. Copia la lista a una hoja de cálculo o un papel. Al lado de cada título, escribe a qué área de la matriz se parece (atención, finanzas, legal, personas…) y en qué nivel crees que está: un asistente que responde preguntas o resume (nivel 1), uno que conversa con cada ciudadano (nivel 2), una herramienta que puntúa o decide algo en un sistema (nivel 3).
3. Si quieres leer un registro completo, búscalo por su título en la [página de registros de transparencia](https://www.gov.uk/algorithmic-transparency-records).

**Qué observar:** la mayoría de los títulos son asistentes que responden preguntas, resumen documentos o ayudan a redactar: nivel 1, en áreas de atención y de trabajo con documentos. Los pocos que puntúan riesgos o detectan fraude son los de más riesgo y los que más explican cómo revisa una persona. Es la misma forma de la matriz: mucho nivel 1, poco hacia la derecha. El número y los títulos cambian con cada publicación; los registros están en inglés.

## Dirección y estrategia: del informe para el directorio al seguimiento de iniciativas

La dirección trabaja con informes, cifras de todas las áreas y decisiones que se siguen durante meses. Su recorrido por la escalera:

- **Nivel 1.** El informe mensual para el **directorio** (*board of directors*), redactado a partir de los informes de cada área, con cada cifra enlazada a su origen. La IA redacta; las cifras salen del sistema, no del modelo.
- **Nivel 2.** Preguntas en lenguaje natural sobre el tablero, según el rol: «¿por qué subieron las bajas de clientes en el trimestre?». Pide un **almacén de datos** (*data warehouse*), la base donde se juntan los datos de todos los sistemas para analizarlos, con permisos por rol.
- **Nivel 3.** Seguimiento de las iniciativas estratégicas: compara el avance real con el plan, avisa los atrasos y actualiza el registro de proyectos con la aprobación de su dueño.
- **Nivel 4.** Un agente que, ante un desvío, pide datos a cada área, prepara escenarios y propone acciones al comité. Es de los últimos en llegar: con datos incompletos, propone con mucha seguridad cosas equivocadas.

El riesgo propio de la dirección no es una acción mal hecha sino una cifra mal citada ante el directorio. Por eso el control del nivel 1 es estricto: ninguna cifra sin fuente.

## Red y operaciones: planificación, despliegue, centro de operaciones y técnicos en campo

Es el área donde la empresa ficticia más subió en su primer año, porque tiene mucho volumen, procesos repetidos y gente en la calle que pierde tiempo buscando información.

- **Planificación y despliegue.** En el nivel 1, buscar en normas técnicas, planos y procedimientos de construcción con la fuente citada. En el nivel 3, proponer el diseño de una ampliación de red a partir del inventario, para que lo revise un ingeniero.
- **Centro de operaciones.** El **NOC** (*Network Operations Center*, centro de operaciones de red) vigila alarmas día y noche. En el nivel 1, resúmenes de alarmas en lenguaje claro; en el nivel 3, abrir tickets correlacionados con aprobación; en el nivel 4, el agente de avería masiva.
- **Técnicos en campo.** Es la fila completa de la empresa ficticia: búsqueda en manuales desde el celular (nivel 1, caso 3), el asistente que conoce las órdenes del día, la zona y los equipos de la camioneta (nivel 2), la reprogramación de visitas con aprobación del coordinador (nivel 3) y el piloto del agente de avería masiva en una zona (nivel 4).

*Diagrama: **Un agente de avería masiva, paso a paso.** Los participantes están arriba y el tiempo corre hacia abajo. ① El monitoreo de red marca una alarma en una zona; ② el agente lee los tickets nuevos de esa zona y los agrupa; ③ consulta al monitoreo si la falla está confirmada y ④ recibe la confirmación con los clientes afectados; ⑤ propone al revisor del centro de operaciones un aviso y tres visitas; ⑥ el revisor aprueba con un cambio; ⑦ se crean las órdenes de trabajo y ⑧ sale el aviso a los clientes por mensajería, con el registro de todo. A la derecha, las fases: detectar, confirmar, proponer, aprobar y actuar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html#13-diagrama-2))

El flujo muestra lo que distingue a un agente de una automatización de nivel 3: nadie le dijo «agrupa estos tickets»; recibió la meta («que los clientes de una zona con avería sepan qué pasa y cuándo se resuelve») y armó los pasos. Por eso la empresa ficticia lo lleva primero en modo sombra y con un revisor que aprueba cada acción, con un tope de gasto. Cómo funcionan por dentro una red de acceso y su centro de operaciones está en [Cómo funciona un telco](https://aaramirez.github.io/telco/), y la gestión remota de los equipos en casa del cliente, en [Gestión remota de equipos](https://aaramirez.github.io/gestion-remota-de-equipos/temario.html).

## Sistemas: mesa de ayuda, accesos e incidentes

El área de sistemas suele ser la que construye los casos de los demás y la última en tener los suyos. Tiene tres buenos candidatos:

- **Mesa de ayuda.** En el nivel 1, respuestas con fuentes a las preguntas de siempre (cómo conectarse a la red privada, cómo pedir un equipo). En el nivel 2, un asistente que ya sabe qué computador tiene la persona, qué rol cumple y qué accesos tiene, gracias al directorio corporativo y al **SSO** (*single sign-on*, inicio de sesión único).
- **Accesos.** En el nivel 3, dar de alta o restablecer accesos con la aprobación del jefe directo y según la **matriz de accesos** (*access matrix*) por rol: la tabla que dice qué sistemas abre cada puesto. El riesgo es dar un acceso de más; la regla de la matriz lo decide, no el modelo.
- **Incidentes.** En el nivel 4, un agente que lee registros y alertas, agrupa síntomas, propone una causa y los pasos del **manual de operación** (*runbook*), y ejecuta solo los de bajo riesgo. Se mide con el **tiempo medio de recuperación** (*mean time to recovery*, MTTR) y con cuántas veces hubo que revertir lo que hizo.

## Ventas y mercadeo: propuestas, calificación de prospectos y campañas

Ventas trabaja con mucho texto (propuestas, correos, guiones) y con un sistema que ya tiene casi todos los datos, el **CRM** (*Customer Relationship Management*, sistema de gestión de clientes).

- **Propuestas.** En el nivel 1, la propuesta para un pequeño comercio armada con la plantilla, las tarifas vigentes y casos parecidos. El riesgo clásico es una tarifa vieja: la base de conocimiento necesita fecha de vigencia.
- **Calificación de prospectos.** Un **prospecto** (*lead*) es alguien que mostró interés y todavía no compra. En el nivel 2, el asistente ordena los prospectos según su historial y sugiere el siguiente paso; en el nivel 4, un agente les da seguimiento, agenda llamadas y actualiza el CRM dentro de límites.
- **Campañas.** En el nivel 1, textos y variantes de un mensaje; en el nivel 3, una campaña segmentada que se envía solo después de una aprobación, y solo a quien dio su **consentimiento** (*consent*) para recibirla.

**Producto** va de la mano: en el nivel 1, resumir los comentarios de clientes y comparar los planes públicos de la competencia, con la fuente de cada dato; en el nivel 3, cargar la ficha de un plan nuevo en el catálogo, con aprobación, porque un precio mal cargado llega a miles de facturas.

## Atención al cliente: respuestas con fuentes, clasificación de casos y el chatbot como un caso más

Atención fue el punto de partida de la empresa ficticia, y su fila de la matriz es la más llena del mercado:

- **Nivel 1.** Los borradores de respuesta a reclamos con fuentes (caso 2): de 11 a unos 7,4 minutos por respuesta al cierre del año.
- **Nivel 2.** El **chatbot** (*chatbot*), un asistente que conversa con los clientes en la web o por mensajería, sabe quién es el cliente después de identificarlo y pasa a una persona cuando no puede resolver.
- **Nivel 3.** La clasificación y el enrutamiento de los casos (la demora más larga del proceso de reclamos del capítulo 4 era la espera en la cola) y los reembolsos pequeños con aprobación.
- **Nivel 4.** Un agente que sigue un reclamo complejo hasta el cierre: pide datos, coordina con facturación y con los técnicos y avisa al cliente.
- **Nivel 5.** Un modelo pequeño ajustado para clasificar los 40.000 contactos del mes, más barato que mandarlos a un modelo grande.

El chatbot es, para muchas empresas, «el proyecto de IA». En este curso es **un caso más** del portafolio, y no el primero. El bot de preguntas frecuentes de la empresa ficticia llevaba ocho meses «en prueba» porque quiso conversar sin tener debajo una base de conocimiento ordenada; en el plan del año 2 vuelve, apoyado en la base que ya usan los agentes.

*Diagrama: **El chatbot comparte la plataforma con los demás casos de atención.** Arriba, en la franja del cliente, los canales: la web, la mensajería y el teléfono. En el medio, en la franja de atención, tres casos: el chatbot, los borradores para los agentes y la clasificación de casos. Abajo, en la franja de sistemas, lo que comparten: la pasarela de IA con el SSO y el registro, la base de conocimiento, el CRM, el sistema de tickets y la facturación. La flecha entre el chatbot y los agentes es el paso a una persona, que lleva la conversación completa.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html#13-diagrama-3))

Leído así, el chatbot no necesita una plataforma propia: usa la misma base de conocimiento, la misma pasarela, la misma política y el mismo registro que los borradores. Lo que agrega es lo propio del nivel 2: identificar al cliente, recordar la conversación y saber cuándo pasar a una persona.

> **Un caso real.** **Un chatbot que inventó una política.** En 2024, un tribunal de Canadá que resuelve reclamos menores ordenó a una aerolínea pagarle a un pasajero la diferencia de tarifa que su chatbot le había prometido: el bot le explicó una política de descuento por duelo que no coincidía con la página oficial de la propia aerolínea. La empresa argumentó que el chatbot era responsable de sus propias palabras; el tribunal respondió que la empresa responde por todo lo que dice su sitio, lo diga una página o un bot. La lección para el portafolio: el chatbot es un caso de atención con las mismas reglas que los demás, respuestas desde la base de conocimiento vigente y con fuente, y no un experimento aparte.

## Finanzas: cierre, conciliaciones, cobranzas y reembolsos con aprobación

Finanzas es el área donde el filtro de probable frente a exacto del capítulo 4 importa más. Un número no se «predice»: se calcula en el sistema. La IA explica, redacta, clasifica y propone; la cuenta la hace una regla.

- **Cierre.** En el nivel 1, explicar las variaciones del mes frente al presupuesto y redactar el informe, con las cifras sacadas del **ERP** (*Enterprise Resource Planning*, el sistema de gestión contable y administrativa).
- **Conciliaciones.** Una regla empareja lo que coincide; la IA propone qué hacer con las excepciones, que son las que consumen las horas.
- **Cobranzas.** El caso 4 de la empresa ficticia: recordatorios personalizados (nivel 2), que en su piloto tuvo que ajustarse por el tono antes de llegar a producción.
- **Reembolsos.** En el nivel 3, la nota de crédito se propone, la calcula facturación y la aprueba una persona.

*Diagrama: **Un reembolso con aprobación: lo probable y lo exacto.** Los participantes están arriba y el tiempo corre hacia abajo. ① El cliente pide un reembolso por un cobro duplicado; ② el asistente entiende el pedido (parte probable) y ③ le pide a facturación que lo verifique; ④ facturación confirma el cobro doble y calcula el monto exacto con su regla; ⑤ el asistente propone la nota de crédito al supervisor, con el monto y la evidencia; ⑥ el supervisor aprueba; ⑦ facturación emite la nota de crédito y ⑧ el cliente recibe la confirmación, mientras el registro guarda cada paso. Las flechas del monto son grises: ningún número sale del modelo.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html#13-diagrama-4))

El **agente de cierre contable** sigue marcado como trampa en el portafolio de la empresa ficticia (capítulo 5): el proceso no está escrito y un error es caro. No es imposible; es prematuro.

## Legal y regulatorio: contratos, obligaciones y reportes al regulador

Legal lee mucho y se equivoca poco: por eso le sirve el nivel 1 y le cuesta el resto.

- **Contratos.** En el nivel 1, resumir un contrato y compararlo con la plantilla de la empresa, citando la cláusula exacta; en el nivel 2, un asistente que responde a otras áreas sobre los contratos vigentes de cada proveedor, con permisos.
- **Obligaciones.** Una empresa regulada tiene plazos que cumplir: reportes, renovaciones de permisos, respuestas a requerimientos. En el nivel 3, el asistente extrae los plazos de cada resolución nueva y crea una tarea con dueño y fecha, que legal confirma.
- **Reportes al regulador.** En el nivel 4, un agente reúne los datos de los sistemas, arma el borrador del reporte y verifica que las cifras cuadren entre sí, pero lo firma siempre una persona.

En esta fila el control es sencillo de decir y difícil de cumplir: la IA nunca envía nada a un tercero. Los temas de responsabilidad y regulación de la IA misma están en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## Personas, compras y comunicación: inducción, comparación de ofertas y mensajes

Tres áreas más pequeñas que tienen casos claros y de poco riesgo, y uno que no conviene hacer.

- **Personas.** En el nivel 1, respuestas con fuentes sobre políticas internas (vacaciones, beneficios); en el nivel 2, un asistente de **inducción** (*onboarding*) que conoce el rol del nuevo empleado y su avance en el plan de formación; en el nivel 3, trámites como certificados o solicitudes de vacaciones con aprobación. Lo que no conviene: un agente que preseleccione candidatos. La cláusula 4 de la política de la empresa ficticia lo dice: ninguna decisión sobre una persona la toma la IA sola, y muchas regulaciones tratan la selección de personal como un uso de alto riesgo.
- **Compras.** En el nivel 1, la tabla comparativa de las ofertas de varios proveedores, con la cita de cada condición; en el nivel 3, la orden de reposición propuesta cuando el inventario de equipos baja, aprobada por el responsable.
- **Comunicación.** En el nivel 1, borradores de comunicados y de mensajes internos; en el nivel 3, el aviso a los clientes afectados por una avería, armado con la plantilla y la lista del sistema y enviado después de una aprobación, que es justo la pieza que usa el agente de avería masiva.

## La regla del orden: cada área sube su propia escalera

Las filas de la matriz se parecen mucho entre sí. Lo que cambia de un área a otra no es qué casos existen, sino en qué orden se suben y desde dónde parte cada una. Operaciones de campo pudo llegar al nivel 4 en un año porque tenía volumen, un proceso escrito y, después de seis meses, una API. Legal puede quedarse un año entero en el nivel 1 y estar bien: su valor está en leer mejor, no en actuar.

El error típico al leer un catálogo es elegir el caso más vistoso de cada área: el agente de incidentes, el agente de cierre, el chatbot que resuelve todo. Un portafolio de área sano empieza por el nivel 1, que construye la base de conocimiento del área y la costumbre de revisar; sube un nivel por vez y deja los casos de riesgo alto para cuando haya historial.

> **Laboratorio interactivo: Arma el portafolio de un área**
>
> Elige un área y marca tres de sus casos. La escalera muestra qué niveles cubren, qué peldaños quedan vacíos y cuánto riesgo junta el portafolio. Prueba primero los tres casos más vistosos y después tres casos seguidos desde el nivel 1, y activa o desactiva lo que la empresa ya tiene en común (la base de conocimiento y la pasarela).
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/13-casos-por-area.html#13-lab-2

> **En la práctica.** **El año 2 de la empresa ficticia, por áreas.** En el mes 12, el comité pidió a cada área tres casos para el año siguiente, elegidos de la matriz y con su ficha. Legal y compras propusieron tres de nivel 1 cada una, apoyadas en la base de conocimiento que ya existe. Sistemas propuso la mesa de ayuda en los niveles 1 y 2. Ventas quiso empezar por el agente de seguimiento de prospectos, y el comité le pidió primero las propuestas con tarifas vigentes: sin ellas, el agente vendería con precios viejos. Atención recuperó el chatbot de la web, ahora sobre la base ordenada. Es la decisión que deja este capítulo: cada área entra a la escalera por su primer peldaño, aunque la empresa ya esté más arriba en otra.

## Chatbots y agentes personales: otros cursos

Este capítulo trata el chatbot como un caso del portafolio. Cómo se diseña, se construye y se opera uno (identidad del cliente, flujos, paso a una persona, medición) está en [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html). El uso individual de agentes, el que cada persona arma para su propio trabajo, está en [Agentes personales](https://aaramirez.github.io/agentes-personales/temario.html). Y la arquitectura de cada nivel, en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

## La idea clave

Cada área tiene casos en los cinco niveles; la diferencia está en el orden en que se suben. El nivel 1 es casi igual en todas (buscar y redactar con fuentes) y construye lo que necesitan los demás. Los niveles 3 y 4 piden una API, un proceso escrito y un historial de aprobaciones, y su riesgo crece con lo que tocan: dinero, clientes, reguladores o personas.

## Pruébate

### Pruébate

- **¿Por qué el nivel 1 se parece tanto en todas las áreas?**
  Respuesta: Porque casi siempre es buscar y redactar con fuentes; cambian los documentos (manuales, contratos, políticas, informes), no la técnica.
- **¿Qué necesita casi siempre un caso de nivel 3 que no necesita uno de nivel 1?**
  Respuesta: Una API documentada del sistema donde vive el proceso, para que la IA pueda actuar en él con aprobación, además de un registro de cada acción.
- **En un reembolso con aprobación, ¿qué hace la IA y qué hace el sistema de facturación?**
  Respuesta: La IA entiende el pedido, reúne la evidencia y propone; facturación verifica el cobro y calcula el monto exacto con su regla. Ningún número sale del modelo, y una persona aprueba.
- **¿Por qué el chatbot es «un caso más» del portafolio y no el primero?**
  Respuesta: Porque usa la misma base de conocimiento, pasarela, política y registro que los demás casos de atención, y sin una base ordenada debajo responde mal, como el bot de la empresa ficticia que llevaba ocho meses en prueba.
- **¿Qué caso de personas no conviene hacer y por qué?**
  Respuesta: Un agente que preseleccione candidatos: es una decisión sobre una persona que la política no deja a la IA sola, y muchas regulaciones lo tratan como uso de alto riesgo.
- **¿Por qué legal puede quedarse en el nivel 1 y estar bien?**
  Respuesta: Porque su valor está en leer y comparar mejor, no en actuar en sistemas, y cualquier envío a un tercero debe firmarlo una persona.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un sistema de soporte a la operación (OSS) y uno de soporte al negocio (BSS) en una empresa de telecomunicaciones?
   Pista: busca «OSS BSS telecom».
2. ¿Qué es la norma ITIL y cómo define la diferencia entre un incidente y un problema en una mesa de ayuda?
3. ¿Qué dice la Ley de IA de la Unión Europea sobre los sistemas usados en el empleo y la selección de personal?
   Pista: busca su anexo III.
4. ¿Qué es una conciliación bancaria y qué tipos de diferencias suelen aparecer entre el extracto del banco y los registros contables?
5. ¿Qué es el estándar de registros de transparencia algorítmica del Reino Unido y qué campos pide llenar?
   Pista: busca «Algorithmic Transparency Recording Standard».

## Para saber más

### Para saber más

- [Registros de transparencia algorítmica del Reino Unido](https://www.gov.uk/algorithmic-transparency-records) · inventario público de usos de IA, en inglés
- [Índice económico de Anthropic](https://www.anthropic.com/economic-index) · en qué tareas se usa la IA, en inglés
- [Chatbots empresariales](https://aaramirez.github.io/chatbots-empresariales/temario.html) · curso del sitio
