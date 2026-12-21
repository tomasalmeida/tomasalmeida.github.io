---
title: "Mutation testing para código e testes gerados por IA"
date: 2026-11-10T12:00:00+01:00
draft: false
tags: ["testing", "mutation-testing", "ai"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Assistentes de programação com IA conseguem gerar uma implementação funcional em poucos segundos. Também conseguem gerar uma suíte de testes que passa no mesmo tempo. Essa velocidade é útil, mas uma execução verde não nos diz se os testes pegariam um defeito real.

O mutation testing nos dá uma maneira prática de verificar essa questão. Uma ferramenta de mutação faz pequenas alterações no código de produção, executa a suíte de testes e informa quais dessas alterações os testes detectaram. Os programas alterados são chamados de mutantes. Uma suíte de testes que falha quando um mutante está presente matou esse mutante. Um mutante sobrevivente mostra um comportamento que os testes não distinguiram.

Isso importa quando um assistente de IA escreve tanto o código quanto os testes. O assistente pode produzir testes plausíveis que percorrem o caminho feliz e deixam passar as decisões que importam. O mutation testing verifica a relação entre a implementação e as asserções, em vez de apenas checar se o processo de testes terminou com sucesso.

## Um teste que passa é só um sinal

O [repositório mutant-testing](https://github.com/tomasalmeida/mutant-testing) é um pequeno exemplo em Java com dois módulos Maven independentes:

* `validators` calcula e valida as letras de controle de DNI e NIE espanhóis.
* `text-analysis` verifica se parênteses, colchetes e chaves estão balanceados.

Os testes são pequenos o bastante para serem lidos de uma sentada. Os testes do validador verificam um DNI válido (`3A`) e um NIE válido (`X0000001R`). Os testes de colchetes verificam uma expressão balanceada e uma expressão com pares incompatíveis (`{[}]`). Todos os testes passam. Isso é uma evidência útil, mas não descreve todo o comportamento de nenhuma das duas classes.

Por exemplo, os testes do validador não verificam um documento inválido, uma entrada em minúsculas, os outros prefixos de NIE nem casos suficientes de letra de controle para exercitar direito a tabela do módulo 23. Os testes de colchetes não verificam uma expressão vazia, texto comum sem colchetes, um colchete de fechamento sem par nem cada tipo de colchete isoladamente.

A cobertura de linhas não expõe essas lacunas. Os relatórios do PIT para este projeto mostram 100% de cobertura de linhas nos dois módulos:

```text
validators:    17/17 lines, 96/115 mutants killed  (83%)
text-analysis: 19/19 lines, 119/140 mutants killed (85%)
```

Os percentuais exatos são resultados dos relatórios que estão atualmente no repositório de exemplo, não um limite universal de qualidade. Mas eles deixam claro o ponto importante: executar todas as linhas de produção é compatível com deixar passar alterações significativas sem detecção.

## O que o mutation testing muda

O PIT pode aplicar alterações como trocar uma comparação, mudar um valor de retorno, alterar um operador aritmético ou remover uma chamada de método. Depois ele executa os testes contra cada versão modificada. Uma mutação útil é aquela que representa um erro plausível no código de produção.

Em `BalancedBracketsValidator`, a implementação empilha os colchetes de abertura, desempilha quando encontra um de fechamento e verifica se o par combina:

```java
if (isOpeningBracket(bracket)) {
    stack.push(bracket);
} else if (isClosingBracket(bracket)) {
    final Character openingBracket = stack.pop();
    if (areUnmatchablePair(openingBracket, bracket)) {
        return false;
    }
}
```

O teste existente de expressão com pares incompatíveis mata mutações na lógica de pareamento. Outros sobreviventes mostram que a suíte não especificou por completo o comportamento em torno do loop e dos métodos auxiliares. O mais notável é que a implementação chama `stack.pop()` para um colchete de fechamento mesmo quando a pilha está vazia. Por isso, uma entrada como `")"` merece uma decisão explícita: deve retornar `false`, ou lançar uma exceção faz parte do contrato? O mutation testing não consegue escolher o requisito, mas deixa visível a decisão que está faltando.

O resultado costuma ser resumido como uma pontuação de mutação:

```text
mutation score = killed mutants / (all mutants - excluded mutants)
```

A pontuação é um sinal útil, mas os mutantes sobreviventes nos dizem mais do que o número. Eles mostram onde os testes deixam uma mudança de comportamento significativa passar despercebida.

O mutation testing não prova que a implementação está correta. Um teste pode matar um mutante pelo motivo errado, e um operador de mutação não consegue representar todos os bugs possíveis de produção. A técnica mede a força da suíte de testes diante de um conjunto definido de pequenas alterações. Isso é uma verificação muito mais forte do que a cobertura de linhas sozinha.

## O que os relatórios do repositório revelam

O relatório do validador contém sobreviventes em vários pontos interessantes:

* Trocar o retorno de `isValid` por `true` sobrevive porque os testes só afirmam documentos válidos. Um teste com documento inválido deixaria o contrato mais explícito.
* Alterar a conversão de maiúsculas/minúsculas em `getControlDigit` sobrevive em uma mutação, então o comportamento em relação à caixa das letras não está totalmente distinguido.
* Alterar o `23` no cálculo da letra de controle sobrevive. Os exemplos atuais não cobrem restos diferentes o suficiente para proteger esse algoritmo.
* Várias mutações em torno da conversão do prefixo do NIE sobrevivem. Testar `Y` e `Z`, além de `X`, verificaria o mapeamento e não apenas um prefixo.

Por exemplo, estes testes adicionariam uma asserção negativa e exercitariam os três prefixos de NIE:

```java
@Test
void rejectsAnIncorrectControlLetter() {
    assertFalse(validator.isValid("X0000001S"));
}

@Test
void validatesEachNiePrefix() {
    assertTrue(validator.isValid("X0000001R"));
    assertTrue(validator.isValid("Y0000001S"));
    assertTrue(validator.isValid("Z0000001Y"));
}
```

O cálculo também merece exemplos com restos diferentes, em vez de um único número de documento:

```java
@Test
void calculatesDifferentControlLetters() {
    assertEquals('T', validator.getControlDigit("00000000"));
    assertEquals('R', validator.getControlDigit("00000001"));
    assertEquals('Z', validator.getControlDigit("12345678"));
}
```

O relatório dos colchetes conta uma história parecida. Os exemplos existentes de expressões aninhadas e incompatíveis matam muitas mutações importantes, mas ainda restam sobreviventes em torno do limite do loop, do valor de retorno e dos métodos auxiliares que classificam os colchetes. Adicionar exemplos para entrada vazia, texto ao redor de colchetes, fechamentos sem par e os três pares de colchetes descreveria melhor o comportamento público do que adicionar asserções só para aumentar a pontuação.

Alguns desses casos podem ser expressos diretamente com a implementação atual:

```java
@Test
void acceptsEmptyInputAndTextWithoutBrackets() {
    assertTrue(validator.isBalanced(""));
    assertTrue(validator.isBalanced("ordinary text"));
}

@Test
void acceptsAllSupportedBracketTypes() {
    assertTrue(validator.isBalanced("()[]{}"));
    assertTrue(validator.isBalanced("text ({[value]})"));
}
```

Um colchete de fechamento sem par precisa de um contrato explícito antes de adicionarmos o teste. A implementação atual chama `stack.pop()` com a pilha vazia, então `isBalanced(")")` lança `EmptyStackException` em vez de retornar `false`. Se retornar `false` for o comportamento desejado, a implementação deveria proteger o `pop` e o teste deveria deixar esse requisito visível:

```java
@Test
void rejectsAnUnmatchedClosingBracket() {
    assertFalse(validator.isBalanced(")"));
}
```

Esse é o ciclo de feedback útil: o relatório não diz "escreva mais testes" de forma abstrata. Ele aponta um comportamento que mudou e deixa a pessoa desenvolvedora decidir se esse comportamento importa.

## Por que testes gerados por IA costumam deixar mutantes sobreviverem

Testes gerados por IA geralmente têm algumas características que o mutation testing expõe.

### Eles seguem a implementação de perto demais

Quando o mesmo assistente escreve o método e os testes, ele pode repetir as premissas da implementação nos dois lugares. O teste pode reconstruir o valor esperado com a mesma fórmula do código de produção. Se os dois cometem o mesmo erro, o teste passa sem verificar o comportamento pretendido.

Um valor esperado independente é mais seguro:

```java
assertTrue(validator.isValid("X0000001R"));
```

A asserção descreve um exemplo de negócio conhecido, em vez de chamar o mesmo cálculo para construir o resultado esperado.

### Eles preferem o caminho mais fácil por uma branch

Um teste gerado costuma usar valores comuns, porque eles dão um exemplo limpo. Valores de fronteira, coleções vazias, chaves duplicadas, fusos horários, retries e entradas malformadas exigem mais interpretação. Esses são os casos que costumam matar mutantes de condicionais, de fronteira e de valor de retorno.

### Eles afirmam que algo aconteceu

Mocks podem fazer um teste parecer detalhado quando ele verifica pouco. Um teste pode verificar que uma dependência foi chamada e ainda assim deixar passar um resultado incorreto, um argumento incorreto ou uma chamada a mais. O mutation testing pode revelar isso quando mudanças no valor retornado ou na condição de uma branch sobrevivem.

### Eles otimizam para uma saída com formato de cobertura

Um assistente consegue ver que uma linha não coberta precisa de um teste e criar um que execute a linha. Executar não basta para ter uma asserção útil. Um teste que só verifica que nenhuma exceção foi lançada pode deixar várias mutações vivas.

O mutation testing dá à pessoa desenvolvedora uma falha concreta para investigar. A pergunta muda: em vez de saber se um teste parece completo, passa a ser por que uma alteração específica sobreviveu.

## Reproduzindo o exemplo

O repositório usa Java 11 e mantém o build autocontido com Docker. A partir da raiz, o README executa tanto os testes unitários quanto o PIT pela fase `test` do Maven:

```bash
docker run --rm \
  -v "$PWD":/workspace \
  -v "$HOME/.m2":/root/.m2 \
  -w /workspace \
  maven:3.9-eclipse-temurin-11 \
  mvn test
```

O PIT está configurado no POM raiz com todos os mutadores habilitados, e seu goal `mutationCoverage` está ligado à fase `test`. Os relatórios são gravados no diretório `target/pit-reports/` de cada módulo. Um único módulo pode ser executado com `mvn -pl validators test` ou `mvn -pl text-analysis test` dentro do mesmo contêiner.

Executar o mutation testing depois que a suíte normal está verde é importante: o PIT altera o programa de propósito. A primeira execução pode ser lenta, então comece pelo código alterado na tarefa atual e use recursos incrementais quando estiverem disponíveis.

## Como usar mutation testing com código gerado por IA

Eu uso o fluxo a seguir quando um assistente gera uma implementação e seus testes.

### 1. Defina o comportamento primeiro

Escreva as entradas, saídas, erros, efeitos colaterais e fronteiras que importam. Pode ser uma lista curta ou alguns exemplos. A lista dá à revisão uma referência independente do código gerado.

Para o validador de colchetes, essa lista deve responder o que acontece com entrada vazia, texto comum, pares corretamente aninhados, pares incompatíveis, um colchete de fechamento sem par e um colchete de abertura sem par. Para o validador de documentos, deve incluir DNIs válidos e inválidos, todos os prefixos de NIE, tratamento de maiúsculas e minúsculas e entradas malformadas.

### 2. Peça ao assistente a implementação inicial e os testes

O assistente pode economizar tempo com a preparação, os fixtures e os casos repetitivos. Mesmo assim, eu leria o código antes de executar o mutation testing. Procure premissas sobre arredondamento, tratamento de nulos, tempo, ordenação, concorrência e chamadas externas.

### 3. Execute as verificações normais

Compile o código e execute a suíte de testes normal. A análise estática e os testes comuns pegam erros de sintaxe, erros de tipo e regressões conhecidas. Execute o mutation testing depois que os testes estiverem verdes, porque ele altera o programa de propósito.

### 4. Execute a ferramenta de mutação

Ferramentas como o [PIT](https://pitest.org/) para Java, o [Stryker](https://stryker-mutator.io/) para JavaScript e TypeScript e o [mutmut](https://mutmut.readthedocs.io/) para Python conseguem gerar mutantes e executar a suíte de testes contra eles.

Comece pelo código alterado na tarefa atual. Exclua código gerado ou cola de framework que não contenha decisões da aplicação, e inspecione o relatório em vez de tratar a pontuação como o resultado.

### 5. Leia cada mutante sobrevivente relevante

Para cada sobrevivente, decida qual caso se aplica:

1. O comportamento importa e a suíte de testes precisa de um teste novo.
2. O comportamento importa, mas a implementação ou o teste precisa ser alterado.
3. O mutante é equivalente ao código original e deve ser excluído.
4. O código é complicado demais para ser testado com clareza e deve ser simplificado.

Um mutante equivalente produz o mesmo comportamento observável mesmo que o código-fonte tenha mudado. Esses mutantes são uma limitação do mutation testing, não uma evidência de que a suíte é fraca. Exclua-os com um motivo documentado, em vez de adicionar uma asserção que só existe para satisfazer o relatório.

### 6. Devolva os sobreviventes ao assistente com cuidado

Um relatório de mutação é uma boa entrada para outra rodada de IA. Peça ao assistente que explique o comportamento representado por um mutante sobrevivente e proponha um teste para esse comportamento. Inclua o código original, o diff do mutante e o requisito. Pedir apenas uma pontuação de mutação mais alta pode produzir asserções acopladas à ferramenta em vez de testes que descrevem o domínio.

Revise o teste proposto e execute a ferramenta de mutação de novo. O teste deve falhar contra o mutante por um motivo que corresponda ao requisito.

## A pontuação de mutação não é uma meta em si

Uma pontuação alta ainda pode esconder testes fracos. Alguns mutantes são fáceis de matar sem verificar nenhum comportamento significativo, e alguns defeitos importantes estão fora dos operadores de mutação habilitados na ferramenta. Uma pontuação baixa também pode ser aceitável em código com branches defensivas, fronteiras de integração ou mutantes equivalentes que custam caro para eliminar.

Eu prefiro usar o mutation testing de três maneiras:

* Como ferramenta de revisão para código recém-gerado ou muito alterado.
* Como forma de encontrar testes fracos em lógica de negócio que deve mudar.
* Como verificação de regressão quando uma suíte de testes está sendo reescrita por um assistente de IA.

O objetivo não é fazer cada linha sobreviver a um número fixo de mutações. O objetivo é entender quais alterações os testes detectariam e se essas alterações representam comportamento que o sistema promete preservar.

## Conclusão

O exemplo do `mutant-testing` deixa a distinção concreta: os dois módulos chegam a 100% de cobertura de linhas e, ainda assim, o PIT encontra mutantes sobreviventes. Os testes executam o código, mas não especificam por completo suas fronteiras, seus casos negativos nem a variação algorítmica.

Essa distinção importa mais quando um único assistente de IA criou os dois lados do teste. Uma suíte que passa pode compartilhar as premissas da implementação. Os mutantes sobreviventes expõem essas premissas, apontam exemplos que faltam e criam trabalho específico para a próxima revisão.

Use o relatório de mutação como evidência, não como uma pontuação para otimizar às cegas. Mantenha os testes que descrevem comportamento real, investigue os sobreviventes, documente os mutantes equivalentes e deixe que a decisão final venha dos requisitos que o software precisa atender.

## Referências

1. [Repositório de exemplo Mutant Testing](https://github.com/tomasalmeida/mutant-testing)
2. [PIT Mutation Testing](https://pitest.org/)
3. [Stryker Mutation Testing](https://stryker-mutator.io/)
4. [Documentação do mutmut](https://mutmut.readthedocs.io/)
