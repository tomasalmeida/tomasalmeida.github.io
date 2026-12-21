---
title: "Reduzir a pegada do Kafka significa escolher os trade-offs certos"
date: 2026-09-14T12:00:00+02:00
draft: false
tags: ["kafka", "confluent"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

## Uma discussão comum

Como [Customer Success Technical Architect](/pt-br/about/), costumam me perguntar como gerenciar os recursos do Kafka. A pergunta normalmente surge quando um cluster está crescendo, quando uma equipe de plataforma está revisando a capacidade ou quando uma arquitetura precisa ficar mais eficiente: como podemos reduzir a pegada do Kafka sem enfraquecer as garantias de que nossas aplicações precisam?

No começo, o Kafka pode parecer enganosamente leve. Você cria um topic, envia alguns registros e o cluster parece ter espaço de sobra. O cenário muda conforme a plataforma cresce. Mais topics trazem mais partições. Mais réplicas trazem mais cópias dos dados. Mais consumers podem trazer mais tráfego de fetch e mais coordenação de consumer groups.

Quando um cluster Kafka chega ao limite, o primeiro instinto costuma ser adicionar capacidade. Às vezes essa é a resposta certa. Mas adicionar brokers não elimina as decisões que criaram essa pegada. Também pode deixar a plataforma mais cara e mais difícil de entender.

Eu penso na pegada do Kafka como uma combinação de armazenamento, memória, CPU, tráfego de rede e estado operacional. Reduzir uma parte normalmente afeta outra. O objetivo não é deixar todos os números o menor possível, e sim manter os recursos proporcionais ao valor e às garantias de que cada carga de trabalho precisa.

### O custo muitas vezes é invisível para os desenvolvedores

Em muitas organizações, a equipe de desenvolvimento e a equipe de plataforma não estão muito conectadas nas decisões sobre recursos. Os desenvolvedores focam em entregar uma funcionalidade, então criar um topic pode parecer um pequeno detalhe de implementação. A equipe de plataforma vê o outro lado: cada topic pode adicionar partições, réplicas, armazenamento, tráfego de rede, monitoramento e trabalho operacional futuro.

Isso não significa que as equipes de desenvolvimento sejam descuidadas nem que as equipes de plataforma devam bloquear todo novo topic. O custo de uma decisão de aplicação muitas vezes fica escondido de quem a toma. Um topic pode ser fácil de criar e, mesmo assim, ter um efeito duradouro na plataforma Kafka.

Tornar esse custo visível melhora a conversa. Os desenvolvedores podem explicar o throughput, a retenção e a disponibilidade de que precisam. As equipes de plataforma podem explicar os recursos e os trade-offs por trás desses requisitos. O resultado é melhor do que cada equipe fazendo suposições sozinha.

## Entendendo a pegada do Kafka

A pegada do Kafka é mais do que a quantidade de dados armazenados em disco. Um topic consome recursos por meio de:

* O número de partições e seus metadados.
* O fator de replicação e as cópias de réplica resultantes.
* Os segmentos de log retidos e seus índices.
* O tráfego de rede de producers, consumers e replicação.
* A memória do broker, os descritores de arquivo e as operações do sistema de arquivos.
* O trabalho de recuperação, reatribuição e monitoramento.

É por isso que um topic com pouco tráfego ainda pode importar. Partições vazias ou quase ociosas continuam tendo metadados, diretórios, estado de réplica e operações de ciclo de vida. Muitos topics de baixo volume podem criar uma pegada operacional significativa, mesmo quando o volume de dados parece inofensivo.

O primeiro passo útil é medir essas dimensões separadamente. O uso de disco pode apontar para a retenção ou para o tamanho dos payloads. Uma contagem alta de réplicas pode apontar para a replicação. Uma recuperação lenta ou pressão no controller pode apontar para partições demais. Tratar tudo como um único problema de armazenamento costuma levar à otimização errada.

## Reduzindo a pegada

### Reduza a retenção quando a capacidade de reprocessamento permitir

A retenção costuma ser o controle de armazenamento mais visível. Um topic pode reter registros por um período de tempo ou até atingir um limite de tamanho. Reduzir qualquer um dos limites significa que o Kafka tem menos bytes para manter online.

Isso pode servir para eventos transitórios, dados derivados e cargas de trabalho em que o sistema de origem consegue regenerar os registros. Também é um bom lembrete para escolher a retenção por carga de trabalho, em vez de copiar um valor padrão que ninguém volta a revisar.

O trade-off é a capacidade de reprocessamento (replay). Uma retenção menor deixa menos tempo para recuperar um consumer, reconstruir uma view materializada, investigar um incidente ou fazer backfill em outro sistema. Um limite de tamanho tem um problema parecido: um pico de tráfego pode remover dados antes do que uma expectativa baseada em tempo sugere.

Antes de reduzir a retenção, eu perguntaria:

1. Até que ponto os consumers podem realisticamente ficar atrasados?
2. O sistema de origem consegue reproduzir os dados?
3. Por quanto tempo uma investigação de incidente precisa dos registros originais?
4. O topic é uma fonte da verdade ou apenas um meio de transporte para outro sistema?

O menor valor de retenção não é automaticamente o melhor. É o menor valor que ainda suporta os cenários de recuperação e reprocessamento que a equipe combinou de oferecer.

### Use compressão, mas considere o trabalho que ela transfere

A compressão reduz os dados gravados em disco e enviados pela rede. Os producers podem comprimir batches com algoritmos como `gzip`, `snappy`, `lz4` ou `zstd`. Batches maiores e bem formados normalmente dão ao compressor mais dados repetidos para encontrar.

A compressão é especialmente útil quando a largura de banda da rede ou o armazenamento é o limite. Ela pode reduzir os dados replicados entre brokers e os dados enviados aos consumers.

O trade-off é CPU e latência. A compressão custa CPU no producer, e a descompressão custa CPU no consumer. O resultado depende do payload, do tamanho do batch, do throughput, do codec e da implementação do cliente. Um JSON muito compressível pode se beneficiar bastante, enquanto uma mensagem Avro pequena pode ganhar muito pouco.

A compressão não resolve um modelo de mensagem superdimensionado. Enviar um objeto grande com campos redundantes ainda pode ser mais caro do que projetar um evento menor, mesmo depois de comprimir. Meça a CPU do producer, a CPU do consumer, o throughput e a latência de ponta a ponta junto com a redução de disco.

### Seja deliberado com o número de partições

As partições dão paralelismo, mas não são de graça. Explorei os limites operacionais em [Por que as partições do Kafka são limitadas por broker](/pt-br/posts/2026/08/why-kafka-partitions-are-limited-per-broker/). Cada partição adiciona metadados no broker, arquivos de log, índices, estado de réplica e trabalho de recuperação. A replicação multiplica as réplicas de partição que o cluster precisa gerenciar.

Uma estimativa aproximada é:

```text
partition replicas = topic partitions * replication factor
replicas per broker = partition replicas / broker count
```

Por exemplo, um topic com 100 partições e fator de replicação 3 cria 300 réplicas no cluster. A distribuição depende da atribuição, mas o estado adicional existe tanto se o topic estiver ocupado o dia todo quanto se receber alguns registros por hora.

O trade-off é throughput e concorrência. Menos partições podem limitar o paralelismo dos producers e o número de consumers que podem trabalhar ao mesmo tempo. Aumentar as partições depois é possível, mas pode mudar a distribuição de chaves por partição e afetar suposições sobre ordenação. Reduzi-las é mais disruptivo, porque normalmente significa criar um novo topic e migrar os dados.

Eu prefiro escolher as partições a partir de um requisito real: throughput esperado, concorrência de consumers, distribuição de chaves e crescimento. Uma grande folga arbitrária pode parecer prudente, mas vira estado permanente do broker. Revise o número de partições durante o planejamento de capacidade, em vez de tratá-lo como um detalhe de implementação invisível.

### Reconsidere o fator de replicação com cuidado

A replicação cria várias cópias de cada partição. É uma das formas mais claras de aumentar o uso de armazenamento e de rede, principalmente em topics de alto volume.

Reduzir o fator de replicação pode economizar espaço em disco e tráfego de replicação. Também pode facilitar o rebalanceamento do cluster, porque há menos réplicas para mover.

O trade-off é disponibilidade e durabilidade. Com menos réplicas, há menos tolerância a falhas de brokers, manutenção e problemas de disco. Uma terceira cópia não é só armazenamento extra. Ela também ajuda o sistema a continuar operando e a se recuperar quando outra cópia está indisponível.

Nem todo topic precisa da mesma política de durabilidade. Um resultado temporário que pode ser regenerado pode ter requisitos diferentes de um log de eventos usado para reconstruir o estado de clientes. Reduzir a replicação deve ser uma decisão explícita de confiabilidade, não uma otimização de armazenamento escondida em um template genérico de topic.

### Ajuste o tamanho dos segmentos com um propósito

O Kafka armazena registros em segmentos de log. O tamanho dos segmentos e as configurações de rolagem afetam a rapidez com que os dados se tornam elegíveis para a retenção e quanto trabalho é necessário para abrir, fechar e limpar arquivos.

Segmentos menores podem fazer a retenção reagir mais rápido, porque os dados antigos são separados em arquivos mais cedo. Também podem facilitar a movimentação ou a recuperação de cada arquivo.

O trade-off é a sobrecarga do sistema de arquivos e dos índices. Segmentos pequenos demais significam mais arquivos, mais metadados e mais operações de limpeza. Segmentos maiores reduzem essa sobrecarga, mas registros antigos podem ficar ao lado dos mais novos até o segmento rolar. Isso pode atrasar uma limpeza precisa.

Ajustar segmentos não é uma forma universal de economizar espaço. É útil quando há um problema específico de retenção, recuperação ou sistema de arquivos para resolver. Avalie a configuração junto com o volume de tráfego, a retenção e o tamanho de segmento esperado.

### Remova o que não é mais usado

Topics, consumer groups, ACLs e configurações de cliente sem uso criam ruído operacional. Topics sem uso também consomem estado de partições e réplicas, mesmo quando não recebem mais registros.

Apagar dados obsoletos pode reduzir o armazenamento e simplificar o monitoramento. Remover consumer groups abandonados pode reduzir metadados e facilitar a identificação das cargas de trabalho ativas.

O trade-off é a reversibilidade e a responsabilidade pelos recursos. Um topic que parece ocioso pode ser usado por um job periódico, por um processo de recuperação de desastres ou por uma investigação pouco frequente. Apagá-lo sem verificar quem é o responsável pode transformar uma limpeza em um incidente.

Eu prefiro um ciclo de vida explícito: identificar o responsável, verificar a produção e o consumo recentes, anunciar a descontinuação, aplicar uma quarentena ou um período de retenção menor e apagar só depois da janela combinada. Esse pequeno processo é mais barato do que restaurar um topic cujo propósito foi mal compreendido.

### Reduza o payload na origem

O Kafka armazena e transmite os registros que as aplicações produzem. Remover campos sem uso, evitar dados repetidos, escolher um formato de serialização adequado e separar blobs grandes dos metadados do evento pode reduzir ao mesmo tempo o armazenamento, o tráfego de rede e o trabalho de serialização.

O trade-off é a evolução de schemas e a conveniência para o desenvolvedor. Um evento compacto pode exigir que os consumers façam outra consulta. Dados desnormalizados são mais fáceis de consumir, mas maiores para reter e replicar. Um formato binário pode ser menor, mas menos legível que JSON na hora de depurar.

Esta é uma das otimizações com efeito mais amplo. Cada cópia retida e cada transferência posterior se beneficiam de um registro menor. Mesmo assim, ela deve ser guiada pelo domínio: remova os dados que são realmente desnecessários, não os dados de que um consumer depende em silêncio.

## Aplicando os trade-offs

### A lição operacional

O fio condutor é que as configurações do Kafka codificam decisões de produto e de confiabilidade. A retenção diz até onde a equipe consegue reprocessar. A replicação diz quanta falha o sistema consegue tolerar. As partições dizem quanto paralelismo a carga de trabalho precisa. A compressão e o design do payload decidem onde gastar CPU em troca de economia de armazenamento e de rede.

É por isso que eu não criaria uma regra global como "use sempre menos partições" ou "mantenha a retenção o mais curta possível". A pergunta melhor é: de que garantia esta carga de trabalho precisa, e qual é o design de Kafka mais barato que a oferece?

### Use chargeback para tornar a responsabilidade visível

O chargeback pode tornar a pegada do Kafka visível. Em vez de tratar a plataforma Kafka como um recurso compartilhado ilimitado, a organização atribui parte do custo às equipes e aplicações que a usam. A alocação pode considerar topics, partições, bytes retidos, replicação, tráfego de rede ou capacidade dos brokers.

Isso transfere parte da responsabilidade para as equipes que criam e usam recursos do Kafka. Quando uma equipe vê que muitas partições, retenção longa ou um fator de replicação alto têm um custo, as decisões sobre recursos passam a fazer parte da conversa sobre o design da aplicação. Os desenvolvedores podem comparar o valor de uma garantia com os recursos necessários para oferecê-la. As equipes de plataforma podem se concentrar em viabilizar boas decisões, em vez de revisar cada topic manualmente.

O trade-off é que o chargeback pode criar incentivos errados. Se o modelo for complicado demais, impreciso ou usado como punição, as equipes podem evitar o Kafka mesmo quando ele é a tecnologia certa. Elas também podem otimizar a métrica cobrada em vez do custo total do sistema, por exemplo reduzindo a retenção enquanto aumentam o armazenamento downstream ou o trabalho operacional.

O chargeback deve ser transparente e proporcional. A equipe de plataforma continua responsável por oferecer um serviço confiável, mas as equipes que o usam devem entender as consequências de seus requisitos. Um bom modelo incentiva a responsabilização e a conversa. Ele não deve transformar o planejamento de capacidade em uma competição para fugir dos custos.

### Um checklist prático de revisão

Ao revisar a pegada do Kafka, eu olharia o seguinte, nesta ordem:

1. Meça separadamente armazenamento, partições, réplicas, rede, CPU e tempo de recuperação.
2. Identifique os topics cuja retenção não combina com seus requisitos de reprocessamento.
3. Verifique se o número de partições reflete um paralelismo real de producers e consumers.
4. Revise a replicação em relação ao requisito de durabilidade e disponibilidade.
5. Compare as configurações de compressão e os tamanhos de payload com as métricas de CPU e latência.
6. Procure topics e consumer groups sem uso, mas confirme quem é o responsável antes de apagar.
7. Mude uma dimensão por vez e observe o efeito.
8. Documente o trade-off para que a próxima pessoa que operar o cluster entenda por que a configuração existe.

## Conclusão

Reduzir a pegada do Kafka não significa deixar o Kafka menor a qualquer custo. Significa remover os recursos que não sustentam um requisito real, mantendo as garantias de que os usuários dependem.

Toda otimização tem um preço. Retenção menor reduz a capacidade de reprocessamento. Menos partições reduzem o paralelismo. Menos réplicas reduzem a tolerância a falhas. A compressão reduz o uso de rede e armazenamento, mas gasta CPU. Payloads menores reduzem a pegada, mas podem adicionar complexidade de schema e de consultas.

A otimização mais útil é aquela cujo trade-off a equipe entende, mede e aceita. Isso transforma o gerenciamento de capacidade do Kafka em uma prática de engenharia, em vez de cortes de emergência.
