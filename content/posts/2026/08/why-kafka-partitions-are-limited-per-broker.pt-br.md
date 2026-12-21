---
title: "Por que as partições do Kafka são limitadas por broker"
date: 2026-08-25T12:00:00+02:00
draft: false
tags: ["kafka", "confluent"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Uma pergunta comum ao projetar um cluster Kafka é: quantas partições um broker consegue suportar? Não existe uma resposta única que sirva para todos os clusters. Os topics do Kafka usam partições para que producers e consumers possam trabalhar em paralelo. Mas cada partição também gera trabalho e estado nos brokers que a hospedam. O limite prático depende dos recursos do broker, do fator de replicação, da versão do Kafka e das necessidades operacionais. Trate a quantidade de partições como um limite de capacidade operacional, e não apenas como uma decisão de design lógico.

## Uma partição é estado do broker

Uma partição não é só um número nos metadados do topic. Em um broker, cada réplica de partição normalmente tem:

* Um diretório de log com arquivos de segmentos e índices.
* Uma entrada nos metadados do broker e no estado das réplicas.
* Uma tarefa de replicação como líder ou como follower.
* Atividade de rede e de disco para produzir, buscar e replicar registros.
* Trabalho de recuperação após uma reinicialização ou um desligamento não limpo.

Por isso, um topic com muitas partições consome mais recursos do broker, mesmo quando o tráfego é baixo. Partições vazias continuam tendo metadados, arquivos e custos de ciclo de vida.

## A replicação aumenta o número

O número que realmente importa costuma ser a quantidade de réplicas de partições por broker, e não só a de partições do topic.

Uma estimativa aproximada para o cluster inteiro é:

```text
partition replicas = topic partitions * replication factor
replicas per broker = partition replicas / broker count
```

Por exemplo, um topic com 1.000 partições e fator de replicação 3 cria 3.000 réplicas. Em um cluster com seis brokers, são cerca de 500 réplicas por broker se a distribuição for uniforme.

A distribuição pode ficar temporariamente desigual durante uma reatribuição, uma manutenção de brokers ou uma falha.

## O KRaft melhora a escala do cluster, não o custo das partições

O KRaft, por si só, não aumenta o número de partições que um broker consegue suportar. O limite por nó continua dependendo da memória, do armazenamento, dos descritores de arquivo, da CPU e da capacidade de rede do broker.

O que o KRaft melhora é a forma como o Kafka gerencia os metadados. Os controllers do KRaft armazenam os metadados do cluster em um log de metadados replicado, incluindo topics, partições e o estado das réplicas. Isso elimina o caminho separado de metadados do ZooKeeper e pode tornar mais eficientes a propagação de metadados e o failover do controller.

Há dois limites a considerar:

* O limite de partições por nó, que é restringido pelos recursos de cada broker.
* O limite de partições do cluster inteiro, que define a escala total do cluster Kafka.

O KRaft pode ajudar um cluster a gerenciar mais partições no nível dos metadados, mas o limite prático ainda depende de ter nós suficientes. Em outras palavras, o KRaft pode melhorar o gerenciamento de metadados, mas não torna partições adicionais gratuitas em um broker existente.

## O que fica caro?

### Memória e metadados

O Kafka mantém os metadados de partições e réplicas nos processos do broker e do controller. O uso exato de memória depende da versão do Kafka, da configuração e da carga de trabalho. Ainda assim, uma grande quantidade de partições significa mais metadados para carregar, propagar e gerenciar.

### Descritores de arquivo e arquivos

Cada partição tem diretórios, segmentos de log e arquivos de índice. Um broker com muitas partições pode precisar de muito mais descritores de arquivo e de operações no sistema de arquivos. É por isso que os limites do sistema operacional e o desempenho do diretório de logs importam ao aumentar a quantidade de partições.

### Tempo de recuperação

Depois que um broker reinicia, o Kafka precisa descobrir os logs e colocar as réplicas de volta em serviço. Mais partições significam mais estado de réplicas para carregar e mais trabalho de recuperação. Um broker pode estar disponível enquanto algumas réplicas ainda estão se recuperando, deixando o cluster under-replicated por mais tempo.

### Eleições de líder e trabalho do controller

As partições têm líderes. Quando um broker falha, o Kafka precisa reatribuir a liderança das partições afetadas. Uma falha que envolva milhares de líderes gera mais mudanças de metadados e mais atividade de clientes do que uma que envolva poucas partições.

### Replicação e rebalanceamento

O tráfego de replicação é guiado pelo volume de dados, mas a quantidade de partições acrescenta sobrecarga de agendamento e de controle. Mover muitas réplicas entre brokers também leva tempo e pode competir com o tráfego normal dos clientes.

## Mais partições nem sempre significam mais throughput

As partições só oferecem paralelismo quando a carga de trabalho consegue aproveitá-lo. Um consumer group pode processar várias partições simultaneamente, mas uma instância de consumer normalmente processa uma partição por vez.

Adicionar partições pode não melhorar o desempenho quando:

* Os consumers já estão limitados pela CPU, por serviços downstream ou pela largura de banda da rede.
* Os producers usam chaves que concentram os registros em poucas partições.
* A carga de trabalho é limitada pelo throughput de disco e não pelo paralelismo das partições.
* As partições extras aumentam os custos de coordenação e recuperação mais do que aumentam a concorrência útil.

A quantidade de partições também é difícil de reduzir depois. O Kafka permite aumentar o número de partições de um topic, mas reduzi-lo geralmente significa criar um novo topic e migrar os dados.

## Perguntas práticas para dimensionar

Antes de criar muitas partições, estime:

1. O paralelismo necessário de producers e consumers.
2. O tráfego esperado e a retenção, incluindo o tráfego de pico.
3. O fator de replicação e as réplicas por broker resultantes.
4. A quantidade de brokers e o crescimento futuro esperado.
5. O tempo de recuperação e de reatribuição que o time consegue tolerar.
6. Os limites de descritores de arquivo, armazenamento, memória e rede.

Um bom ponto de partida é escolher partições suficientes para a concorrência dos consumers e o crescimento esperado, e depois validar o resultado com um teste de carga. Evite multiplicar o número por um fator arbitrário só porque as partições são difíceis de reduzir.

## Minhas conclusões

Qualquer oferta de Kafka como serviço deveria limitar o número de partições por broker. Ela também deveria limitar outras configurações sensíveis a recursos, como conexões de clientes e requisições por segundo. Esses limites ajudam a evitar que picos repentinos desestabilizem o cluster.

O serviço também deveria impor um número máximo de partições por topic e oferecer quotas para os clientes. Sem essas salvaguardas, um serviço ou um tenant pode criar partições demais ou consumir uma fatia desproporcional dos recursos do cluster. Isso poderia afetar outros usuários.

## Conclusão

O Kafka não impõe um único limite universal de partições que sirva para todos os clusters. O limite prático depende dos recursos do broker, da versão do Kafka, do fator de replicação, do padrão de tráfego, das ferramentas operacionais e dos requisitos de recuperação.

A distinção importante é esta: as partições oferecem paralelismo, enquanto as réplicas consomem capacidade do broker. Dimensione as duas com critério, monitore as réplicas por broker e trate o crescimento de partições como uma mudança operacional, e não como uma configuração inofensiva de um topic.

### Documentação

* [Kafka documentation](https://kafka.apache.org/documentation/)
* [Confluent documentation: Kafka partitions](https://docs.confluent.io/kafka/design/partitions.html)
* [Confluent documentation: Scaling Kafka with KRaft](https://docs.confluent.io/platform/current/kafka-metadata/kraft.html#scaling-ak-with-kraft)
