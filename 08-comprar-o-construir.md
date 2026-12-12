---
titulo: "Comprar, construir o combinar: plataforma y proveedores"
curso: "IA en la empresa"
posicion: "Capítulo 08 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Comprar, construir o combinar: plataforma y proveedores

*Cada caso del portafolio pide herramientas, y casi todas se pueden comprar hechas, construir sobre una plataforma propia o armar con una mezcla de las dos. Este capítulo muestra qué herramientas pide cada nivel de la escalera, qué conviene compartir entre todos los casos y cómo elegir proveedores sin quedar atrapado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html.

La empresa ficticia ya tiene un portafolio de cinco casos (capítulo 5), un caso de negocio para el primero (capítulo 6) y un centro de excelencia de cuatro personas que coordina la IA (capítulo 7). La pregunta que llega ahora a la mesa del comité viene con folletos: un proveedor ofrece «un asistente para atención al cliente listo en dos semanas», otro ofrece «una plataforma para construir todos sus casos», y el área de sistemas dice que puede hacerlo «en casa» con un modelo abierto. Los tres tienen algo de razón.

> **Imagínalo así.** Piensa en cómo se equipa una cocina de restaurante. Nadie fabrica su propio horno ni su refrigerador: se compran, porque todos los restaurantes los necesitan iguales. La receta de la casa, en cambio, no se compra: es lo que hace que la gente vuelva. Y entre las dos cosas hay una mezcla: la masa de hojaldre se compra hecha y el relleno se prepara en la cocina. Además, el gas, el agua y la cámara de frío son de todos los platos: se instalan una vez y los usan todos. Con la IA es igual: hay hornos, hay recetas y hay instalaciones comunes.

Este capítulo ordena esa decisión en cuatro pasos: qué herramientas pide cada nivel, qué se comparte entre todos los casos, cómo decidir caso por caso entre comprar, construir o combinar, y cómo elegir y contratar a los proveedores.

## Las herramientas por nivel, como categorías

Los productos cambian cada mes; las categorías, mucho menos. Por eso conviene pensar en **categorías de herramientas** y no en marcas. Cada nivel de la escalera del capítulo 2 agrega categorías nuevas y usa las del nivel anterior.

**Nivel 1, generar con contexto.** El corazón es la búsqueda en los documentos de la empresa con respuesta citada (la técnica **RAG**, *Retrieval-Augmented Generation*, generación aumentada con recuperación). Pide:

- un **proveedor de modelos** (*model provider*): la empresa que ofrece el modelo de lenguaje por API;
- **conectores** (*connectors*) que leen las carpetas compartidas, el gestor de documentos o la wiki, respetando los permisos;
- un **modelo de incrustaciones** (*embedding model*), que convierte cada fragmento de texto en una lista de números que representa su significado, y una **base de datos vectorial** (*vector database*), que guarda esas listas y encuentra los fragmentos parecidos a una pregunta;
- lectores de PDF y de documentos escaneados (**OCR**, *Optical Character Recognition*, reconocimiento óptico de caracteres);
- un **repositorio de instrucciones** (*prompt repository*) con versiones y un **banco de evaluación** (*evaluation harness*) que mide si las respuestas son correctas.

**Nivel 2, interacciones personalizadas.** Se agregan la identidad y la memoria: el **inicio de sesión único** (*single sign-on*, SSO) y el **control de acceso por rol** (*role-based access control*, RBAC), un almacén de memoria de la conversación con reglas de retención, y los **adaptadores de canal** (*channel adapters*) para el chat web, el correo, la mensajería corporativa o WhatsApp. Si hay voz, también **reconocimiento de voz** (*speech-to-text*) y **síntesis de voz** (*text-to-speech*).

**Nivel 3, automatizaciones.** La IA empieza a actuar en los sistemas, y aparecen las integraciones: clientes de API para el CRM, los tickets o las órdenes de trabajo; servidores de herramientas con el **MCP** (*Model Context Protocol*, protocolo de contexto de modelos), una norma abierta para describirle a un modelo qué herramientas puede usar y con qué datos; un **orquestador de flujos** (*workflow orchestrator*) que ejecuta los pasos, reintenta y deja registro; un servicio de **aprobaciones** y un **motor de políticas** (*policy engine*) que decide qué acción está permitida para quién.

**Nivel 4, agentes con objetivos.** Una **plataforma de agentes** (*agent runtime*) que planifica, ejecuta y revisa; un gestor de **presupuestos** de tiempo, costo y pasos; y evaluadores de tareas completas.

**Nivel 5, modelos ajustados.** Infraestructura de entrenamiento (normalmente alquilada en la nube), un **registro de modelos** (*model registry*) con sus versiones y un **enrutador de modelos** (*model router*) que manda cada pedido al modelo que corresponde.

*Diagrama: **Las herramientas que pide cada nivel.** Cada fila es un nivel de la escalera, con el mismo color que en el capítulo 2, y a la derecha las categorías de herramientas que agrega. Se lee de abajo hacia arriba: cada nivel usa todo lo de las filas inferiores. La franja de abajo, con borde grueso, es la plataforma común, que no pertenece a ningún nivel porque la usan todos.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html#08-diagrama-1))

Una advertencia práctica: la empresa no necesita todas las categorías el primer año. La empresa ficticia, con tres casos de nivel 1, uno de nivel 2 y uno de nivel 3 para el segundo semestre, necesita las filas 1 y 2 completas, una parte de la fila 3 y nada de las filas 4 y 5. Comprar una «plataforma de agentes» en el mes dos es pagar por un piso que todavía no se construye.

## Lo que se comparte entre todos los casos

Si cada caso compra o construye todo lo suyo, en un año la empresa tiene cinco proveedores de modelos, cinco formas de iniciar sesión, cinco facturas por consumo y ningún lugar donde ver qué datos salieron hacia dónde. Es el «cementerio de pilotos» del capítulo 1, pero en producción.

> **Imagínalo así.** En un edificio de oficinas, cada empresa decora su piso como quiere, pero la entrada con control de acceso, el ascensor, la electricidad con su medidor y las cámaras del pasillo son del edificio. Nadie instala su propio ascensor. Lo compartido no es lo que se ve; es lo que hace posible que cada piso funcione y que alguien sepa quién entró.

La **plataforma común** (*shared platform*) es el conjunto de piezas que usan todos los casos. Tiene cuatro que no se negocian:

1. **Identidad.** Todo pedido a la IA llega con la cuenta corporativa de quien lo hace (SSO) y sus permisos (RBAC). Así el asistente solo encuentra los documentos que esa persona ya podía ver.
2. **Monitoreo.** La **observabilidad** (*observability*) es la capacidad de ver qué pasa dentro del sistema: cuántos pedidos, cuánto tardan, cuántos fallan y qué calidad tuvieron las respuestas. Sin ella, un problema se descubre por la queja de un cliente.
3. **Costos.** Los proveedores cobran por **token** (*token*), un trozo de palabra que el modelo procesa; la plataforma cuenta los tokens de cada caso y de cada área, fija topes y avisa antes de que llegue la factura.
4. **Registro de auditoría** (*audit log*): quién pidió qué, con qué datos, qué respondió el modelo, qué versión de las instrucciones se usó y quién aprobó.

En la práctica, esas cuatro piezas se juntan en la **pasarela de IA** (*AI gateway*) que apareció en el capítulo 6 para medir el consumo: un servicio intermedio por el que pasan todos los pedidos de todos los casos antes de llegar a cualquier proveedor de modelos. Es la portería del edificio. Hay pasarelas como producto del mercado (las ofrecen los grandes proveedores de nube y empresas especializadas, y existen opciones de código abierto como LiteLLM), y también se construyen sobre un **proxy de API** que la empresa ya tenga.

*Diagrama: **Un pedido que pasa por la plataforma común.** Los participantes están arriba y el tiempo corre hacia abajo. ① Un agente de atención pide un borrador desde el sistema de tickets; ② la aplicación del caso llama a la pasarela con el token de sesión del agente; ③ la pasarela verifica su identidad y su rol con el SSO; ④ aplica la política (datos sensibles enmascarados, tope de gasto del caso) y elige el modelo; ⑤ envía el pedido al proveedor; ⑥ recibe la respuesta y los tokens usados; ⑦ escribe el registro de auditoría y el costo; ⑧ devuelve el borrador a la aplicación. A la derecha, las fases: identificar, controlar, generar y registrar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html#08-diagrama-2))

La ventaja de la pasarela se nota el día que algo cambia. Si un proveedor sube precios, falla o cambia su política de datos, se cambia una configuración en la pasarela y todos los casos siguen funcionando. Si el comité pregunta cuánto gastó atención en noviembre, la respuesta sale de un tablero y no de cinco facturas.

### Práctica (en la terminal): Una sola API, muchos proveedores

Vas a consultar la lista pública de modelos de un servicio que reúne a muchos proveedores detrás de una sola API (OpenRouter, un ejemplo del mercado; esta consulta no necesita cuenta). Es lo mismo que hace una pasarela de IA: un formato común delante de varios proveedores. Ejecuta una línea a la vez. Si en macOS o Linux no tienes `python3`, instálalo o usa solo la primera línea para ver el JSON crudo.

```
# Windows (PowerShell)
curl.exe -s https://openrouter.ai/api/v1/models -o modelos.json
(Get-Content modelos.json -Raw | ConvertFrom-Json).data | Group-Object { $_.id.Split('/')[0] } | Sort-Object Count -Descending | Select-Object -First 15 Count, Name
(Get-Content modelos.json -Raw | ConvertFrom-Json).data | Where-Object { $_.id -like 'google/*' } | Select-Object id, @{n='entrada_usd_millon';e={[double]$_.pricing.prompt*1e6}}, @{n='salida_usd_millon';e={[double]$_.pricing.completion*1e6}} | Format-Table -AutoSize

# macOS y Linux
curl -s https://openrouter.ai/api/v1/models -o modelos.json
python3 -c "import json,collections; c=collections.Counter(m['id'].split('/')[0] for m in json.load(open('modelos.json',encoding='utf-8'))['data']); [print(n,k) for k,n in c.most_common(15)]"
python3 -c "import json; [print(m['id'], round(float(m['pricing']['prompt'])*1e6,3), round(float(m['pricing']['completion'])*1e6,3)) for m in json.load(open('modelos.json',encoding='utf-8'))['data'] if m['id'].startswith('google/')]"
```

1. La primera línea descarga la lista. La segunda cuenta cuántos modelos ofrece cada proveedor a través de la misma API.
2. La tercera muestra, para los modelos de un proveedor, el precio en dólares por millón de tokens de entrada y de salida. Cambia `google/` por otro proveedor de la lista de la segunda línea y vuelve a correrla.
3. Abre el archivo `modelos.json` con cualquier editor y fíjate en que todos los modelos, de todos los proveedores, se describen con los mismos campos (`id`, `pricing`, `context_length`).

**Qué observar:** decenas de proveedores y cientos de modelos responden con el mismo formato, así que cambiar de modelo es cambiar un nombre en la configuración y no reescribir la aplicación. Esa es la llave de salida que da una pasarela. Los precios confirman además lo que viste en el capítulo 6: dentro de una misma familia, el modelo grande cuesta muchas veces más que el pequeño. Los modelos y precios cambian todo el tiempo.

## Comprar, construir o combinar: criterios para decidir

Con la plataforma común definida, cada caso se decide por separado. Hay tres caminos:

- **Comprar** una solución hecha: un producto **SaaS** (*Software as a Service*, software como servicio) que se paga por usuario o por uso y se configura, sin programar. Ejemplos de categorías: el asistente general de oficina, la transcripción de llamadas que viene con la plataforma de telefonía, el agente de mesa de ayuda incluido en un sistema de tickets.
- **Construir** sobre la plataforma común: el equipo arma el caso con modelos por API, los conectores y la pasarela. Da control total y obliga a mantenerlo.
- **Combinar**: se compra la pieza genérica y se construye la parte propia. Por ejemplo, se usa la función de IA que trae el sistema de tickets, pero conectada por la pasarela y alimentada con la base de conocimiento propia.

> **Imagínalo así.** Es la vieja pregunta de alquilar, comprar o construir una casa. Alquilar es rápido y no exige saber de albañilería, pero no puedes tirar paredes. Construir te da exactamente lo que quieres, pero tarda, cuesta y después hay que mantenerla. Comprar una casa hecha y remodelar la cocina es lo que hace casi todo el mundo.

Ocho preguntas ordenan la decisión. Ninguna decide sola; juntas inclinan la balanza:

| Pregunta | Si la respuesta es «sí», empuja hacia… |
|---|---|
| ¿El caso diferencia a la empresa frente a la competencia? | Construir |
| ¿Hay un producto en el mercado que cubre al menos el 80 % del caso? | Comprar |
| ¿Necesita integrarse con varios sistemas propios (CRM, órdenes, facturación)? | Construir o combinar |
| ¿Hay equipo técnico para construirlo y mantenerlo durante años? | Construir |
| ¿Se necesita valor en menos de tres meses? | Comprar |
| ¿Usa datos que no pueden salir de la empresa o del país? | Construir o combinar |
| ¿El volumen es tan alto que el precio por usuario se vuelve caro? | Construir |
| ¿El proceso cambia seguido y exige ajustar la lógica? | Construir o combinar |

*Diagrama: **El árbol de decisión de comprar, construir o combinar.** Se lee de arriba abajo, respondiendo una pregunta por rombo. La primera es la más importante: si el caso no diferencia a la empresa y existe un producto que lo cubre, se compra, aunque conectado a la plataforma común. Si diferencia, la pregunta siguiente es si hay equipo para mantenerlo. Las hojas de abajo dicen el camino y lo que nunca se negocia en ninguno: identidad, registro y salida.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html#08-diagrama-3))

Dos trampas frecuentes. La primera es construir lo que no diferencia: un equipo pasa seis meses haciendo su propio transcriptor de llamadas, que el mercado vende por centavos el minuto. La segunda es comprar lo que sí diferencia: el conocimiento de cómo la empresa resuelve sus reclamos termina viviendo en la configuración de un proveedor del que no se puede salir.

> **Laboratorio interactivo: Comprar o construir**
>
> Elige uno de los casos de la empresa ficticia (o empieza de cero) y responde las ocho preguntas. Las barras muestran hacia dónde empuja cada respuesta, y la lectura da la recomendación con su porqué. Cambia una respuesta a la vez para ver cuál pesa más.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html#08-lab-1

## El modelo más pequeño que alcanza la calidad

Un principio de operación del capítulo 1 dice: usar el modelo más pequeño que alcance la calidad pedida y subir solo cuando haga falta. Tiene una razón económica y una técnica.

La económica ya apareció en el capítulo 6 y en la práctica anterior: entre el modelo pequeño y el grande de una misma familia puede haber un factor de 10 a 100 en el precio por token. Si el caso procesa 20.000 llamadas al mes, esa diferencia es el caso de negocio entero. La técnica es la **latencia** (*latency*), el tiempo que tarda la respuesta: los modelos pequeños responden más rápido, y en una conversación con un cliente cada segundo cuenta.

> **Imagínalo así.** Para ir a la panadería de la esquina no se pide un camión de mudanzas. El camión puede hacer el viaje, claro, pero cuesta más, tarda más en arrancar y no cabe en la calle. Y para mudarte no sirve la bicicleta. El truco es saber qué viaje es cada pedido.

¿Cómo se sabe si el modelo pequeño alcanza? Con un **conjunto de oro** (*golden set*): unas cien a doscientas preguntas reales del caso, con la respuesta correcta acordada por los expertos del área. Se corre cada modelo candidato sobre el conjunto y se mide qué porcentaje responde bien. Se elige el más barato que supera el umbral que el dueño del caso fijó antes de empezar. Las tablas públicas de comparación (*benchmarks*) sirven para hacer una primera lista, pero no reemplazan el conjunto de oro: miden tareas generales, no los reclamos de tu empresa.

Cuando los pedidos de un mismo caso son de dificultad muy distinta, el **enrutador de modelos** manda los fáciles al modelo pequeño y los difíciles al grande. Eso también vive en la pasarela.

> **Laboratorio interactivo: El modelo más pequeño que alcanza**
>
> Cuatro tareas de la empresa ficticia, cada una con su volumen mensual y su umbral de calidad. Elige para cada tarea el modelo pequeño, mediano o grande y mira la calidad contra el umbral y el costo mensual. Después pulsa «El más pequeño que alcanza» y compara con «Todo con el grande».
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html#08-lab-2

## Evaluar proveedores: calidad, costo, datos, soporte y salida

Elegir proveedor no es elegir «el mejor modelo». Es elegir con quién se va a trabajar varios años. Cinco criterios cubren lo importante:

1. **Calidad**: el resultado en el conjunto de oro de los casos de la empresa, no en la demostración del vendedor.
2. **Costo**: precio por token o por usuario, descuentos por volumen, costo del procesamiento en lote y lo que cuesta la integración.
3. **Datos**: dónde se procesan y se guardan (la **residencia de datos**, *data residency*), cuánto tiempo se retienen, si se usan para entrenar modelos y qué certificaciones de seguridad tiene el proveedor.
4. **Soporte**: el **acuerdo de nivel de servicio** (*service level agreement*, SLA), que fija la disponibilidad comprometida y qué pasa si no se cumple; los límites de uso; y si hay a quién llamar en un incidente.
5. **Salida**: qué tan fácil es irse. Si las instrucciones, los datos y las integraciones quedan en formatos propios del proveedor, la empresa sufre **dependencia del proveedor** (*vendor lock-in*): cambiar cuesta tanto que no se cambia aunque convenga.

La forma ordenada de comparar es una matriz ponderada, como la del capítulo 5: cada proveedor se puntúa de 1 a 5 en cada criterio, los pesos se acuerdan antes y se publica el cálculo. Algunos criterios, además, son **eliminatorios** (*knock-out*): si un proveedor usa los datos de la empresa para entrenar sus modelos y no lo permite desactivar, no importa cuánto puntúe en calidad.

> **Laboratorio interactivo: Comparador de proveedores**
>
> Cuatro proveedores ficticios, puntuados de 1 a 5 en los cinco criterios. Ajusta el peso de cada criterio o elige un perfil, y activa el umbral eliminatorio de datos. Las barras muestran cuánto aporta cada criterio al puntaje total de cada proveedor y la lectura dice quién gana y por qué.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/08-comprar-o-construir.html#08-lab-3

> **Un caso real.** **Un cambio de proveedor que tomó una tarde.** Un operador de servicios de la región había conectado sus tres primeros casos a un mismo proveedor de modelos, pero a través de una pasarela propia. Cuando el proveedor anunció un cambio de precios y, semanas después, tuvo una caída de varias horas, el equipo probó otro modelo con el conjunto de oro de cada caso, comprobó que dos de los tres alcanzaban el umbral y cambió el enrutamiento en la pasarela esa misma tarde. El tercer caso, que dependía de una función exclusiva del primer proveedor, siguió donde estaba. La lección que se llevó: la pasarela y el conjunto de oro son la llave de salida, y cada función exclusiva que se usa es una puerta que se cierra.

## Contratos: dónde quedan los datos, quién entrena con ellos y cómo se sale

El contrato es donde los criterios de datos y de salida se vuelven obligaciones. Los proveedores grandes publican sus condiciones para empresas, y las preguntas que hay que poder responder antes de firmar son pocas:

- **¿Dónde se procesan y se guardan los datos?** En qué país o región, y si se puede fijar.
- **¿Se usan para entrenar?** Las versiones empresariales de los principales proveedores dicen que no, por defecto; las cuentas personales y gratuitas, muchas veces sí. Esa diferencia es una de las razones de la política de uso del capítulo 9.
- **¿Cuánto tiempo se retienen?** Los pedidos y las respuestas suelen guardarse un tiempo para detectar abusos; hay opciones de retención cero para algunos casos.
- **¿Quién más los trata?** Los **subencargados** (*subprocessors*): otras empresas que el proveedor usa, por ejemplo su nube.
- **¿Cómo se sale?** Plazo de aviso, exportación de datos e instrucciones en formatos abiertos, y borrado certificado al terminar.

Estas condiciones suelen quedar en un **acuerdo de tratamiento de datos** (*data processing agreement*, DPA), un anexo del contrato que dice qué hace el proveedor con los datos personales que recibe. La evaluación de los riesgos legales de cada cláusula está en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html), y las reglas de datos personales, en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

### Práctica (en el navegador): Lo que dicen los proveedores sobre tus datos

Vas a leer las condiciones públicas para empresas de dos proveedores de modelos y llenar una tabla de cinco filas. Solo necesitas el navegador; las páginas están en inglés.

1. Abre la página de [privacidad para empresas de OpenAI](https://openai.com/enterprise-privacy/) y la de [gobierno de datos de Vertex AI en Google Cloud](https://cloud.google.com/vertex-ai/generative-ai/docs/data-governance).
2. Para cada una, busca y anota: si usan los datos del cliente para entrenar, cuánto tiempo retienen los pedidos, si se puede elegir la región, qué certificaciones mencionan y cómo se borran los datos.
3. Marca en tu tabla las celdas que no pudiste responder con la página pública.

**Qué observar:** los dos dicen que, en sus servicios empresariales, los datos del cliente no se usan para entrenar por defecto, pero el detalle de retención y región cambia de un producto a otro del mismo proveedor. Las celdas vacías de tu tabla son exactamente las preguntas que van al contrato. Las condiciones cambian con el tiempo: lee siempre la versión vigente.

## Lo que decidió la empresa ficticia

Con las ocho preguntas, la matriz de proveedores y el conjunto de oro de cada caso, el comité decidió así:

| Caso o pieza | Decisión | Por qué |
|---|---|---|
| Pasarela de IA, SSO, registro y costos | Construir (sobre un producto de pasarela del mercado) | Es lo que comparten todos los casos; debe ser de la empresa |
| Asistente general de oficina para todos | Comprar | No diferencia; es la alternativa aprobada al uso con cuentas personales |
| Base de conocimiento y búsqueda con fuentes | Construir sobre la plataforma | La usan tres casos y es conocimiento propio |
| Borradores de respuesta a reclamos | Combinar | La función de IA del sistema de tickets, conectada por la pasarela a la base propia |
| Búsqueda en manuales para técnicos | Construir sobre la plataforma | Reusa la base de conocimiento; solo cambia el canal (celular del técnico) |
| Transcripción de llamadas | Comprar | Viene con la plataforma de telefonía; se procesa en la región |
| Reprogramación de visitas con aprobación | Construir (segundo semestre) | Diferencia, toca las órdenes de trabajo y exige control fino |

Los modelos: un proveedor principal con un modelo pequeño y uno mediano, y un segundo proveedor probado con los mismos conjuntos de oro como salida de emergencia. Las 50 licencias del asistente general se mantienen y se amplían solo cuando la política de uso esté publicada. Es la decisión que deja este capítulo.

## Cómo se construye cada nivel: otro curso

Este capítulo mira la plataforma desde el negocio: qué piezas, quién las elige y con qué criterio. Cómo se construye cada una (la búsqueda con fuentes, la memoria, las herramientas con MCP, la evaluación y la pasarela) está en [Aplicaciones con IA](https://aaramirez.github.io/aplicaciones-con-ia/temario.html).

## La idea clave

Comprar lo que no te diferencia, construir lo que sí, y compartir la plataforma entre casos. La identidad, el monitoreo, el costo y el registro se instalan una vez y los usan todos; el modelo se elige con un conjunto de oro propio, el más pequeño que alcanza, y el contrato deja escrita la puerta de salida.

## Pruébate

### Pruébate

- **¿Qué cuatro piezas forman la plataforma común que comparten todos los casos?**
  Respuesta: Identidad (SSO y permisos por rol), monitoreo u observabilidad, control de costos por caso y registro de auditoría. En la práctica se juntan en una pasarela de IA.
- **¿Para qué sirve una pasarela de IA el día que un proveedor sube precios o falla?**
  Respuesta: Todos los casos pasan por ella, así que se cambia el modelo o el proveedor en un solo lugar y los casos siguen funcionando, sin tocar cada aplicación.
- **Un caso no diferencia a la empresa y hay un producto que cubre casi todo. ¿Qué se hace?**
  Respuesta: Se compra, pero conectado a la plataforma común (identidad, registro y costos) y con una salida escrita en el contrato.
- **¿Cómo se decide si el modelo pequeño alcanza para un caso?**
  Respuesta: Con un conjunto de oro: preguntas reales con respuestas acordadas por expertos. Se corre cada modelo y se elige el más barato que supera el umbral fijado antes.
- **¿Qué es la dependencia del proveedor y qué la reduce?**
  Respuesta: Es cuando salir de un proveedor cuesta tanto que no se sale aunque convenga. La reducen la pasarela, los conjuntos de oro propios, las instrucciones y los datos en formatos abiertos y las cláusulas de salida del contrato.
- **¿Por qué el uso de los datos para entrenar es un criterio eliminatorio?**
  Respuesta: Porque, si el proveedor entrena con los datos de la empresa y no se puede desactivar, información de clientes o interna puede terminar influyendo en un modelo que usan otros, y ningún puntaje de calidad compensa ese riesgo.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una base de datos vectorial por dentro y qué significa buscar por «similitud del coseno»?
   Pista: busca «cosine similarity embeddings».
2. ¿Qué diferencia hay entre un modelo de pesos abiertos (*open-weight*) y uno de código abierto (*open source*) según la Open Source Initiative?
3. ¿Qué es la certificación SOC 2 y qué diferencia hay entre un informe de tipo I y uno de tipo II?
4. ¿Qué es el costo total de propiedad (TCO) y qué partidas suele olvidar quien compara comprar con construir?
   Pista: busca «total cost of ownership software build vs buy».
5. ¿Qué es una solicitud de propuestas (RFP) y qué secciones suele tener cuando se contrata un servicio de IA?

## Para saber más

### Para saber más

- [Manual de IA del gobierno del Reino Unido](https://www.gov.uk/government/publications/ai-playbook-for-the-uk-government) · incluye cómo comprar IA, en inglés
- [HELM, evaluación abierta de modelos de Stanford](https://crfm.stanford.edu/helm/) · comparación pública de modelos, en inglés
- [Aplicaciones con IA: cómo se construye cada nivel](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · curso del sitio
