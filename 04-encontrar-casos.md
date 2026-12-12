---
titulo: "Encontrar casos de uso"
curso: "IA en la empresa"
posicion: "Capítulo 04 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Encontrar casos de uso

*Con el diagnóstico hecho, la empresa necesita una lista de casos que valga la pena ordenar. Este capítulo enseña a encontrarlos desde los dolores del negocio y no desde la tecnología, a recorrer un proceso de punta a punta y a separar las tareas que le sirven a un modelo probabilístico de las que piden una regla o un sistema.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html.

Un **caso de uso** (*use case*) de IA es una tarea concreta de un proceso, hecha por personas concretas, que la IA puede hacer mejor, más rápido o más barato, con una forma de medir si lo logró. «IA para finanzas» no es un caso de uso; «conciliar los pagos que llegan por transferencia sin número de referencia» sí lo es.

La empresa ficticia ya sabe dónde está (capítulo 3): debe cerrar sus brechas de datos y de cumplimiento antes de empezar, y su primer nivel al alcance es el 1. Mientras esas brechas se cierran, puede hacer algo que no cuesta casi nada y ahorra meses: encontrar los casos. Este capítulo explica cómo.

## Empezar por los dolores y los objetivos, no por la tecnología

La forma más común de buscar casos es también la peor: alguien ve una demostración, se entusiasma y pregunta «¿dónde podemos usar esto?». Es un martillo buscando clavos. Sale una lista de ideas brillantes que no resuelven nada que a alguien le duela, y nadie las defiende cuando llega el momento de pagar.

> **Imagínalo así.** Un buen médico no empieza la consulta diciendo «tengo un aparato nuevo de rayos X, veamos qué le encontramos». Pregunta qué le duele, desde cuándo y qué le impide hacer. Recién después decide qué examen pedir, y a veces no pide ninguno porque basta con descanso.

El orden correcto tiene tres pasos:

1. **Objetivos del negocio.** Qué quiere lograr la empresa este año: bajar la tasa de clientes que se van, reducir el tiempo de instalación, cerrar la contabilidad en menos días. Salen de la estrategia, no del área de sistemas.
2. **Dolores.** Qué impide lograrlos, dicho por la gente que hace el trabajo: «los reclamos repetidos nos llenan la cola», «el técnico llega sin saber qué equipo lleva el cliente», «la conciliación de transferencias se hace a mano».
3. **Tareas.** Dentro de cada dolor, qué tareas concretas lo causan. Recién en este punto aparece la pregunta de si la IA ayuda.

*Diagrama: **De los objetivos a las fichas.** Un embudo que se lee de arriba abajo. Arriba, los pocos objetivos del año; debajo, los dolores que los frenan; después, las tareas concretas que causan cada dolor; luego, las tareas que pasan el filtro de este capítulo (los candidatos), y al final, las fichas completas que llegan al capítulo 5 para priorizarse. Los números son de la empresa ficticia. A la derecha, quién participa en cada etapa.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html#04-diagrama-1))

## El taller por área: tareas frecuentes, lentas, repetitivas o con mucho texto

La herramienta práctica es un **taller de descubrimiento** (*discovery workshop*) por área: dos horas, entre seis y diez personas que hacen el trabajo (no solo sus jefes), alguien que conoce la escalera de la IA y una pizarra. El taller no busca soluciones: busca tareas.

La guía para encontrarlas son cuatro señales. Una tarea es buena candidata si cumple al menos dos:

- **Frecuente.** Se hace cientos o miles de veces al mes. Ahorrar dos minutos en algo que pasa 40.000 veces vale más que ahorrar una hora en algo que pasa dos veces al año.
- **Lenta.** Hace esperar a un cliente o a otra área.
- **Repetitiva.** Se hace casi igual cada vez, con variaciones que una persona reconoce de un vistazo.
- **Con mucho texto.** Leer, resumir, clasificar, redactar, buscar en documentos. Es donde los modelos de lenguaje son fuertes.

Un taller bien hecho termina con una lista de veinte a cuarenta tareas por área, cada una con una estimación grosera de cuántas veces se hace al mes y cuánto tarda. Las preguntas que más ayudan son simples: «¿qué haces todos los días que te parece una pérdida de tiempo?», «¿qué te preguntan siempre lo mismo?», «¿dónde buscas información y no la encuentras?», «¿qué copias de un sistema a otro?».

### Práctica (en el navegador): Un taller de diez minutos con una hoja de cálculo

Vas a hacer una versión mínima del taller con tu propio trabajo, en una hoja de cálculo en línea (Google Sheets, Excel en la web o la que prefieras; cualquiera sirve). No pongas datos de clientes ni de la empresa: solo nombres de tareas.

1. Crea una hoja con cinco columnas: tarea, veces al mes, minutos cada vez, ¿mucho texto? (sí o no), ¿regla fija? (sí o no).
2. Anota diez tareas que haces en un mes normal, desde responder un tipo de correo hasta preparar un informe.
3. Agrega una columna «horas al mes» con la fórmula `=B2*C2/60` y cópiala hacia abajo.
4. Ordena la hoja por esa columna, de mayor a menor.

**Qué observar:** las tareas que más horas consumen casi nunca son las más vistosas: suelen ser pequeñas y muy frecuentes. Fíjate en cuáles de las primeras tienen mucho texto y no tienen una regla fija: son tus candidatas a IA. Las que tienen regla fija apuntan a otra cosa, como se ve en la sección «Probable frente a exacto».

## Recorrer un proceso de punta a punta y marcar dónde ayuda la IA

El taller encuentra tareas sueltas. La segunda técnica encuentra las que importan: tomar un proceso completo y recorrerlo de punta a punta, desde que empieza (el cliente reclama) hasta que termina (el cliente queda conforme y el caso se cierra), anotando cada paso, quién lo hace, qué sistema usa y cuánto tarda. A ese dibujo se le llama **mapa del proceso** (*process map*).

> **Imagínalo así.** Si quieres que un viaje en auto sea más rápido, no sirve de mucho poner llantas nuevas. Hay que mirar el trayecto entero: quizás pierdes una hora en un peaje, otra buscando estacionamiento y diez minutos en una calle que se podía evitar. Solo con el recorrido completo a la vista se ve dónde está la demora.

Recorrer el proceso completo evita dos errores. El primero es acelerar un paso que no era el cuello de botella: si el reclamo espera dos días en una cola antes de que alguien lo lea, redactar la respuesta en un minuto en lugar de cinco no cambia lo que vive el cliente. El segundo es ignorar los pasos que dependen de otro: si la IA clasifica mejor el reclamo pero el sistema de tickets no sabe enrutar esa clasificación, no se gana nada.

En cada paso del mapa se marca una de tres cosas: la IA **asiste** (propone y la persona decide), una **regla o sistema** lo resuelve mejor, o se **deja igual**. Con eso se calcula el tiempo que se libera, que es la suma de cada paso multiplicado por las veces que pasa.

*Diagrama: **El proceso de reclamos de la empresa ficticia.** Cada carril horizontal es un participante: el cliente, el agente de atención, facturación y los sistemas. Los pasos están numerados en orden, con su tiempo actual. Las marcas de color dicen qué hacer en cada uno: la IA asiste (rosa), una regla o un sistema lo resuelve (azul) o queda igual (gris). La espera en la cola del paso 3 es la demora más larga y no la resuelve la IA: la resuelve una mejor clasificación y enrutamiento.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html#04-diagrama-2))

> **Laboratorio interactivo: El proceso de reclamos**
>
> Los ocho pasos del proceso de reclamos de la empresa ficticia, con su tiempo actual. Marca en cada paso si la IA asiste, si lo resuelve una regla o un sistema, o si queda igual, y mira el tiempo que se libera al mes y cuánto espera el cliente. El laboratorio te avisa si pones la IA donde hace falta un cálculo exacto.
>
> Minutos de trabajo por reclamo, paso a paso
>
> Días que espera el cliente
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html#04-lab-2

## Probable frente a exacto: cuándo basta una respuesta plausible y cuándo hace falta un cálculo o un sistema

Esta es la idea técnica más importante del capítulo. Un modelo de lenguaje es **probabilístico** (*probabilistic*): para cada palabra que escribe, calcula la probabilidad de muchas palabras posibles y elige una. Si le haces la misma pregunta dos veces, puede contestar distinto. Un parámetro llamado **temperatura** (*temperature*) controla cuánto se arriesga: con temperatura baja elige casi siempre la palabra más probable; con temperatura alta, se permite opciones menos probables. Un sistema tradicional, en cambio, es **determinista** (*deterministic*): la misma entrada da siempre la misma salida.

> **Imagínalo así.** Un escritor y una calculadora. Si le pides al escritor un texto de bienvenida para un cliente nuevo, cada vez te dará uno distinto, y todos pueden estar bien. Si le pides que sume una factura de treinta líneas, puede equivocarse en una y el resultado se verá igual de convincente. A la calculadora no le pides un texto de bienvenida, y al escritor no le pides la suma.

El laboratorio muestra cómo la misma pregunta produce respuestas distintas según la temperatura, frente a una consulta exacta que siempre da lo mismo.

> **Laboratorio interactivo: El escritor y la calculadora**
>
> Mueve la temperatura y pulsa «Preguntar diez veces» para ver cuántas respuestas distintas da el modelo a la misma pregunta. Compara con la consulta al sistema, que da siempre la misma respuesta.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html#04-lab-3

De ahí sale un filtro simple para cada tarea del taller:

- **Basta una respuesta plausible** cuando hay muchas respuestas correctas posibles y una persona puede revisarla: redactar, resumir, clasificar con revisión, sugerir, traducir, extraer datos de un documento para que alguien los confirme.
- **Hace falta exactitud** cuando hay una sola respuesta correcta y equivocarse cuesta: calcular un monto, aplicar una tarifa, decidir si un cliente cumple una condición del contrato, contar registros. Eso lo hace una regla, una fórmula o un sistema.
- **No hace falta nada** cuando la tarea es rara, el beneficio es mínimo o el problema es otro (una cola mal enrutada, un formulario mal diseñado).

*Diagrama: **¿IA, regla o nada?** Un árbol de decisión que se recorre de arriba abajo, respondiendo sí o no. La primera pregunta descarta lo que no vale la pena; la segunda manda a una regla lo que tiene una respuesta fija; la tercera separa lo que trabaja con lenguaje; la última decide si la IA puede actuar sola con revisión o si debe consultar un sistema para el dato exacto. Las hojas de colores son las cuatro salidas posibles.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html#04-diagrama-3))

El filtro no siempre da una sola respuesta. Muchas tareas buenas son mixtas: la IA entiende lo que pide el cliente (plausible) y un sistema calcula el monto del ajuste (exacto). Eso no es una debilidad del caso, es su diseño, y lleva a la sección siguiente.

> **Laboratorio interactivo: ¿IA, regla o nada?**
>
> Quince tareas de una empresa de servicios. Clasifica cada una en IA, regla o sistema, o nada, y pulsa «Revisar» para ver por qué cada una cae donde cae.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html#04-lab-1

### Práctica (en el navegador): La misma pregunta tres veces

Vas a comprobar que un modelo de lenguaje es probabilístico. Usa cualquier asistente de IA gratuito; [Duck.ai](https://duck.ai/) funciona sin crear una cuenta.

1. Escribe: «Escribe en una frase un mensaje de bienvenida para un cliente nuevo de un servicio de internet». Repite la misma pregunta en dos conversaciones nuevas. Copia las tres respuestas.
2. En una conversación nueva, pega esta lista y pide la suma: «Suma estos montos: 12,40; 7,15; 33,90; 18,05; 4,75; 26,30; 9,99; 15,45; 21,60; 8,85».
3. Haz la misma suma en una calculadora o una hoja de cálculo (el resultado correcto es 158,44).

**Qué observar:** las tres bienvenidas son distintas y todas sirven: ahí la variación no molesta. En la suma, el modelo puede acertar o equivocarse por unos centavos, y la respuesta se ve igual de segura en los dos casos. Algunos asistentes usan por debajo una herramienta de cálculo y aciertan siempre: es justamente el diseño correcto, el modelo entiende y una herramienta calcula. El resultado puede variar según el asistente y el día.

## Base de datos y conversación: la IA consulta los sistemas, no los reemplaza

Una idea que aparece en casi todos los talleres es «que la IA sepa todo de nuestros clientes». La forma equivocada de lograrlo es copiar los datos del CRM a los documentos que lee el asistente, o peor, entrenar un modelo con ellos. Los datos se desactualizan al día siguiente y quedan donde no tienen permisos.

La forma correcta es que la IA **consulte** los sistemas en el momento. Una **base de datos relacional** (*relational database*), como la de facturación, guarda los datos en tablas con columnas fijas y responde a consultas en **SQL** (*Structured Query Language*, lenguaje de consultas estructurado) siempre con el mismo resultado exacto. El modelo de lenguaje hace lo que la base de datos no sabe hacer: entender una pregunta en lenguaje natural, decidir qué consultar y redactar la respuesta. La base de datos hace lo que el modelo no sabe hacer: dar el dato exacto y vigente.

*Diagrama: **La IA consulta, el sistema responde.** Los participantes están arriba y el tiempo corre hacia abajo. ① El agente pregunta en lenguaje natural; ② el asistente elige la herramienta de consulta con sus datos; ③ la herramienta ejecuta una consulta SQL fija, con los permisos del agente; ④ la base de datos devuelve las filas exactas; ⑤ la herramienta entrega los datos; ⑥ el asistente redacta la respuesta con el monto exacto y su origen. A la derecha, las fases: interpretar (probable), consultar (exacto) y redactar (probable).* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/04-encontrar-casos.html#04-diagrama-4))

Este reparto tiene una regla práctica: **el número sale del sistema, las palabras salen del modelo**. Cuando la herramienta de consulta usa consultas fijas y no deja que el modelo escriba SQL libre, se evita además que una pregunta mal entendida termine leyendo la tabla equivocada. Es la misma lógica de las herramientas del nivel 3 del capítulo 2, solo que aquí la herramienta lee en vez de cambiar algo.

### Práctica (en el navegador): Una consulta exacta en SQL

Vas a crear una tabla pequeña de facturas inventadas y consultarla en el navegador, con [SQLite Online](https://sqliteonline.com/), que no pide registro. Todo queda en tu navegador.

```
CREATE TABLE facturas (cliente INTEGER, mes TEXT, concepto TEXT, monto REAL);
INSERT INTO facturas VALUES (4471, '2026-10', 'plan mensual', 25.00), (4471, '2026-10', 'plan mensual', 25.00), (4471, '2026-10', 'reconexión', 5.00), (5120, '2026-10', 'plan mensual', 40.00);
SELECT cliente, SUM(monto) AS total FROM facturas WHERE mes = '2026-10' GROUP BY cliente;
SELECT concepto, COUNT(*) AS veces FROM facturas WHERE cliente = 4471 GROUP BY concepto HAVING COUNT(*) > 1;
```

1. Abre el sitio, borra lo que haya en el editor, pega el bloque completo y pulsa **Run**.
2. Mira el resultado de la primera consulta: cuánto se le cobró en octubre a cada cliente.
3. Si el sitio muestra solo el último resultado, corre cada `SELECT` por separado. La segunda consulta busca conceptos cobrados más de una vez al cliente 4471.
4. Pulsa **Run** varias veces sobre la misma consulta.

**Qué observar:** el total del cliente 4471 es 55 y la segunda consulta encuentra el «plan mensual» cobrado dos veces: el cobro duplicado del reclamo. Cada vez que corres la consulta da exactamente lo mismo, porque la base de datos no adivina: busca por coincidencia exacta. Eso es lo que hace la herramienta de consulta del diagrama; el modelo de lenguaje entiende la pregunta y redacta, pero el número lo da la base de datos. Si corres el bloque dos veces, el sitio avisará que la tabla ya existe: es normal.

## La ficha de un caso: problema, usuarios, datos, nivel, riesgo y métrica

Cada candidato que pasa el filtro se escribe en una **ficha de caso** (*use case card*) de una página. La ficha es lo que se lleva a priorizar en el capítulo 5 y lo que, si se aprueba, se vuelve caso de negocio en el capítulo 6. Tiene siempre los mismos campos:

| Campo | Qué se escribe | Ejemplo: borradores de respuesta a reclamos por cobro |
|---|---|---|
| Problema | El dolor, en una frase, con su número | Los reclamos por cobro tardan 4 días en responderse; el 30 % vuelve a reclamar |
| Usuarios | Quién usa la solución y cuántos son | 25 agentes del equipo de reclamos |
| Volumen | Cuántas veces al mes pasa la tarea | 6.000 reclamos al mes |
| Datos | Qué fuentes necesita, con su dueño | Política de cobros (facturación), ficha del cliente en el CRM, historial del ticket |
| Nivel | En qué nivel de la escalera cae | 1 (respuesta con fuentes), con consulta al sistema de facturación para el monto |
| Tipo | Probable, exacto o mixto | Mixto: la IA redacta, el sistema da el monto |
| Riesgo | Qué pasa si se equivoca y cómo se controla | Respuesta con dato errado al cliente; el agente revisa y aprueba cada borrador |
| Métrica | Qué se mide hoy y qué se espera | Tiempo de respuesta (hoy 4 días) y reclamos repetidos (hoy 30 %) |
| Dueño | Quién responde por el caso | Jefa del equipo de reclamos |

> **En la práctica.** **Una ficha incompleta dice algo.** Si un candidato no tiene dueño, sus datos no tienen dónde salir o su métrica no se mide hoy, no se descarta: se anota qué le falta. Muchas veces la tarea vale la pena y lo que falta es justamente una de las brechas del diagnóstico. Un buen caso tiene dueño, datos disponibles y una métrica que ya se mide hoy; los que no la tienen todavía esperan en la lista.

La empresa ficticia hizo cuatro talleres (atención, técnicos, facturación y ventas), recorrió el proceso de reclamos de punta a punta y salió con 62 tareas. El filtro de probable frente a exacto dejó 15 candidatos: 9 de IA, 4 mixtos y 2 que resultaron ser reglas mal implementadas en el sistema de tickets, que sistemas corrigió en una semana sin ninguna IA. De los 13 que quedaron, 8 tienen la ficha completa y pasan al capítulo 5 para ordenarse por valor y factibilidad.

## El catálogo de casos por área está en el capítulo 13

Este capítulo enseña el método para encontrar casos en cualquier área. El catálogo con ejemplos concretos por área (dirección, red y operaciones, sistemas, ventas, atención, finanzas, legal, personas y compras) y por nivel de la escalera está en el capítulo 13. Conviene leerlo después de hacer los talleres y no antes: si se lee antes, la lista del taller se parece demasiado al catálogo y se pierden los dolores propios.

## La idea clave

Un buen caso tiene dueño, datos disponibles y una métrica que ya se mide hoy. Se encuentra desde los dolores y no desde la tecnología, recorriendo el proceso entero, y se diseña con cuidado: el modelo pone las palabras y el sistema pone los números.

## Pruébate

### Pruébate

- **¿Por qué no conviene empezar a buscar casos preguntando «dónde podemos usar la IA»?**
  Respuesta: Porque es un martillo buscando clavos: salen ideas que no resuelven dolores reales y que nadie defiende. Se empieza por los objetivos y los dolores, y recién en las tareas se pregunta si la IA ayuda.
- **Nombra las cuatro señales de una buena tarea candidata.**
  Respuesta: Frecuente, lenta, repetitiva y con mucho texto. Conviene que cumpla al menos dos.
- **¿Qué se gana al recorrer un proceso de punta a punta en lugar de mirar tareas sueltas?**
  Respuesta: Se ve dónde está la demora real y qué pasos dependen de otros, para no acelerar un paso que no era el cuello de botella.
- **¿Qué significa que un modelo de lenguaje sea probabilístico?**
  Respuesta: Que elige cada palabra según probabilidades, así que la misma pregunta puede dar respuestas distintas. La temperatura controla cuánto varía.
- **¿Quién debe calcular el monto de un ajuste por cobro duplicado, el modelo o el sistema de facturación? ¿Por qué?**
  Respuesta: El sistema, porque hay una sola respuesta correcta y equivocarse cuesta. El modelo entiende el pedido y redacta; el número sale del sistema.
- **¿Qué campos tiene la ficha de un caso?**
  Respuesta: Problema, usuarios, volumen, datos, nivel, tipo (probable, exacto o mixto), riesgo, métrica y dueño.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el muestreo *top-p* (*nucleus sampling*) y en qué se diferencia de la temperatura?
   Pista: busca «top-p vs temperature».
2. ¿Qué son las salidas estructuradas (*structured outputs*) y cómo ayudan a que un modelo devuelva siempre el mismo formato?
3. ¿Qué es una vista (*view*) en una base de datos y por qué se usa para limitar lo que un programa puede leer?
   Pista: busca «CREATE VIEW» y «principio de menor privilegio».
4. ¿Qué significan las siglas ACID en una base de datos y por qué importan para un sistema de facturación?
5. ¿Qué es la minería de procesos (*process mining*) y cómo descubre un proceso a partir de los registros de los sistemas?

## Para saber más

### Para saber más

- [Guía de ingeniería de instrucciones, en español](https://www.promptingguide.ai/es) · explica temperatura y otros parámetros
- [SQLite Online](https://sqliteonline.com/) · base de datos en el navegador
- [IA generativa: usar la IA en el trabajo diario](https://aaramirez.github.io/ia-generativa/temario.html) · curso del sitio
