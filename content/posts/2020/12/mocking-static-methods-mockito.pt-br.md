---
title: "Mockando métodos estáticos (e construtores) com o Mockito 3.5.0+"
date: 2020-12-30T23:22:39+01:00
draft: false
tags: ["mockito", "unit test"]
categories: ["test"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Desde a versão 3.4.0, o Mockito nos permite [mockar métodos estáticos](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html#48), então você não precisa adicionar o powermock como dependência para a maioria das suas necessidades.

Não vou discutir por que devemos evitar métodos estáticos ou classes helper com métodos estáticos, porque vários artigos já fazem isso muito bem ([1](https://dzone.com/articles/why-static-bad-and-how-avoid), [2](https://blog.christianposta.com/testing/java-static-methods-can-be-a-code-smell/), [3](https://www.vojtechruzicka.com/avoid-utility-classes/), etc..). No mundo real do desenvolvimento, precisamos lidar com métodos estáticos, e o mockito nos ajuda a criar testes unitários quando esses métodos estáticos estão envolvidos.

## O código

### Classe estática helper / util

Temos uma classe Helper estática com dois métodos (um com argumentos e outro sem). 

Para o nosso exemplo, adicionamos um código bem simples, mas normalmente os métodos estáticos têm código mais difícil de prever e nem sempre amigável ao junit.

```java
public class GreetingsUtil {

    public static String sayFormalGoodbye() {
        return "Farewell";
    }

    public static String getFormalHello(final String name) {
        return "Hello " + name;
    }
}
```
_Código completo disponível no [repo de exemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/main/java/pro/tomasalmeida/examples/statics/util/GreetingsUtil.java) no github_


### Nossa classe

E agora, o código que usa a classe helper

```java
public class PolitePerson {

    public String startConversationWith(final String name) {
        return GreetingsUtil.getFormalHello(name) + "!";
    }

    public String finishConversation() {
        return GreetingsUtil.sayFormalGoodbye() + "!";
    }
}
```
_Código completo disponível no [repo de exemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/main/java/pro/tomasalmeida/examples/statics/greetings/PolitePerson.java) no github_

## Adicione a dependência do mockito inline

Normalmente, com Junit5 e Mockito, adicionamos a dependência `mockito-core`, mas neste caso precisamos usar o `mockito-inline` para habilitar o mock de métodos estáticos.

```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-inline</artifactId>
    <version>3.6.28</version> 
</dependency>
```
_A versão completa do arquivo `pom.xml` pode ser encontrada no [repo de exemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/pom.xml) no github._

Como você pode ver, uso a versão 3.6.28, que era a mais recente disponível no momento em que escrevi. Confira https://mvnrepository.com/artifact/org.mockito/mockito-inline para verificar se existe uma mais nova quando você ler este artigo.

## Teste unitário

Nossos testes unitários precisam testar os dois métodos.

### Criando um teste que mocka um método estático sem argumentos

```java
@Test
void shouldFinishConversation() {

    //given the object we want to test
    PolitePerson politePerson = new PolitePerson();

    // we use a try-with-resources block
    try (MockedStatic<GreetingsUtil> greetingsUtilMockedStatic = mockStatic(GreetingsUtil.class)) {

        //given part: pay attention that inside the when we use a method reference
        greetingsUtilMockedStatic.when(GreetingsUtil::sayFormalGoodbye).thenReturn("Bye");

        //when part: we call the part of the real code which uses the static method
        final String goodbyeMessage = politePerson.finishConversation();

        //then part: we verify our mocked method is called and the class does its part (in this case, adding the "!")
        assertEquals("Bye!", goodbyeMessage);
    }
}
```
_Código completo disponível no [repo de exemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/test/java/pro/tomasalmeida/examples/statics/greetings/PolitePersonTest.java) no github_

Algumas observações sobre o código acima:
1. Importamos estaticamente o método `mockStatic` (e outros).
2. A parte do try-with-resources é um pouco verbosa e nos obriga a colocar a maior parte do código dentro do bloco `try`.
3. O método mockado usa uma referência de método; no próximo exemplo, mostramos como mudar o comportamento com base no argumento.

### Criando um teste que mocka um método estático com argumentos

```java
@Test
void shouldStartConversation() {

    //given the object we want to test
    PolitePerson politePerson = new PolitePerson();

    // we use a try-with-resources block
    try (MockedStatic<GreetingsUtil> greetingsUtilMockedStatic = mockStatic(GreetingsUtil.class)) {

        //given part: pay attention that inside the when we verify the given argument is equals to "John"
        greetingsUtilMockedStatic.when(() -> GreetingsUtil.getFormalHello(eq("John"))).thenReturn("Hello John");
    
        //when part: we call the part of the real code which uses the static method
        final String helloMessage = politePerson.startConversationWith("John");
    
        //then part: we verify our mocked method is called and the class does its part (in this case, adding the "!")
        assertEquals("Hello John!", helloMessage);
    }
}
```
_Código completo disponível no [repo de exemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/test/java/pro/tomasalmeida/examples/statics/greetings/PolitePersonTest.java) no github_

Algumas observações sobre o código acima:
1. Novamente, importamos estaticamente o método `mockStatic` (e outros).
2. Usamos uma expressão lambda dentro do when.
3. Estamos testando se o argumento recebido pelo nosso método estático mockado é igual a "John".

## Bônus: mockando construtores

Alguns métodos criam novos objetos internamente e, nos testes, podemos querer controlar como esses objetos internos se comportam. Para isso, no Mockito 3.5.0+ você também pode mockar construtores.

```java
@Test
void shouldForceAnInformalPerson() {
    // we use a try-with-resources block
    try (MockedConstruction politePersonConstructionMocked = mockConstruction(PolitePerson.class)) {

        // given part: in our example, we create the new object, but this part could be inside a method call
        PolitePerson mockedPolitePerson = new PolitePerson();

        // given part: when the mock PolitePerson finish conversation is called, an informal goodbye is sent
        when(mockedPolitePerson.finishConversation()).thenReturn("Take it easy");

        // when part: call the method
        final String informalGoodbyeMessage = mockedPolitePerson.finishConversation();

        // then part: we verify our fake message is returned and we verify the mock is called only once
        assertEquals("Take it easy", informalGoodbyeMessage);
        verify(mockedPolitePerson, times(1)).finishConversation();
    }
}
```
_Código completo disponível no [repo de exemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/test/java/pro/tomasalmeida/examples/statics/greetings/PolitePersonTest.java) no github_

Algumas observações sobre o código acima:
1. Parte given: aqui também criamos o objeto, mas no mundo real a criação do objeto faz parte da parte "then".
2. Usamos o método verify do mockito para testar que o método é chamado apenas uma vez. O `times(1)` não é necessário para o valor 1, mas prefiro colocá-lo explicitamente para deixar o código mais preciso.

Se você encontrou algum erro ou quer me ajudar a melhorar este artigo, por favor [comente no pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/1)

## Referências:
1. [Mockito documentation static methods](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html#48)
2. [Mockito documentation constructors](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html#49)
