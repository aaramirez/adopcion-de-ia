---
titulo: "Pilotos que escalan: de la prueba a producción"
curso: "IA en la empresa"
posicion: "Capítulo 11 de 14"
url: https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Pilotos que escalan: de la prueba a producción

*La empresa ficticia tiene su portafolio, su plataforma, su política y un plan para las personas. Falta lo que separa a una empresa con pilotos de una empresa con procesos cambiados: llevar cada caso de la prueba a producción. Este capítulo trata los criterios de salida, el plan de 30, 60 y 90 días, la secuencia simular, aprobar y automatizar, el despliegue por anillos y el plan de doce meses, mes por mes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html.

Al final del segundo mes, la empresa ficticia tiene las bases en su lugar: documentos con dueño y vigencia, una política de una página y media, la pasarela de IA con el inicio de sesión único y el registro de cada pedido, y una herramienta aprobada abierta a todos. El comité aprobó el piloto de los borradores de respuesta a reclamos (capítulo 6), pero solo la parte del piloto: unos 4.000 de los 12.000 de la inversión. El resto depende de lo que pase en ocho semanas.

Los tres pilotos del capítulo 1 llevaban meses «en prueba». Este es distinto, y no por el modelo: tiene fecha de fin, criterios acordados antes de empezar y un plan para lo que viene después.

> **Imagínalo así.** Un restaurante que quiere un plato nuevo no lo pone en la carta el primer día. Lo sirve una semana como «sugerencia del chef» a las mesas que lo piden, anota cuántos lo terminan, qué comentan y cuánto tarda la cocina, y el lunes decide: entra a la carta, se cambia la receta o se olvida. Si nunca decide, el plato queda para siempre en la pizarra de sugerencias, ocupando a un cocinero y sin que nadie sepa si conviene.

## Un piloto con fecha de fin y criterios de éxito acordados antes de empezar

Un **piloto** (*pilot*) es una prueba acotada con usuarios reales, datos reales y un plazo. Lo que lo convierte en una herramienta de decisión, y no en una demostración larga, son sus **criterios de salida** (*exit criteria*): los umbrales que, medidos al final, dicen si el caso pasa a producción. Se escriben antes de empezar, con su número, y los firma el patrocinador. Si se escriben al final, siempre se cumplen: se eligen mirando los resultados.

Los criterios de salida cubren cuatro preguntas, y cada una sale de un sistema:

- **¿Lo usan?** La adopción: qué parte de los reclamos del grupo piloto se respondió con un borrador. Sale del sistema de tickets.
- **¿Está bien?** La calidad: qué parte de los borradores se envió con cambios menores, según una revisión de una muestra. Sale de la evaluación semanal con el conjunto de oro y de la revisión de muestras.
- **¿Ahorra?** La eficiencia: minutos por respuesta, comparados con la línea base de 11 minutos. Sale de los tiempos del sistema de tickets.
- **¿Es seguro?** Los incidentes: borradores con datos de otro cliente, respuestas sin fuente, quejas. Se mide con el registro de auditoría y el canal de reportes. Es una **métrica de resguardo** (*guardrail metric*): no dice si el caso es bueno, dice si hay que detenerlo.

Todo eso se escribe en la **carta del piloto** (*pilot charter*), una página que es la continuación del caso de negocio:

```
PILOTO: Borradores de respuesta a reclamos escritos
Dueña: jefa del equipo de reclamos · Patrocinadora: directora de operaciones
Grupo: 10 agentes voluntarios del equipo de reclamos
Comparación: los otros 20 agentes del mismo equipo
Fechas: semanas 1 a 8 (meses 3 y 4) · Decisión: comité de fin del mes 4

Criterios de salida (todos deben cumplirse):
  Adopción  ≥ 60 % de los reclamos del grupo responden con borrador
  Ahorro    ≥ 3 minutos por respuesta frente a la línea base de 11
  Calidad   ≥ 80 % enviados con cambios menores (muestra de 50 por semana)
Umbral de parada (detiene el piloto en cualquier semana):
  1 borrador con datos de otra cuenta enviado a un cliente

Si sigue: se libera el resto de la inversión y se despliega por anillos
Si se cierra: se apaga la función, se escribe lo aprendido
             y el equipo pasa al caso 3
```

Fíjate en el **grupo de comparación** (*control group*): los 20 agentes del mismo equipo que no usan el borrador durante esas ocho semanas. Sirve para separar el efecto de la IA de todo lo demás que cambia al mismo tiempo. Si en esas semanas entra un nuevo tipo de reclamo más fácil, los tiempos bajan en los dos grupos; la diferencia entre ellos es lo que se le puede atribuir al borrador. Cómo leer esas diferencias está en el capítulo 12.

*Diagrama: **Un piloto con y sin criterio de salida.** Dos líneas de tiempo de doce meses. Arriba, un piloto sin criterios: empieza, se extiende «un mes más» tres veces, cambia de dueño y sigue en prueba al final del año, con un costo que se acumula mes a mes. Abajo, el piloto con carta: ocho semanas, una decisión en el comité y tres salidas posibles (seguir, ajustar o cerrar), cada una con lo que pasa después. La barra gris al pie de cada línea es el costo acumulado.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html#11-diagrama-1))

### Práctica (en el navegador): ¿Pasó el piloto? Una hoja de cálculo con sus criterios

Vas a calcular los tres criterios de salida del piloto de borradores con datos inventados de los diez agentes del grupo piloto. Sirve cualquier hoja de cálculo en línea.

1. Copia este bloque y pégalo en la celda A1. Si queda en una sola columna, usa «Dividir texto en columnas» con la coma como separador.

```
Agente,Reclamos,ConBorrador,MinutosPromedio,MuestraRevisada,CambiosMenores
A01,210,180,6.9,5,5
A02,190,150,7.4,5,4
A03,205,40,10.6,5,3
A04,220,190,6.8,5,5
A05,180,150,7.2,5,4
A06,200,170,7.0,5,4
A07,195,60,10.1,5,4
A08,215,185,7.1,5,5
A09,185,160,7.3,5,4
A10,200,170,6.9,5,5
```

2. En H2, la adopción del grupo: `=SUMA(C2:C11)/SUMA(B2:B11)` (en una hoja en inglés, `=SUM(C2:C11)/SUM(B2:B11)`). Dale formato de porcentaje.
3. En H3, el ahorro en minutos frente a la línea base de 11, ponderado por reclamos: `=11-SUMAPRODUCTO(B2:B11;D2:D11)/SUMA(B2:B11)` (en inglés, `=11-SUMPRODUCT(B2:B11,D2:D11)/SUM(B2:B11)`).
4. En H4, la calidad: `=SUMA(F2:F11)/SUMA(E2:E11)` (en inglés, `=SUM(F2:F11)/SUM(E2:E11)`).
5. Compara cada valor con su criterio: 60 %, 3 minutos y 80 %. Después borra las filas de A03 y A07 y mira cómo cambian los tres números.

**Qué observar:** el grupo cumple los tres criterios (adopción cerca del 73 %, ahorro de unos 3,3 minutos y calidad del 88 %), pero dos agentes casi no usan el borrador y tiran el promedio hacia abajo. Sin ellos, la adopción sube al 85 % y el ahorro a casi 4 minutos, y es tentador sacarlos «porque no cuentan». No se sacan: en producción también habrá personas que lo usen poco, y los criterios se miden sobre todo el grupo que se acordó. Lo que sí corresponde es preguntarles por qué no lo usan: es la mejor fuente de ajustes. Si tu hoja usa coma como separador de argumentos, cambia los punto y coma; si no reconoce el punto decimal de la columna D, cámbialo por coma.

## El plan de 30, 60 y 90 días de un caso

Un caso no pasa de «aprobado» a «en producción» de un salto. Entre los dos hay un plan corto, en tres tramos de un mes, que sirve para casi cualquier caso de los niveles 1 a 3. Cada tramo termina con algo que se puede mostrar y con una pregunta que se responde con datos.

*Diagrama: **El plan de 30, 60 y 90 días.** Tres columnas, una por tramo, con lo que se construye (arriba), lo que se mide (en el medio) y la puerta del final (el rombo). El día 30 la pregunta es si funciona con datos reales; el día 60, si lo usan y ahorra; el día 90, si puede operar sin el equipo que lo construyó. Debajo, en gris, lo que corre todo el tiempo: el conjunto de oro cada semana, el registro de cada pedido y el costo por caso en la pasarela.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html#11-diagrama-2))

- **Días 1 a 30: funcionar.** Conectar el caso con sus fuentes (la base de conocimiento, el sistema de tickets), escribir las instrucciones en el repositorio con su versión, correr el conjunto de oro y entregarlo a un grupo de 5 a 15 personas. La pregunta del día 30: ¿responde bien con datos reales, no con los de la demostración?
- **Días 31 a 60: medir.** El grupo trabaja con el caso todos los días. Se mide la adopción, la calidad y el ahorro contra la línea base y el grupo de comparación; cada semana se ajustan las instrucciones y se agregan documentos que faltaban, siempre pasando por el conjunto de oro antes de publicar. La pregunta del día 60: ¿cumple los criterios de salida? Para los casos de nivel 1, casi siempre se decide aquí.
- **Días 61 a 90: operar.** Se prepara lo que pide producción: soporte (quién atiende cuando falla), monitoreo con alertas, el procedimiento de vuelta atrás escrito, la formación del resto de los usuarios y el traspaso del equipo que construyó al que opera. La pregunta del día 90: ¿puede seguir funcionando si el equipo del centro de excelencia se va a otro caso?

En la empresa ficticia, el piloto de borradores corrió las ocho semanas de los meses 3 y 4 y llegó al comité con estos números: adopción del 74 %, ahorro de 3,6 minutos (no los 4 del caso de negocio, pero por encima del umbral de 3), 88 % de borradores enviados con cambios menores y ningún incidente de datos de otra cuenta. El comité decidió seguir y liberó el resto de la inversión. Los 3,6 minutos reemplazaron a los 4 en el caso de negocio: el valor esperado bajó un poco y el comité lo prefirió así, porque ahora era un dato medido y no un supuesto.

## Simular, aprobar y después automatizar

Los casos de nivel 1 generan texto que una persona lee antes de usarlo. Los de nivel 3 **actúan**: escriben en un sistema, mueven una cita, emiten un reembolso. Para esos, el piloto tiene una pieza más: la IA se gana la autonomía por peldaños, como dice la política del capítulo 9.

> **Imagínalo así.** Un conductor que aprende con instructor no maneja solo el primer día. Primero va de copiloto y dice en voz alta lo que haría («ahora freno», «ahora giro»), sin tocar los pedales. Después maneja con el instructor al lado y un freno de su lado del auto. Recién cuando lleva semanas sin que el instructor tenga que frenar, sale solo, y aun así le revisan el registro de vez en cuando.

Los tres peldaños del piloto de un caso que actúa son:

1. **Simular.** La IA propone la acción y nada se ejecuta. A este modo se le llama **modo sombra** (*shadow mode*): el caso corre en paralelo al proceso real, ve los mismos pedidos y registra lo que habría hecho, mientras las personas siguen trabajando como siempre. Al final de cada día se comparan las dos columnas: lo que hizo la persona y lo que habría hecho la IA. Es la forma más barata de encontrar errores, porque ninguno llega a un cliente.
2. **Aprobar cada acción.** La IA prepara la acción completa y una persona la aprueba o la rechaza con un clic. Solo al aprobar, el sistema la ejecuta. Lo que se mide aquí es qué parte se aprueba sin cambios y cuánto tarda la aprobación.
3. **Automatizar con vigilancia.** Para el tipo de acción que demostró ser confiable, la IA actúa sola y una persona revisa una muestra y puede detenerla. Las acciones de otros tipos siguen pidiendo aprobación.

La tecnología de esta secuencia es concreta. La IA no toca el sistema de órdenes directamente: llama a una **herramienta** (*tool*), una función con un formato definido («reprogramar orden: número, fecha nueva, franja horaria») que la plataforma expone, muchas veces con el **protocolo de contexto de modelos** (*Model Context Protocol*, MCP), una norma abierta para conectar modelos con sistemas. Entre la IA y la herramienta hay un **orquestador** (*orchestrator*): el programa que guarda el estado de cada pedido, decide si la acción necesita aprobación según el peldaño del caso, espera la respuesta de la persona y recién entonces llama a la API. El peldaño en el que está cada tipo de acción es una configuración del orquestador, no una promesa: cambiarlo es un cambio con versión, aprobado por el comité.

*Diagrama: **Una reprogramación de visita en los tres peldaños.** Los participantes están arriba y el tiempo corre hacia abajo. ① El cliente pide cambiar su visita por el chat; ② el asistente consulta la disponibilidad en el sistema de órdenes (solo lectura); ③ el orquestador recibe la propuesta y mira el peldaño del caso. En modo sombra, ④ guarda la propuesta en el registro y el coordinador hace el cambio a mano, como siempre. Con aprobación, ⑤ el orquestador envía la propuesta al coordinador; ⑥ el coordinador aprueba; ⑦ el orquestador llama a la API de órdenes; ⑧ el cliente recibe la confirmación. Automático, el paso ⑤ y el ⑥ desaparecen para los cambios simples. A la derecha, las fases: entender, proponer, aprobar, ejecutar y registrar.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html#11-diagrama-3))

En la empresa ficticia, la reprogramación de visitas es el caso 5 del portafolio, la única apuesta del año. Tuvo que esperar a que sistemas terminara la API de órdenes de trabajo, al final del mes 6. En el mes 7 corrió en modo sombra: los coordinadores descubrieron que la IA proponía franjas en las que el técnico tenía que cruzar la ciudad dos veces, y se agregó la distancia a la herramienta de disponibilidad. En el mes 8 pasó a aprobar cada reprogramación. En el mes 9, después de cuatro semanas con el 95 % de las propuestas aprobadas sin cambios, las reprogramaciones simples (para el mismo día o el siguiente, dentro de la misma zona) pasaron a aprobación por muestra; las que cambian de zona o de semana siguen pidiendo aprobación una por una.

## Despliegue gradual: un grupo, un área, toda la empresa

Cuando un piloto cumple sus criterios, la tentación es encenderlo para todos al día siguiente. Pero diez agentes voluntarios no son noventa agentes con distintos turnos, experiencias y tipos de reclamo. Lo que funcionó con unos puede fallar con otros, y si falla para todos a la vez, el daño es grande y la vuelta atrás, urgente.

El **despliegue gradual** (*phased rollout*) enciende el caso por **anillos** (*rings*): círculos de usuarios cada vez más amplios, con una puerta entre uno y otro. El primer anillo, pequeño, funciona como un **canario** (*canary release*), por los canarios que los mineros bajaban a la mina para detectar gases antes de que afectaran a las personas: si algo sale mal, se nota ahí primero.

*Diagrama: **El despliegue por anillos de los borradores.** Cuatro anillos concéntricos, del centro hacia afuera: el grupo piloto (10 agentes), el equipo de reclamos completo (30), todo atención (90) y, en el anillo exterior punteado, otras áreas que podrían usar la misma función en el año 2. Sobre cada salto, la puerta: qué métricas deben mantenerse y durante cuánto tiempo. A la derecha, el interruptor de la bandera de función: un cambio de configuración que apaga el caso para un anillo sin tocar a los demás.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html#11-diagrama-4))

La pieza técnica que lo hace posible es la **bandera de función** (*feature flag*): un interruptor en la configuración que decide, usuario por usuario, si ve la función nueva. La aplicación pregunta a la bandera antes de mostrar el botón «Proponer borrador»; la bandera responde según el anillo de esa persona. Pasar de un anillo al siguiente es cambiar un porcentaje o una lista, sin publicar código. Y apagar el caso para todos, si aparece un incidente grave, toma segundos. Hay productos del mercado para manejar banderas (LaunchDarkly, Unleash o Flagsmith, por ejemplo, este último y Unleash también de código abierto), y muchas plataformas las traen incluidas.

### Práctica (en la terminal): Cómo decide una bandera de función quién entra al anillo

Las herramientas de banderas reparten a las personas en anillos con una función de resumen (*hash*): convierten el identificador de cada persona en un número del 0 al 99 y encienden la función a quienes caen por debajo del porcentaje. Vas a hacer lo mismo con treinta agentes inventados. Abre la terminal (PowerShell en Windows; Terminal en macOS y Linux) y ejecuta una línea a la vez.

```
# Windows (PowerShell)
$ids = 1..30 | ForEach-Object { "agente-{0:D3}" -f $_ }
$md5 = [System.Security.Cryptography.MD5]::Create()
$ids | ForEach-Object { $h = $md5.ComputeHash([Text.Encoding]::UTF8.GetBytes("borradores:" + $_)); [pscustomobject]@{ id = $_; cubeta = ([BitConverter]::ToUInt32($h,0) % 100) } } | Where-Object { $_.cubeta -lt 33 }

# macOS y Linux
python3 -c "import hashlib; [print(i, b) for i in ['agente-%03d'%n for n in range(1,31)] for b in [int.from_bytes(hashlib.md5(('borradores:'+i).encode()).digest()[:4],'little')%100] if b<33]"
```

1. La última línea muestra los agentes que caen en el anillo del 33 %, con su número de cubeta. Cuenta cuántos son.
2. Vuelve a ejecutarla. Anota si la lista cambió.
3. Cambia `33` por `66` y ejecútala otra vez. Fíjate si los agentes de la primera lista siguen dentro.
4. Cambia `borradores:` por `manuales:` y ejecútala de nuevo con 33.

**Qué observar:** con 33 entran 12 de los 30 agentes, cerca de un tercio pero no exacto, porque el reparto es al azar. La lista no cambia entre ejecuciones: cada persona cae siempre en la misma cubeta, así que nadie entra y sale del caso de un día para otro. Al subir a 66, todos los del primer anillo siguen dentro y se suman otros: el anillo crece sin sacar a nadie. Con otro nombre de caso, el reparto es distinto, para que no sean siempre las mismas personas las que prueban todo primero. Los dos sistemas dan la misma lista porque usan la misma función de resumen.

Cada puerta entre anillos tiene su criterio, más simple que el del piloto: las métricas del anillo anterior se mantienen durante un tiempo acordado. En la empresa ficticia, los borradores pasaron al equipo de reclamos completo en el mes 5 y a los 90 agentes de atención en el mes 6, con una condición en cada salto: que la calidad no bajara del 80 % y que el ahorro no cayera por debajo de 3 minutos durante dos semanas seguidas. En el segundo anillo la calidad bajó al 79 % una semana, por los reclamos de un producto nuevo que no estaba en la base de conocimiento; se agregaron sus documentos y se esperó otra semana antes de abrir el tercero.

> **Un caso real.** **Un despliegue gradual que dejó medir.** Un estudio académico publicado en 2023 por investigadores de Stanford y del MIT siguió a más de 5.000 agentes de soporte de una empresa de software que incorporó un asistente de IA que sugería respuestas. La empresa no lo encendió para todos a la vez: lo fue habilitando por grupos a lo largo de varios meses. Eso permitió comparar, en el mismo periodo, a quienes ya lo tenían con quienes todavía no. El resultado promedio fue un 14 % más de casos resueltos por hora, pero muy desigual: los agentes nuevos o con menos experiencia mejoraron mucho más que los más experimentados, que casi no cambiaron. El despliegue gradual no solo bajó el riesgo: produjo la medición que un encendido general nunca habría dado.

## Seguir, ajustar o cerrar: la decisión al final del piloto

El día de la decisión, el comité tiene tres salidas, y las tres son buenas si se toman con datos:

- **Seguir.** Se cumplen los criterios de salida. El caso pasa a producción, se libera la inversión que estaba condicionada y empieza el despliegue por anillos.
- **Ajustar.** Algunos criterios se cumplen y otros no, y hay una causa identificada que se puede corregir: faltan documentos, el tono de las respuestas no gusta, la aprobación tarda demasiado. Se corrige y se repite el tramo de medición con una fecha nueva, una sola vez. Un caso que se ajusta dos veces sin cumplir es un caso que se cierra.
- **Cerrar.** Los criterios no se cumplen y no hay una causa que se pueda corregir en poco tiempo, o el problema dejó de existir. Se apaga la función, se escribe lo aprendido en el registro de casos y el equipo pasa a otro caso del portafolio.

La salida que más cuesta es la tercera, por una trampa conocida: el **costo hundido** (*sunk cost*). Ya se gastaron meses y dinero, y cerrar parece desperdiciarlos. Pero ese dinero ya no vuelve de ninguna forma; lo único que se decide es si se gasta más. Un comité que nunca cierra un piloto no está midiendo: está acumulando demostraciones.

> **Laboratorio interactivo: El piloto en su día 90**
>
> Elige uno de los tres pilotos de una empresa genérica y mira sus métricas al final del plazo, comparadas con sus criterios de salida y su umbral de parada. Decide seguir, ajustar o cerrar, y mira qué pasó en los seis meses siguientes con tu decisión y con las otras dos. La lectura explica qué señal de las métricas pesaba más.
>

>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html#11-lab-2

En la empresa ficticia, la decisión difícil del año fue el piloto de recordatorios de cobranza (nivel 2), en los meses 5 y 6: el pago subió dos puntos frente al grupo de comparación, no los cinco de la meta, y las quejas por el tono pasaron el umbral de parada. Había una causa clara, mensajes demasiado insistentes con clientes que casi siempre pagaban a tiempo, así que el comité decidió ajustar: plantillas nuevas con tres tonos según el historial de pago, otra prueba en el mes 8 y producción en el mes 9. Cómo se leyeron esos números está en el capítulo 12.

## El plan de doce meses: base, nivel 1, nivel 2, nivel 3 y piloto de nivel 4

Juntando los casos del portafolio, el plan del año tiene una forma que se repite en casi todas las empresas que suben la escalera del capítulo 2: **la base** en los meses 1 y 2 (datos, política, pasarela, conjuntos de oro y línea base, sin casos todavía); **nivel 1** desde el mes 3, donde se forma el hábito y se aprende a medir, con el primer **nivel 2** hacia el final del semestre; **nivel 3** en los meses 7 a 9, cuando hay una API y un proceso escrito; y un **piloto de nivel 4** al final, no para tenerlo en producción en el año, sino para saber si el año 2 puede apostar por él.

Lo que ordena el plan no son las ganas de cada área sino las **dependencias** (*dependencies*): un caso no puede empezar antes de que esté listo lo que necesita. La base de conocimiento antes que los borradores y la búsqueda en manuales; la API de órdenes antes que la reprogramación; un caso de nivel 3 funcionando antes que un agente de nivel 4. Y el centro de excelencia tiene cuatro personas: si todo se pone en el mismo trimestre, no da abasto.

> **Laboratorio interactivo: Arma el plan de doce meses**
>
> Ubica las bases y los casos del portafolio de la empresa ficticia en los cuatro trimestres del año (o déjalos para el año 2) con los botones de cada tarjeta. El tablero marca en rojo las dependencias que se rompen y con borde punteado las que quedan justas, la barra de cada trimestre muestra la carga del centro de excelencia (15 por trimestre) y la lectura cuenta cuántos procesos cambiados tendrá la empresa al mes 12 y cuántos meses de beneficio suma el año.
>
> Se usa en la página: https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html#11-lab-1

## Los doce meses de la empresa ficticia, uno por uno

Con el laboratorio en mente, este es el plan que la empresa ficticia aprobó en el mes 2 y lo que pasó al ejecutarlo. Las decisiones del comité están en la columna de la derecha.

*Diagrama: **Los doce meses de la empresa ficticia.** Las columnas son los meses y las filas, los frentes: la base, los casos de nivel 1, el nivel 2, el nivel 3 y el piloto de nivel 4. Cada barra es un caso, con su color según el peldaño en que está (piloto o modo sombra, aprobación, producción); los rombos son las decisiones del comité. La flecha fina marca la dependencia que más pesó: la reprogramación no empieza hasta que la API de órdenes está lista. La barra larga del nivel 1, la base de conocimiento, sostiene los borradores y la búsqueda en manuales, que empiezan cuando ella ya está en producción.* ([ver el diagrama](https://aaramirez.github.io/adopcion-de-ia/11-pilotos-que-escalan.html#11-diagrama-5))

| Mes | Qué pasa | Decisión |
|---|---|---|
| 1 | Base: dueños de documentos, clasificación de datos, pasarela con SSO y registro, línea base de los KPI | — |
| 2 | Se firma la política; se abre el asistente general aprobado para todos; conjuntos de oro de los dos primeros casos | El comité aprueba el plan del año |
| 3 | La base de conocimiento con fuentes entra en producción para atención; empieza el piloto de borradores con 10 agentes; sistemas empieza la API de órdenes | — |
| 4 | Sigue el piloto de borradores; empieza el piloto de búsqueda en manuales con 15 técnicos de una zona | Borradores: **seguir** (74 %, 3,6 min, 88 %) |
| 5 | Borradores para los 30 del equipo de reclamos; piloto de recordatorios de cobranza con 2.000 clientes y su grupo de comparación | Búsqueda en manuales: **seguir** |
| 6 | Borradores para los 90 agentes; búsqueda en manuales para los 120 técnicos; la API de órdenes queda lista; revisión de mitad de año | Recordatorios: **ajustar** (tono y quejas) |
| 7 | Reprogramación de visitas en modo sombra; se reescriben las plantillas de cobranza | — |
| 8 | Reprogramación con aprobación de cada una; vuelven los recordatorios ajustados; empieza el asistente de técnicos en el celular | — |
| 9 | Reprogramaciones simples con aprobación por muestra; recordatorios en producción; asistente de técnicos para todos | Reprogramación simple: **subir un peldaño** |
| 10 | Piloto de nivel 4: el agente de avería masiva corre en modo sombra en una zona, con un revisor del centro de operaciones | — |
| 11 | Sigue el modo sombra; se ajustan sus límites de gasto y las acciones que puede proponer | — |
| 12 | El agente pasa a aprobar cada acción; se repite el diagnóstico; se arma el plan del año 2 | Agente: **seguir en piloto** el año 2 |

Dos detalles explican por qué el año funcionó. El plan dejó holgura en el segundo semestre, y por eso el ajuste de los recordatorios no atrasó la reprogramación. Y los casos con más riesgo de cerrarse (el agente de cierre contable, el modelo propio para clasificar correos) se habían dejado fuera en el capítulo 5.

> **En la práctica.** **El agente que no pasó a producción, a propósito.** En el mes 12, el agente de avería masiva completaba bien siete de cada diez avisos en modo sombra, justo la meta de nivel 4, pero el revisor del centro de operaciones encontró que en dos ocasiones había propuesto visitas a clientes que no estaban en la zona afectada. El líder del centro de excelencia propuso pasarlo a producción con aprobación de cada acción; la directora de operaciones prefirió dejarlo como piloto en el año 2, con aprobación de cada acción y un objetivo de tres meses sin errores de zona antes de volver a discutirlo. Es la decisión que deja este capítulo: escalar lo que demostró su valor y darle al resto un criterio y una fecha, no un «más adelante».

## La idea clave

Un piloto sin criterio de salida no termina: se queda como demostración para siempre. El que escala tiene una carta firmada antes de empezar (grupo, fechas, criterios, umbral de parada), un plan de 30, 60 y 90 días que termina con algo que opera sin sus constructores, una secuencia de simular, aprobar y automatizar para los casos que actúan, y un despliegue por anillos con una bandera que lo apaga en segundos. Ordenados por sus dependencias, esos pilotos forman el plan del año: base, nivel 1, nivel 2, nivel 3 y un piloto de nivel 4.

## Pruébate

### Pruébate

- **¿Por qué los criterios de salida se escriben antes de empezar el piloto y no al final?**
  Respuesta: Porque si se escriben al final se eligen mirando los resultados y siempre se cumplen. Escritos antes y firmados por el patrocinador, son una regla de decisión y no una justificación.
- **¿Para qué sirve el grupo de comparación de un piloto?**
  Respuesta: Para separar el efecto de la IA de todo lo demás que cambia en el mismo periodo. Si los tiempos bajan en los dos grupos, la diferencia entre ellos es lo que se le puede atribuir al caso.
- **¿Qué es el modo sombra y por qué es el primer peldaño de un caso que actúa en los sistemas?**
  Respuesta: Es correr el caso en paralelo al proceso real, registrando lo que haría sin ejecutar nada mientras las personas trabajan como siempre. Encuentra los errores sin que ninguno llegue a un cliente.
- **¿Qué hace una bandera de función en un despliegue por anillos?**
  Respuesta: Decide, persona por persona, si ve la función nueva. Permite pasar de un anillo al siguiente cambiando una configuración y apagar el caso para todos en segundos si aparece un incidente.
- **¿Cuándo conviene ajustar en lugar de seguir o cerrar?**
  Respuesta: Cuando algunos criterios se cumplen y otros no, y hay una causa identificada que se puede corregir pronto. Se corrige y se mide una vez más; si vuelve a fallar, se cierra.
- **¿Por qué el piloto de nivel 4 va al final del año y no al principio?**
  Respuesta: Porque depende de lo anterior: necesita la base de conocimiento, sistemas con API, un caso de nivel 3 funcionando y un equipo que ya sabe evaluar y operar. Sin eso, un agente actúa sobre datos y sistemas que no están listos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el efecto Hawthorne y por qué puede inflar los resultados de un piloto con voluntarios?
   Pista: busca los estudios de la planta Hawthorne de Western Electric.
2. ¿Cuántas personas hacen falta en un piloto para distinguir un ahorro de 3 minutos de la variación normal entre agentes?
   Pista: busca «tamaño de muestra» y «potencia estadística».
3. ¿Qué es una clave de idempotencia y por qué importa cuando una automatización reintenta una llamada a una API?
   Pista: busca «idempotency key».
4. ¿En qué se diferencia un despliegue azul-verde (*blue-green deployment*) de un despliegue canario?
5. ¿Qué es el método de la ruta crítica (*critical path method*) y cómo encuentra las tareas que no pueden atrasarse en un plan?

## Para saber más

### Para saber más

- [Generative AI at Work, NBER](https://www.nber.org/papers/w31161) · el estudio de los agentes de soporte, en inglés
- [Canarying releases, libro de SRE de Google](https://sre.google/workbook/canarying-releases/) · cómo se hace un despliegue canario, en inglés
- [Feature Toggles, Martin Fowler](https://martinfowler.com/articles/feature-toggles.html) · los tipos de banderas de función, en inglés
- [Aplicaciones con IA: cómo se construye cada nivel](https://aaramirez.github.io/aplicaciones-con-ia/temario.html) · curso del sitio
