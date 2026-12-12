---
titulo: "El caso de negocio y el retorno de la inversión"
curso: "IA en la empresa"
posicion: "Capítulo 06 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/06-caso-de-negocio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El caso de negocio y el retorno de la inversión

*Un caso de IA llega al comité con una promesa de horas ahorradas. Este capítulo enseña a convertir esa promesa en un caso de negocio honesto: beneficios que se pueden medir, todos los costos (también el consumo por uso y la revisión humana), escenarios y el mes en que la inversión se recupera.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/06-caso-de-negocio.html.

El capítulo anterior dejó a la empresa ficticia con cinco prioridades. La segunda, los borradores de respuesta a reclamos escritos, es la ganancia rápida más clara: mucho volumen, una persona que revisa cada borrador y datos que el sistema de tickets ya cuenta. Antes de aprobarla, el comité pide lo que pediría por cualquier inversión: ¿cuánto cuesta, cuánto devuelve y cuándo?

Ese documento se llama **caso de negocio** (*business case*): la justificación económica de una iniciativa, con sus beneficios, sus costos, sus supuestos y sus riesgos. Su número más famoso es el **retorno de la inversión** (*return on investment*, ROI): cuánto gana la empresa por cada unidad que pone, después de recuperar lo invertido.

> **Imagínalo así.** Piensas en comprar un lavavajillas. El vendedor dice que te ahorra una hora diaria. Una cuenta honesta mira más cosas: cuánto cuesta el aparato y su instalación, cuánta agua y luz gasta cada lavado, que igual tienes que enjuagar y acomodar los platos, que las ollas grandes siguen yendo a mano y que las primeras semanas lo usarás poco. Y la pregunta final: esa hora que ganas, ¿la usas en algo o se pierde frente al teléfono? Un caso de negocio de IA hace exactamente esa cuenta.

## Los beneficios que se pueden medir y los que no

Los beneficios de un caso de IA caen en tres grupos, y el caso de negocio los trata distinto:

1. **Medibles en dinero.** Horas de trabajo liberadas, cobros que entran antes, horas extra que dejan de pagarse, contrataciones que se evitan. Entran en el cálculo.
2. **Medibles, pero no en dinero.** La satisfacción del cliente, el tiempo de primera respuesta, la consistencia entre agentes. Se miden con su propio indicador y se presentan al lado del cálculo, sin convertirlos a pesos con supuestos discutibles.
3. **Difíciles de medir.** Que los agentes nuevos aprendan más rápido, que la marca suene igual en todos los canales, que el equipo pierda el miedo a la IA. Se mencionan, pero no sostienen el caso.

La regla es simple: **el caso debe cerrar solo con el primer grupo**. Si necesita convertir la satisfacción en dinero para que los números den, todavía no está listo.

Las horas se calculan con datos del sistema, no con encuestas. Para los borradores de reclamos, el sistema de tickets dice cuántos reclamos escritos llegan al mes y cuánto tarda hoy un agente en responderlos, desde que abre el caso hasta que envía. Ese **tiempo medio de atención** (*average handle time*, AHT) medido antes del cambio es la **línea base** (*baseline*). Sin ella, cualquier ahorro es una impresión.

## Los costos completos: licencias, consumo por uso, integración, personas y revisión humana

El error más común en un caso de negocio de IA es contar solo lo que aparece en la cotización del proveedor. Los costos completos tienen seis partes, y la licencia suele ser la más pequeña.

*Diagrama: **El iceberg de los costos.** Sobre la línea del agua, lo que aparece en la cotización: licencias y suscripción. Debajo, de arriba abajo, lo que se olvida: el consumo por uso que crece con el volumen, la integración con los sistemas, las personas del equipo y de la base de conocimiento, la revisión humana de cada resultado y la operación (monitoreo, evaluación y soporte). A la derecha, si cada costo es único (se paga al principio) o recurrente (todos los meses).* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/06-caso-de-negocio.html#06-diagrama-1))

- **Licencias y suscripciones.** Un precio por usuario al mes o una cuota de la plataforma. Es el costo visible.
- **Consumo por uso.** Los proveedores de modelos cobran por **token** (*token*), el fragmento de texto con el que el modelo lee y escribe: a grandes rasgos, una palabra en español son uno o dos tokens. Cada borrador consume los tokens de entrada (el reclamo, las instrucciones y los fragmentos de la base de conocimiento que se le pasan) y los de salida (el borrador). Este costo crece con el volumen y con el tamaño del modelo elegido.
- **Integración.** Conectar el asistente con el sistema de tickets por su **API** (*Application Programming Interface*, interfaz de programación), con la identidad corporativa y con la base de conocimiento. Es un costo único grande y casi siempre subestimado.
- **Personas.** El equipo que lo construye y lo mantiene, la parte del tiempo de quien cuida la base de conocimiento y la formación de los usuarios.
- **Revisión humana.** Cada borrador lo lee y corrige un agente antes de enviarlo. Ese tiempo no desaparece: se resta del ahorro. Un caso que promete «6 minutos menos», lo que la IA ahorra al escribir, cuando el agente igual tarda 2 en revisar, está inflado.
- **Operación.** Monitorear calidad y costo, evaluar las respuestas cada semana, atender incidentes y pagar la plataforma compartida que el caso usa.

### De dónde sale el costo por uso

El consumo por uso es el costo que más sorprende, porque no se ve hasta que llega la factura. Las empresas que lo controlan ponen entre sus sistemas y los proveedores una **pasarela de IA** (*AI gateway*): un servicio por el que pasan todas las llamadas a los modelos y que registra, por cada una, quién la hizo, para qué caso, cuántos tokens usó y cuánto costó. Hay productos del mercado para esto (LiteLLM, Portkey o Helicone, por ejemplo), y las nubes grandes ofrecen el suyo.

*Diagrama: **Cuánto cuesta un borrador, paso a paso.** Los participantes están arriba y el tiempo corre hacia abajo. ① El agente abre el reclamo; ② el sistema de tickets pide un borrador por API a la pasarela, con la etiqueta del caso; ③ la pasarela envía al proveedor unos 3.000 tokens de entrada (instrucciones, reclamo y fragmentos de la base de conocimiento); ④ el proveedor devuelve unos 400 tokens de salida; ⑤ la pasarela entrega el borrador y ⑥ anota los tokens y el costo en el registro de consumo; ⑦ el agente revisa, corrige y envía. Abajo, bajo el registro, el tablero de costos suma cada mes el consumo por caso: es el número que entra en el caso de negocio.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/06-caso-de-negocio.html#06-diagrama-2))

### Práctica (en el navegador): Cuánto cuesta un borrador en la página de precios

Vas a calcular el consumo por uso de un borrador con los precios públicos de un proveedor de modelos. Sirve cualquiera; estas páginas no piden registro:

- [Precios de la API de Anthropic](https://docs.anthropic.com/en/docs/about-claude/pricing)
- [Precios de la API de OpenAI](https://platform.openai.com/docs/pricing)
- [Precios de Mistral AI](https://mistral.ai/pricing)

1. Elige un proveedor y anota, para su modelo más grande y para su modelo más pequeño, el precio por millón de tokens de entrada (*input*) y de salida (*output*).
2. Calcula el costo de un borrador con 3.000 tokens de entrada y 400 de salida: (3.000 × precio de entrada + 400 × precio de salida) ÷ 1.000.000.
3. Multiplica por 4.200 borradores al mes (el volumen del caso de la empresa ficticia).
4. Compara el resultado con el costo de 4 minutos de trabajo de un agente.

**Qué observar:** el borrador cuesta una fracción de centavo con el modelo pequeño y varias veces más con el grande, pero en los dos casos el consumo es mucho menor que el costo del tiempo humano: lo que mueve el caso de negocio son los minutos, no los tokens. La diferencia entre modelos sí importa a gran volumen y por eso se usa el modelo más pequeño que alcanza la calidad pedida. Los precios cambian a menudo y suelen estar en dólares.

## El costo por tarea resuelta frente al costo actual

La forma más clara de presentar un caso de IA es comparar el costo de **una tarea resuelta** hoy y con la IA. Para los borradores de reclamos de la empresa ficticia, con datos inventados para el curso y en una moneda cualquiera:

|  | Hoy | Con borrador de IA |
|---|---|---|
| Minutos del agente por reclamo | 11 | 7 (5 de edición y 2 de revisión) |
| Costo del tiempo del agente (8 por hora) | 1,47 | 0,93 |
| Consumo del modelo | — | 0,04 |
| Costos fijos prorrateados (900 al mes ÷ 4.200 borradores) | — | 0,21 |
| **Costo por reclamo resuelto** | **1,47** | **1,19** |

El ahorro es de 0,28 por reclamo, un 19 % (la suma de la columna da 1,18 por el redondeo de cada fila). No es espectacular, y eso es una buena señal: los casos honestos rara vez prometen la mitad del costo. Fíjate en tres detalles:

- Los costos fijos se reparten entre los reclamos que **de verdad** usan el borrador (4.200 de 6.000, porque la adopción esperada es del 70 %). Si la adopción baja, cada borrador carga más costo fijo.
- La revisión humana está dentro de los 7 minutos. Si se omite, el ahorro parece casi el doble.
- El consumo del modelo es el costo más pequeño de la tabla. Elegir un modelo diez veces más caro lo subiría a 0,40 y se comería más de la mitad del ahorro.

## Escenarios pesimista, esperado y optimista

Cada número del caso es un supuesto. Para que el comité vea el rango y no un solo punto, el caso se presenta en tres **escenarios** (*scenarios*): pesimista, esperado y optimista. Cada uno cambia los supuestos más inciertos, no todos a la vez por capricho.

| Supuesto | Pesimista | Esperado | Optimista |
|---|---|---|---|
| Reclamos que usan el borrador | 45 % | 70 % | 85 % |
| Minutos ahorrados por reclamo | 2,5 | 4 | 5 |
| Consumo por borrador | 0,06 | 0,04 | 0,03 |
| Mes en que se recupera la inversión | no se recupera en 24 meses | 13 | 7 |
| Valor neto acumulado a 24 meses | −16.600 | 14.100 | 41.100 |

Los tres comparten la inversión inicial (12.000: integración con el sistema de tickets, la parte del caso en la base de conocimiento, formación y el equipo durante el piloto), los costos fijos de 900 al mes y una **rampa de adopción** de tres meses: el primer mes usa el borrador un tercio de los que lo usarán, el segundo, dos tercios.

El escenario pesimista no es un adorno. Dice algo útil: si la adopción se queda en 45 % y la revisión toma más de lo previsto, el caso pierde dinero. Esas dos variables son las que el piloto tiene que medir primero.

## Punto de equilibrio y periodo de recuperación

Si se suman mes a mes los beneficios menos los costos, empezando con la inversión inicial en negativo, se obtiene el **flujo acumulado** (*cumulative cash flow*). El mes en que cruza el cero es el **punto de equilibrio** (*break-even point*), y el tiempo que tarda en llegar ahí es el **periodo de recuperación** (*payback period*).

*Diagrama: **El flujo acumulado en tres escenarios.** El eje horizontal son los meses, del 0 al 24; el vertical, el valor acumulado. Las tres curvas empiezan en −12.000, la inversión inicial, y se curvan los primeros tres meses por la rampa de adopción. Cada punto marcado es un punto de equilibrio: el optimista en el mes 7 y el esperado en el mes 13. La curva pesimista nunca cruza el cero: cada mes pierde un poco más.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/06-caso-de-negocio.html#06-diagrama-3))

El ROI se calcula sobre un horizonte, normalmente uno o dos años: la ganancia neta del periodo dividida por todo lo que se gastó en él. Con el escenario esperado, a 24 meses la empresa gasta unos 37.500 (inversión, costos fijos y consumo) y libera horas por unos 51.500; el ROI es de 14.100 ÷ 37.500, cerca del 38 %. Es un número razonable, y lo que lo hace creíble es que se puede rastrear hasta cada supuesto.

> **Laboratorio interactivo: Calculadora de ROI**
>
> El caso de los borradores de reclamos, con todos sus supuestos a la vista. Cambia el volumen, los minutos de hoy y con la IA (revisión incluida), la adopción y su rampa, el costo por hora, el consumo por uso, los costos fijos y la inversión, o elige un escenario. Mira el flujo acumulado de 24 meses, el punto de equilibrio y el costo por reclamo hoy y con la IA.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/06-caso-de-negocio.html#06-lab-1

### Práctica (en el navegador): El punto de equilibrio en una hoja de cálculo

Vas a armar el flujo acumulado del escenario esperado en cualquier hoja de cálculo (Excel, LibreOffice Calc, Google Sheets u otra), sin datos de tu empresa.

La fórmula del resultado neto de cada mes, con la rampa de adopción de tres meses, tiene dos versiones: la primera línea es para una hoja en español; la segunda, para una en inglés.

```
=6000*0,7*MIN(1;A3/3)*(4/60*8-0,04)-900
=6000*0.7*MIN(1,A3/3)*(4/60*8-0.04)-900
```

1. En la columna A escribe los meses del 0 al 24 (A2 a A26). En B2 escribe la inversión inicial en negativo: `-12000`.
2. Escribe la fórmula en B3 y cópiala hacia abajo hasta B26.
3. En C2 escribe `=B2` y en C3 `=C2+B3`; copia C3 hacia abajo. La columna C es el flujo acumulado.
4. Busca el primer mes en que la columna C es positiva. Luego cambia, en la columna B, el 0,7 por 0,45 y el 4 por 2,5, y vuelve a mirar.

**Qué observar:** con el escenario esperado, la columna C cruza el cero en el mes 13. Con 45 % de adopción y 2,5 minutos de ahorro, el resultado mensual queda negativo y el acumulado se aleja del cero cada mes. Dos supuestos, cambiados con cifras plausibles, separan un buen caso de uno que pierde dinero.

## Las trampas: horas ahorradas que nadie usa y adopción que se supone completa

Los casos de negocio de IA fallan de formas que se repiten. Conocerlas permite revisarlas antes de que lo haga el comité.

- **Horas ahorradas que nadie usa.** Los 4 minutos por reclamo suman unas 280 horas al mes, casi dos personas de tiempo completo. Pero esas horas solo valen dinero si se usan en algo: absorber el crecimiento de contactos sin contratar, dejar de pagar horas extra o pasar agentes a llamadas de retención. Si se diluyen en pausas más largas, el beneficio en el papel no aparece en ningún presupuesto. El caso debe decir **en qué se usan** las horas.
- **Adopción que se supone completa.** Calcular con el 100 % del volumen desde el primer día. En la realidad hay agentes que no confían, reclamos que el borrador no cubre y semanas de aprendizaje. Una adopción del 60 al 80 % con rampa es un supuesto más defendible.
- **Revisión humana olvidada.** Contar el tiempo que la IA ahorra al escribir y no el que la persona gasta en revisar.
- **El mismo ahorro contado dos veces.** Dos casos que prometen ahorrar los mismos minutos del mismo agente (el borrador y el resumen de la llamada, por ejemplo) no se suman sin revisar.
- **Costos que crecen con el éxito.** Si el caso funciona, el volumen sube y el consumo por uso también. El caso debe mostrar el costo con el doble del volumen.
- **Precios que cambian.** Los precios por token han bajado mucho en pocos años, pero un cambio de modelo o de proveedor puede subirlos. Conviene un escenario con el consumo al doble.

> **Laboratorio interactivo: Sensibilidad: qué variable mueve más el resultado**
>
> El caso esperado de la empresa ficticia, con cada supuesto movido de su valor pesimista a su valor optimista, uno por vez. Las barras muestran cuánto cambia el valor neto a 24 meses; las más largas son las que el piloto debe medir primero. Compara los rangos realistas (de pesimista a optimista) con un rango igual de ±20 % para todos los supuestos.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/06-caso-de-negocio.html#06-lab-2

A este ejercicio se le llama **análisis de sensibilidad** (*sensitivity analysis*), y su gráfico de barras ordenadas, **gráfico de tornado** (*tornado chart*) por su forma. Su mensaje para el caso de la empresa ficticia es claro: lo que más pesa son la adopción y los minutos ahorrados, dos cosas que dependen de las personas y del proceso. El precio del modelo, el tema que más se discute en las reuniones, es de lo que menos mueve el resultado.

## El caso de negocio en una página para el comité

El comité no lee veinte páginas. Un buen caso cabe en una, con siempre las mismas partes, para que todos los casos se comparen igual:

```
CASO: Borradores de respuesta a reclamos escritos
Dueña: jefa del equipo de reclamos · Patrocinadora: directora de operaciones
Nivel: 1 (generar con contexto) · Depende de: base de conocimiento ordenada

Problema: 6.000 reclamos escritos al mes; 11 minutos por respuesta (línea base, sistema de tickets)
Propuesta: borrador con fuentes dentro del ticket; el agente revisa y envía

Beneficio: 4 minutos menos por reclamo; 280 horas al mes con adopción del 70 %
Uso de las horas: absorber el crecimiento de contactos del año sin contratar
Costos: inversión 12.000 · fijos 900 al mes · consumo 0,04 por borrador

Escenarios a 24 meses: pesimista −16.600 · esperado +14.100 · optimista +41.100
Recuperación (esperado): mes 13 · Variables críticas: adopción y minutos ahorrados

Piloto: 10 agentes, 8 semanas · Sigue si: adopción ≥ 60 % y ahorro ≥ 3 minutos
Riesgos: borrador con datos de otra cuenta (control: permisos por caso); respuesta
sin fuente (control: el borrador muestra su fuente y el agente la verifica)
```

Las últimas líneas son las más importantes: conectan el caso de negocio con el piloto. Las variables críticas que salieron del análisis de sensibilidad se vuelven los criterios de salida del piloto, con su umbral, acordados antes de empezar.

> **En la práctica.** **La decisión del comité.** La empresa ficticia presentó el caso con los tres escenarios. El comité no se fijó en el optimista sino en el pesimista, y preguntó qué haría falta para no caer en él. La respuesta del dueño del caso fue concreta: medir la adopción y los minutos con diez agentes durante ocho semanas, antes de comprometer la inversión completa. El comité aprobó solo la parte del piloto (unos 4.000 de los 12.000) y dejó el resto condicionado a los criterios de salida. Es la decisión que deja este capítulo: invertir por etapas, a medida que los supuestos se confirman.

## La idea clave

Un caso de negocio honesto incluye la revisión humana y una adopción menor al cien por ciento. Se construye con la línea base del sistema, todos los costos (también el consumo por uso y la operación), tres escenarios y un análisis de sensibilidad que dice qué medir primero. Su valor no está en el ROI que promete, sino en que cada número se puede rastrear hasta un supuesto que el piloto va a comprobar.

## Pruébate

### Pruébate

- **¿Por qué el caso debe cerrar solo con los beneficios medibles en dinero?**
  Respuesta: Porque convertir la satisfacción u otros beneficios cualitativos en dinero exige supuestos discutibles; si el caso solo da números positivos con ellos, no es sólido. Esos beneficios se presentan aparte, con su propio indicador.
- **Nombra cuatro costos que no aparecen en la cotización del proveedor.**
  Respuesta: Consumo por uso, integración con los sistemas, personas (equipo, base de conocimiento, formación), revisión humana y operación (monitoreo, evaluación, soporte). Cualquiera de esos.
- **¿Qué hace una pasarela de IA y por qué ayuda al caso de negocio?**
  Respuesta: Es el servicio por el que pasan todas las llamadas a los modelos; registra quién llamó, para qué caso, cuántos tokens usó y cuánto costó. Así el consumo por uso de cada caso se mide en lugar de estimarse.
- **¿Qué es el periodo de recuperación?**
  Respuesta: El tiempo que tarda el flujo acumulado (que empieza en negativo con la inversión) en llegar a cero, es decir, en recuperar lo invertido.
- **Un caso libera 280 horas al mes. ¿Por qué eso no garantiza un beneficio en dinero?**
  Respuesta: Porque las horas solo valen dinero si se usan en algo concreto, como absorber crecimiento sin contratar o dejar de pagar horas extra. Si se diluyen, el beneficio no aparece en ningún presupuesto.
- **¿Para qué sirve el análisis de sensibilidad en un caso de IA?**
  Respuesta: Para saber qué supuesto mueve más el resultado; esas variables críticas son las que el piloto debe medir primero y se vuelven sus criterios de salida.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el valor actual neto (VAN) y por qué un ingreso dentro de dos años vale menos que uno de hoy?
   Pista: busca «valor del dinero en el tiempo» y «tasa de descuento».
2. ¿Qué es la tasa interna de retorno (TIR) y en qué se diferencia del ROI simple?
3. ¿Qué es la caché de instrucciones (*prompt caching*) que ofrecen algunos proveedores y cuánto puede bajar el costo de los tokens de entrada que se repiten?
   Pista: búscala en la documentación de precios de un proveedor.
4. ¿Qué descuento dan los proveedores por el procesamiento por lotes (*batch*) y para qué tareas sirve, si la respuesta no se necesita al instante?
5. ¿Qué es la paradoja de Jevons y por qué podría hacer que un servicio más barato termine costando más en total?
   Pista: viene de la economía del carbón en el siglo XIX.

## Para saber más

### Para saber más

- [FinOps para IA, de la FinOps Foundation](https://www.finops.org/wg/finops-for-ai-overview/) · cómo se gestiona el costo de la IA en la nube, en inglés
- [Precios de la API de Anthropic](https://docs.anthropic.com/en/docs/about-claude/pricing) · ejemplo de precios por token, en inglés
- [Aplicaciones con IA: cómo se construye cada nivel](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · curso del sitio
