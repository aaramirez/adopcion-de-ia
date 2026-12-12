---
titulo: "Medir: KPI por nivel y el tablero de la adopción"
curso: "IA en la empresa"
posicion: "Capítulo 12 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/12-medir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Medir: KPI por nivel y el tablero de la adopción

*Un caso de IA sin medición es una opinión con presupuesto. Este capítulo ordena qué se mide (adopción, calidad, eficiencia y negocio), por qué la línea base va antes del cambio, qué indicadores pide cada nivel de la escalera, cuánto cuesta cada tarea y cómo se arma un tablero que el comité lea en cinco minutos y que diga cuándo parar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/12-medir.html.

Es la reunión del comité de IA al cierre del mes 6. La empresa ficticia tiene los borradores de respuesta a reclamos funcionando para los 90 agentes, la búsqueda en manuales en el celular de los 120 técnicos y un piloto de recordatorios de cobranza que termina esta semana. Cada dueño de caso trae su presentación, y las tres dicen lo mismo con otras palabras: «va muy bien». La directora de operaciones hace la pregunta que corta la reunión: «¿Comparado con qué?».

> **Imagínalo así.** El tablero de un auto no muestra cuarenta indicadores: muestra la velocidad, el combustible, la temperatura del motor y unas luces que se encienden solo cuando algo anda mal. Quien maneja no lee manuales en la autopista; mira el tablero, y si la luz roja se enciende, se detiene. Un buen tablero de IA hace lo mismo: pocos números, cada uno comparado con lo normal, y una luz que dice cuándo parar.

Este capítulo responde la pregunta de la directora. Usa dos términos del capítulo 1: un **KPI** (*Key Performance Indicator*, indicador clave de desempeño), el número que dice si un caso cumple su propósito, y la **línea base** (*baseline*), el valor de ese número antes del cambio.

## Cuatro familias de métricas: adopción, calidad, eficiencia y negocio

Las métricas de un caso de IA no son una lista suelta: forman una cadena. Si nadie usa la herramienta, no importa qué tan buena sea. Si la usan pero se equivoca, el tiempo ahorrado se pierde corrigiendo. Si ahorra tiempo pero ese tiempo no va a ningún lado, el negocio no cambia. Por eso se miden cuatro familias, en este orden:

1. **Adopción**: ¿la usan? Usuarios activos por semana, porcentaje de las tareas en que se usa (en los borradores, qué parte de los reclamos tiene borrador) y uso repetido. Es el tema del capítulo 10.
2. **Calidad**: ¿responde bien? Porcentaje de respuestas correctas según una evaluación, borradores aceptados con cambios menores, respuestas con su fuente citada y la satisfacción de quien la usa.
3. **Eficiencia**: ¿ahorra tiempo o costo? Minutos por tarea, horas liberadas al mes, costo por tarea resuelta.
4. **Negocio**: ¿cambió el resultado que importa? Tiempo de espera del cliente, reclamos atrasados, pagos a tiempo, satisfacción del cliente, ingresos.

*Diagrama: **La cadena de las cuatro familias.** Se lee de izquierda a derecha: adopción, calidad, eficiencia y negocio, cada una con su pregunta y con las métricas del caso de los borradores de reclamos. Las primeras se mueven en días y avisan temprano; las últimas tardan meses y son las que le importan al comité. Debajo de toda la cadena corre la franja de resguardo: métricas que no deben empeorar mientras las otras mejoran, como los incidentes de datos y las quejas.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/12-medir.html#12-diagrama-1))

Las dos primeras familias son **indicadores adelantados** (*leading indicators*): cambian rápido y anuncian lo que vendrá. Las dos últimas son **indicadores rezagados** (*lagging indicators*): confirman el resultado, pero tarde. Un tablero que solo mira el negocio se entera de un problema tres meses después; uno que solo mira la adopción celebra el uso sin saber si sirve. Hacen falta las cuatro.

Hay una quinta clase de métricas que no es una familia sino una barrera: las **métricas de resguardo** (*guardrail metrics*). No se busca que mejoren; se vigila que no empeoren. En los borradores, el resguardo es «cero borradores con datos de otra cuenta»; en los recordatorios de cobranza, las quejas de clientes por el tono. Vuelven al final del capítulo, cuando se habla de parar.

## La línea base: medir antes de cambiar

> **Imagínalo así.** Quien empieza una dieta y no se pesó el primer día no sabe cuánto bajó. Puede sentirse más liviano, puede que la ropa le quede mejor, pero si alguien le pregunta cuántos kilos, solo tiene una impresión. Y si empezó la dieta justo después de las fiestas de fin de año, parte de lo que baja lo habría bajado igual.

La línea base se mide antes de cambiar el proceso, con el mismo sistema y la misma definición que se usará después. En la empresa ficticia se midió durante los meses 1 y 2, mientras se construía la base: el sistema de tickets dio 11 minutos por respuesta a un reclamo escrito y una espera de hasta 3 días para el cliente; el sistema de llamadas internas contó cuántas veces llamaban los técnicos al soporte para preguntar por un equipo. Sin esos números, todo lo que viene después en este capítulo sería una impresión.

Medir antes no alcanza por sí solo. Dos cosas pueden engañar aunque haya línea base:

- **La estacionalidad** (*seasonality*). Muchos procesos tienen meses altos y bajos: en la empresa ficticia, los reclamos suben después de la facturación anual y en temporada de lluvias. Si la línea base se toma en el mes más alto y el piloto corre en uno bajo, parte de la mejora es el calendario.
- **Otros cambios al mismo tiempo.** Si en el mismo mes atención estrenó una plantilla nueva en el sistema de tickets, la mejora se reparte entre la plantilla y la IA, y no hay forma de separarlas mirando solo al grupo del piloto.

La herramienta para las dos es un **grupo de control** (*control group*): personas parecidas a las del piloto que siguen trabajando como antes durante el mismo tiempo. Si el calendario o la plantilla nueva bajan los minutos, los bajan en los dos grupos; la diferencia entre ellos es lo que hizo la IA. Por eso el piloto de recordatorios de cobranza de la empresa ficticia mandó mensajes a 2.000 clientes atrasados y dejó a otros 2.000 parecidos con el recordatorio de siempre. Cuando se reparte al azar quién queda en cada grupo, se le llama **prueba A/B** (*A/B test*).

> **Laboratorio interactivo: Línea base o no**
>
> La misma serie de minutos por reclamo, seis meses antes y seis meses después del borrador de IA. Cambia la estacionalidad, activa otra mejora que llegó el mismo mes y elige cómo se mide el «antes»: lo que recuerda el equipo, el mes anterior, el promedio de seis meses o la línea base con grupo de control. Compara el efecto que se reporta con el efecto real de la IA.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/12-medir.html#12-lab-2

> **En la práctica.** **El piloto que mejoró solo.** Al planear el piloto de borradores, la jefa del equipo de reclamos quería comparar el mes del piloto con el mes anterior, el más pesado del año por la facturación anual. El analista de datos del centro de excelencia hizo la cuenta con los datos del año anterior: sin hacer nada, ese mes y el siguiente bajaban casi un minuto por reclamo. Se acordó tomar como línea base el promedio de los meses 1 y 2 y usar como grupo de control a los otros veinte agentes del equipo. El piloto ahorró 3,6 minutos por reclamo comparado con el grupo de control; comparado con el mes pesado, habría «ahorrado» 4,5.

## KPI por nivel: precisión y satisfacción, resolución sin escalar, éxito de la automatización, éxito del agente

Cada nivel de la escalera del capítulo 2 hace algo distinto, así que se mide con indicadores distintos. Las metas de la tabla son rangos de referencia que se usan en la industria como punto de partida; cada dueño de caso fija las suyas con el comité, según el costo de un error.

*Diagrama: **Los KPI de cada nivel.** Una escalera de cinco peldaños, de abajo arriba. En cada peldaño, la pregunta que responde el indicador principal y sus metas de referencia. Fíjate en cómo cambia la pregunta: en el nivel 1, «¿responde bien?»; en el 2, «¿resuelve sin una persona?»; en el 3, «¿la acción salió bien?»; en el 4, «¿cumplió el objetivo dentro del presupuesto?»; y en el 5, «¿es mejor que el modelo general?».* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/12-medir.html#12-diagrama-3))

| Nivel | Qué se mide | Metas de referencia |
|---|---|---|
| 1 · Generar con contexto | Precisión evaluada, cobertura, latencia, satisfacción | Precisión ≥ 80 %, cobertura ≥ 85 %, latencia p95 ≤ 2,5 s, pulgar arriba ≥ 75 % |
| 2 · Interacciones personalizadas | Resolución sin escalar, uso repetido, satisfacción del cliente | Sin escalar ≥ 40 %, uso repetido ≥ 50 % |
| 3 · Automatizaciones | Éxito de la acción, errores, tiempo de aprobación, horas | Éxito ≥ 95 %, error ≤ 1 %, aprobación p95 ≤ 30 min |
| 4 · Agentes con objetivos | Tareas completas dentro del presupuesto, reversiones, pasos | Éxito ≥ 70 % dentro del presupuesto |
| 5 · Modelos ajustados | Mejora sobre el modelo base, costo y latencia | Mejor que el modelo base en el conjunto de oro, a menor costo |

Algunos términos de la tabla:

- **Precisión evaluada**: el porcentaje de respuestas correctas cuando una persona experta (o un proceso automático revisado por personas) califica una muestra. Se mide cada semana contra el **conjunto de oro** (*golden set*) del capítulo 8, las preguntas reales del caso con su respuesta acordada, y sobre una muestra de respuestas reales del mes.
- **Cobertura** (*coverage*): de todas las preguntas que llegan, cuántas tienen respuesta en la base de conocimiento. Una cobertura baja no es culpa del modelo: faltan documentos.
- **Resolución sin escalar** (*containment rate*, tasa de contención): en un asistente que conversa con clientes, el porcentaje de conversaciones que terminan resueltas sin pasar a una persona. Se mide junto con la satisfacción, porque contener a un cliente que se va enojado no es un éxito.
- **Éxito de la automatización**: de las acciones que la IA ejecutó en un sistema (reprogramar, reembolsar, cambiar un dato), cuántas quedaron bien sin que nadie tuviera que corregirlas.
- **Tasa de reversión** (*rollback rate*): cuántas acciones de un agente hubo que deshacer. En el nivel 4 importa tanto como el éxito.

### Promedios que esconden: la latencia

La **latencia** (*latency*) es cuánto tarda la respuesta desde que se pide. Con ella aparece una trampa que vale para casi cualquier métrica de tiempo: el promedio esconde los casos malos. Si 19 respuestas tardan un segundo y una tarda veinte, el promedio parece aceptable y una de cada veinte personas se queda mirando la pantalla. Por eso se mide el **percentil 95** (*95th percentile*, p95): el valor por debajo del cual queda el 95 % de las respuestas. Una meta de «p95 ≤ 2,5 s» dice que solo una de cada veinte puede pasar de dos segundos y medio.

### Práctica (en la terminal): Promedio contra percentil 95

Vas a calcular el promedio y el percentil 95 de veinte tiempos de respuesta inventados, en segundos, como los que registra la pasarela de IA. Abre la terminal (PowerShell en Windows; Terminal en macOS y Linux) y ejecuta una línea a la vez. En macOS y Linux necesitas `python3`.

```
# Windows (PowerShell)
$t = 1.1,1.3,0.9,1.2,1.4,1.0,1.6,1.2,1.1,1.3,0.8,1.5,1.2,1.0,1.4,1.3,6.8,1.1,7.5,1.2
($t | Measure-Object -Average).Average
($t | Sort-Object)[[math]::Ceiling(0.95 * $t.Count) - 1]
($t | Where-Object { $_ -gt 2.5 }).Count

# macOS y Linux
python3 -c "t=[1.1,1.3,0.9,1.2,1.4,1.0,1.6,1.2,1.1,1.3,0.8,1.5,1.2,1.0,1.4,1.3,6.8,1.1,7.5,1.2]; print(round(sum(t)/len(t),2))"
python3 -c "import math; t=sorted([1.1,1.3,0.9,1.2,1.4,1.0,1.6,1.2,1.1,1.3,0.8,1.5,1.2,1.0,1.4,1.3,6.8,1.1,7.5,1.2]); print(t[math.ceil(0.95*len(t))-1])"
python3 -c "t=[1.1,1.3,0.9,1.2,1.4,1.0,1.6,1.2,1.1,1.3,0.8,1.5,1.2,1.0,1.4,1.3,6.8,1.1,7.5,1.2]; print(sum(x>2.5 for x in t))"
```

1. La primera línea de Windows guarda los veinte tiempos; las siguientes calculan el promedio, el percentil 95 y cuántas respuestas pasan de 2,5 segundos. En macOS y Linux, cada línea hace uno de esos cálculos con los datos incluidos.
2. Compara el promedio y el percentil 95 con la meta del nivel 1: p95 ≤ 2,5 s.
3. Cambia el 6.8 y el 7.5 por 1.8 y 2.0 en todas las líneas y vuelve a correrlas.

**Qué observar:** el promedio da 1,8 segundos, dentro de la meta, pero el percentil 95 da 6,8: dos de cada veinte personas esperaron más de seis segundos. Si el tablero mostrara solo el promedio, el caso parecería sano. Al cambiar los dos valores lentos, el percentil 95 cae por debajo de la meta. Hay varias formas de calcular un percentil; con muestras grandes dan casi lo mismo.

## El costo: por consulta, por tarea y por mes

El costo se mira en tres escalas, y cada una responde una pregunta distinta:

- **Por consulta**: cuánto cobra el proveedor por cada llamada al modelo, según los **tokens** (*tokens*, los fragmentos de texto con que el modelo lee y escribe) de entrada y de salida. En los borradores, unos 3.000 de entrada y 400 de salida: 0,04 en el caso de negocio, 0,05 en el mes 6, porque los reclamos reales resultaron más largos. Sirve para elegir el modelo.
- **Por tarea resuelta**: el consumo más la parte de los costos fijos y el tiempo de revisión humana, dividido entre las tareas que de verdad se resolvieron. Es el que se compara con el costo de hoy (1,47 por reclamo en el capítulo 6). Sirve para saber si el caso sigue valiendo la pena.
- **Por mes**: la suma de todo, por caso y por área, contra el presupuesto. Sirve para que no haya sorpresas en la factura.

La fuente de los tres es la **pasarela de IA** (*AI gateway*) del capítulo 8: cada pedido pasa por ella con la etiqueta de su caso, y ella anota los tokens y el costo en su registro. Con eso se ponen **alertas de presupuesto** (*budget alerts*): un aviso cuando un caso llega al 80 % de su tope del mes, y un corte automático o una revisión cuando lo pasa. Un error de programación que repite llamadas en bucle puede gastar el presupuesto de un mes en una noche; la alerta lo detecta en minutos.

Un detalle que el tablero debe mostrar: el costo por tarea **sube** cuando la adopción baja, porque los costos fijos se reparten entre menos tareas. Un caso con adopción del 30 % puede costar por tarea más que el proceso manual aunque el consumo del modelo sea mínimo.

## El tablero ejecutivo: pocas métricas, tendencia y semáforo

> **Imagínalo así.** Un parte médico de un paciente estable cabe en una línea: «signos vitales normales, sigue el tratamiento». El médico no le lee a la familia todos los análisis; los tiene, y los saca solo si algo se sale de rango. Un tablero ejecutivo es el parte médico del portafolio.

Un **tablero** (*dashboard*) para el comité sigue cuatro reglas:

1. **Pocas métricas.** Una o dos por familia y por caso, no veinte. Las demás existen en un tablero de detalle que usa el dueño del caso.
2. **Siempre comparadas.** Cada número va junto a su línea base y su meta. «78 %» no dice nada; «78 %, meta 75 %, línea base sin datos» sí.
3. **Con tendencia.** Una línea pequeña de los últimos meses (*sparkline*, gráfico de tendencia mínimo) dice si el número viene subiendo o cayendo, que importa más que el valor de hoy.
4. **Con semáforo.** Verde si cumple la meta, amarillo si está fuera de la meta pero dentro de un margen acordado, rojo si cruza el umbral de alarma. Los umbrales se acuerdan antes, al aprobar el caso, no en la reunión.

### De dónde salen los números

Un tablero confiable no se llena a mano con capturas de pantalla. Los números salen de los sistemas, todos los días, por el mismo camino:

*Diagrama: **De dónde salen los números del tablero.** A la izquierda, las fuentes en la franja de sistemas del negocio: el sistema de tickets (minutos, espera, reclamos con borrador), la pasarela de IA (pedidos, tokens, costo, latencia, versión), la identidad y la consola de la herramienta (quién tiene acceso y quién la usa), las encuestas y el pulgar de cada respuesta, y el banco de evaluación con el conjunto de oro. Las flechas llevan los datos cada noche al almacén de datos, donde se juntan por caso, área y mes. A la derecha, el tablero del comité y las alertas que avisan al dueño del caso cuando un número cruza su umbral.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/12-medir.html#12-diagrama-2))

- Cada fuente entrega sus datos por API o por una exportación programada, con un identificador del caso.
- Un proceso nocturno de **extracción, transformación y carga** (*extract, transform, load*, ETL) los lleva a un **almacén de datos** (*data warehouse*), una base de datos pensada para consultas y reportes, donde se unen por caso, área y mes.
- Una herramienta de **inteligencia de negocios** (*business intelligence*, BI) dibuja el tablero sobre el almacén. Hay muchas en el mercado, comerciales y de código abierto; la empresa suele tener ya una.
- Las alertas se disparan desde el almacén o desde la pasarela y llegan por correo o chat al dueño del caso.

Cómo se construyen esas tuberías de datos está en [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html).

### El tablero de la empresa ficticia

Esto es lo que vio el comité al cierre del mes 6, en una sola pantalla:

*Diagrama: **El tablero del comité al cierre del mes 6.** Una fila por bloque: adopción de toda la empresa, los borradores de reclamos, la búsqueda en manuales, el piloto de recordatorios de cobranza y el costo total. Cada tarjeta tiene el valor del mes, su meta y un punto de semáforo con su palabra (verde, amarillo o rojo), para que se lea también sin color. De un vistazo: casi todo en verde, tres amarillos que piden trabajo y un rojo en una métrica de resguardo.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/12-medir.html#12-diagrama-4))

| Bloque | Métrica | Mes 6 | Meta | Semáforo |
|---|---|---|---|---|
| Adopción | Uso semanal de la herramienta aprobada | 51 % | 50 % | verde |
| Adopción | Uso repetido (de los activos) | 68 % | ≥ 60 % | verde |
| Borradores (N1) | Reclamos con borrador | 71 % | ≥ 60 % | verde |
| Borradores (N1) | Aceptados con cambios menores | 86 % | ≥ 80 % | verde |
| Borradores (N1) | Minutos por reclamo (línea base 11) | 7,6 | ahorro ≥ 3 | verde |
| Borradores (N1) | Pulgar arriba de los agentes | 78 % | ≥ 75 % | verde |
| Borradores (N1) | Consumo por borrador | 0,05 | ≤ 0,06 | verde |
| Borradores (N1) | Espera de reclamos escritos (línea base 3 días) | 1,8 días | 1 día | amarillo |
| Manuales (N1) | Cobertura | 79 % | ≥ 85 % | amarillo |
| Manuales (N1) | Llamadas al soporte interno | −28 % | — | informativo |
| Recordatorios (N2, piloto) | Pago a 30 días frente al grupo de control | +2 puntos | +5 | amarillo |
| Recordatorios (N2, piloto) | Quejas por el tono (resguardo) | 0,6 % | parar si > 0,5 % | rojo |
| Costo | Costo total de IA del mes | 3.900 | presupuesto 4.500 | verde |

Las decisiones salieron solas. La espera de los reclamos escritos bajó de 3 días a 1,8, pero no llegó a 1: las horas liberadas todavía no se reasignaron por completo a los reclamos atrasados, y la jefa del equipo de reclamos quedó a cargo de hacerlo. La cobertura de la búsqueda en manuales está baja porque faltan los manuales de dos equipos nuevos: es una tarea de los dueños de documentos, no del modelo. Y el rojo de los recordatorios se trata en la última sección.

> **Laboratorio interactivo: Tablero de KPI**
>
> Elige un caso de la empresa ficticia (hay uno de cada nivel, del 1 al 4). El laboratorio carga los valores de su último mes. Mueve cada valor y mira cómo cambia su semáforo, el estado general del caso y la recomendación para el comité: seguir y ampliar, seguir y vigilar, ajustar antes de ampliar o parar.
>
> Amarillo se muestra con un anillo azul y la palabra; el semáforo se lee también sin color.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/12-medir.html#12-lab-1

### Práctica (en el navegador): Un semáforo en una hoja de cálculo

Vas a armar un tablero mínimo con formato condicional, en cualquier hoja de cálculo en línea (por ejemplo, Hojas de cálculo de Google con tu cuenta personal, o Excel en la web).

1. Copia este bloque y pégalo en la celda A1. Si queda en una sola columna, usa «Dividir texto en columnas» con la coma como separador.

```
Métrica,Valor,Meta,Alarma
Reclamos con borrador (%),71,60,50
Aceptados con cambios menores (%),86,80,70
Pulgar arriba (%),78,75,60
Cobertura de manuales (%),79,85,70
Uso semanal (%),51,50,35
```

2. En E1 escribe «Semáforo». En E2, la fórmula en una hoja en español: `=SI(B2>=C2;"verde";SI(B2>=D2;"amarillo";"rojo"))`. En inglés: `=IF(B2>=C2,"verde",IF(B2>=D2,"amarillo","rojo"))`. Cópiala hasta E6.
3. Selecciona E2:E6 y abre el formato condicional. Agrega tres reglas de «el texto contiene»: «verde» con relleno verde, «amarillo» con relleno amarillo y «rojo» con relleno rojo.
4. Cambia el valor de la cobertura a 69 y después a 86, y mira cómo cambia la celda.

**Qué observar:** el semáforo no lo decide nadie en la reunión: lo deciden la meta y la alarma escritas en la fila, acordadas antes. La palabra junto al color hace que el tablero se lea también en blanco y negro o por alguien que no distingue los colores. Esta regla sirve para métricas en que más es mejor; para los minutos o el costo, donde menos es mejor, hay que invertir las comparaciones. El separador de argumentos (coma o punto y coma) depende del idioma de la hoja.

## Cuándo una métrica dice que hay que parar

Un tablero que nunca dice «pare» es decoración. Al aprobar cada caso, el comité acuerda dos tipos de umbral además de las metas:

- **Umbrales de parada** en las métricas de resguardo: un solo incidente de datos de clientes expuestos a quien no corresponde, quejas por encima de un porcentaje, una acción automática fuera del alcance permitido. Cruzarlos detiene el caso o lo baja un peldaño de autonomía (capítulo 9) **sin discusión**, y la discusión viene después.
- **Umbrales de revisión** en las métricas de calidad y negocio: si la precisión cae dos semanas seguidas o el costo por tarea pasa al del proceso manual, el dueño del caso trae un plan al comité siguiente.

También hay señales que no son un número sino una tendencia: la precisión que baja un poco cada semana porque el proveedor cambió el modelo o porque la base de conocimiento envejece. A esa degradación lenta se le llama **deriva** (*drift*), y por eso la evaluación con el conjunto de oro se repite cada semana, no solo al lanzar el caso.

> **En la práctica.** **El rojo de los recordatorios.** En el piloto de recordatorios de cobranza, la tasa de pago a 30 días subió 2 puntos frente al grupo de control, menos que la meta de 5, y las quejas por el tono llegaron a 0,6 %, por encima del umbral de parada de 0,5 %. Como era un resguardo, la gerente de cobranzas detuvo los envíos esa misma semana, sin esperar al comité. Al revisar las quejas, el patrón era claro: los mensajes personalizados mencionaban el monto y los días de atraso en la primera línea, y a varios clientes les sonó a amenaza. El comité decidió ajustar, no cerrar: reescribir las plantillas y el tono, con revisión de legal y de atención, y volver a probar en el mes 8 con el mismo grupo de control.

> **Un caso real.** **Medir la eficiencia y descubrir tarde la calidad.** A comienzos de 2024, una empresa sueca de pagos, Klarna, anunció públicamente que su asistente de IA atendía dos tercios de los chats de servicio al cliente en su primer mes, con un trabajo equivalente al de unos 700 agentes y conversaciones mucho más cortas. Un año después, según declaraciones de la propia empresa recogidas por la prensa, empezó a contratar de nuevo personas para la atención y reconoció que el foco en el costo había bajado la calidad: quería que cualquier cliente pudiera hablar con una persona. Las cifras de eficiencia eran reales; lo que enseña el caso es que un tablero con eficiencia y sin calidad ni satisfacción muestra un éxito que el cliente no está viviendo.

## La idea clave

Sin línea base no hay mejora que mostrar, solo una impresión. Se mide antes de cambiar, con un grupo de control cuando el calendario u otros cambios pueden engañar; se miden las cuatro familias en cadena (adopción, calidad, eficiencia y negocio) con los KPI que pide cada nivel; el costo se lleva por consulta, por tarea y por mes desde la pasarela; y el tablero del comité tiene pocas métricas, tendencia, semáforo y umbrales de parada acordados antes de empezar.

## Pruébate

### Pruébate

- **¿Por qué las cuatro familias de métricas se miden en cadena y no por separado?**
  Respuesta: Porque cada una depende de la anterior: si nadie la usa, la calidad no importa; si se equivoca, el tiempo se pierde corrigiendo; si ahorra tiempo que no se usa, el negocio no cambia. Las primeras avisan temprano y las últimas confirman tarde.
- **El mes del piloto se compara con el mes anterior, que fue el más pesado del año. ¿Qué problema tiene la comparación y cómo se corrige?**
  Respuesta: La estacionalidad: parte de la mejora la habría traído el calendario. Se corrige con una línea base de varios meses y, mejor, con un grupo de control que vive el mismo calendario sin la IA.
- **¿Qué diferencia hay entre una meta y un umbral de parada en una métrica de resguardo?**
  Respuesta: La meta es el valor que se busca alcanzar; el umbral de parada es el límite que, si se cruza, detiene el caso o lo baja un peldaño de autonomía sin esperar a la discusión.
- **¿Por qué se mide el percentil 95 de la latencia y no solo el promedio?**
  Respuesta: Porque el promedio esconde los casos lentos: puede estar dentro de la meta mientras una de cada veinte personas espera muchos segundos. El percentil 95 dice cuánto esperan casi todas.
- **¿Por qué el costo por tarea sube cuando baja la adopción?**
  Respuesta: Porque los costos fijos (plataforma, equipo, integración) se reparten entre menos tareas resueltas, aunque el consumo del modelo por consulta no cambie.
- **¿Qué KPI principal corresponde a un caso de nivel 3 y cuál a uno de nivel 4?**
  Respuesta: Nivel 3: el éxito de la automatización (acciones que quedaron bien sin corrección, con meta de referencia ≥ 95 %), con errores y tiempo de aprobación. Nivel 4: las tareas completas con éxito dentro del presupuesto (≥ 70 %), junto con la tasa de reversión.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ley de Goodhart y qué tiene que ver con premiar a un equipo por una sola métrica?
   Pista: busca «Goodhart's law» y «métricas de vanidad».
2. ¿Qué es el método de diferencias en diferencias y en qué se parece a comparar un piloto con un grupo de control?
   Pista: busca «difference in differences».
3. ¿Cómo se calcula si la diferencia entre dos grupos de una prueba A/B es estadísticamente significativa?
   Pista: busca «significancia estadística prueba A/B» y «valor p».
4. ¿Qué son el CSAT y el NPS, cómo se calcula cada uno y por qué no miden lo mismo?
5. ¿Qué es un objetivo de nivel de servicio (SLO) y qué es un presupuesto de errores en la ingeniería de confiabilidad?
   Pista: busca «SLO error budget».

## Para saber más

### Para saber más

- [Monitoreo de sistemas distribuidos, libro de SRE de Google](https://sre.google/sre-book/monitoring-distributed-systems/) · las cuatro señales doradas y los percentiles, en inglés
- [Marco de gestión de riesgos de IA del NIST](https://www.nist.gov/itl/ai-risk-management-framework) · la función «medir», en inglés
- [Ingeniería de datos](https://aaramirez.github.io/ingenieria-de-datos/temario.html) · curso del sitio: tuberías y almacenes de datos
