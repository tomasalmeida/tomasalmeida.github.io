---
title: "Migrando de JUnit 4 a JUnit 5"
date: 2022-06-20T22:14:25+02:00
draft: false
tags: ["test", "junit5"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

En 2019 di una charla en el [Netcentric](https://www.netcentric.biz/) Summit sobre la migración a Junit5 y sus ventajas. Puedes consultar el contenido aquí:
- Vídeo: [Netcentric | JUnit 5, mockito 2 and AEM Mocks, is it true for you?](https://www.youtube.com/watch?v=XJiZbnbu6uc)
- Post del blog: [JUnit 5: leveraging new features for testing](https://www.netcentric.biz/insights/2020/07/junit5-new-features.html) 

Después de 3 años, quise revisar el procedimiento para migrar de junit4 a junit5, ¡así que vamos a ello! El resultado fue esta [PR](https://github.com/Netcentric/accesscontroltool/pull/637).

## Pasos

### 1. Dependencias

#### 1.2 pom.xml principal

En el pom.xml principal, sustituye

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
por (comprueba la última versión en https://mvnrepository.com/artifact/org.junit/junit-bom)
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

#### 1.2 pom.xml de los módulos


En el pom.xml de cada módulo, sustituye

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

### 2. Migración del código

Yo uso Intellij para migrar el código.

1. Ve a Refactor > Migrate packages and classes > Junit (4.x -> 5.x)
2. Intenta compilar tu código para ver si todos los imports se han sustituido correctamente
3. Si compila bien, ya tienes hecha la migración básica. En la mayoría de los casos tendremos que reescribir algunos tests.

### 3. Mejorando los tests

#### 3.1 @Test(expected=...)

Junit 5 tiene una forma más elegante de probar las excepciones esperadas. Si tienes

```java
@Test(expected=IllegalArgumentException.class)
public void testIfExceptionIsThrown() throws Exception {
    prepareMethod();
    methodCall();
}
```

tienes que migrarlo a

```java
@Test
void testIfExceptionIsThrown() {
    prepareMethod();
    assertThrows(IllegalArgumentException.class, () -> methodCall());
}
```

#### 3.2 @RunWith(MockitoJUnitRunner.class)

Si tienes

```java
@RunWith(MockitoJUnitRunner.class)
public class MyClassTest {
```

tienes que migrarlo a `ExtendWith` y añadir una nueva dependencia de Mockito. 

Comprueba la última versión en https://mvnrepository.com/artifact/org.mockito/mockito-junit-jupiter.

Nueva dependencia:
```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-junit-jupiter</artifactId>
    <version>4.6.1</version>
    <scope>test</scope>
</dependency>
```

Y después el nuevo ExtendWith:
```java
@ExtendWith(MockitoExtension.class)
public class MyClassTest {
```

#### 3.3 Sustituir imports

A veces la migración no consigue sustituir todos los imports. Hazlo a mano

| Import antiguo                            | Import nuevo                                       |
|-------------------------------------------|----------------------------------------------------|
| `import static org.mockito.Matchers.any;` | `import static org.mockito.ArgumentMatchers.any;`  | 
| `import static org.junit.Assert.`         | `import static org.junit.jupiter.api.Assertions.`  |  

#### 3.4 Unnecessary stubbings detected.

Las nuevas versiones de Mockito son más [estrictas con los stubbings innecesarios y quieren que uses strict stubbing](http://blog.mockito.org/2018/07/new-mockito-api-lenient.html). 
Si todavía no quieres tocar tus tests para hacerlos más estrictos, tendrás que añadir otra anotación a tu clase o añadir lenient a tu mock.

##### Configuración en la clase

Añade `@MockitoSettings(strictness = Strictness.LENIENT)`

```java
@ExtendWith(MockitoExtension.class)
@MockitoSettings(strictness = Strictness.LENIENT)
public class MyClassTest {
```

##### Configuración en el test

Añade `lenient()` delante de cada stubbing que falle:

```
lenient().when(mock.getName()).thenReturn(name);
```

#### 3.5 Tests parametrizados

En Junit5 los tests parametrizados se rediseñaron. Échale un vistazo a la [sección Parameterized Tests](https://junit.org/junit5/docs/current/user-guide/#writing-tests-parameterized-tests).

## Referencias
1. [Migrating from JUnit 4 to JUnit 5 | The IntelliJ IDEA Blog](https://blog.jetbrains.com/idea/2020/08/migrating-from-junit-4-to-junit-5/)
2. [Mockito and JUnit 5 - Using ExtendWith | Baeldung](https://www.baeldung.com/mockito-junit-5-extension)
---

Si encuentras algún error o quieres ayudarme a mejorar este artículo, por favor [comenta en la pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/7).
