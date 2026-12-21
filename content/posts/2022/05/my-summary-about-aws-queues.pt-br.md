---
title: "Meu resumo sobre as filas da AWS"
date: 2022-05-29T12:40:26+02:00
draft: false
tags: ["aws", "queue"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Fiquei em dúvida se escrevia este post, porque a AWS evolui muito rápido e ele provavelmente vai ficar desatualizado logo. Por isso estou incluindo a documentação da AWS: reserve um tempinho para consultar a documentação oficial e confirmar o que eu descobri (e, se puder, me mande uma mensagem para que eu atualize o post, se for preciso).

## SQS
O AWS SQS é uma fila simples 1:1, ou seja, entrega mensagens de A para B.
* É um serviço de pull: o SQS guarda a mensagem e espera o consumer retirá-la.
  * O período de retenção é de 14 dias
* Existem dois tipos
  * Standard
  * FIFO (ordem garantida)

### Usos

* Ótimo para desacoplamento e para uso com Lambda. Se tivermos muitas filas, talvez o EventBridge seja uma opção melhor.
* É melhor usar filas na comunicação interna entre microsserviços (entre Lambdas) e o EventBridge na comunicação externa dos microsserviços.
* Para conectar dois sistemas com capacidades de throughput diferentes: a fila facilita a vida do receptor. Por exemplo, ao conectar um serviço novo a um serviço legado.
* Para jobs em lote (batch)
  * receber votos -> SQS -> contar votos

### Documentação
[Documentação oficial](https://aws.amazon.com/sqs/)

## SNS
Serviço de mensagens pub/sub totalmente gerenciado.
* De 1 para muitos: um publica a mensagem e vários podem se inscrever e consumi-la.
* Serviço de push: as mensagens são empurradas para o consumer e não podem ficar na fila.
* Filtragem de mensagens: para reduzir a quantidade de mensagens que você consome.

### Usos
* Padrão Fan Out: como o SNS empurra a mensagem para o consumer, podemos colocar uma SQS como consumer, assim o consumer pode retirar a mensagem da SQS.
  * SNS -> SQS -> consumer.
* Permite paralelizar tarefas
* Filas diferentes para todos os serviços inscritos no topic
* Aplicações orientadas a eventos: serviços escutando outros serviços
* Enviar e-mails, mensagens de texto, etc.

### Documentação
[Documentação oficial](https://aws.amazon.com/sns/)

## Amazon EventBridge
Barramento de eventos serverless para conectar aplicações com dados de várias fontes. 
* De muitos para muitos: várias fontes podem gerar mensagens que podem ser consumidas por vários consumers
* Barramento de eventos
* Não é o de maior throughput
* Baseado em filtros (regras):
* Serviço de push: as mensagens são empurradas para o consumer e não podem ficar na fila.
* Os eventos podem ser da AWS, de terceiros ou personalizados

### Usos
* Desacoplar microsserviços
* Aplicações orientadas a eventos
* Receber eventos de outras contas da AWS
* Integrar com vários provedores de SaaS que conseguem se conectar ao EventBridge

### Documentação
[Documentação oficial](https://docs.aws.amazon.com/eventbridge)

## Kinesis
Alto throughput para streams de dados em tempo real
* De muitos para muitos: várias fontes podem gerar mensagens que podem ser consumidas por vários consumers
* O maior throughput
* Armazenadas e reprocessáveis (7 dias)

### Usos
* Ingerir uma enorme quantidade de dados e análise em tempo real
* Jogos geram toneladas de eventos, então normalmente enviam petabytes de dados para que os criadores do jogo possam analisar o comportamento e o uso dos jogadores e melhorar o jogo

### Documentação
[Documentação oficial](https://docs.aws.amazon.com/kinesis)

## Documentação não oficial
Existem toneladas de documentos e vídeos sobre esse assunto; este aqui eu recomendo:
* https://www.youtube.com/watch?v=Id2IVs1f7S0

---
Se você encontrou algum erro ou quer me ajudar a melhorar este artigo, por favor [comente no pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/6).
