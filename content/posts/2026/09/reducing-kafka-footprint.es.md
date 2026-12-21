---
title: "Reducir la huella de Kafka significa elegir los compromisos adecuados"
date: 2026-09-14T12:00:00+02:00
draft: false
tags: ["kafka", "confluent"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

## Una discusión habitual

Como [Customer Success Technical Architect](/es/about/), me preguntan a menudo cómo gestionar los recursos de Kafka. La pregunta suele aparecer cuando un clúster está creciendo, cuando un equipo de plataforma está revisando la capacidad o cuando una arquitectura necesita ser más eficiente: ¿cómo podemos reducir la huella de Kafka sin debilitar las garantías que necesitan nuestras aplicaciones?

Al principio, Kafka puede parecer engañosamente ligero. Creas un topic, envías unos cuantos registros y el clúster parece tener espacio de sobra. El panorama cambia a medida que crece la plataforma. Más topics traen más particiones. Más réplicas traen más copias de los datos. Más consumers pueden traer más tráfico de fetch y más coordinación de consumer groups.

Cuando un clúster de Kafka llega a sus límites, el primer instinto suele ser añadir capacidad. A veces es la respuesta correcta. Pero añadir brokers no elimina las decisiones que generaron esa huella. Además, puede encarecer la plataforma y hacerla más difícil de entender.

Yo pienso en la huella de Kafka como una combinación de almacenamiento, memoria, CPU, tráfico de red y estado operativo. Reducir una parte normalmente afecta a otra. El objetivo no es hacer que todas las cifras sean lo más pequeñas posible, sino mantener los recursos proporcionales al valor y a las garantías que necesita cada carga de trabajo.

### El coste suele ser invisible para los desarrolladores

En muchas organizaciones, el equipo de desarrollo y el equipo de plataforma no están muy conectados en lo que respecta a las decisiones sobre recursos. Los desarrolladores se centran en entregar una funcionalidad, así que crear un topic puede parecer un pequeño detalle de implementación. El equipo de plataforma ve la otra cara: cada topic puede añadir particiones, réplicas, almacenamiento, tráfico de red, monitorización y trabajo operativo futuro.

Esto no significa que los equipos de desarrollo sean descuidados ni que los equipos de plataforma deban bloquear cada nuevo topic. El coste de una decisión de aplicación suele estar oculto para quienes la toman. Un topic puede ser fácil de crear y, aun así, tener un efecto duradero en la plataforma Kafka.

Hacer visible ese coste mejora la conversación. Los desarrolladores pueden explicar el throughput, la retención y la disponibilidad que necesitan. Los equipos de plataforma pueden explicar los recursos y los compromisos que hay detrás de esos requisitos. El resultado es mejor que si cada equipo diera cosas por supuestas por su cuenta.

## Entender la huella de Kafka

La huella de Kafka es más que la cantidad de datos almacenados en disco. Un topic consume recursos a través de:

* El número de particiones y sus metadatos.
* El factor de replicación y las copias de réplica resultantes.
* Los segmentos de log retenidos y sus índices.
* El tráfico de red de producers, consumers y replicación.
* La memoria del broker, los descriptores de fichero y las operaciones del sistema de ficheros.
* El trabajo de recuperación, reasignación y monitorización.

Por eso un topic con poco tráfico puede seguir importando. Las particiones vacías o casi inactivas siguen teniendo metadatos, directorios, estado de réplica y operaciones de ciclo de vida. Muchos topics de poco volumen pueden crear una huella operativa considerable aunque el volumen de datos parezca inofensivo.

El primer paso útil es medir estas dimensiones por separado. El uso de disco puede apuntar a la retención o al tamaño de los payloads. Un número alto de réplicas puede apuntar a la replicación. Una recuperación lenta o una presión excesiva sobre el controller pueden apuntar a demasiadas particiones. Tratarlo todo como un único problema de almacenamiento suele llevar a optimizar lo que no toca.

## Reducir la huella

### Reducir la retención cuando la capacidad de reproducción lo permita

La retención suele ser el control de almacenamiento más visible. Un topic puede retener registros durante un periodo de tiempo o hasta alcanzar un límite de tamaño. Reducir cualquiera de los dos límites significa que Kafka tiene menos bytes que mantener en línea.

Esto puede encajar con eventos transitorios, datos derivados y cargas de trabajo en las que el sistema de origen puede regenerar los registros. También es un buen recordatorio para elegir la retención según la carga de trabajo, en lugar de copiar un valor por defecto que nadie vuelve a revisar.

El compromiso es la capacidad de reproducción (replay). Una retención más corta deja menos tiempo para recuperar un consumer, reconstruir una vista materializada, investigar un incidente o rellenar otro sistema. Un límite de tamaño tiene un problema parecido: un pico de tráfico puede eliminar datos antes de lo que sugiere una expectativa basada en el tiempo.

Antes de reducir la retención, yo preguntaría:

1. ¿Hasta qué punto pueden retrasarse los consumers de forma realista?
2. ¿Puede el sistema de origen reproducir los datos?
3. ¿Cuánto tiempo necesita una investigación de incidentes los registros originales?
4. ¿El topic es una fuente de verdad o solo un medio de transporte para otro sistema?

El valor de retención más pequeño no es automáticamente el mejor. Es el más pequeño que sigue soportando los escenarios de recuperación y reproducción que el equipo ha acordado ofrecer.

### Usar compresión, pero tener en cuenta el trabajo que traslada

La compresión reduce los datos escritos en disco y enviados por la red. Los producers pueden comprimir lotes con algoritmos como `gzip`, `snappy`, `lz4` o `zstd`. Los lotes más grandes y bien formados suelen darle al compresor más datos repetidos que encontrar.

La compresión es especialmente útil cuando el límite es el ancho de banda de red o el almacenamiento. Puede reducir los datos replicados entre brokers y los datos enviados a los consumers.

El compromiso es la CPU y la latencia. La compresión cuesta CPU en el producer y la descompresión cuesta CPU en el consumer. El resultado depende del payload, del tamaño del lote, del throughput, del códec y de la implementación del cliente. Un JSON muy comprimible puede beneficiarse mucho, mientras que un mensaje Avro pequeño puede ganar muy poco.

La compresión no arregla un modelo de mensajes sobredimensionado. Enviar un objeto grande con campos redundantes puede seguir siendo más caro que diseñar un evento más pequeño, incluso después de comprimir. Mide la CPU del producer, la CPU del consumer, el throughput y la latencia de extremo a extremo junto con la reducción de disco.

### Ser deliberado con el número de particiones

Las particiones aportan paralelismo, pero no son gratis. Exploré los límites operativos en [Por qué las particiones de Kafka están limitadas por broker](/es/posts/2026/08/why-kafka-partitions-are-limited-per-broker/). Cada partición añade metadatos en el broker, ficheros de log, índices, estado de réplica y trabajo de recuperación. La replicación multiplica las réplicas de partición que el clúster debe gestionar.

Una estimación aproximada es:

```text
partition replicas = topic partitions * replication factor
replicas per broker = partition replicas / broker count
```

Por ejemplo, un topic con 100 particiones y un factor de replicación de 3 crea 300 réplicas en el clúster. La distribución depende de la asignación, pero el estado adicional existe tanto si el topic está activo todo el día como si recibe unos pocos registros por hora.

El compromiso es el throughput y la concurrencia. Menos particiones pueden limitar el paralelismo de los producers y el número de consumers que pueden trabajar a la vez. Aumentar las particiones más adelante es posible, pero puede cambiar la distribución de claves por partición y afectar a las suposiciones sobre el orden. Reducirlas es más disruptivo, porque normalmente implica crear un topic nuevo y migrar los datos.

Prefiero elegir las particiones a partir de un requisito real: throughput esperado, concurrencia de consumers, distribución de claves y crecimiento. Un gran margen arbitrario puede parecer prudente, pero se convierte en estado permanente del broker. Revisa el número de particiones durante la planificación de capacidad en lugar de tratarlo como un detalle de implementación invisible.

### Reconsiderar el factor de replicación con cuidado

La replicación crea varias copias de cada partición. Es una de las formas más claras de aumentar el uso de almacenamiento y de red, sobre todo en topics de mucho volumen.

Reducir el factor de replicación puede ahorrar espacio en disco y tráfico de replicación. También puede hacer que el clúster sea más fácil de reequilibrar, porque hay menos réplicas que mover.

El compromiso es la disponibilidad y la durabilidad. Con menos réplicas, hay menos tolerancia a fallos de brokers, tareas de mantenimiento y problemas de disco. Una tercera copia no es solo almacenamiento extra. También ayuda a que el sistema siga funcionando y se recupere cuando otra copia no está disponible.

No todos los topics necesitan la misma política de durabilidad. Un resultado temporal que se puede regenerar puede tener requisitos distintos a los de un log de eventos usado para reconstruir el estado de un cliente. Reducir la replicación debe ser una decisión de fiabilidad explícita, no una optimización de almacenamiento escondida en una plantilla genérica de topics.

### Ajustar el tamaño de los segmentos con un propósito

Kafka almacena los registros en segmentos de log. El tamaño de los segmentos y los ajustes de rotación afectan a la rapidez con la que los datos pasan a ser elegibles para la retención y al trabajo necesario para abrir, cerrar y limpiar ficheros.

Los segmentos más pequeños pueden hacer que la retención reaccione más rápido, porque los datos antiguos se separan antes en ficheros distintos. También pueden facilitar el traslado o la recuperación de cada fichero.

El compromiso es la sobrecarga del sistema de ficheros y de los índices. Demasiados segmentos pequeños significan más ficheros, más metadatos y más operaciones de limpieza. Los segmentos más grandes reducen esa sobrecarga, pero los registros antiguos pueden quedarse junto a los más nuevos hasta que el segmento rote. Eso puede retrasar una limpieza precisa.

Ajustar los segmentos no es una forma universal de ahorrar espacio. Es útil cuando hay un problema concreto de retención, recuperación o sistema de ficheros que resolver. Evalúa el ajuste junto con el volumen de tráfico, la retención y el tamaño de segmento esperado.

### Eliminar lo que ya no se usa

Los topics, consumer groups, ACLs y configuraciones de cliente sin uso generan ruido operativo. Los topics sin uso también consumen estado de particiones y réplicas, aunque ya no reciban registros.

Borrar datos obsoletos puede reducir el almacenamiento y simplificar la monitorización. Eliminar consumer groups abandonados puede reducir los metadatos y facilitar la identificación de las cargas de trabajo activas.

El compromiso es la reversibilidad y la responsabilidad sobre cada recurso. Un topic que parece inactivo puede estar siendo usado por un job periódico, un proceso de recuperación ante desastres o una investigación poco frecuente. Borrarlo sin comprobar quién es su responsable puede convertir una limpieza en un incidente.

Prefiero un ciclo de vida explícito: identificar al responsable, comprobar la producción y el consumo recientes, anunciar la deprecación, aplicar una cuarentena o un periodo de retención más corto y borrar solo después de la ventana acordada. Ese pequeño proceso es más barato que restaurar un topic cuyo propósito se había malinterpretado.

### Hacer más pequeño el payload desde el origen

Kafka almacena y transmite los registros que producen las aplicaciones. Eliminar campos sin usar, evitar datos repetidos, elegir un formato de serialización adecuado y separar los blobs grandes de los metadatos del evento puede reducir a la vez el almacenamiento, el tráfico de red y el trabajo de serialización.

El compromiso es la evolución de esquemas y la comodidad para el desarrollador. Un evento compacto puede obligar a los consumers a hacer otra consulta. Los datos desnormalizados son más fáciles de consumir, pero más grandes de retener y replicar. Un formato binario puede ser más pequeño, pero menos legible que JSON al depurar.

Esta es una de las optimizaciones con un efecto más amplio. Cada copia retenida y cada transferencia posterior se benefician de un registro más pequeño. Aun así, debe guiarla el dominio: elimina los datos que sean realmente innecesarios, no los datos de los que un consumer depende sin decirlo.

## Aplicar los compromisos

### La lección operativa

El hilo común es que los ajustes de Kafka codifican decisiones de producto y de fiabilidad. La retención dice hasta dónde puede reproducir el equipo. La replicación dice cuánto fallo puede tolerar el sistema. Las particiones dicen cuánto paralelismo necesita la carga de trabajo. La compresión y el diseño del payload deciden dónde gastar CPU a cambio de ahorrar almacenamiento y red.

Por eso no crearía una regla global como «usa siempre menos particiones» o «mantén la retención lo más corta posible». La mejor pregunta es: ¿qué garantía necesita esta carga de trabajo y cuál es el diseño de Kafka más barato que la ofrece?

### Usar el chargeback para hacer visible la responsabilidad

El chargeback puede hacer visible la huella de Kafka. En lugar de tratar la plataforma Kafka como un recurso compartido ilimitado, la organización atribuye parte de su coste a los equipos y aplicaciones que la usan. La asignación puede tener en cuenta topics, particiones, bytes retenidos, replicación, tráfico de red o capacidad de los brokers.

Esto traslada parte de la responsabilidad a los equipos que crean y usan recursos de Kafka. Cuando un equipo ve que muchas particiones, una retención larga o un factor de replicación alto tienen un coste, las decisiones sobre recursos pasan a formar parte de la conversación sobre el diseño de la aplicación. Los desarrolladores pueden comparar el valor de una garantía con los recursos necesarios para ofrecerla. Los equipos de plataforma pueden centrarse en facilitar buenas decisiones en lugar de revisar cada topic a mano.

El compromiso es que el chargeback puede crear incentivos equivocados. Si el modelo es demasiado complicado, impreciso o se usa como castigo, los equipos pueden evitar Kafka incluso cuando es la tecnología adecuada. También pueden optimizar la métrica que se cobra en lugar del coste total del sistema, por ejemplo reduciendo la retención mientras aumentan el almacenamiento posterior o el trabajo operativo.

El chargeback debe ser transparente y proporcional. El equipo de plataforma sigue siendo responsable de ofrecer un servicio fiable, pero los equipos que lo usan deben entender las consecuencias de sus requisitos. Un buen modelo fomenta la responsabilidad y la conversación. No debería convertir la planificación de capacidad en una competición por evitar costes.

### Una lista de comprobación práctica

Al revisar la huella de Kafka, miraría lo siguiente por orden:

1. Mide por separado el almacenamiento, las particiones, las réplicas, la red, la CPU y el tiempo de recuperación.
2. Identifica los topics cuya retención no se corresponde con sus requisitos de reproducción.
3. Comprueba si el número de particiones refleja un paralelismo real de producers y consumers.
4. Revisa la replicación frente al requisito de durabilidad y disponibilidad.
5. Compara los ajustes de compresión y los tamaños de payload con las métricas de CPU y latencia.
6. Busca topics y consumer groups sin uso, pero verifica quién es el responsable antes de borrar.
7. Cambia una dimensión cada vez y observa el efecto.
8. Documenta el compromiso para que la siguiente persona que opere el clúster entienda por qué existe ese ajuste.

## Conclusión

Reducir la huella de Kafka no consiste en hacer Kafka más pequeño a cualquier precio. Consiste en eliminar los recursos que no respaldan un requisito real, manteniendo las garantías de las que dependen los usuarios.

Toda optimización tiene un precio. Una retención más corta reduce la capacidad de reproducción. Menos particiones reducen el paralelismo. Menos réplicas reducen la tolerancia a fallos. La compresión reduce el uso de red y almacenamiento, pero gasta CPU. Los payloads más pequeños reducen la huella, pero pueden añadir complejidad de esquemas y de consultas.

La optimización más útil es aquella cuyo compromiso el equipo entiende, mide y acepta. Eso convierte la gestión de la capacidad de Kafka en una práctica de ingeniería en lugar de una serie de recortes de emergencia.
