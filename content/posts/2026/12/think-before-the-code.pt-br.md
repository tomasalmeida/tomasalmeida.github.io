---
title: "O problema, o cliente e a necessidade"
date: 2026-12-20T12:00:00+01:00
draft: false
tags: ["engineering", "product-thinking", "ai"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

Muitas das conversas que tenho sobre Kafka começam por uma solução. Alguém pergunta como aumentar o número de partições, ou se um topic pode manter seus registros por um ano, ou quantos brokers adicionar. Normalmente, minha resposta a essas perguntas é outra pergunta: o que você quer alcançar, e quem está esperando por isso?

Parece uma tentativa de desviar do assunto, de ganhar tempo, e às vezes é, mas no fundo não. Eu realmente acho que é a coisa mais útil que posso fazer. Dar os comandos ou as explicações é fácil; entender o problema real é muito mais difícil.

Nota: no texto original, uso o termo _pain_ (que se traduz como dor) que aqui fica sem sentido... Acho que não consegui trazer o mesmo contexto em todos os lados.

![Do caos ao sucesso: um desenvolvedor com a cabeça emaranhada conversa com a cliente, mostra um protótipo, itera e entrega um resultado que a deixa feliz](/posts/2026/12/think-before-the-code/think-before-the-code.jpg)

## O problema e o que eu proponho

**O problema.** fazer código é barato hoje em dia. Com um assistente de IA, consigo ter uma implementação funcionando em minutos, então parar para pensar antes parece desperdício. É mais fácil deixar a IA fazer o código e ver o que acontece. O resultado é que pulamos a parte difícil: entender o problema. Construímos rápido, mas podemos construir a coisa errada, para uma pessoa com quem nunca conversamos. O custo não desapareceu. Ele se mudou de escrever o código para revisá-lo, executá-lo e consertar uma solução de que ninguém precisava.

> Quando um assistente não sabe o que queremos, ele chuta, e o chute parece muito seguro de si.

### As perguntas

Antes de falar de soluções, respondemos a três perguntas, nesta ordem:

1. Qual é a necessidade, e por que ela importa? Isso é sobre o problema, não sobre como resolvê-lo.
2. Quem tem essa necessidade? Esse é o nosso cliente, uma pessoa real com quem podemos conversar.
3. O que deixaria essa pessoa feliz? Como ela saberia que a necessidade foi resolvida?

Só depois disso procuramos uma solução. Então, falhe rápido: teste suas dúvidas com o experimento mais barato que você encontrar e decida, antes de começar, qual resultado faria você parar. Código barato torna isso fácil, e isso é bom. Mas um experimento rápido só ajuda se soubermos para qual problema ele serve.

## Uma história de fracasso

Eu estava projetando uma ferramenta interna, e o design não funcionava. Tentei algumas ideias e nenhuma parecia certa. Demorei demais para entender por quê: eu não sabia quem ia usar os dados, nem o que ia fazer com eles.

Sem isso, toda decisão era um chute. Os dados deveriam ser detalhados ou resumidos? Eu deveria calcular no backend ou no frontend? Quais campos importam? Um usuário real consegue responder a essas perguntas. Um usuário imaginário, não. Eu estava melhorando uma solução para um problema que eu não tinha escrito.

A correção não foi um design melhor. Eu precisei encontrar as pessoas que iam usar os dados e perguntar do que elas precisavam. Depois disso, a maioria das dúvidas de design ficou fácil de responder. Eu só não sabia o que elas realmente precisavam.

### Entenda o problema, não a solução

"Reduzir a pegada do Kafka" é um pedido de solução. Em [Reduzir a pegada do Kafka](/pt-br/posts/2026/09/reducing-kafka-footprint/) eu escrevi que essa pergunta surge quando um cluster está crescendo, quando uma equipe de plataforma revisa a capacidade ou quando uma arquitetura precisa ser mais eficiente. São problemas diferentes. Cada uma precisa de uma resposta diferente, e nenhuma delas é sobre o Kafka em si.

Então eu tento entender primeiro o que está por trás do pedido. O que não está funcionando hoje? Por que isso importa? Quanto custa: dinheiro, tempo, risco ou a paciência de alguém? Se eu não consigo explicar por que isso é um problema, não estou pronto para falar de soluções. O mesmo vale para um pedido como "adicionar mais partições" ou "manter os dados por um ano".

## Quem é o seu cliente?

Eu uso a palavra "cliente" em um sentido amplo. Ninguém precisa pagar. É a pessoa que vai usar, ler ou operar o que você constrói, ou que vai receber uma ligação de madrugada por causa disso.

Na minha ferramenta interna, os clientes eram as pessoas que usavam os dados, e eu nunca dei um nome a elas. Para uma equipe de plataforma, o cliente é o desenvolvedor que cria um topic e muitas vezes não consegue ver o custo dessa escolha. Escrevi sobre essa lacuna no post sobre a pegada. Isso é um problema de cliente antes de ser um problema técnico. Para um teste, o cliente é a pessoa que lê a mensagem de falha em um pipeline seis meses depois.

Quando você dá nome ao cliente, duas coisas ficam mais fáceis. Você pode perguntar a ele do que precisa. Parece óbvio, mas pulamos isso o tempo todo. E você pode dizer não, porque uma funcionalidade de que nenhuma pessoa real precisa costuma ser uma funcionalidade que ninguém vai usar.

Às vezes eu escolho a pessoa errada. Tudo bem. É mais barato descobrir cedo do que depois do lançamento.

## O que deixaria o cliente feliz?

A última parte é a que mais esquecemos. Quando sabemos o que precisa ser resolvido e para quem, perguntamos como a pessoa saberia que isso foi resolvido. O que ela veria ou sentiria? O que ela deixaria de fazer?

Na minha ferramenta interna, a resposta veio das pessoas que usavam os dados, não de mim. Para um cluster Kafka que está crescendo, a resposta pode ser uma conta menor, mais capacidade livre ou menos alertas. São resultados diferentes, e uma boa solução para um pode ser inútil para outro. Quando conseguimos descrever "feliz" antes de começar, também conseguimos ver depois se chegamos lá. Escrevemos isso em poucas frases, nas palavras do cliente, não nas nossas.

"Feliz" não significa perfeito. O cliente não precisa da solução completa no primeiro dia. Se melhoramos a situação um pouco, isso já é uma vitória, e é melhor do que uma resposta perfeita que chega tarde. Então perguntamos de novo: está melhor agora? O que ainda falta resolver?

> <a href="https://goalsandprogress.com/progress-over-perfection-practices/" target="_blank" rel="noopener noreferrer">Progresso acima da perfeição</a> também nos mantém honestos, porque cada pequeno passo dá ao cliente a chance de nos dizer se estamos indo na direção certa.

## Falhe rápido, mas saiba em que você está falhando

Falhar rápido é um bom conselho, mas é fácil usá-lo do jeito errado. Se ninguém entendeu o problema, uma falha rápida ensina pouco. O protótipo quebrou, mas a ideia estava errada ou só o protótipo?

### Quando falhar rápido
Uma vez um cliente me fez uma pergunta e eu não tinha certeza da resposta. Eu também tinha a minha própria dúvida. Em vez de discutir por muito tempo, construí uma demo para testar. Foi rápido, pude repetir muitas vezes e o cliente ficou satisfeito com o resultado. Nesse caso eu não estava errado, minhas suposições estavam certas. Mas teria sido igualmente útil se eu estivesse errado: um experimento pequeno e barato com uma única pergunta, e uma resposta que eu podia mostrar em vez de discutir. Isso só funcionou porque tínhamos um problema real, um cliente claro e uma ideia clara do que o cliente queria alcançar.

> Antes de construir qualquer coisa, decida qual resultado faria você parar. É muito mais difícil concordar sobre isso depois de duas semanas de trabalho.

Falhar rápido também é uma propriedade dos sistemas, não só das equipes. O [KIP-937](/pt-br/posts/2026/08/why-kip-937-is-important/) é um bom exemplo. Um producer pode enviar um timestamp em nanossegundos em vez de milissegundos, e um topic pode se encher de registros datados séculos no futuro. Se o broker os aceita, o erro fica escondido até que a retenção pare de funcionar, e então alguém precisa vasculhar semanas de dados. Se o broker rejeita o registro, a equipe do producer vê o erro no primeiro envio ruim, perto da linha que o causou.

> Um aviso. Falhar rápido significa cometer seus erros onde eles são baratos: uma demo, um script, uma branch temporária, uma conversa. Não significa entregar coisas quebradas rapidamente e chamar o incidente de lição.

## Considerações finais:

### Escrever código cedo não tem problema

Não estou dizendo que você nunca deve escrever código cedo. A demo acima é código, e ela ajudou. O que importa é que era um experimento com uma única pergunta, e eu estava pronto para apagá-la. Apagar é a parte difícil. Quando o código existe, as pessoas começam a defendê-lo.

Não sei dizer quanta definição é suficiente antes de começar. Algumas frases, um excalidraw, algum acordo são minhas respostas habituais, mas não tenho certeza de que funcione para todas as equipes nem para todos os tamanhos de problema.

### O que lembrar

* Código está barato hoje, então a parte difícil é entender o problema, não escrever a solução.
* Comece pelo problema: o que precisa ser resolvido e por que importa. Não comece pela solução.
* Encontre o cliente, uma pessoa real a quem você possa perguntar.
* Descreva o que "feliz" significa para ele, nas palavras dele. Melhorar a situação um pouco já é uma vitória, e progresso é melhor que perfeição.
* Falhe rápido, mas só quando você souber o que está testando. Decida antes de começar qual resultado faria você parar.
* Escrever código cedo não tem problema se for um experimento com uma única pergunta e você estiver pronto para apagá-lo.
