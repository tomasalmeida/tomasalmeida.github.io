---
title: "El problema, el cliente y el dolor"
date: 2026-12-20T12:00:00+01:00
draft: false
tags: ["engineering", "product-thinking", "ai"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Muchas de las conversaciones que tengo sobre Kafka empiezan por una solución. Alguien pregunta cómo aumentar el número de particiones, o si un topic puede conservar sus registros durante un año, o cuántos brokers añadir. Normalmente, mi respuesta a estas preguntas es otra pregunta: ¿qué quieres conseguir y quién está esperando por ello?

Suena a intento de esquivar el tema, a ganar tiempo, y a veces lo es, pero en el fondo no. De verdad creo que es lo más útil que puedo hacer. Dar los comandos o las explicaciones es fácil; entender el problema real es mucho más difícil.

![Del caos al éxito: un desarrollador con la cabeza enredada habla con la cliente, le enseña un prototipo, itera y entrega un resultado que la hace feliz](/posts/2026/12/think-before-the-code/think-before-the-code.jpg)

## El problema y lo que propongo

**El problema.** El código es barato ahora. Con un asistente de IA puedo tener una implementación funcionando en minutos, así que parar a pensar antes parece una pérdida de tiempo. Es más fácil pedir código y ver qué pasa. El resultado es que nos saltamos la parte difícil: entender el problema. Construimos rápido, pero quizá construimos lo que no toca, para una persona con la que nunca hemos hablado. El coste no desapareció. Se movió de escribir el código a revisarlo, ejecutarlo y arreglar una solución que nadie necesitaba.

> Cuando un asistente no sabe lo que queremos, adivina, y la suposición suena muy segura de sí misma.

### Las preguntas

Antes de hablar de soluciones, respondemos a tres preguntas, en este orden:

1. ¿Cuál es el dolor y por qué duele? Se trata del problema, no de cómo resolverlo.
2. ¿Quién tiene este dolor? Este es nuestro cliente, una persona real con la que podemos hablar.
3. ¿Qué lo haría feliz? ¿Cómo sabría que el dolor ha desaparecido?

Solo después buscamos una solución. Entonces, fallar rápido: pon a prueba tus dudas con el experimento más barato que encuentres y decide antes de empezar qué resultado te haría parar. El código barato lo hace fácil, y eso es bueno. Pero un experimento rápido solo ayuda si sabemos para qué problema es.

## Una historia de fracaso

Estaba diseñando una herramienta interna y el diseño no funcionaba. Probé varias ideas y ninguna me convencía. Tardé demasiado en entender por qué: no sabía quién iba a usar los datos ni qué iba a hacer con ellos.

Sin eso, cada decisión era una suposición. ¿Los datos debían ser detallados o resumidos? ¿Debía calcularlos en el backend o en el frontend? ¿Qué campos importan? Un usuario real puede responder a estas preguntas. Uno imaginario, no. Yo estaba mejorando una solución para un problema que no había escrito.

La solución no fue un mejor diseño. Tuve que encontrar a las personas que iban a usar los datos y preguntarles qué necesitaban. Después de eso, la mayoría de las dudas de diseño se respondieron fácilmente. Simplemente no conocía el dolor real.

### Entender el dolor, no la solución

«Reducir la huella de Kafka» es una petición de solución. En [Reducir la huella de Kafka](/es/posts/2026/09/reducing-kafka-footprint/) escribí que esta pregunta aparece cuando un clúster está creciendo, cuando un equipo de plataforma revisa la capacidad o cuando una arquitectura tiene que ser más eficiente. Son dolores diferentes. Cada uno necesita una respuesta distinta, y ninguno trata del propio Kafka.

Por eso intento entender primero el dolor. ¿Qué no funciona hoy? ¿Por qué importa? ¿Qué cuesta: dinero, tiempo, riesgo o la paciencia de alguien? Si no puedo explicar por qué duele, no estoy listo para hablar de soluciones. Lo mismo pasa con una petición como «añadir más particiones» o «conservar los datos durante un año».

## ¿Quién es tu cliente?

Uso la palabra «cliente» en un sentido amplio. Nadie tiene que pagar. Es la persona que va a usar, leer u operar lo que construyes, o a quien le van a llamar de madrugada por su culpa.

En mi herramienta interna, los clientes eran las personas que usaban los datos, y nunca les puse nombre. Para un equipo de plataforma, el cliente es el desarrollador que crea un topic y muchas veces no puede ver el coste de esa decisión. Escribí sobre esta brecha en el post de la huella. Es un problema de cliente antes que un problema técnico. Para un test, el cliente es la persona que lee el mensaje de fallo en un pipeline seis meses después.

Cuando nombras al cliente, dos cosas se vuelven más fáciles. Puedes preguntarle qué necesita. Suena obvio, pero nos lo saltamos todo el tiempo. Y puedes decir que no, porque una funcionalidad que ninguna persona real necesita suele ser una funcionalidad que nadie va a usar.

A veces elijo a la persona equivocada. No pasa nada. Es más barato descubrirlo pronto que después del lanzamiento.

## ¿Qué lo haría feliz?

La última parte es la que más olvidamos. Una vez que conocemos el dolor y quién lo tiene, preguntamos cómo sabría que está resuelto. ¿Qué vería o sentiría? ¿Qué dejaría de hacer?

En mi herramienta interna, la respuesta vino de las personas que usaban los datos, no de mí. Para un clúster de Kafka que está creciendo, la respuesta podría ser una factura más baja, más capacidad libre o menos alertas. Son resultados distintos, y una buena solución para uno puede ser inútil para otro. Cuando podemos describir «feliz» antes de empezar, también podemos ver después si lo hemos conseguido. Lo escribimos en unas pocas frases, con las palabras del cliente, no con las nuestras.

«Feliz» no significa perfecto. El cliente no necesita la solución completa el primer día. Si reducimos el dolor un poco, ya es una victoria, y es mejor que una respuesta perfecta que llega tarde. Entonces volvemos a preguntar: ¿está mejor ahora? ¿Qué sigue doliendo?

> <a href="https://goalsandprogress.com/progress-over-perfection-practices/" target="_blank" rel="noopener noreferrer">Progreso por encima de la perfección</a> también nos mantiene honestos, porque cada pequeño paso le da al cliente la oportunidad de decirnos si vamos en la dirección correcta.

## Falla rápido, pero sabiendo en qué estás fallando

Fallar rápido es un buen consejo, pero es fácil usarlo mal. Si nadie entendió el problema, un fallo rápido enseña poco. El prototipo se rompió, pero ¿la idea era errónea o solo el prototipo?

### Cuándo fallar rápido
Una vez un cliente me hizo una pregunta y no estaba seguro de la respuesta. Yo también tenía mi propia duda. En lugar de discutirlo durante mucho tiempo, construí una demo para probarlo. Fue rápido, pude repetirlo muchas veces y el cliente quedó contento con el resultado. En ese caso no me equivoqué, mis suposiciones eran correctas. Pero habría sido igual de útil si me hubiera equivocado: un experimento pequeño y barato con una sola pregunta, y una respuesta que podía enseñar en lugar de discutir. Eso solo funcionó porque teníamos un problema real, un cliente claro y una idea clara de lo que el cliente quería conseguir.

> Antes de construir nada, decide qué resultado te haría parar. Es mucho más difícil ponerse de acuerdo en esto después de dos semanas de trabajo.

Fallar rápido también es una propiedad de los sistemas, no solo de los equipos. [KIP-937](/es/posts/2026/08/why-kip-937-is-important/) es un buen ejemplo. Un producer puede enviar un timestamp en nanosegundos en lugar de milisegundos, y un topic puede llenarse de registros fechados siglos en el futuro. Si el broker los acepta, el error queda oculto hasta que la retención deja de funcionar, y entonces alguien tiene que revisar semanas de datos hacia atrás. Si el broker rechaza el registro, el equipo del producer ve el error en el primer envío incorrecto, cerca de la línea que lo causó.

> Una advertencia. Fallar rápido significa cometer tus errores donde son baratos: una demo, un script, una rama temporal, una conversación. No significa publicar cosas rotas a toda velocidad y llamar lección al incidente.

## Reflexiones finales:

### Escribir código pronto está bien

No digo que nunca debas escribir código pronto. La demo de antes es código, y ayudó. Lo que importa es que era un experimento con una sola pregunta y estaba dispuesto a borrarlo. Borrar es la parte difícil. Cuando el código existe, la gente empieza a defenderlo.

No sé decir cuánta definición es suficiente antes de empezar. Unas pocas frases, un excalidraw, algún acuerdo son mis respuestas habituales, pero no estoy seguro de que funcione para todos los equipos ni para todos los tamaños de problema.

### Qué recordar

* El código es barato ahora, así que la parte difícil es entender el problema, no escribir la solución.
* Empieza por el dolor: qué duele y por qué importa. No empieces por la solución.
* Encuentra al cliente, una persona real a la que puedas preguntar.
* Describe qué significa «feliz» para él, con sus palabras. Reducir un poco el dolor ya es una victoria, y el progreso es mejor que la perfección.
* Falla rápido, pero solo cuando sepas qué estás probando. Decide antes de empezar qué resultado te haría parar.
* Escribir código pronto está bien si es un experimento con una sola pregunta y estás dispuesto a borrarlo.
