---
titulo: "Diagnóstico de preparación: datos, personas, procesos y tecnología"
curso: "IA en la empresa"
posicion: "Capítulo 03 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Diagnóstico de preparación: datos, personas, procesos y tecnología

*Antes de elegir casos o comprar herramientas, la empresa necesita saber dónde está parada. Este capítulo recorre las seis dimensiones del diagnóstico de preparación, enseña a leer el resultado y a separar las brechas que bloquean de las que se cierran andando.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html.

La empresa ficticia tomó su primera decisión en el capítulo 1: antes de comprar más licencias, saber dónde está. Ahora hay que hacerlo. Un **diagnóstico de preparación** (*readiness assessment*) es una revisión ordenada de lo que la empresa tiene y le falta para que un caso de IA llegue a producción: no de lo que quiere hacer, sino de lo que puede sostener.

> **Imagínalo así.** Antes de una cirugía programada, el médico pide exámenes: sangre, corazón, alergias. No es burocracia: una persona con la presión descontrolada no entra al quirófano, aunque la operación sea sencilla. Algunos resultados se corrigen en una semana con un medicamento; otros obligan a posponer la operación. El diagnóstico de preparación son esos exámenes, y su resultado no dice «sí o no»: dice qué hay que corregir antes y qué se puede corregir en el camino.

El diagnóstico mira **seis dimensiones**: alineación con el negocio, datos, personas, procesos, tecnología y cumplimiento. Cada una se evalúa con preguntas concretas, que se pueden contestar con evidencia y no con opiniones. Las seis vienen de la escalera del capítulo 2: lo que exige cada nivel cae en alguna de ellas.

*Diagrama: **Las seis dimensiones del diagnóstico.** Cada vértice del hexágono es una dimensión, con la pregunta que la resume. Los anillos concéntricos son los puntajes de 0 a 100. El polígono relleno es un ejemplo de resultado y el anillo punteado, el mínimo que pide el nivel 1 de la escalera. Fíjate en la forma: un polígono con una punta muy corta tiene un problema aunque las demás puntas sean largas.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html#03-diagrama-1))

## Alineación con el negocio: problema claro, métrica de éxito y patrocinador ejecutivo

La primera dimensión no tiene nada de técnico y es la que más proyectos detiene. Pregunta tres cosas:

- **¿Hay un problema claro?** «Usar IA en atención» no es un problema. «Los reclamos por cobro tardan cuatro días en responderse y los clientes se van» sí lo es.
- **¿Hay una métrica que ya se mide?** El tiempo de respuesta, el porcentaje de reclamos repetidos, las horas de cierre contable. Si la métrica no se mide hoy, el primer trabajo es medirla: es la **línea base** (*baseline*).
- **¿Hay un patrocinador?** El **patrocinador ejecutivo** (*executive sponsor*) es una persona de la dirección con autoridad sobre el presupuesto y sobre el proceso que va a cambiar. No basta el entusiasmo del área de sistemas: si el proceso es de atención, el patrocinador tiene que mandar en atención.

Una cuarta pregunta suele olvidarse: **¿el problema está en la estrategia del año?** Un caso que nadie conecta con los objetivos de la empresa pierde su presupuesto en la primera revisión.

## Datos: documentos ordenados, dueños, permisos, frescura y datos sensibles

En el capítulo 2 quedó claro que el nivel 1 depende más de los documentos que del modelo. Esta dimensión mide si esos documentos están en condiciones de entrar a un índice. Hay cinco preguntas:

- **¿Dónde están?** Si los manuales viven en carpetas compartidas, en adjuntos de correo y en la computadora de un supervisor, primero hay que juntarlos en repositorios conocidos.
- **¿Tienen dueño?** Cada documento necesita una persona que responda por su contenido y lo actualice. Un documento sin dueño envejece sin que nadie lo note.
- **¿Tienen permisos?** El índice debe respetar quién puede ver qué. Si en la carpeta de atención está también la planilla de sueldos, el asistente la encontrará.
- **¿Están frescos?** La **frescura** (*freshness*) es cuán al día está un documento. Hacen falta una fecha de vigencia y una regla para retirar versiones viejas, o pasará lo del laboratorio de la reconexión: dos precios y ninguna forma de saber cuál vale.
- **¿Tienen datos sensibles?** Los **datos personales** (*personally identifiable information*, PII) son los que identifican a una persona: nombre, documento de identidad, teléfono, dirección, número de cuenta. Antes de indexar, se detectan y se **enmascaran** (*redact*) o se excluyen.

Detrás de cada pregunta hay tecnología concreta. Los **conectores** leen los repositorios y heredan sus permisos; un **catálogo de datos** (*data catalog*) registra qué fuentes existen, quién es su dueño y qué tan sensibles son; y un **filtro de datos sensibles** revisa cada fragmento antes de que llegue al índice.

*Diagrama: **El camino de un documento hasta el índice, y de una pregunta hasta la respuesta.** Los participantes están arriba y el tiempo corre hacia abajo. ① El dueño publica la versión vigente con su fecha y sus permisos; ② el conector detecta el cambio; ③ el filtro enmascara los datos sensibles; ④ el índice guarda los fragmentos con sus metadatos y retira la versión anterior. Después, ⑤ una persona pregunta con su cuenta de la empresa y ⑥ el índice solo devuelve los fragmentos que esa persona puede ver. A la derecha, las fases: publicar, preparar, indexar y consultar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html#03-diagrama-2))

El laboratorio siguiente muestra qué pasa cuando el índice respeta o no los permisos y cuando el filtro de datos sensibles está apagado.

> **Laboratorio interactivo: Quién ve qué en el índice**
>
> Elige quién pregunta y qué pregunta. Mira qué documentos encuentra el asistente, cuáles quedan fuera por permisos y qué pasa si apagas el filtro por permisos o el enmascaramiento de datos personales.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html#03-lab-3

### Práctica (en la terminal): Buscar datos personales en un texto

Vas a crear un archivo de prueba con datos inventados y buscar en él, con una expresión regular, correos y teléfonos: lo mismo que hace, a mayor escala, un filtro de datos sensibles antes de indexar. Todo ocurre en tu computadora; no se envía nada.

```
# Windows (PowerShell)
Set-Content -Path prueba-pii.txt -Value "Cliente Ana Rojas, correo ana.rojas@ejemplo.com, tel. +58 412 555 0101. Pidió reconexión.", "Nota interna: revisar caja 14 del poste.", "Escribió luis@ejemplo.com desde el 0414-555-0199."
Select-String -Path prueba-pii.txt -Pattern "[\w.]+@[\w.]+" -AllMatches | ForEach-Object { $_.Matches.Value }
Select-String -Path prueba-pii.txt -Pattern "\+?\d[\d -]{8,}\d" -AllMatches | ForEach-Object { $_.Matches.Value }
(Get-Content prueba-pii.txt) -replace "[\w.]+@[\w.]+", "[CORREO]" -replace "\+?\d[\d -]{8,}\d", "[TELÉFONO]"
Remove-Item prueba-pii.txt

# macOS y Linux
printf '%s\n' "Cliente Ana Rojas, correo ana.rojas@ejemplo.com, tel. +58 412 555 0101. Pidió reconexión." "Nota interna: revisar caja 14 del poste." "Escribió luis@ejemplo.com desde el 0414-555-0199." > prueba-pii.txt
grep -oE "[[:alnum:]._]+@[[:alnum:].]+" prueba-pii.txt
grep -oE "\+?[0-9][0-9 -]{8,}[0-9]" prueba-pii.txt
sed -E -e "s/[[:alnum:]._]+@[[:alnum:].]+/[CORREO]/g" -e "s/\+?[0-9][0-9 -]{8,}[0-9]/[TELÉFONO]/g" prueba-pii.txt
rm prueba-pii.txt
```

1. La primera línea crea el archivo `prueba-pii.txt` con tres notas inventadas.
2. La segunda y la tercera muestran los correos y los teléfonos que encuentra cada patrón.
3. La cuarta muestra el texto enmascarado. Compáralo con el original.
4. La última borra el archivo de prueba.

**Qué observar:** los patrones encuentran correos y teléfonos, pero no el nombre «Ana Rojas»: un nombre no tiene forma fija. Por eso los filtros reales combinan patrones con modelos que reconocen nombres y direcciones, y aun así se revisan por muestreo. El «14» de la caja no se confunde con un teléfono porque el patrón pide al menos diez dígitos. Detectar datos sensibles es tecnología imperfecta: la política decide qué hacer con lo que se escapa.

## Personas: el equipo mínimo y las habilidades que faltan

Un caso de IA no lo hace una sola persona. El **equipo mínimo** de un caso tiene cinco roles, que en una empresa mediana pueden ser cinco personas o tres con más de un sombrero:

| Rol | Qué hace | Si falta… |
|---|---|---|
| **Dueño de producto** (*product owner*) | Decide qué se construye, prioriza y responde por la métrica | Nadie decide; el caso se vuelve una lista de deseos |
| **Experto del área** (*domain expert*) | Conoce el proceso real, revisa respuestas y escribe ejemplos | La IA responde bien en la demostración y mal en la operación |
| **Ingeniero de datos** (*data engineer*) | Conecta fuentes, limpia, mantiene el índice fresco | Los documentos envejecen y nadie lo nota |
| **Ingeniero de IA** (*AI engineer*) | Arma recuperación, instrucciones, herramientas y evaluación | Se depende por completo del proveedor |
| **Ingeniero de plataforma** (*platform engineer*) | Identidad, monitoreo, costos, despliegue | Cada caso inventa su propia infraestructura |

La pregunta del diagnóstico no es «¿tenemos expertos en IA?», sino «¿quién ocupa cada rol en el primer caso y cuántas horas tiene?». Una habilidad que casi siempre falta es la **evaluación** (*evaluation*): saber armar un conjunto de preguntas con su respuesta correcta y medir con él cada cambio. Otra es la de quien escribe y mantiene las instrucciones del asistente, que suele ser alguien del área y no de sistemas. El capítulo 7 retoma los roles con el modelo operativo, y el capítulo 10, la formación.

## Procesos: lo que no está documentado no se puede automatizar

> **Imagínalo así.** Si le pides a alguien que cocine «el arroz de la abuela» y la receta nunca se escribió, cada intento sale distinto, y nadie puede decir cuál salió bien porque nadie sabe cómo era. Antes de enseñarle la receta a un ayudante, hay que escribirla: ingredientes, pasos, tiempos y cómo se sabe que está listo.

Para los niveles 1 y 2, alcanza con que las políticas estén escritas. Desde el nivel 3, cuando la IA actúa, hace falta el proceso documentado: pasos, quién decide en cada uno, qué sistema se toca, qué excepciones existen y cuánto tarda cada paso hoy. Un proceso así se suele dibujar con una notación estándar como **BPMN** (*Business Process Model and Notation*, notación para modelar procesos de negocio), aunque un diagrama de cajas y flechas bien hecho también sirve.

El diagnóstico pregunta, para los procesos candidatos: ¿está escrito?, ¿se hace igual en todas las sedes?, ¿se conocen los tiempos de cada paso?, ¿se sabe cuáles son las excepciones más frecuentes? Si cada supervisor lo hace a su manera, la IA va a aprender la manera de uno o va a fallar con todas.

## Tecnología: proveedor de modelos, plataforma común, identidad y monitoreo

La dimensión técnica no pregunta si la empresa tiene «tecnología de punta». Pregunta si existen las piezas que todos los casos van a compartir:

- **Proveedor de modelos.** Con qué proveedor o proveedores se trabaja, bajo qué contrato y con qué condiciones sobre los datos. Puede ser un modelo en la nube por API o uno abierto alojado por la propia empresa.
- **Plataforma común.** Dónde viven el índice, las instrucciones versionadas y los conectores, para que el segundo caso no empiece de cero.
- **Identidad.** Si existe inicio de sesión único (*single sign-on*, SSO) y si los sistemas exponen los permisos de cada persona. Sin eso, el nivel 2 no es posible.
- **APIs de los sistemas.** Si el CRM, el sistema de tickets y el de órdenes tienen una **API** (*Application Programming Interface*, interfaz de programación) documentada. Sin API, el nivel 3 no es posible.
- **Monitoreo.** Si se puede ver, por caso, cuántas consultas hubo, cuánto costaron, cuánto tardaron y cuántas fallaron. Esa capacidad se llama **observabilidad** (*observability*).

Qué se compra y qué se construye de todo esto es el tema del capítulo 8; aquí solo se pregunta qué hay.

## Cumplimiento: qué datos no pueden salir y quién lo decide

La sexta dimensión pregunta si hay reglas claras sobre los datos y alguien con autoridad para aplicarlas:

- **Clasificación de datos.** ¿Existe una clasificación (público, interno, confidencial, restringido) y se sabe en qué categoría cae cada fuente?
- **Qué puede salir.** ¿Qué categorías pueden enviarse a un proveedor externo, bajo qué contrato y a qué país? A la pregunta de en qué país se guardan los datos se le llama **residencia de datos** (*data residency*).
- **Quién decide.** ¿Hay una persona o un comité (legal, seguridad, protección de datos) que apruebe un caso nuevo en días y no en meses?
- **Qué dice la ley.** Casi todos los países de la región tienen una ley de protección de datos personales, y algunos sectores tienen reglas propias.

### Práctica (en el navegador): Qué hace el proveedor con los datos

Vas a comparar lo que dice un proveedor de modelos sobre los datos de sus clientes empresariales. Solo necesitas el navegador; las páginas son públicas.

1. Abre la [página de privacidad empresarial de OpenAI](https://openai.com/enterprise-privacy/) y busca si usa los datos de los clientes empresariales para entrenar sus modelos y por cuánto tiempo los retiene.
2. Abre el [centro de privacidad de Anthropic](https://privacy.anthropic.com/) y busca las mismas dos respuestas para sus productos comerciales.
3. En cada página, busca también si se puede elegir la región donde se guardan los datos.

**Qué observar:** los planes empresariales suelen prometer que los datos no se usan para entrenar y fijan plazos de retención, mientras que las cuentas personales gratuitas pueden tener otras condiciones. Esa diferencia es la razón técnica por la que la IA en la sombra preocupa: el mismo modelo, con otra cuenta, tiene otras reglas sobre los datos. Las condiciones cambian; lo que vale es el contrato firmado.

## Leer el resultado: brechas que bloquean y brechas que se cierran andando

Con las seis dimensiones evaluadas, el resultado tiene forma de hexágono irregular. Leerlo bien es más importante que el puntaje promedio, que engaña: una empresa con cinco dimensiones en 80 y una en 20 tiene un promedio de 70 y no puede empezar.

> **Imagínalo así.** Un barril de madera está hecho de tablas verticales. Si una tabla es más corta que las demás, el agua se sale por ahí: el barril se llena solo hasta la altura de la tabla más corta, por altas que sean las otras. Alargar una tabla que ya es larga no sube el agua ni un centímetro.

*Diagrama: **El barril de la preparación.** Cada tabla es una dimensión y su altura, el puntaje. Las líneas horizontales marcan lo que pide cada nivel de la escalera. El agua llega hasta la tabla más corta (en el ejemplo, datos), y esa altura fija el nivel alcanzable hoy. Las flechas muestran que invertir en la tabla más corta sube el agua; invertir en la más alta, no.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html#03-diagrama-3))

Además del nivel alcanzable, cada brecha se clasifica en una de dos clases:

- **Brechas que bloquean.** Sin cerrarlas, el primer caso no puede empezar o no debe: no hay patrocinador; los documentos del caso no tienen dueño ni versión vigente; no se sabe qué datos pueden salir de la empresa; no existe ninguna forma de identificar a quién usa el asistente.
- **Brechas que se cierran andando.** Se pueden resolver en paralelo con el primer piloto, porque el piloto mismo ayuda a cerrarlas: formación de los usuarios, tablero de costos, catálogo de datos completo, documentación de los procesos del nivel 3, la plataforma común.

*Diagrama: **Brechas que bloquean y brechas que se cierran andando.** Cada fila es una dimensión. En la columna de la izquierda, en rojo, lo que debe estar resuelto antes del primer caso; en la de la derecha, en verde, lo que se puede resolver mientras el piloto avanza. La regla para decidir: si la brecha puede causar un daño (un dato filtrado, una respuesta falsa al cliente, un caso sin dueño), bloquea.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html#03-diagrama-4))

> **Laboratorio interactivo: Autodiagnóstico de preparación**
>
> Responde las 20 preguntas pensando en tu empresa o en tu área (o carga uno de los perfiles de ejemplo). El radar muestra las seis dimensiones, los anillos marcan lo que pide cada nivel y la lectura dice hasta qué nivel puedes llegar hoy y qué brechas bloquean.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html#03-lab-1

## El diagnóstico de la empresa ficticia y sus tres brechas

La directora de operaciones encargó el diagnóstico a un equipo de tres personas (una de atención, una de sistemas y una de legal) que entrevistó a doce personas y revisó las carpetas y los sistemas durante dos semanas. El resultado, en una escala de 0 a 100:

| Dimensión | Puntaje | Lo que encontraron |
|---|---|---|
| Alineación | 70 | Patrocinadora nombrada; problema claro en atención (tiempo de respuesta a reclamos); la métrica se mide en el sistema de tickets |
| Datos | 30 | Manuales y políticas en carpetas compartidas, con copias repetidas, sin dueño ni fecha de vigencia; una carpeta de atención con planillas de clientes |
| Personas | 40 | Un analista de datos y dos personas de integraciones en sistemas; nadie con experiencia en evaluación de IA |
| Procesos | 55 | Atención documentado; el trabajo de los técnicos, no; facturación sí, con excepciones conocidas |
| Tecnología | 60 | SSO para todos los empleados; CRM y tickets con API; el sistema de órdenes, sin API documentada |
| Cumplimiento | 35 | Sin clasificación de datos ni política de uso; datos de clientes pegados en herramientas con cuentas personales |

Las tres brechas:

1. **Datos (bloquea).** Sin documentos con dueño y vigencia, el nivel 1 respondería con versiones viejas. Plan: un dueño por cada familia de documentos de atención, retirar duplicados y marcar la vigencia. Seis semanas.
2. **Cumplimiento (bloquea).** No se sabe qué datos pueden salir. Plan: clasificación de datos simple en cuatro categorías, decisión de legal sobre el proveedor y una política de uso corta (capítulo 9). Cuatro semanas, en paralelo.
3. **Personas (se cierra andando).** Falta quien evalúe. Plan: formar al analista de datos en evaluación y apoyarse en el proveedor para el primer caso, mientras se define el equipo (capítulo 7).

Con datos en 30, la tabla más corta del barril, la empresa no llega hoy ni al nivel 1. Si cierra las dos brechas que bloquean, queda lista para un primer caso de nivel 1 en atención. El nivel 3 con los técnicos tendrá que esperar a que el sistema de órdenes tenga una API y a que el proceso de visitas esté escrito.

> **Laboratorio interactivo: Del radar al plan**
>
> Parte del diagnóstico de la empresa ficticia. Tienes seis bimestres para invertir: en cada uno elige qué dimensión reforzar. Mira cómo cambia el radar, en qué mes se habilita cada nivel de la escalera y cuánto esfuerzo se va en dimensiones que no eran la más débil.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/03-diagnostico.html#03-lab-2

> **En la práctica.** **La decisión del capítulo.** Con el diagnóstico, el comité de dirección de la empresa ficticia aprobó cerrar primero datos y cumplimiento, en paralelo y durante los dos primeros meses, y no comprar ninguna herramienta nueva antes de eso. También pidió repetir el diagnóstico cada seis meses, con las mismas preguntas, para ver si el hexágono crece de forma pareja. Con eso la empresa sabe dónde está; el paso siguiente es decidir qué hacer primero (capítulo 4).

## La idea clave

El nivel al que puedes llegar lo fija tu dimensión más débil, no la más fuerte. Un diagnóstico útil no termina en un puntaje: termina en una lista corta de brechas que bloquean, con dueño y plazo, y en la decisión de no empezar hasta cerrarlas.

## Pruébate

### Pruébate

- **¿Cuáles son las seis dimensiones del diagnóstico de preparación?**
  Respuesta: Alineación con el negocio, datos, personas, procesos, tecnología y cumplimiento.
- **Una empresa tiene 90 en tecnología, 85 en alineación y 20 en datos. ¿Qué nivel puede alcanzar y qué conviene hacer?**
  Respuesta: El que permite su dimensión más débil, datos, que no alcanza ni para el nivel 1. Conviene invertir en datos (dueños, vigencia, permisos) y no en más tecnología.
- **¿Por qué el promedio de las seis dimensiones engaña?**
  Respuesta: Porque una dimensión muy baja bloquea aunque las demás sean altas: el promedio puede ser bueno y la empresa no poder empezar.
- **Da un ejemplo de brecha que bloquea y otro de brecha que se cierra andando.**
  Respuesta: Bloquea: no hay patrocinador, los documentos no tienen dueño ni vigencia, no se sabe qué datos pueden salir. Se cierra andando: la formación de los usuarios, el tablero de costos, la plataforma común.
- **¿Por qué el índice de documentos debe heredar los permisos de los repositorios?**
  Respuesta: Porque si no, el asistente puede mostrarle a cualquier persona un documento que no debería ver, como una planilla de sueldos que quedó en una carpeta compartida.
- **¿Por qué un proceso no documentado no se puede automatizar?**
  Respuesta: Porque no hay una forma acordada de hacerlo ni una medida de cuándo sale bien: la IA aprendería la manera de una persona o fallaría con las excepciones que nadie escribió.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ley de protección de datos personales de tu país y qué dice sobre enviar datos a otro país?
   Pista: busca el nombre de la ley y «transferencia internacional de datos».
2. ¿Qué son SCIM y el aprovisionamiento automático de usuarios, y por qué importan cuando una persona deja la empresa?
3. ¿Qué es el principio de minimización de datos y de qué norma viene?
4. ¿Qué es un modelo de reconocimiento de entidades nombradas (*named entity recognition*, NER) y cómo ayuda a detectar nombres y direcciones en un texto?
5. ¿Qué es el gobierno de datos (*data governance*) y qué roles define, como el de custodio y el de dueño de datos?

## Para saber más

### Para saber más

- [Marco de gestión de riesgos de IA del NIST](https://www.nist.gov/itl/ai-risk-management-framework) · referencia pública, en inglés
- [Privacidad empresarial de OpenAI](https://openai.com/enterprise-privacy/) · condiciones de un proveedor, en inglés
- [IA responsable: riesgos, sesgo y regulación](https://aaramirez.github.io/ia-responsable/temario.html) · curso del sitio
