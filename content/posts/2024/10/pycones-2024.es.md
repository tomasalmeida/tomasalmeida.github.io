---
title: "PyConES 2024: ¡mis impresiones de mi primera conferencia de Python!"
date: 2024-10-06T21:54:45+01:00
draft: false
tags: ["python", "conference"]
categories: ["conferences"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

## PyconEs 2024 en Vigo

PyConES es la conferencia anual de Python en España y la organiza la asociación Python España. La comunidad de Python en Vigo es bastante activa, así que la invitaron a organizar la PyConES 2024. Por cierto, Python Vigo fue un pilar para la creación de VigoTech Alliance, la metacomunidad de comunidades tecnológicas de Vigo.

Resumiendo la historia: Confluent era patrocinador (y un compañero daba una charla), así que no tenía excusas para no asistir. Si no quieres saber más, el TL;DR es que me impresionaron la cantidad de gente, la calidad de las charlas y la organización. ¡Enhorabuena a todos los implicados! 

## La agenda y cómo elegir las charlas
![Cómo me siento al elegir charlas - niño delante de una heladería](kid-icecream.jpeg "Cómo me siento al elegir charlas - niño delante de una heladería")

No se pueden tener todos los sabores, así que hay que elegir. La agenda era bastante completa, con charlas para todos los niveles e intereses. A mí me interesaban las charlas sobre gobernanza de datos, calidad de datos y las dos relacionadas con Kafka. Si no se cumplía ninguno de esos requisitos, intentaba elegir las más raras, y creo que acerté 🙈.

### 0.  Nuestra primera API Restful + auth + OpenAPI

Este taller del viernes fue muy interesante para entender cómo se puede hacer REST en Django y Python. Tengo que volver a revisar con calma el repositorio, que está muy bien organizado (https://github.com/APSL/pycones2024), para hacerme una idea completa de todo, pero fue divertido abrir el IDE y programar un poco (o, al menos, verificar lo que el copilot sugería como código 😅).

### 1. Keynote

Ismael Faro, de IBM, dio la keynote y me encantó su pasión por la IA y la computación cuántica. Habló sobre el futuro de la IA y de la computación cuántica. Mis puntos técnicos clave de su charla:
* Conocer SWE-bench y cómo estos agentes de IA están corrigiendo bugs reales en código real.
* InstructLab.ai, una herramienta que quiero explorar y probar. Si lo he entendido bien, ayuda a mejorar el modelo LLM.
* Seguir y leer a Andrej Karpathy. Una referencia en IA que está haciendo cosas muy interesantes.
* La computación cuántica no es una amenaza para la computación clásica, sino un complemento. Me gustó la analogía del ordenador cuántico como coprocesador. La CPU trabajará con la GPU (como hoy) y con QPUs.

### 2.  Mapeando viviendas turísticas ilegales con Python

Juan nos contó cómo usó Python y todos los datos disponibles del Ayuntamiento de Madrid para mapear pisos turísticos ilegales. Parte de su trabajo se puede ver en http://desalkila.madrid/, donde se ve la diferencia entre los pisos con licencia y los registrados. Como dijo él, tiene que esperar a leer un correo enorme del equipo legal para saber si puede publicar su código, pero espero que pueda hacerlo pronto.

### 3. Visualize Realtime Stock Market Data with Kafka and FlinkSQL

Lucia Cerchie, de Confluent, dio una buena charla sobre cómo usar Kafka y FlinkSQL para visualizar datos del mercado bursátil. Me gustó cómo explicó la arquitectura y el uso de las herramientas. A veces se me olvida lo impresionante que es Kafka combinado con Flink y la potencia del procesamiento en tiempo real. Creo que este artículo del blog es el resumen de su charla: https://www.confluent.io/blog/how-to-use-flinksql-streamlit-kafka-part-1/. 

### 4. Apache Kafka y Python en Feeberse: Streaming de datos en tiempo real

La gente de Feeberse hizo una introducción muy dinámica a Kafka en Python, con algunas demos y ejemplos. Como dijeron, sed buena gente y descargad su software desde https://feeberse.com/ y dadles feedback. Espero que ellos también tomen mi feedback para empezar a usar Confluent Cloud 😅 y Schema Registry.

### 5.   Menos 'hype', más responsabilidad? Quien decide qué en el uso de datos y la IA 

Anna estuvo excelente dando varios ejemplos de por qué son importantes la gobernanza de datos y la ética de la IA. Una charla con varios enlaces, informes y frases que te hacen pensar en el futuro.

### 6.   Representación del Juego del Caos: Convirtiendo secuencias genéticas a imagenes 

Es curioso cómo la biología siempre es un tema que encanta a los ingenieros informáticos. Esta charla trataba de cómo convertir secuencias genéticas en imágenes y analizar la imagen para encontrar patrones.

### 7.  Cómo destruir el mundo usando Python y un virus sintético 

Otra charla que usaba la biología, en este caso un subtema. La base de la charla era crear un virus mezclando genes. Aprendí sobre la tecnología CRISPR-Cas y cómo se puede usar para crear un virus. Si nunca has jugado a "Plague", creo que es un buen momento para probarlo.

### 8.   Asegurando la calidad del dato con Databricks 

En resumen, esta charla me dejó la idea de las seis dimensiones de la calidad de los datos. Fue lo principal que me llevé de la charla y seguro que lo usaré en el futuro.

### 9.   El modelo más importante 

Naomi Ceder, una leyenda del mundo Python, dio una charla sobre la importancia del modelo en el desarrollo de software. Hablando de lo complejo que puede ser definir una "var", repasó las bases del desarrollo de software.

### 10.   Para desplegar tengo que coger el coche 

Puga fue Puga y, otra vez, una charla que te hace pensar... y reír. El mundo del software a veces se olvida del mundo real y esta charla fue un buen recordatorio.

### 11.    Aprende Aprendizaje por refuerzo jugando a Doom 

Dices Doom y ya tienes mi atención. Esta charla trataba de cómo usar aprendizaje por refuerzo para jugar a Doom. Tengo que mirar los repositorios que compartieron y probar a jugar con ello.

## Mis conclusiones

* La IA es puro hype en todas partes, y aquí no es diferente.
* La gobernanza y la calidad de los datos son importantes y tenemos que cuidarlas.
* Kafka sigue siendo esa cosa enorme que todo el mundo conoce, pero que no todo el mundo usa.
* El lenguaje Python se usa en todas partes y en todo tipo de proyectos.
* Me encantan las conferencias y tengo que asistir a más.

Gracias a todas las personas que organizaron la conferencia y a los ponentes. Gracias de nuevo a Confluent por patrocinar el evento y, por último pero no menos importante, tenemos que impulsar más comunidad en todas partes.
