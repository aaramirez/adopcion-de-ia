---
titulo: "Adoptar la IA no es comprar una herramienta"
curso: "IA en la empresa"
posicion: "Capítulo 01 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Adoptar la IA no es comprar una herramienta

*Casi todas las empresas ya tienen gente usando IA y algún piloto que nunca salió de la demostración. Este capítulo separa tres situaciones que se confunden (uso individual, pilotos sueltos y adopción) y explica qué hace falta para pasar de una a otra.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html.

## Tres situaciones: uso individual, pilotos sueltos y adopción

Pregunta en cualquier empresa si «ya usan inteligencia artificial» y casi siempre la respuesta es sí. Alguien en mercadeo escribe borradores con un asistente, alguien en finanzas le pide fórmulas de hoja de cálculo, y el área de sistemas probó un bot para la mesa de ayuda. Pero si preguntas qué proceso trabaja distinto gracias a eso, cuánto tiempo se ahorra y quién lo mide, la respuesta suele ser un silencio.

> **Imagínalo así.** Una empresa compra membresías de gimnasio para toda la oficina. Seis meses después, unos pocos van tres veces por semana, otros fueron dos veces en enero y la mayoría nunca pisó el lugar. Nadie diría que «la empresa está en forma». Estar en forma no se compra: se construye con una rutina, alguien que la acompaña y una balanza que dice si funciona. Con la IA pasa lo mismo: las licencias son la membresía; la adopción es la rutina.

Antes de seguir, dos términos que el curso usa todo el tiempo. La **inteligencia artificial** (*artificial intelligence*, IA) es el conjunto de técnicas que permiten a un programa hacer tareas que antes pedían criterio humano: clasificar, resumir, redactar, predecir. La que llegó a todas las oficinas desde 2023 es la **IA generativa** (*generative AI*), que produce texto, imágenes o código a partir de una instrucción, casi siempre con un **modelo de lenguaje grande** (*large language model*, LLM): un programa entrenado con enormes cantidades de texto que predice, palabra por palabra, una respuesta plausible.

Con esos términos, una empresa puede estar en una de tres situaciones:

1. **Uso individual.** Las personas usan herramientas de IA por su cuenta, a veces con cuentas personales y gratuitas. Hay beneficio real, pero queda en cada persona: no se mide, no se comparte y nadie sabe qué datos de la empresa se pegaron en esas herramientas. A eso último se le llama **IA en la sombra** (*shadow AI*): uso que la empresa no ve ni controla.
2. **Pilotos sueltos.** Algún área consiguió presupuesto y probó algo: un bot, un resumen automático de llamadas, un modelo para predecir clientes que se van. Cada **piloto** (*pilot*), una prueba acotada con usuarios reales, vive aislado, con su proveedor, sus datos y su entusiasta, y casi ninguno pasa a operar de verdad.
3. **Adopción.** La IA trabaja dentro de procesos concretos de la empresa, conectada a sus sistemas, con un dueño, una métrica que se compara contra la situación anterior y reglas claras sobre qué datos usa. Hay un portafolio de casos, alguien decide cuáles siguen y cuáles se cierran, y la gente sabe qué herramienta está aprobada.

*Diagrama: **Tres situaciones que se confunden.** Cada columna es una situación. Arriba, cómo se ve en la empresa; en el medio, dónde vive la IA (en una persona, en un piloto aislado o dentro de un proceso conectado a los sistemas); abajo, qué se puede medir. Solo en la tercera columna la IA toca los sistemas de la empresa y deja una métrica.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-diagrama-1))

Las tres situaciones conviven. Una empresa que ya adoptó la IA en atención al cliente puede tener uso individual en legal y un piloto suelto en ventas. Por eso conviene mirarse área por área y no buscar una sola etiqueta. El laboratorio siguiente hace justo eso: marcas lo que ya existe y ves dónde cae tu empresa en la ruta que sigue el curso.

> **Laboratorio interactivo: ¿En qué situación está tu empresa?**
>
> Marca lo que ya existe en tu empresa (o en tu área). El medidor muestra cuánto tienes de cada situación y el mapa de la ruta marca dónde estás y cuál es el siguiente paso. Prueba también los perfiles de ejemplo.
>
> Tu situación hoy
>
> La ruta del curso: cuánto tienes de cada estación
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-lab-1

## Por qué los pilotos se quedan en la demostración

Un piloto nace con una **demostración** (*demo*): alguien muestra que la IA resume un contrato o responde una pregunta de un cliente, y la sala aplaude. A veces se arma una **prueba de concepto** (*proof of concept*, PoC), que solo comprueba que algo es técnicamente posible. El piloto debería ser el paso siguiente: usuarios reales, datos reales y un plazo. Y después viene **producción** (*production*): el sistema opera todos los días, con soporte, monitoreo y alguien que responde cuando falla.

Entre la demostración y producción se pierden la mayoría de las iniciativas. Los informes públicos sobre IA en empresas coinciden en un patrón: muchas organizaciones dicen usar IA, pocas reportan un impacto claro en sus resultados. Al cuello de botella se le dice, en inglés de consultoría, *pilot purgatory*: el purgatorio de los pilotos.

*Diagrama: **El embudo de los pilotos.** De izquierda a derecha, las etapas: idea, demostración, piloto, producción y escala. La altura de cada barra es cuántas iniciativas siguen vivas (las proporciones son ilustrativas). Debajo de cada salto está la causa más común de abandono. Fíjate que casi ninguna causa es técnica: faltan un dueño, una métrica, datos listos o un lugar en el proceso.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-diagrama-2))

Las causas se repiten tanto que se pueden listar:

- **Sin patrocinador.** Nadie con autoridad sobre el presupuesto y el proceso lo pide ni lo defiende. El **patrocinador** (*sponsor*) es la persona de la dirección que pone su nombre al caso.
- **Sin métrica ni línea base.** Si nadie midió cuánto tardaba la tarea antes, la mejora es una impresión. La **línea base** (*baseline*) es la medición de la situación actual, antes del cambio.
- **Datos que no están listos.** La demostración usó diez documentos limpios; la operación real tiene miles, desordenados, repetidos y sin dueño.
- **Fuera del proceso.** La IA vive en una pestaña aparte. El empleado copia, pega y vuelve: el trabajo extra mata el uso.
- **Sin fecha de fin.** Un piloto sin criterios de salida acordados antes de empezar no termina nunca: se queda como demostración para siempre.
- **Costo desconocido.** Nadie calculó cuánto cuesta operar a escala, y cuando llega la primera factura por consumo el caso se congela.

> **Laboratorio interactivo: El cementerio de pilotos**
>
> Cinco pilotos de una empresa genérica. Cambia para cada uno si tiene patrocinador, métrica con línea base, datos listos y lugar dentro del proceso, y pulsa «Correr los pilotos» para ver hasta qué etapa llega cada uno y por qué se detiene.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-lab-2

### Práctica (en el navegador): Uso alto no es impacto alto

Vas a leer las conclusiones de un informe público y gratuito sobre la IA en el mundo, el AI Index de la Universidad de Stanford. Solo necesitas el navegador; no pide registro.

1. Abre el [capítulo de economía del AI Index 2026](https://hai.stanford.edu/ai-index/2026-ai-index-report/economy) y busca la lista de conclusiones principales (*takeaways*).
2. En la conclusión sobre adopción en organizaciones, anota qué porcentaje de organizaciones encuestadas dice usar IA y qué dice sobre el uso de agentes.
3. En la conclusión sobre productividad, anota en qué tipo de trabajo aparecen las mayores ganancias.
4. Compara las dos notas con las tres situaciones de este capítulo: ¿qué porcentaje describe uso y cuál describiría adopción?

**Qué observar:** el porcentaje de organizaciones que «usan» IA es muy alto, pero eso cuenta cualquier uso, incluido el individual. Las ganancias de productividad aparecen sobre todo donde el trabajo es estructurado y el resultado se puede medir: es el mismo argumento de este capítulo a favor de meter la IA en procesos y medir siempre. Las cifras cambian con cada edición del informe.

## Lo que cambia cuando la IA entra en un proceso y no solo en una persona

> **Imagínalo así.** Una calculadora de bolsillo ayuda a quien la usa, pero la tienda no sabe cuántas cuentas se hicieron ni si salieron bien. La caja registradora conectada al inventario, en cambio, cambia el negocio: cada venta descuenta existencias, queda registrada, se puede auditar y alimenta el pedido del mes siguiente. La IA en una persona es la calculadora; la IA en un proceso es la caja conectada.

Un **proceso** (*process*) es una secuencia de pasos que la empresa repite para producir un resultado: atender un reclamo, programar una visita técnica, cerrar la facturación del mes. Cuando la IA entra en un proceso, cambian cinco cosas a la vez, y cada una pide tecnología concreta:

- **Los datos llegan de los sistemas, no de un copiar y pegar.** La IA consulta el **CRM** (*Customer Relationship Management*, el sistema donde vive la ficha de cada cliente) o el sistema de tickets mediante una **API** (*Application Programming Interface*, interfaz de programación): una puerta por la que un programa le pide datos a otro, con credenciales.
- **La respuesta se apoya en los documentos de la empresa.** En vez de contestar «de memoria», el asistente busca primero en una base de conocimiento (manuales, políticas, tarifas) y responde citando la fuente. A esa técnica se le llama **RAG** (*Retrieval-Augmented Generation*, generación aumentada con recuperación); cómo se construye está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).
- **Alguien aprueba antes de que pase algo.** El diseño se llama **humano en el bucle** (*human in the loop*): la IA propone, una persona revisa y confirma.
- **Todo queda registrado.** Un **registro de auditoría** (*audit log*) guarda quién pidió qué, qué respondió la IA, quién aprobó y qué cambió en el sistema.
- **Se mide contra la línea base.** Hay un **KPI** (*Key Performance Indicator*, indicador clave de desempeño), por ejemplo el tiempo medio de respuesta a un reclamo, y se compara con el valor de antes.

También cambia quién responde. En el uso individual, cada persona decide; en un proceso hay un dueño, el acceso pasa por la identidad corporativa (el **inicio de sesión único**, *single sign-on* o SSO, con el que una sola cuenta de la empresa abre todas las herramientas) y el costo aparece en un presupuesto, porque los proveedores cobran por consumo.

*Diagrama: **Un reclamo con la IA dentro del proceso.** Los participantes están arriba y el tiempo corre hacia abajo. ① El cliente escribe; ② el sistema de tickets abre el caso y llama al asistente por API; ③ y ④ el asistente busca en la base de conocimiento y recibe los fragmentos con su fuente; ⑤ propone una respuesta con citas al agente humano; ⑥ el agente la corrige y aprueba; ⑦ la respuesta sale al cliente; ⑧ el ticket guarda todo en el registro de auditoría y el tiempo alimenta el KPI. A la derecha, las fases: entender, proponer, aprobar y registrar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-diagrama-3))

Compara ese flujo con lo que pasa en el uso individual: el agente abre otra pestaña, pega el mensaje del cliente (quizás con su nombre y su número de cuenta), copia la respuesta, la ajusta y la envía. Funciona, pero no deja huella, no se puede mejorar y nadie sabe si se filtraron datos. El laboratorio pone los dos caminos lado a lado.

> **Laboratorio interactivo: La misma consulta, dos caminos**
>
> Avanza paso a paso la misma consulta de un cliente por dos caminos: un empleado con un chat de IA abierto en otra pestaña, y la IA dentro del sistema de tickets. Los contadores muestran, en cada paso, el tiempo, los datos que salen de la empresa, lo que queda registrado y lo que se puede medir.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-lab-3

### Práctica (en la terminal): Detrás de la herramienta hay una API con llave

Vas a tocar, sin credenciales y sin cambiar nada, la puerta por la que un sistema de la empresa le habla a un proveedor de modelos. Abre la terminal (PowerShell en Windows; Terminal en macOS y Linux) y ejecuta una línea a la vez.

```
# Windows (PowerShell)
curl.exe -s https://api.openai.com/v1/models
curl.exe -s https://api.anthropic.com/v1/models
curl.exe -sL https://status.openai.com/api/v2/status.json

# macOS y Linux
curl -s https://api.openai.com/v1/models
curl -s https://api.anthropic.com/v1/models
curl -sL https://status.openai.com/api/v2/status.json
```

1. Las dos primeras líneas piden la lista de modelos a dos proveedores sin presentar ninguna llave. Lee el mensaje de error de cada una.
2. La tercera consulta la página de estado pública de un proveedor. Busca el campo `description`.

**Qué observar:** los dos proveedores rechazan el pedido porque falta la credencial (una llave de API en un encabezado). Esa llave es lo que la empresa administra cuando la IA entra en un proceso: quién la tiene, cuánto puede gastar y qué queda registrado. La página de estado dice si el servicio funciona normal o con problemas: cuando un proceso depende de un proveedor externo, alguien tiene que vigilarla. El texto exacto de los mensajes puede cambiar con el tiempo.

## Los principios de operación: empezar acotado, entregar rápido y medir siempre

Las empresas que pasan de pilotos a adopción no tienen más presupuesto ni mejores modelos. Tienen una forma de trabajar que se resume en tres principios.

> **Imagínalo así.** Quien aprende a cocinar no empieza con un banquete para cien personas. Hace un plato, lo prueba, lo corrige y lo repite hasta que sale bien; después agrega otro. Si cocina el banquete entero de una vez, solo se entera de que la sal estaba mal cuando ya sirvió todo.

1. **Empezar acotado.** Un proceso, un tipo de consulta, un grupo de usuarios. No «la IA para atención al cliente», sino «borradores de respuesta para los reclamos por cobro duplicado, con diez agentes». Lo acotado se puede medir, se puede explicar y, si falla, se puede deshacer.
2. **Entregar rápido.** Algo que usen personas reales en semanas, no en trimestres. Cada entrega es una oportunidad de aprender qué funciona; un proyecto de un año aprende una sola vez, al final.
3. **Medir siempre.** Línea base antes de empezar, la misma métrica durante el piloto y una decisión al final: seguir, ajustar o cerrar. Sin medición, la conversación con el comité es de opiniones.

A esos tres los acompañan otros que el curso retoma más adelante: usar el modelo más pequeño que alcance la calidad pedida, mantener a una persona aprobando hasta que la automatización demuestre que es segura, y documentar instrucciones, datos y decisiones para poder deshacer cualquier cambio.

*Diagrama: **El ciclo de operación.** Se recorre en el sentido de las flechas: acotar un caso, entregarlo a un grupo pequeño, medir contra la línea base y decidir. La decisión tiene tres salidas: seguir y ampliar el grupo, ajustar y volver a entregar, o cerrar y liberar al equipo para otro caso. En el centro, lo que no cambia en ninguna vuelta: el dueño del caso y su métrica.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-diagrama-4))

Estos principios no son una cuestión de estilo: cambian la cantidad de veces que la empresa aprende en un año. El siguiente laboratorio lo muestra con un plan de doce meses.

> **Laboratorio interactivo: Grande de una vez o acotado y repetido**
>
> Elige el alcance del primer caso y la duración de cada ciclo de entrega. La línea de tiempo muestra los doce meses: cuándo llega el primer valor, cuántas veces la empresa mide y decide, y cuánto trabajo se pierde si una suposición resulta falsa.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-lab-4

## La ruta del curso en un mapa: diagnóstico, portafolio, organización, pilotos, medición y escala

El curso sigue el orden en que una empresa toma decisiones. Cada parte responde una pregunta y deja una decisión tomada.

*Diagrama: **La ruta del curso.** Seis estaciones, de izquierda a derecha y de arriba abajo, cada una con su pregunta y los capítulos que la responden. La flecha punteada de vuelta recuerda que, al medir, la empresa vuelve al portafolio con datos: la ruta es un ciclo que se repite cada año, no una línea que se recorre una vez.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-diagrama-5))

- **Diagnóstico** (capítulos 2 y 3): ¿dónde estamos? La escalera de madurez de cinco niveles y un diagnóstico honesto de datos, personas, procesos y tecnología.
- **Portafolio** (capítulos 4 a 6): ¿qué hacemos primero? Encontrar casos, ordenarlos por valor y factibilidad y justificar cada uno con números.
- **Organización** (capítulos 7 a 9): ¿quién decide y con qué reglas? El modelo operativo con su **centro de excelencia** (*center of excellence*, CoE), comprar o construir la plataforma y la política de uso.
- **Pilotos** (capítulos 10 y 11): ¿cómo lo llevamos a la gente? Formación, gestión del cambio y pilotos con criterio de salida.
- **Medición** (capítulo 12): ¿vale la pena seguir? KPI por nivel y un tablero que el comité pueda leer.
- **Escala** (capítulos 13 y 14): ¿cómo llega a toda la empresa? Casos por área y el cambio en la experiencia de clientes y empleados.

## La empresa de servicios ficticia: su punto de partida

Para que cada decisión tenga un ejemplo concreto, el curso acompaña a una **empresa de servicios ficticia** durante doce meses. Vende un servicio por suscripción a hogares y pequeños comercios: lo instala, lo mantiene y lo cobra cada mes. Todos sus datos son inventados para el curso:

| Dato | Valor |
|---|---|
| Empleados | 800 |
| Clientes activos | 150.000 |
| Centro de atención | 90 agentes, unos 40.000 contactos al mes por teléfono, chat y correo |
| Técnicos en la calle | 120, unas 9.000 visitas al mes entre instalaciones y reparaciones |
| Facturación | mensual, a todos los clientes, con cobranza de los atrasados |
| Sistemas principales | CRM, sistema de tickets, sistema de órdenes de trabajo para los técnicos, facturación, carpetas compartidas con manuales y políticas |

*Diagrama: **La empresa ficticia el día uno.** Arriba, las tres áreas que tocan al cliente; abajo, sus sistemas, unidos por líneas grises. Las burbujas punteadas son la IA que ya existe: uso individual con cuentas personales y tres pilotos sueltos. Ninguna burbuja toca un sistema; todas viven al costado. Ese es el punto de partida: hay IA en la empresa, pero ningún proceso cambió.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-diagrama-6))

Hoy, la empresa está en una mezcla de las dos primeras situaciones:

- **Uso individual:** una encuesta interna rápida dice que cerca de un tercio de los empleados usa algún asistente de IA, la mayoría con cuentas personales. Nadie sabe qué datos de clientes se pegaron ahí.
- **Tres pilotos sueltos:** un bot de preguntas frecuentes en la web, armado por un proveedor, que lleva ocho meses «en prueba»; un resumen automático de llamadas que probó un supervisor de atención con una licencia de evaluación; y un analista de finanzas que entrenó un modelo en su computadora para predecir qué clientes se atrasarán en el pago.
- **Licencias:** el año pasado se compraron 50 licencias de un asistente; 18 personas lo usan cada semana.
- **Lo que no existe:** política de uso, inventario de usos, patrocinador, métricas con línea base y procesos cambiados. El número de procesos que trabajan distinto gracias a la IA es cero.

> **Laboratorio interactivo: Licencias compradas o procesos cambiados**
>
> Mueve las palancas de la empresa ficticia: cuántas licencias compra, cuántas personas las usan de verdad y cuántos procesos cambia con la IA dentro. Compara las horas que la empresa «cree» ahorrar con las que puede demostrar con una métrica, y el costo de cada hora demostrada.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/01-adoptar-no-es-comprar.html#01-lab-5

> **En la práctica.** **La primera decisión de la empresa ficticia.** La gerencia general estuvo a punto de comprar 300 licencias más «para que todos usen IA». En lugar de eso tomó tres decisiones más baratas: nombrar como patrocinadora a la directora de operaciones, que es dueña de atención y de los técnicos; congelar los tres pilotos hasta saber cuáles tienen dueño, datos y métrica; y hacer primero el diagnóstico de preparación (capítulo 3). Es la decisión que deja este capítulo: antes de comprar, saber dónde se está.

## Cómo usa la IA cada persona: otro curso

Este curso trata de la empresa: cómo decide, se organiza y mide. Cómo usa la IA cada persona en su trabajo diario (qué herramienta elegir para cada tarea, cómo escribir una buena instrucción y cómo revisar lo que responde) está en [IA generativa](https://aaramirez.github.io/ia-generativa/temario.html). Los riesgos, el sesgo y la regulación están en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## La idea clave

La adopción se mide en procesos cambiados, no en licencias compradas. Una empresa adoptó la IA cuando puede señalar un proceso, su dueño, la métrica de antes y la de ahora, y la regla que dice qué datos usa. Todo lo demás (las licencias, las demostraciones, el entusiasmo de algunos) es punto de partida.

## Pruébate

### Pruébate

- **¿Cuál es la diferencia entre un piloto suelto y un caso adoptado?**
  Respuesta: El caso adoptado trabaja dentro de un proceso, conectado a los sistemas, con un dueño, una métrica comparada con la línea base y reglas sobre los datos. El piloto suelto vive aislado y casi nunca pasa a operar.
- **Una empresa compró 500 licencias y 400 personas las usan cada semana. ¿Ya adoptó la IA?**
  Respuesta: No necesariamente: eso es uso individual extendido. Si ningún proceso cambió y nada se mide contra una línea base, el beneficio existe pero no se puede demostrar ni mejorar.
- **¿Por qué la mayoría de las causas de abandono de un piloto no son técnicas?**
  Respuesta: Porque los pilotos suelen fallar por falta de patrocinador, de métrica con línea base, de datos listos, de un lugar en el proceso o de una fecha de fin, no porque el modelo no funcione.
- **¿Qué es la línea base y por qué se mide antes de empezar?**
  Respuesta: Es la medición de la situación actual antes del cambio. Sin ella no hay forma de demostrar la mejora: solo queda una impresión.
- **Nombra tres cosas que aparecen cuando la IA entra en un proceso y no estaban en el uso individual.**
  Respuesta: Datos que llegan de los sistemas por API, aprobación humana antes de actuar, registro de auditoría, identidad corporativa, un dueño, un costo en el presupuesto y un KPI contra la línea base (cualquiera de esas).
- **¿Por qué empezar acotado ayuda a aprender más rápido?**
  Respuesta: Porque un caso pequeño se entrega en semanas y permite medir y decidir varias veces en un año; un proyecto grande aprende una sola vez, al final, cuando corregir es más caro.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un token y por qué los proveedores de modelos de lenguaje cobran por token y no por pregunta?
   Pista: busca «precio por millón de tokens» en la página de precios de cualquier proveedor.
2. ¿Qué es el ciclo de sobreexpectación (*hype cycle*) de Gartner y en qué fase ubican a la IA generativa en su edición más reciente?
3. ¿Qué diferencia hay entre los códigos de estado HTTP 401 y 403 que puede devolver una API?
   Pista: compara «Unauthorized» y «Forbidden».
4. ¿Qué es la norma ISO/IEC 42001 y qué le pide a una organización que usa IA?
   Pista: busca «sistema de gestión de inteligencia artificial».
5. ¿Qué es el ciclo PDCA (planificar, hacer, verificar, actuar) y en qué se parece al ciclo de operación de este capítulo?

## Para saber más

### Para saber más

- [AI Index 2026, Universidad de Stanford](https://hai.stanford.edu/ai-index/2026-ai-index-report) · informe anual, en inglés
- [Marco de gestión de riesgos de IA del NIST](https://www.nist.gov/itl/ai-risk-management-framework) · referencia pública, en inglés
- [IA generativa: usar la IA en el trabajo diario](https://aaramirez.github.io/ia-generativa/temario.html) · curso del sitio
