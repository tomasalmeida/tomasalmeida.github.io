---
title: "Por que o KIP-937 é importante para os timestamps das mensagens do Kafka"
date: 2026-08-28T12:00:00+02:00
draft: false
tags: ["kafka", "confluent"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Os registros do Kafka têm timestamps e, na maior parte do tempo, mal pensamos neles. Isso muda rápido quando um producer envia um timestamp em nanossegundos em vez de milissegundos. De repente, um registro pode parecer vindo de centenas de anos no futuro. O Kafka pode aceitá-lo, e o erro original pode ficar escondido até afetar a retenção, os segmentos do log ou os consumers downstream.

O [KIP-937](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071414/KIP-937+Improve+Message+Timestamp+Validation) ataca esse problema diretamente. Ele separa os timestamps do passado dos timestamps do futuro, para que os operadores possam permitir dados históricos legítimos sem aceitar também datas claramente implausíveis.

A parte frustrante é o quão pequeno o bug original pode ser. Um único erro de conversão em um helper de producer compartilhado pode encher um topic de registros com datas muito além do horário atual. O time do producer pode ver envios com sucesso. Mais tarde, o time de operações vê segmentos que se recusam a envelhecer e jobs de stream processing com resultados surpreendentes.

## O problema de um único limite simétrico

Historicamente, o Kafka usava `log.message.timestamp.difference.max.ms` para validar a diferença absoluta entre o timestamp de um registro e o horário atual do broker:

```text
time_difference = absolute(record_timestamp - broker_timestamp)

if time_difference > difference_max:
    reject the record
```

A regra é simples, mas trata as duas direções do tempo como iguais. Um registro da semana passada e um registro do ano 2326 são, igualmente, registros com uma grande diferença em relação ao relógio do broker.

Essa não é uma premissa operacional muito útil. Timestamps históricos costumam ser intencionais. Reprocessar eventos arquivados, importar dados e reconstruir topics precisam deles. Já um timestamp muito no futuro tem mais chance de significar que um producer tem um problema de relógio, usou a unidade errada ou aplicou uma transformação incorreta.

O valor padrão antigo era `Long.MAX_VALUE`. Na prática, isso permitia timestamps em quase qualquer ponto do intervalo representável. Era conveniente por compatibilidade, mas dava ao Kafka muito pouca proteção contra registros com data futura.

## Por que timestamps futuros causam problemas reais

O Kafka usa timestamps em várias partes do gerenciamento do log. Dependendo da configuração do topic, eles podem influenciar a retenção e o roll de segmentos. Um registro com data muito futura pode fazer um segmento parecer mais novo do que realmente é.

Isso pode levar a:

* Segmentos do log que não fazem roll nem expiram quando os operadores esperam.
* Dados retidos consumindo mais espaço em disco do que o planejado.
* Monitoramento e depuração confusos, porque o tempo do evento deixa de se parecer com o tempo de ingestão.
* Aplicações downstream tomando decisões incorretas com base em eventos aparentemente futuros.
* Investigação de incidentes difícil quando um pequeno erro de configuração de um producer muda o comportamento do broker.

O problema não é o Kafka suportar timestamps de evento. O tempo do evento tem valor. O problema é aceitar um timestamp futuro obviamente errado sem um limite claro.

## O que o KIP-937 muda

O KIP-937 introduz duas configurações do broker que definem a política de timestamps:

* `log.message.timestamp.before.max.ms` controla o quanto um registro pode estar atrás do relógio do broker.
* `log.message.timestamp.after.max.ms` controla o quanto um registro pode estar à frente do relógio do broker.

A validação passa a ser direcional:

```text
if record_timestamp <= broker_timestamp:
    difference = broker_timestamp - record_timestamp
    validate against before.max.ms
else:
    difference = record_timestamp - broker_timestamp
    validate against after.max.ms
```

Essa separação é a parte útil da proposta. Um time pode permitir uma janela longa para reprocessamento histórico e manter pequena a janela para o futuro.

Por exemplo, uma carga de trabalho que importa eventos do ano anterior pode precisar de um limite generoso para o passado, mas de apenas uma pequena margem de defasagem de relógio para o futuro. Isso se encaixa muito melhor na carga do que forçar os dois casos por um único valor absoluto.

## A compatibilidade é deliberadamente gradual

As novas configurações usam inicialmente o antigo valor máximo como padrão. Isso preserva o comportamento existente quando um cluster é atualizado sem mudança de configuração. A configuração antiga `log.message.timestamp.difference.max.ms` fica deprecada, mas os padrões iniciais evitam rejeitar de repente producers que antes eram aceitos.

O KIP também descreve uma direção futura: o padrão de tolerância para o futuro poderia passar a ser de uma hora, ou `3600000` milissegundos. O Kafka vai emitir um aviso quando vir timestamps futuros além desse limite proposto. Assim, os operadores podem encontrar os producers problemáticos antes de chegar um padrão mais rígido.

Na prática, a migração não precisa ser dramática. Ela pode acontecer de forma gradual:

1. Atualize o Kafka sem mudar a política efetiva de timestamps.
2. Observe os avisos e identifique producers com registros de data futura.
3. Decida de quantos dados históricos cada carga de trabalho legitimamente precisa.
4. Configure limites separados para o passado e o futuro.
5. Prepare os producers e as operações para o eventual padrão mais rígido para o futuro.

Mudar a configuração, porém, não é livre de riscos. Depois do KIP-937, o Kafka pode rejeitar um timestamp futuro com o código de erro `32`, `INVALID_TIMESTAMP`. Se um registro de um batch falha na validação do timestamp, o Kafka rejeita o batch inteiro.

## Por que o erro importa

Um registro rejeitado é muito mais fácil de corrigir quando o producer recebe uma explicação útil. O erro de validação inclui o timestamp do registro, seu offset e o intervalo aceitável com base no horário do broker e nos dois limites configurados.

Erros comuns também ficam mais fáceis de diagnosticar. Um producer que usa nanossegundos Unix em vez de milissegundos envia um valor várias ordens de grandeza grande demais. O erro aponta para a conversão do timestamp, em vez de deixar os operadores adivinhando a partir de um comportamento estranho de segmentos ou de retenção.

A rejeição também acontece antes de a mensagem ser anexada ao segmento ativo do log. O Kafka protege o log antes que dados temporais inválidos passem a fazer parte do seu ciclo de vida em disco.

## `CreateTime` e `LogAppendTime`

A mudança importa mais quando o topic usa `CreateTime`, em que o producer fornece o timestamp do registro. Com `LogAppendTime`, o broker sobrescreve o timestamp com o seu horário atual. Essa validação não é feita contra o valor fornecido pelo producer.

Vale lembrar dessa distinção ao escolher o tipo de timestamp do topic:

* `CreateTime` preserva o tempo do evento do producer e é útil para processamento por tempo de evento, mas os relógios e as unidades dos timestamps do producer precisam ser gerenciados com cuidado.
* `LogAppendTime` dá ao broker o controle do timestamp e é útil quando a referência operacional desejada é o tempo de ingestão.

O KIP-937 melhora a validação dos timestamps fornecidos pelo producer. Ele não elimina a decisão sobre qual noção de tempo um topic deve representar.

## Quem deveria se importar com a validação de timestamps?

### Operadores e administradores

A retenção usa os timestamps que o Kafka utiliza para determinar a idade dos segmentos do log. Se um producer escreve um registro com um timestamp muito no futuro, o Kafka pode tratar aquele segmento como mais novo do que realmente é. Dados que já são antigos do ponto de vista operacional podem então continuar no disco porque o broker não considera o segmento pronto para exclusão.

Isso pode minar a política de retenção configurada para o topic. O uso de disco pode crescer além das previsões, os alertas podem chegar tarde e a limpeza pode exigir corrigir o producer e esperar os segmentos fazerem roll. Um `log.message.timestamp.after.max.ms` bem configurado reduz a chance de um único timestamp ruim estender a vida aparente de dados antigos.

![Diagrama mostrando como um registro do Kafka com data futura pode fazer um segmento de log parecer mais novo e atrasar a limpeza por retenção](retention-future-timestamp.svg "Um timestamp futuro pode atrasar a limpeza por retenção do Kafka")

*Um registro com data futura pode fazer um segmento parecer mais novo do que é, mantendo dados antigos no disco além da janela de retenção pretendida.*

É por isso que operadores e administradores deveriam se importar. A validação de timestamps mantém a política de retenção mais próxima do armazenamento que o cluster realmente usa. Um limite sensato para o futuro expõe dados ruins antes que virem pressão de disco, limpeza atrasada ou uma previsão de capacidade confusa. O limite do passado também exige atenção: se for configurado de forma agressiva demais, um reprocessamento ou backfill legítimo pode falhar justamente quando o time precisa dele.

### Desenvolvedores

Para quem desenvolve, tudo começa por produzir timestamps que o Kafka consiga interpretar corretamente. Problemas comuns incluem:

* Enviar nanossegundos em vez de milissegundos desde a época Unix.
* Usar um relógio significativamente adiantado em relação ao broker.
* Reutilizar um timestamp inválido durante um reprocessamento ou backfill.
* Aplicar uma transformação que muda a unidade ou o significado do timestamp.
* Assumir que um timestamp futuro é inofensivo porque o registro é aceito pelo cliente.

Esses erros podem causar erros `INVALID_TIMESTAMP`, rejeitar um batch de registros inteiro ou fazer o processamento downstream por tempo de evento calcular janelas e atrasos errados. No Kafka Streams, um único timestamp de evento ruim pode colocar um registro na janela errada ou mudar como um período de graça é tratado. No Apache Flink, ele pode adiantar cedo demais um watermark e fechar uma janela antes de os demais eventos chegarem. O inverso também é possível: um timestamp muito no passado pode segurar o watermark enquanto o job espera por um tempo de evento que nunca aparece. Se o timestamp ruim chega ao Kafka, ele também pode contribuir para os problemas de retenção descritos acima.

#### Como um único evento errado pode afetar um stream

Imagine uma agregação de cinco minutos recebendo eventos por volta das `10:00`. Um evento aconteceu de fato às `10:01`, mas o producer envia o timestamp na unidade errada ou com uma data muito futura. O processador de stream normalmente não tem como saber, de forma independente, que o valor está errado, então trata o timestamp como verdade. O Kafka Streams pode colocar o evento em outra janela, alterar o agregado ou considerar a janela completa na hora errada. O Flink pode construir um watermark a partir desse evento futuro e fechar a janela das `10:00` antes de os outros eventos válidos chegarem. Esses eventos podem então ser considerados atrasados, descartados, enviados para um side output de eventos atrasados ou tratados por uma lógica de recuperação.

O erro oposto também prejudica. Um timestamp muito no passado pode manter o progresso do tempo de evento atrás da carga de trabalho. Isso pode atrasar janelas, timers, joins e alertas. Um único evento malformado pode fazer os resultados parecerem um bug da aplicação, mesmo que o código de processamento esteja fazendo exatamente o que os timestamps mandam.

Quem desenvolve deveria documentar se um topic carrega tempo de evento ou tempo de ingestão. Deveria usar uma biblioteca compartilhada de conversão de timestamps, testar casos de fronteira e de reprocessamento e monitorar os erros do producer. Acertar esse detalhe mantém o comportamento da aplicação previsível e impede que um erro local de formato de dados vire um problema de armazenamento do broker.

## O que os operadores devem verificar

Antes de habilitar um limite mais rígido para o futuro, verifique tanto os producers quanto as políticas dos topics existentes:

* Confirme que os clientes enviam milissegundos desde a época Unix.
* Verifique se os hosts dos producers sincronizam seus relógios.
* Identifique os jobs de reprocessamento e de backfill que usam intencionalmente timestamps de evento antigos.
* Revise os topics que usam `CreateTime` e suas configurações de retenção e de roll de segmentos.
* Monitore as respostas `INVALID_TIMESTAMP` durante o rollout.
* Defina `log.message.timestamp.before.max.ms` e `log.message.timestamp.after.max.ms` com base nas necessidades de cada carga de trabalho, não em um palpite universal.

Uma janela de uma hora para o futuro pode ser sensata para muitas aplicações, mas não serve para todos os sistemas. Processamento atrasado, dispositivos desconectados e produção agendada de eventos podem precisar de mais folga. A melhoria importante é que essa escolha agora é visível e independente da política de dados históricos.

## A lição de design mais ampla

O KIP-937 é mais do que um novo par de configurações do broker. Ele reconhece que "antigo" e "futuro" são problemas de qualidade de dados diferentes. O Kafka deve suportar reprocessamento e importações históricas, ao mesmo tempo em que dificulta a entrada silenciosa de dados futuros acidentais.

A proposta também aponta uma limitação mais ampla do formato de mensagem atual do Kafka: um registro tem um único timestamp, e seu significado depende de o topic usar create time ou append time. O KIP identifica como trabalho futuro a captura dos timestamps tanto do cliente quanto do broker. Isso poderia eventualmente trazer mais observabilidade e decisões de retenção mais precisas.

## Conclusão

A validação de timestamps fica entre a correção da aplicação e as operações do broker. É fácil ignorá-la até que um pequeno bug de producer atinja vários sistemas de uma só vez. O comportamento do armazenamento muda, as expectativas de retenção deixam de bater com a realidade, o monitoramento fica confuso e a lógica de tempo de evento começa a produzir resultados inesperados.

O KIP-937 dá ao Kafka um modelo de política mais claro: configurar de forma independente o quanto os registros podem estar no passado e o quanto podem estar no futuro. Seu rollout focado em compatibilidade dá tempo aos times para encontrar problemas de timestamps. A validação direcional também torna a política final mais fácil de raciocinar. Para operadores de Kafka e donos de aplicações, é uma pequena mudança de configuração com uma melhoria significativa na integridade dos dados.

### Documentação

* [KIP-937: Improve Message Timestamp Validation](https://cwiki.apache.org/confluence/spaces/KAFKA/pages/255071414/KIP-937+Improve+Message+Timestamp+Validation)
* [Documentação do Kafka: `log.message.timestamp.type`](https://kafka.apache.org/documentation/#brokerconfigs_log.message.timestamp.type)
* [Documentação do Kafka: `log.message.timestamp.difference.max.ms`](https://kafka.apache.org/documentation/#brokerconfigs_log.message.timestamp.difference.max.ms)
* [KIP-32: Add timestamps to Kafka message](https://cwiki.apache.org/confluence/display/KAFKA/KIP-32+-+Add+timestamps+to+Kafka+message)
