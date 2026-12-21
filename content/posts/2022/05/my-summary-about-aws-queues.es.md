---
title: "Mi resumen sobre las colas de AWS"
date: 2022-05-29T12:40:26+02:00
draft: false
tags: ["aws", "queue"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Dudé si escribir este post porque AWS evoluciona muy rápido y seguramente quedará obsoleto enseguida. Por eso añado la documentación de AWS: tómate tu tiempo para consultar la documentación oficial y confirmar lo que cuento (y, si puedes, escríbeme un mensaje para que lo actualice si hace falta).

## SQS
AWS SQS es una cola simple 1:1, es decir, entrega mensajes de A a B.
* Es un servicio de tipo pull: SQS guarda el mensaje y espera a que el consumer lo extraiga.
  * El periodo de retención es de 14 días
* Hay dos tipos definidos
  * Standard
  * FIFO (orden garantizado)

### Usos

* Genial para desacoplar y para usar con Lambda. Si tenemos muchas colas, quizá EventBridge sea una mejor opción.
* Es mejor usar colas para la comunicación interna entre microservicios (entre Lambdas) y EventBridge para la comunicación externa de los microservicios.
* Para conectar dos sistemas con distinta capacidad de throughput: la cola le facilita la vida al receptor. Por ejemplo, al conectar un servicio nuevo con un servicio legacy.
* Para procesos por lotes (batch)
  * recibir votos -> SQS -> contar votos

### Documentación
[Documentación oficial](https://aws.amazon.com/sqs/)

## SNS
Servicio de mensajería pub/sub totalmente gestionado.
* De 1 a muchos: uno publica el mensaje y muchos pueden suscribirse y consumirlo.
* Servicio de tipo push: los mensajes se empujan hacia el consumer y no pueden quedarse en la cola.
* Filtrado de mensajes: para reducir la cantidad de mensajes que consumes.

### Usos
* Patrón Fan Out: como SNS empuja el mensaje al consumer, podemos poner una SQS como consumer y así el consumer puede extraer el mensaje de la SQS.
  * SNS -> SQS -> consumer.
* Permite paralelizar tareas
* Colas distintas para todos los servicios suscritos al topic
* Aplicaciones orientadas a eventos: servicios que escuchan a otros servicios
* Enviar correos electrónicos, SMS, etc.

### Documentación
[Documentación oficial](https://aws.amazon.com/sns/)

## Amazon EventBridge
Bus de eventos serverless para conectar aplicaciones con datos de varias fuentes. 
* De muchos a muchos: varias fuentes pueden generar mensajes que pueden ser consumidos por varios consumers
* Bus de eventos
* No es el de mayor throughput
* Basado en filtros (reglas):
* Servicio de tipo push: los mensajes se empujan hacia el consumer y no pueden quedarse en la cola.
* Los eventos pueden ser de AWS, de terceros o personalizados

### Usos
* Desacoplar microservicios
* Aplicaciones orientadas a eventos
* Recibir eventos de otras cuentas de AWS
* Integrar con muchos proveedores SaaS que pueden conectarse a EventBridge

### Documentación
[Documentación oficial](https://docs.aws.amazon.com/eventbridge)

## Kinesis
Alto throughput para streams de datos en tiempo real
* De muchos a muchos: varias fuentes pueden generar mensajes que pueden ser consumidos por varios consumers
* El mayor throughput
* Se almacenan y se pueden reproducir (7 días)

### Usos
* Ingerir muchísimos datos y análisis en tiempo real
* Los videojuegos generan toneladas de eventos, así que normalmente envían petabytes de datos para que los creadores del juego puedan analizar el comportamiento y el uso de los jugadores y mejorar el juego

### Documentación
[Documentación oficial](https://docs.aws.amazon.com/kinesis)

## Documentación no oficial
Hay un montón de documentos y vídeos sobre este tema; este me gusta:
* https://www.youtube.com/watch?v=Id2IVs1f7S0

---
Si encuentras algún error o quieres ayudarme a mejorar este artículo, por favor [comenta en la pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/6).
