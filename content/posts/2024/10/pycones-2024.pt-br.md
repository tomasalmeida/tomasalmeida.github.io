---
title: "PyConES 2024: minhas impressões da minha primeira conferência de Python!"
date: 2024-10-06T21:54:45+01:00
draft: false
tags: ["python", "conference"]
categories: ["conferences"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

## PyconEs 2024 em Vigo

A PyConES é a conferência anual de Python na Espanha e é organizada pela associação Python España. A comunidade de Python em Vigo é bem ativa e por isso foi convidada para sediar a PyConES 2024. Aliás, a Python Vigo foi um dos pilares para a criação da VigoTech Alliance, a meta-comunidade das comunidades de tecnologia de Vigo.

Resumindo a história: a Confluent era patrocinadora (e um colega meu dava uma palestra), então eu não tinha desculpa para não ir. Se você não quer saber mais, o TL;DR é que fiquei impressionado com a quantidade de gente, a qualidade das palestras e a organização. Parabéns a todos os envolvidos! 

## A agenda e como escolher as palestras
![Como eu me sinto escolhendo palestras - criança em frente a uma sorveteria](kid-icecream.jpeg "Como eu me sinto escolhendo palestras - criança em frente a uma sorveteria")

Não dá para ter todos os sabores, então é preciso escolher. A agenda era bem completa, com palestras para todos os níveis e interesses. Eu estava interessado nas palestras sobre governança de dados, qualidade de dados e nas duas relacionadas ao Kafka. Quando nenhum desses critérios se aplicava, eu tentava escolher as mais esquisitas e acho que me dei bem nisso 🙈.

### 0.  Nuestra primera API Restful + auth + OpenAPI

Este workshop de sexta-feira foi muito interessante para entender como o REST pode ser feito em Django e Python. Preciso revisar de novo o repositório, que é muito bem organizado (https://github.com/APSL/pycones2024), para ter uma visão completa de tudo, mas foi divertido abrir a IDE e programar um pouco (ou pelo menos verificar o que o copilot sugeria como código 😅).

### 1. Keynote

Ismael Faro, da IBM, fez a keynote e adorei a paixão dele por IA e computação quântica. Ele falou sobre o futuro da IA e da computação quântica. Meus principais pontos técnicos da palestra:
* Conhecer o SWE-bench e como esses agentes de IA estão corrigindo bugs reais em código real.
* InstructLab.ai, uma ferramenta que quero explorar e testar. Se entendi direito, ela ajuda a melhorar o modelo de LLM.
* Seguir e ler o Andrej Karpathy. Uma referência em IA que está fazendo coisas bem interessantes.
* A computação quântica não é uma ameaça à computação clássica, e sim um complemento. Gostei da analogia do computador quântico como coprocessador. A CPU vai trabalhar com a GPU (como hoje) e com QPUs.

### 2.  Mapeando viviendas turísticas ilegales con Python

O Juan contou como usou Python e todos os dados disponíveis da Prefeitura de Madri para mapear apartamentos turísticos ilegais. Parte do trabalho dele pode ser vista em http://desalkila.madrid/, onde dá para ver a diferença entre os apartamentos com licença e os registrados. Como ele mesmo disse, precisa esperar a resposta de um e-mail enorme do jurídico para saber se pode publicar o código, mas espero que ele consiga fazer isso logo.

### 3. Visualize Realtime Stock Market Data with Kafka and FlinkSQL

Lucia Cerchie, da Confluent, deu uma ótima palestra sobre como usar Kafka e FlinkSQL para visualizar dados do mercado de ações. Gostei de como ela explicou a arquitetura e o uso das ferramentas. Às vezes eu esqueço o quanto o Kafka combinado com o Flink é impressionante e o poder do processamento em tempo real. Acho que este post do blog é o resumo da palestra deles: https://www.confluent.io/blog/how-to-use-flinksql-streamlit-kafka-part-1/. 

### 4. Apache Kafka y Python en Feeberse: Streaming de datos en tiempo real

O pessoal da Feeberse fez uma introdução bem dinâmica ao Kafka em Python, com algumas demos e exemplos. Como eles disseram, sejam gente boa, baixem o software deles em https://feeberse.com/ e deem feedback. Espero que eles também aceitem o meu feedback para começar a usar o Confluent Cloud 😅 e o Schema Registry.

### 5.   Menos 'hype', más responsabilidad? Quien decide qué en el uso de datos y la IA 

A Anna foi excelente ao dar vários exemplos de por que a governança de dados e a ética em IA são importantes. Uma palestra com vários links, relatórios e frases que fazem você pensar sobre o futuro.

### 6.   Representación del Juego del Caos: Convirtiendo secuencias genéticas a imagenes 

Interessante como a biologia sempre é um assunto que os engenheiros de computação adoram. Esta palestra foi sobre como converter sequências genéticas em imagens e analisar a imagem para encontrar padrões.

### 7.  Cómo destruir el mundo usando Python y un virus sintético 

Outra palestra com biologia, nesse caso um subtema. A base dela é criar um vírus misturando genes. Aprendi sobre a tecnologia CRISPR-Cas e como ela pode ser usada para criar um vírus. Se você nunca jogou "Plague", acho que é um bom momento para experimentar.

### 8.   Asegurando la calidad del dato con Databricks 

Resumindo, esta palestra me trouxe a ideia das seis dimensões da qualidade de dados. Foi realmente o principal que tirei dela e com certeza vou usar no futuro.

### 9.   El modelo más importante 

Naomi Ceder, uma lenda do mundo Python, deu uma palestra sobre a importância do modelo no desenvolvimento de software. Falando sobre como a definição de uma "var" pode ser complexa, ela passou pelas bases do desenvolvimento de software.

### 10.   Para desplegar tengo que coger el coche 

O Puga foi o Puga e, de novo, uma palestra que faz você pensar... e rir. O mundo do software às vezes esquece do mundo real e esta palestra foi um bom lembrete disso.

### 11.    Aprende Aprendizaje por refuerzo jugando a Doom 

Falou Doom, já tem a minha atenção. Esta palestra foi sobre como usar aprendizado por reforço para jogar Doom. Preciso conferir os repositórios que eles compartilharam e tentar brincar com isso.

## Minhas conclusões

* IA é hype em todo lugar, e aqui não é diferente.
* Governança e qualidade de dados são importantes e precisamos cuidar disso.
* O Kafka continua sendo essa coisa enorme que todo mundo conhece, mas nem todo mundo usa.
* A linguagem Python é usada em todo lugar e em todo tipo de projeto.
* Eu adoro conferências e preciso ir a mais delas.

Obrigado a todas as pessoas que organizaram a conferência e aos palestrantes. Obrigado de novo à Confluent por patrocinar o evento e, por último mas não menos importante, precisamos incentivar mais comunidade em todo lugar.
