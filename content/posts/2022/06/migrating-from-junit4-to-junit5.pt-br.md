---
title: "Migrando do JUnit 4 para o JUnit 5"
date: 2022-06-20T22:14:25+02:00
draft: false
tags: ["test", "junit5"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Em 2019, dei uma palestra no [Netcentric](https://www.netcentric.biz/) Summit sobre a migração para o Junit5 e suas vantagens. Você pode conferir o conteúdo aqui:
- Vídeo: [Netcentric | JUnit 5, mockito 2 and AEM Mocks, is it true for you?](https://www.youtube.com/watch?v=XJiZbnbu6uc)
- Post no blog: [JUnit 5: leveraging new features for testing](https://www.netcentric.biz/insights/2020/07/junit5-new-features.html) 

Depois de 3 anos, quis revisitar o procedimento de migração do junit4 para o junit5, então vamos lá! O resultado foi este [PR](https://github.com/Netcentric/accesscontroltool/pull/637).

## Passos

### 1. Dependências

#### 1.2 pom.xml principal

No pom.xml principal, substitua

```
<dependencyManagement>
    <dependencies>
...
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.xx</version>
            <scope>test</scope>
        </dependency>
...
   </dependencies>
</dependencyManagement>
```
por (confira a última versão em https://mvnrepository.com/artifact/org.junit/junit-bom)
```
<dependencyManagement>
    <dependencies>
...
      <!-- Junit bill of materials -->
      <dependency>
        <groupId>org.junit</groupId>
        <artifactId>junit-bom</artifactId>        
        <version>5.8.2</version>
        <type>pom</type>
        <scope>import</scope> 
      </dependency>
...
   </dependencies>
</dependencyManagement>
```

#### 1.2 pom.xml dos módulos


No pom.xml de cada módulo, substitua

```
<dependencies>
...
   <dependency>
        <groupId>junit</groupId>
        <artifactId>junit</artifactId>
        <scope>test</scope>
    </dependency>
...
</dependencies>
```
por
```
<dependencies>
...
    <dependency>
       <groupId>org.junit.jupiter</groupId>
       <artifactId>junit-jupiter-api</artifactId>
       <scope>test</scope>
    </dependency>
    <!-- temporarily needed until the tests migration -->
    <dependency>
       <groupId>org.junit.vintage</groupId>
       <artifactId>junit-vintage-engine</artifactId>
       <scope>test</scope>
    </dependency>
...
</dependencies>
```

### 2. Migração do código

Eu uso o Intellij para migrar o código.

1. Vá em Refactor > Migrate packages and classes > Junit (4.x -> 5.x)
2. Tente compilar seu código para ver se todos os imports foram substituídos corretamente
3. Se compilar sem problemas, a migração básica está feita. Na maioria dos casos, vamos precisar reescrever alguns testes.

### 3. Melhorando os testes

#### 3.1 @Test(expected=...)

O Junit 5 tem uma forma mais elegante de testar exceções esperadas. Se você tem

```java
@Test(expected=IllegalArgumentException.class)
public void testIfExceptionIsThrown() throws Exception {
    prepareMethod();
    methodCall();
}
```

precisa migrar para

```java
@Test
void testIfExceptionIsThrown() {
    prepareMethod();
    assertThrows(IllegalArgumentException.class, () -> methodCall());
}
```

#### 3.2 @RunWith(MockitoJUnitRunner.class)

Se você tem

```java
@RunWith(MockitoJUnitRunner.class)
public class MyClassTest {
```

precisa migrar para o `ExtendWith` e adicionar uma nova dependência do Mockito. 

Confira a última versão em https://mvnrepository.com/artifact/org.mockito/mockito-junit-jupiter.

Nova dependência:
```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>4.6.1</version>
    <scope>test</scope>
</dependency>
```

E depois o novo ExtendWith:
```java
@ExtendWith(MockitoExtension.class)
public class MyClassTest {
```

#### 3.3 Substituir imports

Às vezes a migração não consegue substituir todos os imports. Faça isso manualmente

| Import antigo                             | Import novo                                        |
|-------------------------------------------|----------------------------------------------------|
| `import static org.mockito.Matchers.any;` | `import static org.mockito.ArgumentMatchers.any;`  | 
| `import static org.junit.Assert.`         | `import static org.junit.jupiter.api.Assertions.`  |  

#### 3.4 Unnecessary stubbings detected.

As novas versões do Mockito são mais [rigorosas com stubbings desnecessários e querem que você use strict stubbing](http://blog.mockito.org/2018/07/new-mockito-api-lenient.html). 
Se você ainda não quer mexer nos seus testes para torná-los mais rigorosos, vai precisar adicionar outra anotação na sua classe ou adicionar lenient ao seu mock.

##### Configuração na classe

Adicione `@MockitoSettings(strictness = Strictness.LENIENT)`

```java
@ExtendWith(MockitoExtension.class)
@MockitoSettings(strictness = Strictness.LENIENT)
public class MyClassTest {
```

##### Configuração no teste

Adicione `lenient()` na frente de cada stubbing que falhar:

```
lenient().when(mock.getName()).thenReturn(name);
```

#### 3.5 Testes parametrizados

No Junit5 os testes parametrizados foram redesenhados. Dê uma olhada na [seção Parameterized Tests](https://junit.org/junit5/docs/current/user-guide/#writing-tests-parameterized-tests).

## Referências
1. [Migrating from JUnit 4 to JUnit 5 | The IntelliJ IDEA Blog](https://blog.jetbrains.com/idea/2020/08/migrating-from-junit-4-to-junit-5/)
2. [Mockito and JUnit 5 - Using ExtendWith | Baeldung](https://www.baeldung.com/mockito-junit-5-extension)
---

Se você encontrou algum erro ou quer me ajudar a melhorar este artigo, por favor [comente no pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/7).
