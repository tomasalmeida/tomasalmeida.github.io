---
title: "Mockear métodos estáticos (y constructores) con Mockito 3.5.0+"
date: 2020-12-30T23:22:39+01:00
draft: false
tags: ["mockito", "unit test"]
categories: ["test"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Desde la versión 3.4.0, Mockito nos permite [mockear métodos estáticos](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html#48), así que ya no necesitas añadir powermock como dependencia para la mayoría de tus necesidades.

No voy a discutir por qué deberíamos evitar los métodos estáticos o las clases helper con métodos estáticos, porque varios artículos ya lo hacen muy bien ([1](https://dzone.com/articles/why-static-bad-and-how-avoid), [2](https://blog.christianposta.com/testing/java-static-methods-can-be-a-code-smell/), [3](https://www.vojtechruzicka.com/avoid-utility-classes/), etc..). En el mundo real del desarrollo tenemos que lidiar con métodos estáticos, y mockito nos ayuda a crear tests unitarios cuando intervienen estos métodos estáticos.

## El código

### Clase estática helper / util

Tenemos una clase Helper estática con dos métodos (uno con argumentos y otro sin ellos). 

Para nuestro ejemplo hemos añadido un código muy sencillo, pero normalmente los métodos estáticos tienen código más difícil de predecir y no siempre amigable para junit.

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
_Código completo disponible en el [repo de ejemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/main/java/pro/tomasalmeida/examples/statics/util/GreetingsUtil.java) en github_


### Nuestra clase

Y ahora, el código que usa la clase helper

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
_Código completo disponible en el [repo de ejemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/main/java/pro/tomasalmeida/examples/statics/greetings/PolitePerson.java) en github_

## Añade la dependencia de mockito inline

Normalmente, con Junit5 y Mockito añadimos la dependencia `mockito-core`, pero en este caso necesitamos usar `mockito-inline` para habilitar el mockeo de métodos estáticos.

```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-inline</artifactId>
    <version>3.6.28</version> 
</dependency>
```
_La versión completa del fichero `pom.xml` se puede encontrar en el [repo de ejemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/pom.xml) en github._

Como ves, uso la versión 3.6.28, que era la última disponible en el momento de escribir esto. Consulta https://mvnrepository.com/artifact/org.mockito/mockito-inline para comprobar si hay una más reciente cuando leas este artículo.

## Test unitario

Nuestros tests unitarios tienen que probar ambos métodos.

### Creando un test que mockea un método estático sin argumentos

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
_Código completo disponible en el [repo de ejemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/test/java/pro/tomasalmeida/examples/statics/greetings/PolitePersonTest.java) en github_

Algunas notas sobre el código anterior:
1. Hemos importado estáticamente el método `mockStatic` (y otros).
2. La parte del try-with-resources es un poco verbosa y nos obliga a poner la mayor parte del código dentro del bloque `try`.
3. El método mockeado usa una referencia a método; en el siguiente ejemplo mostramos cómo cambiar el comportamiento en función del argumento.

### Creando un test que mockea un método estático con argumentos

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
_Código completo disponible en el [repo de ejemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/test/java/pro/tomasalmeida/examples/statics/greetings/PolitePersonTest.java) en github_

Algunas notas sobre el código anterior:
1. De nuevo, hemos importado estáticamente el método `mockStatic` (y otros).
2. Usamos una expresión lambda dentro del when.
3. Estamos comprobando si el argumento recibido por nuestro método estático mockeado es igual a "John".

## Extra: mockear constructores

Algunos métodos crean objetos nuevos en su interior y, para los tests, podemos querer controlar cómo se comportan esos objetos internos. Para eso, en Mockito 3.5.0+ también puedes mockear constructores.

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
_Código completo disponible en el [repo de ejemplos](https://github.com/tomasalmeida/articles-examples/blob/main/mockito/static/src/test/java/pro/tomasalmeida/examples/statics/greetings/PolitePersonTest.java) en github_

Algunas notas sobre el código anterior:
1. Parte given: aquí también hemos creado el objeto, pero en el mundo real la creación del objeto forma parte de la parte "then".
2. Usamos el método verify de mockito para comprobar que el método se llama una sola vez. El `times(1)` no es necesario para el valor 1, pero prefiero ponerlo explícitamente para que el código sea más preciso.

Si has encontrado algún error o quieres ayudarme a mejorar este artículo, por favor [comenta el pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/1)

## Referencias:
1. [Mockito documentation static methods](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html#48)
2. [Mockito documentation constructors](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html#49)
