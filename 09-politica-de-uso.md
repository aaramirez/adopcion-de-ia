---
titulo: "La política de uso y el inventario de usos"
curso: "IA en la empresa"
posicion: "Capítulo 09 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La política de uso y el inventario de usos

*Un tercio del personal de la empresa ficticia ya usa IA con cuentas personales, y nadie sabe qué datos se pegaron ahí. Este capítulo arma la respuesta: una política corta que dice qué se puede, qué se revisa y qué no; una herramienta aprobada que haga innecesaria la cuenta personal; y un inventario donde cada uso tiene dueño, nivel y datos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html.

En el capítulo 1, la empresa ficticia se miró al espejo y encontró uso individual por todas partes: cerca de un tercio de sus 800 empleados usa algún asistente de IA, casi siempre con una cuenta personal y gratuita. Un agente de atención pega el reclamo de un cliente para que le sugieran una respuesta; alguien de finanzas pega una tabla de cobros para que le arme un resumen. Lo hacen para trabajar mejor, no para causar daño. Pero los datos ya salieron, y la empresa no sabe hacia dónde.

El capítulo anterior eligió una herramienta aprobada para todos. Este capítulo escribe las reglas que la acompañan y el registro donde se anota cada uso.

## Por qué una política antes de la primera herramienta

> **Imagínalo así.** Cuando una familia le presta el auto por primera vez al hijo que acaba de sacar la licencia, no le entrega un manual de doscientas páginas. Le dice tres o cuatro cosas claras: nada de alcohol, siempre con cinturón, avisa dónde estás, y si chocas, llama antes de hacer cualquier otra cosa. Las reglas llegan con las llaves, no después del primer choque. Y son pocas, para que se recuerden.

Una **política de uso aceptable** (*acceptable use policy*, AUP) de IA es el documento que dice qué pueden hacer las personas de la empresa con herramientas de IA, con qué datos y bajo qué condiciones. Llega antes de la primera herramienta por tres razones:

- **El uso ya existe.** No se está decidiendo si la gente usará IA; se está decidiendo si la usará con reglas o sin ellas.
- **Sin reglas, cada persona decide sola** qué datos son demasiado sensibles. Unas serán prudentes y otras no, y nadie podrá decir después que hizo algo indebido, porque nada lo prohibía.
- **Todo lo que viene después depende de ella.** El portafolio, los pilotos y el caso de negocio suponen que hay reglas sobre datos, aprobación humana y registro. Sin la política, cada piloto inventa las suyas.

Una buena política de IA cabe en una o dos páginas, se escribe con palabras de todos los días y trae ejemplos. La política larga, escrita para el abogado, no la lee nadie, y una regla que nadie leyó no protege a nadie.

## Lo permitido, lo que requiere revisión y lo prohibido

La forma más simple de ordenar la política es un semáforo. Cada uso cae en uno de tres colores:

- **Verde, permitido.** Usos con la herramienta aprobada, con información pública o interna no sensible, cuyo resultado revisa la propia persona antes de usarlo: redactar un borrador interno, resumir un manual público, traducir un texto, ordenar ideas para una presentación.
- **Amarillo, requiere revisión.** Usos permitidos solo con una condición: que otra persona revise, que el caso esté en el inventario, o que el área de seguridad apruebe la herramienta. Por ejemplo, contenido que sale a clientes o al público en nombre de la empresa, cualquier uso con datos de clientes, y toda herramienta o extensión nueva.
- **Rojo, prohibido.** Usos que ninguna revisión vuelve aceptables: datos personales o confidenciales en herramientas no aprobadas, contraseñas y llaves en cualquier herramienta, y decisiones con efecto sobre una persona (cortar un servicio, negar un reembolso, evaluar a un empleado) tomadas por la IA sin una persona que decida.

*Diagrama: **El semáforo de la política.** Tres columnas, una por color. Arriba de cada una, la regla en una frase; en el medio, tres ejemplos de la empresa ficticia; abajo, quién decide en ese color: la propia persona en verde, un revisor o el comité en amarillo, y nadie en rojo, porque la regla ya decidió. La flecha de abajo recuerda que un uso puede pasar de amarillo a verde cuando demuestra que es seguro, nunca de rojo a verde sin cambiar la política.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html#09-diagrama-1))

El semáforo sirve porque convierte una política en una pregunta que cualquiera puede hacerse en diez segundos: ¿de qué color es esto? Y si la persona duda, la regla también es simple: si no estás seguro, trátalo como amarillo y pregunta.

> **Laboratorio interactivo: El semáforo de usos**
>
> Doce situaciones reales de una empresa genérica. Elige para cada una verde, amarillo o rojo y pulsa «Revisar». Cada tarjeta muestra el color que le da la política y la regla que aplica. Mira cuáles fallaste: casi siempre es por los datos, no por la tarea.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html#09-lab-1

## Datos sensibles: qué nunca se pega en una herramienta externa

La política no puede listar todas las situaciones, pero sí todos los tipos de datos. Por eso las buenas políticas se apoyan en una **clasificación de la información** (*data classification*): cada dato de la empresa pertenece a una de cuatro categorías, y la política dice qué herramienta puede recibir cada una. Es la clasificación simple que el diagnóstico del capítulo 3 dejó como brecha que bloquea.

| Categoría | Ejemplos | Asistente aprobado | Herramienta externa no aprobada |
|---|---|---|---|
| Pública | Tarifas publicadas, manuales del fabricante | Sí | Sí |
| Interna | Procedimientos, presentaciones internas | Sí | No |
| Confidencial | Contratos, resultados financieros no publicados, planes | Solo en casos del inventario | Nunca |
| Datos personales | Nombre, documento, dirección, teléfono, historial de pagos | Solo en casos del inventario | Nunca |

Fuera de la tabla queda una regla sin excepciones: las contraseñas, las llaves de API y los certificados no se pegan en ninguna herramienta, ni siquiera en la aprobada.

Los **datos personales** son cualquier información que identifica a una persona o permite identificarla; en inglés se habla de *personally identifiable information* (PII). Las leyes de protección de datos de la región exigen saber para qué se usan, quién los trata y dónde están, y pegarlos en una cuenta personal de un asistente rompe las tres cosas. Los datos de tarjetas de pago, además, tienen su propia norma de la industria, el **PCI DSS** (*Payment Card Industry Data Security Standard*, norma de seguridad de datos de la industria de tarjetas). Las reglas detalladas están en [Protección de datos](https://aaramirez.github.io/proteccion-de-datos/temario.html).

La política se apoya en tecnología. Dos herramientas del mercado aparecen en casi todas las empresas que toman esto en serio:

- La **prevención de pérdida de datos** (*data loss prevention*, DLP): un programa que revisa lo que sale de la empresa (por correo, por el navegador, hacia una herramienta de IA) y bloquea o avisa cuando detecta un número de tarjeta, un documento de identidad o un archivo marcado como confidencial.
- El **enmascaramiento** (*masking* o *redaction*): reemplazar los datos sensibles por marcas como `[CORREO]` antes de que el texto llegue al modelo. La pasarela de IA del capítulo 8 lo hace en el paso de la política.

Ninguna de las dos es perfecta, y la práctica siguiente lo muestra.

### Práctica (en la terminal): Enmascarar datos antes de que salgan

Vas a hacer, con una sola línea, lo que hace una herramienta de enmascaramiento: buscar patrones de datos sensibles en un texto inventado y reemplazarlos por marcas. No sale nada de tu computadora.

```
# Windows (PowerShell)
"Cliente Marta Gil, correo marta.gil@ejemplo.com, tarjeta 4111 1111 1111 1111, documento 12345678, reclama un cobro doble" -replace '\d{4}([ -]?\d{4}){3}','[TARJETA]' -replace '[\w.+-]+@[\w-]+\.[\w.]+','[CORREO]' -replace '\d{7,9}','[DOCUMENTO]'

# macOS y Linux
echo "Cliente Marta Gil, correo marta.gil@ejemplo.com, tarjeta 4111 1111 1111 1111, documento 12345678, reclama un cobro doble" | sed -E 's/[0-9]{4}([ -]?[0-9]{4}){3}/[TARJETA]/g; s/[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]+/[CORREO]/g; s/[0-9]{7,9}/[DOCUMENTO]/g'
```

1. Ejecuta la línea de tu sistema y lee el resultado.
2. Cambia el texto: escribe el número de tarjeta todo junto, o el documento con puntos (`12.345.678`), y vuelve a correrla.

**Qué observar:** el correo, la tarjeta y el documento se reemplazan, pero el nombre «Marta Gil» queda intacto, porque un nombre no tiene un patrón fijo. Con el documento escrito con puntos, el patrón ya no lo reconoce. Por eso el enmascaramiento ayuda, pero no reemplaza a la regla: la política dice qué datos no se pegan, y la tecnología atrapa una parte de los descuidos. Las herramientas reales combinan patrones con modelos que reconocen nombres y direcciones, y aun así se les escapan casos.

## La IA en la sombra: prohibir no funciona, ofrecer una alternativa aprobada sí

Se le llama **IA en la sombra** (*shadow AI*) al uso de herramientas de IA que la empresa no aprobó y no ve. Es la versión actual de algo que las áreas de sistemas conocen bien: la **TI en la sombra** (*shadow IT*), las planillas, aplicaciones y cuentas que los equipos usan por su cuenta porque las oficiales no les alcanzan.

> **Imagínalo así.** Si en una oficina el café de la máquina es malo, la gente no deja de tomar café: sale a la esquina, tarda más y vuelve con el vaso en la mano. Prohibir el café de la esquina no sirve; poner una máquina buena en la cocina, sí. La gente usa lo que le resuelve, y elige lo más cómodo.

La reacción natural es prohibir: bloquear los sitios de los asistentes en el filtro de navegación y amenazar con sanciones. Funciona mal por tres razones. La gente usa el celular personal, donde el filtro no llega. El beneficio que perdían era real, y sin alternativa la productividad baja. Y el uso no desaparece, solo se esconde mejor: la empresa pierde lo poco que veía.

Lo que funciona es la combinación que la empresa ficticia eligió en el capítulo 8: una **herramienta aprobada** que sea al menos tan buena y tan cómoda como la cuenta personal, con la cuenta corporativa (SSO), con un contrato que impide que el proveedor entrene con los datos, y con registro. Recién cuando existe esa alternativa tiene sentido bloquear las otras, y la tecnología para hacerlo es conocida: el filtro de navegación de la empresa o un **CASB** (*cloud access security broker*, intermediario de seguridad para servicios en la nube), que detecta qué servicios en la nube se usan desde la red y puede bloquear o redirigir.

*Diagrama: **Dos caminos para el mismo pedido.** Arriba, la IA en la sombra: el empleado abre un asistente con su cuenta personal desde el navegador o el celular, y el texto sale directo a un proveedor sin contrato con la empresa; nada queda registrado y no se sabe si se usará para entrenar. Abajo, el camino aprobado: el mismo pedido entra con la cuenta corporativa, pasa por la pasarela de IA, que enmascara datos y registra, y llega a un proveedor con contrato. Las franjas de color marcan dónde está cada paso: el puesto de trabajo, los sistemas de la empresa e Internet.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html#09-diagrama-2))

> **En la práctica.** **Cómo se mide la IA en la sombra sin espiar a nadie.** Tres fuentes que la mayoría de las empresas ya tiene: el informe del filtro de navegación o del CASB, que cuenta cuántas visitas hubo a sitios de asistentes de IA (sin leer su contenido); una encuesta anónima corta, que pregunta qué herramientas usa cada persona y para qué; y el uso de la herramienta aprobada, que sale de su consola de administración. Si la herramienta aprobada sube y las visitas a las otras bajan, la política funciona. Si las dos suben, la aprobada no está resolviendo lo que la gente necesita.

## El inventario de usos: cada caso con dueño, nivel y datos

La política dice las reglas; el **inventario de usos de IA** (*AI use case inventory*) dice dónde se aplican. Es una lista de todos los usos de IA de la empresa que tocan un proceso o datos que no son públicos, con una fila por uso. Nace del registro de casos del portafolio del capítulo 5 y lo amplía: también entran las herramientas compradas y los usos que llegaron sin pasar por el portafolio.

Cada fila responde siete preguntas: qué hace, quién es el dueño, en qué nivel de la escalera está, qué datos usa y de qué categoría, qué herramienta o proveedor, qué revisión humana tiene y en qué estado está. Así se veía el inventario de la empresa ficticia al cerrar el tercer mes:

| Uso | Dueño | Nivel | Datos | Herramienta | Revisión humana | Estado |
|---|---|---|---|---|---|---|
| Asistente general de oficina | Sistemas | 1 | Interna | Comprada, con SSO | La propia persona | En uso |
| Base de conocimiento y búsqueda con fuentes | Operaciones | 1 | Interna | Plataforma común | Muestreo semanal | Piloto |
| Borradores de respuesta a reclamos | Atención | 1 | Personales | Tickets + pasarela | Cada borrador | Piloto |
| Búsqueda en manuales para técnicos | Operaciones | 1 | Interna | Plataforma común | Muestreo semanal | Diseño |
| Transcripción de llamadas | Atención | 1 | Personales | Comprada (telefonía) | Muestreo | En uso |
| Bot de preguntas frecuentes en la web | Atención | 2 | Pública | Proveedor externo | Ninguna | Pausado |
| Predicción de atrasos en el pago | Finanzas | 5 | Personales | Computadora de un analista | Ninguna | Pausado |
| Reprogramación de visitas | Operaciones | 3 | Personales | Por construir | Cada acción | Propuesto |

Dos filas están en pausa, y no por casualidad: el bot no tiene dueño interno ni revisión, y el modelo de predicción usa datos personales en una computadora fuera de la plataforma. El inventario hace visibles esos problemas; sin él, seguirían funcionando a medias. La evaluación de riesgos de cada fila (qué puede salir mal, a quién afecta y qué tan grave es) se hace con el método que enseña [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

La tecnología del inventario es modesta: al principio, la misma hoja o herramienta de gestión de trabajo del registro de casos; cuando crece, una herramienta de **gobierno de IA** del mercado o la sección de IA del inventario de aplicaciones que el área de sistemas ya mantiene. Lo que importa es que tenga un solo dueño, que se revise cada mes en el comité y que ningún uso pase a producción sin su fila.

### Práctica (en el navegador): Un inventario de usos público

Algunos gobiernos publican sus inventarios de algoritmos e IA. Vas a recorrer el del Reino Unido, que usa un formato común para todos sus organismos. Solo necesitas el navegador; está en inglés.

1. Abre el [registro de transparencia algorítmica del Reino Unido](https://www.gov.uk/algorithmic-transparency-records) y anota cuántos registros tiene hoy.
2. Entra en cualquier registro que mencione un asistente o un modelo de lenguaje (*LLM*, *GPT*, *question and answer*).
3. Busca en él las secciones de dueño (*Owner and Responsibility*), revisión humana (*Human review*), datos (*Data Specification*) y riesgos (*Risks*).
4. Compara esas secciones con las siete preguntas de la fila del inventario de este capítulo: ¿cuáles responde y cuáles agrega?

**Qué observar:** cada registro tiene un responsable con cargo, describe qué hacía la gente antes de la herramienta, dice qué revisión humana hay y qué datos usa. Es la misma fila del inventario, escrita para que la lea cualquier ciudadano. Muchos registros de asistentes con LLM dicen explícitamente que la herramienta no toma decisiones y que una persona revisa cada respuesta. El número de registros y su contenido cambian con el tiempo.

## Humano en el bucle hasta que la automatización demuestre que es segura

El tercer principio de operación del capítulo 1 se vuelve regla en la política: mientras un uso no demuestre que es seguro, una persona revisa. Se le llama **humano en el bucle** (*human in the loop*) cuando una persona aprueba cada resultado antes de que tenga efecto, y **humano sobre el bucle** (*human on the loop*) cuando la IA actúa sola y una persona vigila, revisa una muestra y puede detenerla.

> **Imagínalo así.** Un aprendiz de electricista no instala solo el primer día. Primero mira; después instala y el maestro revisa cada conexión; después el maestro revisa una de cada diez; y al final trabaja solo, aunque el maestro pasa de vez en cuando. Nadie le quita la supervisión por antigüedad: se la quitan por los resultados.

La política no dice «nunca automatizar»; dice cómo se gana cada paso. La escalera tiene cuatro peldaños, y para subir cada uno hay un criterio medible que se acuerda antes:

*Diagrama: **La autonomía se gana por peldaños.** De izquierda a derecha: simular (la IA propone y nada se ejecuta), aprobar cada acción, aprobar una muestra y automático con vigilancia. Sobre cada flecha curva, el criterio para subir, por ejemplo «95 % de propuestas aprobadas sin cambios durante cuatro semanas». La flecha de vuelta, abajo, dice que cualquier incidente grave devuelve el caso al peldaño anterior, sin discusión.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html#09-diagrama-3))

Los números del criterio los fija el dueño del caso con el comité, y dependen del costo de un error: un borrador de respuesta que una persona lee puede quedarse en «aprobar cada uno» para siempre sin problema; una reprogramación de visita automática necesita un historial largo antes de dejar de pedir aprobación. Cómo se lleva un piloto por esos peldaños, con fechas y criterios de salida, es el tema del capítulo 11.

## Documentar y poder deshacer: decisiones, instrucciones y versiones

Un caso de IA cambia de comportamiento por cosas que no parecen código: una frase nueva en las instrucciones, un documento agregado a la base de conocimiento, un modelo actualizado por el proveedor. Si nadie lo anota, el día que las respuestas empeoran nadie sabe qué cambió.

Por eso la política pide tres hábitos, tomados de cómo los equipos de software manejan sus cambios:

- **Las instrucciones tienen versiones.** El texto que se le da al modelo (*system prompt*, instrucción de sistema) se guarda en un **control de versiones** (*version control*), como el código: cada cambio con su autor, fecha y motivo.
- **Todo cambio pasa por el conjunto de oro.** Antes de publicar una instrucción o un modelo nuevo, se corre el conjunto de oro del caso (capítulo 8) y se compara con la versión anterior.
- **Siempre se puede volver atrás.** Una **reversión** (*rollback*) a la versión anterior debe tomar minutos y estar escrita como procedimiento, no improvisarse en medio de un incidente.

*Diagrama: **Un cambio de instrucciones con versión y vuelta atrás.** Los participantes están arriba y el tiempo corre hacia abajo. ① El dueño del caso propone un cambio en las instrucciones; ② el repositorio guarda la versión 1.4 con su motivo; ③ el banco de evaluación corre el conjunto de oro y ④ devuelve 91 % frente al 89 % de la versión 1.3; ⑤ el dueño aprueba y la pasarela publica la 1.4; ⑥ el monitoreo detecta, dos días después, más quejas en un tipo de reclamo; ⑦ la pasarela vuelve a la 1.3 en minutos; ⑧ el registro guarda qué pasó y por qué. A la derecha, las fases: proponer, probar, publicar, vigilar y revertir.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html#09-diagrama-4))

Además de las versiones, el inventario guarda las **decisiones**: por qué se aprobó un caso, por qué se pausó, quién lo decidió y con qué datos. Seis meses después, cuando alguien pregunte por qué el bot de la web quedó en pausa, la respuesta está escrita.

> **Laboratorio interactivo: Arma la política de la empresa ficticia**
>
> Elige las cláusulas que entran en la política. Cada uso del inventario muestra qué cláusulas necesita y si quedan cubiertas. Mira también los dos medidores: cuántas páginas tiene la política (y cuánta gente la leerá completa) y cuánta IA en la sombra queda. Prueba la cláusula «Prohibir toda IA generativa» y mira qué pasa.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/09-politica-de-uso.html#09-lab-2

> **Un caso real.** **Código confidencial en un asistente público.** En 2023, la prensa informó que ingenieros de un gran fabricante de electrónica habían pegado código fuente confidencial y notas de reuniones internas en un asistente de IA público para que los ayudara a corregir y resumir. La empresa reaccionó restringiendo el uso de asistentes externos en sus equipos mientras preparaba herramientas internas, y otras grandes empresas tomaron medidas parecidas en las semanas siguientes. La lección no fue que la IA sea peligrosa, sino que, sin política, sin clasificación de datos y sin una alternativa aprobada, personas bien intencionadas toman decisiones de seguridad que no les corresponden.

## La política de la empresa ficticia

En el segundo mes, la directora de operaciones, como patrocinadora, firmó con la gerencia general una política de una página y media. Dice, en resumen:

1. **Usa la herramienta aprobada**, con tu cuenta corporativa. Es gratis para ti y tus datos no entrenan a nadie.
2. **Mira el color antes de pegar**: lo público y lo interno, sí; datos de clientes y documentos confidenciales, solo en los casos del inventario; contraseñas y llaves, nunca.
3. **Lo que sale a clientes o al público lo revisa una persona.** La IA propone; tú respondes por lo que se envía.
4. **Ninguna decisión sobre una persona la toma la IA sola.** Cortes, reembolsos, evaluaciones: decide una persona.
5. **Todo uso que toque un proceso entra al inventario** con dueño, nivel, datos y revisión, antes de llegar a producción.
6. **¿Necesitas otra herramienta? Pídela.** El centro de excelencia responde en diez días hábiles.
7. **Si te equivocaste, avisa.** Reportar un dato pegado por error no tiene sanción; ocultarlo, sí.

La última cláusula es la que más discusión generó y la que más reportes trajo en el primer trimestre. Es la decisión que deja este capítulo.

## Riesgos, sesgo y regulación: otro curso

Este capítulo trata la política como herramienta de adopción: reglas cortas que permiten usar la IA con confianza. La evaluación formal de riesgos de cada uso, el sesgo, la transparencia hacia los clientes y la regulación (como la Ley de IA de la Unión Europea) están en [IA responsable](https://aaramirez.github.io/ia-responsable/temario.html).

## La idea clave

Una política corta y una herramienta aprobada valen más que una prohibición larga. El semáforo dice qué se puede, qué se revisa y qué no; la clasificación de datos dice qué puede salir; el inventario dice dónde vive cada uso y quién responde por él; y las versiones permiten deshacer cualquier cambio. La gente usa lo que le resuelve: la política funciona cuando lo aprobado es también lo más cómodo.

## Pruébate

### Pruébate

- **¿Por qué la política de uso tiene que existir antes de la primera herramienta y no después?**
  Respuesta: Porque el uso ya existe con cuentas personales; sin reglas, cada persona decide sola qué datos son sensibles, y todo lo que viene después (pilotos, inventario, aprobación humana) se apoya en esas reglas.
- **Un empleado pega un contrato confidencial en un asistente gratuito para resumirlo. ¿De qué color es y por qué?**
  Respuesta: Rojo: es información confidencial en una herramienta no aprobada, sin contrato que impida que el proveedor la guarde o entrene con ella.
- **¿Por qué bloquear los asistentes de IA, sin ofrecer otra cosa, no elimina la IA en la sombra?**
  Respuesta: Porque el beneficio es real y la gente lo busca por otro camino, como el celular personal; el uso se esconde mejor y la empresa pierde lo poco que veía.
- **¿Qué siete preguntas responde una fila del inventario de usos?**
  Respuesta: Qué hace, quién es el dueño, en qué nivel está, qué datos usa y de qué categoría, qué herramienta o proveedor, qué revisión humana tiene y en qué estado está.
- **¿Qué diferencia hay entre humano en el bucle y humano sobre el bucle?**
  Respuesta: En el primero, una persona aprueba cada resultado antes de que tenga efecto; en el segundo, la IA actúa sola y una persona vigila, revisa muestras y puede detenerla.
- **¿Por qué el enmascaramiento automático no reemplaza a la regla de no pegar datos sensibles?**
  Respuesta: Porque solo reconoce patrones; los nombres, las direcciones o los números escritos de otra forma se le escapan. Atrapa descuidos, pero la regla es la que dice qué no debe salir.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la inyección de instrucciones (*prompt injection*) y por qué un documento cargado en la base de conocimiento podría ser un riesgo?
   Pista: busca «OWASP Top 10 for LLM Applications».
2. ¿Qué es la seudonimización y en qué se diferencia de la anonimización según las leyes de protección de datos?
3. ¿Qué es una expresión regular y qué significan `\d` y `{4}` en los patrones de la práctica?
   Pista: busca «expresiones regulares tutorial».
4. ¿Qué exige la norma ISO/IEC 27001 sobre la clasificación de la información?
5. ¿Qué es el principio de mínimo privilegio y cómo se aplica a los permisos de un asistente de IA?
   Pista: busca «principle of least privilege».

## Para saber más

### Para saber más

- [Marco de IA generativa para el gobierno del Reino Unido](https://www.gov.uk/government/publications/generative-ai-framework-for-hmg) · principios de uso seguro, en inglés
- [OWASP Top 10 para aplicaciones con LLM](https://genai.owasp.org/llm-top-10/) · los riesgos más comunes, en inglés
- [IA responsable: riesgos, sesgo y regulación](https://aaramirez.github.io/ia-responsable/temario.html) · curso del sitio
