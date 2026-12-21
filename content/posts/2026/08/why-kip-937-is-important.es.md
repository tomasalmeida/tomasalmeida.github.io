---
title: "Por qué KIP-937 es importante para los timestamps de los mensajes de Kafka"
date: 2026-08-28T12:00:00+02:00
draft: false
tags: ["kafka", "confluent"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Los registros de Kafka tienen timestamps y, casi siempre, apenas pensamos en ellos. Eso cambia rápido cuando un producer envía un timestamp en nanosegundos en lugar de milisegundos. De pronto, un registro puede parecer venido de cientos de años en el futuro. Kafka puede aceptarlo, y el error original puede quedar oculto hasta que afecta a la retención, a los segmentos del log o a los consumers downstream.

[KIP-937](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071414/KIP-937+Improve+Message+Timestamp+Validation) aborda este problema de frente. Separa los timestamps del pasado de los del futuro, de modo que los operadores puedan permitir datos históricos legítimos sin aceptar también fechas claramente inverosímiles.

Lo frustrante es lo pequeño que puede ser el bug original. Un único error de conversión en un helper de producer compartido puede llenar un topic de registros con fechas muy posteriores a la actual. El equipo del producer puede ver envíos correctos. Más tarde, el equipo de operaciones ve segmentos que se niegan a envejecer y trabajos de stream processing con resultados sorprendentes.

## El problema de un único límite simétrico

Históricamente, Kafka usaba `log.message.timestamp.difference.max.ms` para validar la diferencia absoluta entre el timestamp de un registro y la hora actual del broker:

```text
time_difference = absolute(record_timestamp - broker_timestamp)

if time_difference > difference_max:
    reject the record
```

La regla es sencilla, pero trata las dos direcciones del tiempo como si fueran lo mismo. Un registro de la semana pasada y un registro del año 2326 son, sin más, registros con una gran diferencia respecto al reloj del broker.

No es una suposición operativa muy útil. Los timestamps históricos suelen ser intencionados. Reproducir eventos archivados, importar datos y reconstruir topics los necesitan. Un timestamp muy en el futuro, en cambio, es más probable que signifique que un producer tiene un problema de reloj, que ha usado la unidad equivocada o que ha aplicado una transformación errónea.

El valor por defecto antiguo era `Long.MAX_VALUE`. En la práctica, eso permitía timestamps casi en cualquier punto del rango representable. Era cómodo por compatibilidad, pero daba a Kafka muy poca protección frente a registros con fecha futura.

## Por qué los timestamps futuros causan problemas reales

Kafka usa los timestamps en varias partes de la gestión del log. Según la configuración del topic, pueden influir en la retención y en el roll de segmentos. Un registro con una fecha muy futura puede hacer que un segmento parezca más nuevo de lo que realmente es.

Eso puede provocar:

* Segmentos del log que no hacen roll ni expiran cuando los operadores lo esperan.
* Datos retenidos que ocupan más espacio en disco del previsto.
* Monitorización y depuración confusas, porque el tiempo del evento ya no se parece al tiempo de ingesta.
* Aplicaciones downstream que toman decisiones incorrectas basadas en eventos aparentemente futuros.
* Investigaciones de incidentes difíciles cuando un pequeño error de configuración de un producer cambia el comportamiento del broker.

El problema no es que Kafka admita timestamps de evento. El tiempo del evento es valioso. El problema es aceptar un timestamp futuro obviamente erróneo sin un límite claro.

## Qué cambia KIP-937

KIP-937 introduce dos ajustes del broker que definen la política de timestamps:

* `log.message.timestamp.before.max.ms` controla cuánto puede ir un registro por detrás del reloj del broker.
* `log.message.timestamp.after.max.ms` controla cuánto puede ir un registro por delante del reloj del broker.

La validación pasa a ser direccional:

```text
if record_timestamp <= broker_timestamp:
    difference = broker_timestamp - record_timestamp
    validate against before.max.ms
else:
    difference = record_timestamp - broker_timestamp
    validate against after.max.ms
```

Esa separación es la parte útil de la propuesta. Un equipo puede permitir una ventana larga para reproducir datos históricos y mantener pequeña la ventana de futuro.

Por ejemplo, una carga de trabajo que importa eventos del año anterior puede necesitar un límite generoso en el pasado, pero solo un pequeño margen de desfase de reloj hacia el futuro. Eso encaja mucho mejor con la carga que obligar a ambos casos a pasar por un único valor absoluto.

## La compatibilidad se plantea de forma deliberadamente gradual

Los nuevos ajustes usan inicialmente como valor por defecto el máximo antiguo. Así se conserva el comportamiento existente cuando se actualiza un clúster sin cambiar la configuración. El ajuste antiguo `log.message.timestamp.difference.max.ms` queda deprecado, pero los valores por defecto iniciales evitan rechazar de golpe a producers que antes se aceptaban.

La KIP también describe una dirección futura: el margen de futuro por defecto podría pasar a ser una hora, es decir, `3600000` milisegundos. Kafka avisará cuando vea timestamps futuros que superen ese umbral propuesto. Así, los operadores pueden localizar a los producers problemáticos antes de que llegue un valor por defecto más estricto.

En la práctica, la migración no tiene por qué ser dramática. Puede hacerse de forma gradual:

1. Actualiza Kafka sin cambiar la política efectiva de timestamps.
2. Observa los avisos e identifica los producers con registros de fecha futura.
3. Decide cuántos datos históricos necesita legítimamente cada carga de trabajo.
4. Configura límites separados para el pasado y el futuro.
5. Prepara a los producers y a operaciones para el eventual valor por defecto más estricto para el futuro.

Eso sí, cambiar la configuración no está libre de riesgos. Tras KIP-937, Kafka puede rechazar un timestamp futuro con el código de error `32`, `INVALID_TIMESTAMP`. Si un registro de un batch falla la validación del timestamp, Kafka rechaza el batch entero.

## Por qué importa el error

Un registro rechazado es mucho más fácil de arreglar cuando el producer recibe una explicación útil. El error de validación incluye el timestamp del registro, su offset y el rango aceptable según la hora del broker y los dos límites configurados.

Los errores comunes también se diagnostican con más facilidad. Un producer que usa nanosegundos Unix en lugar de milisegundos envía un valor varios órdenes de magnitud demasiado grande. El error apunta a la conversión del timestamp en lugar de dejar a los operadores adivinando a partir de un comportamiento extraño de segmentos o de retención.

El rechazo, además, ocurre antes de que el mensaje se añada al segmento activo del log. Kafka protege el log antes de que unos datos temporales inválidos pasen a formar parte de su ciclo de vida en disco.

## `CreateTime` y `LogAppendTime`

El cambio importa sobre todo cuando el topic usa `CreateTime`, donde es el producer quien proporciona el timestamp del registro. Con `LogAppendTime`, el broker sobrescribe el timestamp con su hora actual. Esta validación no se realiza contra el valor proporcionado por el producer.

Conviene recordar esa diferencia al elegir el tipo de timestamp del topic:

* `CreateTime` conserva el tiempo del evento del producer y es útil para el procesamiento por tiempo de evento, pero hay que gestionar con cuidado los relojes y las unidades de los timestamps del producer.
* `LogAppendTime` da al broker el control del timestamp y es útil cuando la referencia operativa deseada es el tiempo de ingesta.

KIP-937 mejora la validación de los timestamps proporcionados por el producer. No elimina la decisión sobre qué noción de tiempo debe representar un topic.

## ¿A quién debería importarle la validación de timestamps?

### Operadores y administradores

La retención usa los timestamps que Kafka utiliza para determinar la antigüedad de los segmentos del log. Si un producer escribe un registro con un timestamp muy en el futuro, Kafka puede tratar ese segmento como más nuevo de lo que realmente es. Los datos que ya son antiguos desde el punto de vista operativo pueden entonces seguir en disco porque el broker no considera el segmento listo para borrarse.

Esto puede minar la política de retención configurada para el topic. El uso de disco puede crecer por encima de las previsiones, las alertas pueden llegar tarde y la limpieza puede requerir arreglar el producer y esperar a que los segmentos hagan roll. Un `log.message.timestamp.after.max.ms` bien configurado reduce la probabilidad de que un único timestamp erróneo alargue la vida aparente de datos antiguos.

![Diagrama que muestra cómo un registro de Kafka con fecha futura puede hacer que un segmento de log parezca más nuevo y retrasar la limpieza por retención](retention-future-timestamp.svg "Un timestamp futuro puede retrasar la limpieza por retención de Kafka")

*Un registro con fecha futura puede hacer que un segmento parezca más nuevo de lo que es, manteniendo datos antiguos en disco más allá de la ventana de retención prevista.*

Por eso los operadores y administradores deberían prestarle atención. La validación de timestamps mantiene la política de retención más cerca del almacenamiento que realmente usa el clúster. Un límite de futuro sensato saca a la luz los datos erróneos antes de que se conviertan en presión de disco, limpieza retrasada o una previsión de capacidad confusa. El límite del pasado también requiere atención: si lo fijas de forma demasiado agresiva, una reproducción o un backfill legítimos pueden fallar justo cuando el equipo los necesita.

### Desarrolladores

Para los desarrolladores, todo empieza por producir timestamps que Kafka pueda interpretar correctamente. Entre los problemas habituales están:

* Enviar nanosegundos en lugar de milisegundos desde la época Unix.
* Usar un reloj que va bastante por delante del broker.
* Reutilizar un timestamp inválido durante una reproducción o un backfill.
* Aplicar una transformación que cambia la unidad o el significado del timestamp.
* Dar por hecho que un timestamp futuro es inofensivo porque el cliente acepta el registro.

Estos errores pueden provocar errores `INVALID_TIMESTAMP`, rechazar un batch de registros entero o hacer que el procesamiento downstream por tiempo de evento calcule mal las ventanas y los retrasos. En Kafka Streams, un solo timestamp de evento erróneo puede colocar un registro en la ventana equivocada o cambiar cómo se trata un periodo de gracia. En Apache Flink, puede adelantar demasiado pronto un watermark y cerrar una ventana antes de que lleguen el resto de los eventos. También puede ocurrir lo contrario: un timestamp muy en el pasado puede retener el watermark mientras el job espera un tiempo de evento que nunca aparece. Si el timestamp erróneo llega a Kafka, además puede contribuir a los problemas de retención descritos antes.

#### Cómo puede afectar un evento erróneo a un stream

Imagina una agregación de cinco minutos que recibe eventos en torno a las `10:00`. Un evento ocurrió realmente a las `10:01`, pero el producer envía su timestamp en la unidad equivocada o con una fecha muy futura. El procesador de streams normalmente no tiene forma independiente de saber que el valor es erróneo, así que trata el timestamp como verdad. Kafka Streams puede colocar el evento en otra ventana, cambiar el agregado o considerar la ventana completa en el momento equivocado. Flink puede construir un watermark a partir de ese evento futuro y cerrar la ventana de las `10:00` antes de que lleguen los demás eventos válidos. Esos eventos pueden entonces considerarse tardíos, descartarse, enviarse a un side output de eventos tardíos o gestionarse con lógica de recuperación.

El error contrario también hace daño. Un timestamp muy en el pasado puede mantener el progreso del tiempo de evento por detrás de la carga de trabajo. Eso puede retrasar ventanas, timers, joins y alertas. Un solo evento mal formado puede hacer que los resultados parezcan un bug de la aplicación, cuando el código de procesamiento está haciendo exactamente lo que le dicen los timestamps.

Los desarrolladores deberían documentar si un topic transporta tiempo de evento o tiempo de ingesta. Deberían usar una biblioteca compartida de conversión de timestamps, probar los casos límite y de reproducción, y monitorizar los errores del producer. Acertar con este detalle mantiene predecible el comportamiento de la aplicación e impide que un error local de formato de datos se convierta en un problema de almacenamiento del broker.

## Qué deberían comprobar los operadores

Antes de activar un límite de futuro más estricto, revisa tanto los producers como las políticas de los topics existentes:

* Confirma que los clientes envían milisegundos desde la época Unix.
* Comprueba si los hosts de los producers sincronizan sus relojes.
* Identifica los trabajos de reproducción y de backfill que usan intencionadamente timestamps de evento antiguos.
* Revisa los topics que usan `CreateTime` y sus ajustes de retención y de roll de segmentos.
* Monitoriza las respuestas `INVALID_TIMESTAMP` durante el despliegue.
* Fija `log.message.timestamp.before.max.ms` y `log.message.timestamp.after.max.ms` según las necesidades de cada carga de trabajo, no con una única estimación universal.

Una ventana de futuro de una hora puede ser sensata para muchas aplicaciones, pero no es adecuada para todos los sistemas. El procesamiento diferido, los dispositivos desconectados y la producción programada de eventos pueden necesitar más margen. La mejora importante es que esta decisión ahora es visible e independiente de la política de datos históricos.

## La lección de diseño más amplia

KIP-937 es más que un nuevo par de configuraciones del broker. Reconoce que «antiguo» y «futuro» son problemas de calidad de datos distintos. Kafka debería admitir la reproducción y las importaciones históricas, y a la vez dificultar que se introduzcan datos futuros accidentales sin que nadie se entere.

La propuesta también señala una limitación más amplia del formato de mensaje actual de Kafka: un registro tiene un único timestamp, y su significado depende de si el topic usa create time o append time. La KIP identifica como trabajo futuro la captura tanto del timestamp del cliente como del broker. Eso podría acabar dando mejor observabilidad y decisiones de retención más precisas.

## Conclusión

La validación de timestamps está entre la corrección de la aplicación y las operaciones del broker. Es fácil ignorarla hasta que un pequeño bug de un producer llega a varios sistemas a la vez. El comportamiento del almacenamiento cambia, las expectativas de retención dejan de coincidir con la realidad, la monitorización se vuelve confusa y la lógica de tiempo de evento empieza a dar resultados inesperados.

KIP-937 da a Kafka un modelo de política más claro: configurar de forma independiente cuánto pueden estar los registros en el pasado y cuánto en el futuro. Su despliegue centrado en la compatibilidad da a los equipos tiempo para encontrar problemas de timestamps. Además, la validación direccional hace que la política final sea más fácil de razonar. Para los operadores de Kafka y los responsables de aplicaciones, es un pequeño cambio de configuración con una mejora significativa en la integridad de los datos.

### Documentación

* [KIP-937: Improve Message Timestamp Validation](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071414/KIP-937+Improve+Message+Timestamp+Validation)
* [Documentación de Kafka: `log.message.timestamp.type`](https://kafka.apache.org/documentation/#brokerconfigs_log.message.timestamp.type)
* [Documentación de Kafka: `log.message.timestamp.difference.max.ms`](https://kafka.apache.org/documentation/#brokerconfigs_log.message.timestamp.difference.max.ms)
* [KIP-32: Add timestamps to Kafka message](https://cwiki.apache.org/confluence/display/KAFKA/KIP-32+-+Add+timestamps+to+Kafka+message)
