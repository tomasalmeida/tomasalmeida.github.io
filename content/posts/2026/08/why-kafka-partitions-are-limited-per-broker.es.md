---
title: "Por qué las particiones de Kafka están limitadas por broker"
date: 2026-08-25T12:00:00+02:00
draft: false
tags: ["kafka", "confluent"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Una pregunta habitual al diseñar un clúster de Kafka es: ¿cuántas particiones puede soportar un broker? No hay una respuesta única válida para todos los clústeres. Los topics de Kafka usan particiones para que los producers y los consumers puedan trabajar en paralelo. Pero cada partición también genera trabajo y estado en los brokers que la alojan. El límite práctico depende de los recursos del broker, del factor de replicación, de la versión de Kafka y de las necesidades operativas. Trata el número de particiones como un límite de capacidad operativa, no solo como una decisión de diseño lógico.

## Una partición es estado del broker

Una partición no es solo un número en los metadatos del topic. En un broker, cada réplica de una partición normalmente tiene:

* Un directorio de log con ficheros de segmentos e índices.
* Una entrada en los metadatos del broker y en el estado de las réplicas.
* Una tarea de replicación como líder o como follower.
* Actividad de red y de disco para producir, leer y replicar registros.
* Trabajo de recuperación tras un reinicio o un apagado no limpio.

Por tanto, un topic con muchas particiones consume más recursos del broker, incluso cuando el tráfico es bajo. Las particiones vacías siguen teniendo metadatos, ficheros y costes de ciclo de vida.

## La replicación multiplica el número

El número que realmente importa suele ser el de réplicas de particiones por broker, no solo el de particiones del topic.

Una estimación aproximada para todo el clúster es:

```text
partition replicas = topic partitions * replication factor
replicas per broker = partition replicas / broker count
```

Por ejemplo, un topic con 1.000 particiones y un factor de replicación de 3 crea 3.000 réplicas. En un clúster de seis brokers, eso son unas 500 réplicas por broker si la distribución es uniforme.

La distribución puede ser temporalmente desigual durante una reasignación, un mantenimiento de brokers o un fallo.

## KRaft mejora la escalabilidad del clúster, no el coste de las particiones

KRaft, por sí solo, no aumenta el número de particiones que un broker puede soportar. El límite por nodo sigue dependiendo de la memoria, el almacenamiento, los descriptores de fichero, la CPU y la capacidad de red del broker.

Lo que sí mejora KRaft es cómo gestiona Kafka los metadatos. Los controllers de KRaft guardan los metadatos del clúster en un log de metadatos replicado, que incluye topics, particiones y el estado de las réplicas. Esto elimina el camino de metadatos separado de ZooKeeper y puede hacer más eficientes la propagación de metadatos y la conmutación por error del controller.

Hay dos límites que tener en cuenta:

* El límite de particiones por nodo, que está condicionado por los recursos de cada broker.
* El límite de particiones de todo el clúster, que define la escala total del clúster de Kafka.

KRaft puede ayudar a que un clúster gestione más particiones a nivel de metadatos, pero el límite práctico sigue dependiendo de tener suficientes nodos. Dicho de otro modo, KRaft puede mejorar la gestión de metadatos, pero no hace que añadir particiones a un broker existente sea gratis.

## ¿Qué se vuelve caro?

### Memoria y metadatos

Kafka mantiene los metadatos de particiones y réplicas en los procesos del broker y del controller. El uso exacto de memoria depende de la versión de Kafka, de la configuración y de la carga de trabajo. Aun así, un número elevado de particiones implica más metadatos que cargar, propagar y gestionar.

### Descriptores de fichero y ficheros

Cada partición tiene directorios, segmentos de log y ficheros de índice. Un broker con muchas particiones puede necesitar muchos más descriptores de fichero y operaciones sobre el sistema de ficheros. Por eso los límites del sistema operativo y el rendimiento del directorio de logs importan al aumentar el número de particiones.

### Tiempo de recuperación

Tras reiniciar un broker, Kafka debe descubrir los logs y volver a poner las réplicas en servicio. Más particiones significan más estado de réplicas que cargar y más trabajo de recuperación. Un broker puede estar disponible mientras algunas réplicas aún se están recuperando, lo que deja el clúster con réplicas sin sincronizar (under-replicated) durante más tiempo.

### Elecciones de líder y trabajo del controller

Las particiones tienen líderes. Cuando un broker falla, Kafka debe reasignar el liderazgo de las particiones afectadas. Un fallo que afecte a miles de líderes genera más cambios de metadatos y más actividad de clientes que otro que afecte a pocas particiones.

### Replicación y rebalanceo

El tráfico de replicación depende del volumen de datos, pero el número de particiones añade sobrecarga de planificación y de contabilidad. Mover muchas réplicas entre brokers también lleva tiempo y puede competir con el tráfico normal de los clientes.

## Más particiones no siempre son más throughput

Las particiones aportan paralelismo solo cuando la carga de trabajo puede aprovecharlo. Un consumer group puede procesar varias particiones de forma concurrente, pero una instancia de consumer normalmente procesa una partición a la vez.

Añadir particiones puede no mejorar el rendimiento cuando:

* Los consumers ya están limitados por la CPU, por servicios posteriores o por el ancho de banda de red.
* Los producers usan claves que concentran los registros en un número reducido de particiones.
* La carga de trabajo está limitada por el throughput del disco y no por el paralelismo de las particiones.
* Las particiones adicionales aumentan los costes de coordinación y recuperación más de lo que aumentan la concurrencia útil.

Además, el número de particiones es difícil de reducir después. Kafka permite aumentar el número de particiones de un topic, pero reducirlo normalmente implica crear un topic nuevo y migrar los datos.

## Preguntas prácticas para dimensionar

Antes de crear muchas particiones, estima:

1. El paralelismo necesario de producers y consumers.
2. El tráfico esperado y la retención, incluido el tráfico en horas punta.
3. El factor de replicación y las réplicas por broker resultantes.
4. El número de brokers y el crecimiento futuro previsto.
5. El tiempo de recuperación y de reasignación que el equipo puede tolerar.
6. Los límites de descriptores de fichero, almacenamiento, memoria y red.

Un buen punto de partida es elegir las particiones suficientes para la concurrencia de los consumers y el crecimiento esperado, y luego validar el resultado con una prueba de carga. Evita multiplicar la cifra por un factor arbitrario solo porque las particiones sean difíciles de reducir.

## Mis conclusiones

Cualquier oferta de Kafka como servicio debería limitar el número de particiones por broker. También debería limitar otros ajustes sensibles a los recursos, como las conexiones de clientes y las peticiones por segundo. Estos límites ayudan a evitar que picos repentinos desestabilicen el clúster.

El servicio también debería imponer un número máximo de particiones por topic y ofrecer cuotas para los clientes. Sin estas salvaguardas, un servicio o un tenant podría crear demasiadas particiones o consumir una parte desproporcionada de los recursos del clúster. Eso podría afectar a otros usuarios.

## Conclusión

Kafka no impone un único límite universal de particiones que sirva para todos los clústeres. El límite práctico depende de los recursos del broker, de la versión de Kafka, del factor de replicación, del patrón de tráfico, de las herramientas operativas y de los requisitos de recuperación.

La distinción importante es esta: las particiones aportan paralelismo, mientras que las réplicas consumen capacidad del broker. Dimensiona ambas con criterio, monitoriza las réplicas por broker y trata el crecimiento de particiones como un cambio operativo, no como un ajuste inofensivo de un topic.

### Documentación

* [Kafka documentation](https://kafka.apache.org/documentation/)
* [Confluent documentation: Kafka partitions](https://docs.confluent.io/kafka/design/partitions.html)
* [Confluent documentation: Scaling Kafka with KRaft](https://docs.confluent.io/platform/current/kafka-metadata/kraft.html#scaling-ak-with-kraft)
