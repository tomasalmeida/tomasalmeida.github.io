---
title: "Mutation testing para código y tests generados con IA"
date: 2026-11-10T12:00:00+01:00
draft: false
tags: ["testing", "mutation-testing", "ai"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Los asistentes de programación con IA pueden generar una implementación que funciona en pocos segundos. También pueden generar una suite de tests que pasa en el mismo tiempo. Esa velocidad es útil, pero una ejecución en verde no nos dice si los tests detectarían un defecto real.

El mutation testing nos da una forma práctica de responder a esa pregunta. Una herramienta de mutación hace pequeños cambios en el código de producción, ejecuta la suite de tests e informa de cuáles de esos cambios han detectado los tests. Los programas modificados se llaman mutantes. Si una suite de tests falla cuando hay un mutante presente, ha matado a ese mutante. Un mutante superviviente muestra un comportamiento que los tests no distinguieron.

Esto importa cuando un asistente de IA escribe tanto el código como los tests. El asistente puede producir tests verosímiles que recorren el camino feliz y se saltan las decisiones que importan. El mutation testing comprueba la relación entre la implementación y las aserciones, en lugar de limitarse a ver si el proceso de tests terminó correctamente.

## Un test que pasa es solo una señal

El [repositorio mutant-testing](https://github.com/tomasalmeida/mutant-testing) es un pequeño ejemplo en Java con dos módulos Maven independientes:

* `validators` calcula y valida las letras de control de los DNI y NIE españoles.
* `text-analysis` comprueba si los paréntesis, los corchetes y las llaves están equilibrados.

Los tests son lo bastante pequeños como para leerlos de una sentada. Los tests del validador comprueban un DNI válido (`3A`) y un NIE válido (`X0000001R`). Los tests de los corchetes comprueban una expresión equilibrada y una expresión con desajuste (`{[}]`). Todos los tests pasan. Es una evidencia útil, pero no describe todo el comportamiento de ninguna de las dos clases.

Por ejemplo, los tests del validador no comprueban un documento inválido, una entrada en minúsculas, los otros prefijos de NIE ni suficientes casos de letra de control como para ejercitar a fondo la tabla del módulo 23. Los tests de los corchetes no comprueban una expresión vacía, texto normal sin corchetes, un corchete de cierre sin pareja ni cada tipo de corchete por separado.

La cobertura de líneas no deja al descubierto esas carencias. Los informes de PIT de este proyecto muestran un 100 % de cobertura de líneas en ambos módulos:

```text
validators:    17/17 lines, 96/115 mutants killed  (83%)
text-analysis: 19/19 lines, 119/140 mutants killed (85%)
```

Los porcentajes exactos son resultados de los informes que hay actualmente en el repositorio de ejemplo, no un umbral de calidad universal. Pero ilustran el punto importante: ejecutar todas las líneas de producción es compatible con dejar sin detectar cambios que sí son significativos.

## Qué cambia el mutation testing

PIT puede aplicar cambios como sustituir una comparación, cambiar un valor de retorno, alterar un operador aritmético o eliminar una llamada a un método. Después ejecuta los tests contra cada versión modificada. Una mutación útil es la que representa un error plausible en el código de producción.

En `BalancedBracketsValidator`, la implementación apila los corchetes de apertura, desapila cuando encuentra uno de cierre y comprueba si la pareja coincide:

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

El test existente de la expresión con desajuste mata mutaciones en la lógica de emparejamiento. Otros supervivientes muestran que la suite no ha especificado del todo el comportamiento alrededor del bucle y de los métodos auxiliares. Lo más llamativo es que la implementación llama a `stack.pop()` para un corchete de cierre incluso cuando la pila está vacía. Por eso, una entrada como `")"` merece una decisión explícita: ¿debería devolver `false`, o forma parte del contrato lanzar una excepción? El mutation testing no puede elegir el requisito, pero hace visible la decisión que falta.

El resultado se suele resumir como una puntuación de mutación:

```text
mutation score = killed mutants / (all mutants - excluded mutants)
```

La puntuación es una señal útil, pero los mutantes supervivientes nos cuentan más que el número. Muestran dónde los tests dejan pasar desapercibido un cambio de comportamiento significativo.

El mutation testing no demuestra que la implementación sea correcta. Un test puede matar a un mutante por una razón equivocada, y un operador de mutación no puede representar todos los posibles fallos de producción. La técnica mide la solidez de la suite de tests frente a un conjunto definido de cambios pequeños. Es una comprobación mucho más fuerte que la cobertura de líneas por sí sola.

## Qué revelan los informes del repositorio

El informe del validador contiene supervivientes en varios puntos interesantes:

* Sustituir el retorno de `isValid` por `true` sobrevive porque los tests solo comprueban documentos válidos. Un test con un documento inválido haría el contrato más explícito.
* Cambiar la conversión de mayúsculas/minúsculas en `getControlDigit` sobrevive en una mutación, así que el comportamiento respecto a las mayúsculas no está del todo distinguido.
* Cambiar el `23` en el cálculo de la letra de control sobrevive. Los ejemplos actuales no cubren suficientes restos distintos para proteger ese algoritmo.
* Sobreviven varias mutaciones alrededor de la conversión del prefijo del NIE. Probar `Y` y `Z`, además de `X`, comprobaría el mapeo y no solo un prefijo.

Por ejemplo, estos tests añadirían una aserción negativa y ejercitarían los tres prefijos de NIE:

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

El cálculo también merece ejemplos con restos distintos, en lugar de un único número de documento:

```java
@Test
void calculatesDifferentControlLetters() {
    assertEquals('T', validator.getControlDigit("00000000"));
    assertEquals('R', validator.getControlDigit("00000001"));
    assertEquals('Z', validator.getControlDigit("12345678"));
}
```

El informe de los corchetes cuenta algo parecido. Los ejemplos existentes de expresiones anidadas y con desajuste matan muchas mutaciones importantes, pero quedan supervivientes alrededor del límite del bucle, del valor de retorno y de los métodos auxiliares que clasifican los corchetes. Añadir ejemplos para la entrada vacía, el texto alrededor de los corchetes, los cierres sin pareja y los tres pares de corchetes describiría mejor el comportamiento público que añadir aserciones solo para subir la puntuación.

Algunos de esos casos se pueden expresar directamente con la implementación actual:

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

Un corchete de cierre sin pareja necesita un contrato explícito antes de añadir su test. La implementación actual llama a `stack.pop()` con la pila vacía, así que `isBalanced(")")` lanza `EmptyStackException` en lugar de devolver `false`. Si el comportamiento deseado es devolver `false`, la implementación debería proteger el `pop` y el test debería hacer visible ese requisito:

```java
@Test
void rejectsAnUnmatchedClosingBracket() {
    assertFalse(validator.isBalanced(")"));
}
```

Este es el ciclo de feedback útil: el informe no dice «escribe más tests» en abstracto. Señala un comportamiento que ha cambiado y deja que sea la persona que desarrolla quien decida si ese comportamiento importa.

## Por qué los tests generados con IA suelen dejar sobrevivir mutantes

Los tests generados con IA suelen tener varias características que el mutation testing deja al descubierto.

### Siguen demasiado de cerca la implementación

Cuando el mismo asistente escribe el método y sus tests, puede repetir en ambos sitios las suposiciones de la implementación. El test puede reconstruir el valor esperado con la misma fórmula que el código de producción. Si ambos cometen el mismo error, el test pasa sin comprobar el comportamiento previsto.

Es más seguro usar un valor esperado independiente:

```java
assertTrue(validator.isValid("X0000001R"));
```

La aserción describe un ejemplo de negocio conocido, en lugar de llamar al mismo cálculo para construir el resultado esperado.

### Prefieren el camino más fácil por una rama

Un test generado suele usar valores corrientes porque hacen un ejemplo limpio. Los valores límite, las colecciones vacías, las claves duplicadas, las zonas horarias, los reintentos y las entradas mal formadas requieren más interpretación. Esos son los casos que suelen matar a los mutantes de condicionales, de límites y de valores de retorno.

### Afirman que algo ocurrió

Los mocks pueden hacer que un test parezca detallado cuando comprueba poco. Un test puede verificar que se llamó a una dependencia y aun así no detectar un resultado incorrecto, un argumento incorrecto o una llamada de más. El mutation testing puede revelarlo cuando sobreviven cambios en el valor devuelto o en la condición de una rama.

### Optimizan para una salida con forma de cobertura

Un asistente puede ver que una línea sin cubrir necesita un test y crear uno que ejecute esa línea. Ejecutar no basta para tener una aserción útil. Un test que solo comprueba que no se lanzó ninguna excepción puede dejar vivas varias mutaciones.

El mutation testing le da a quien desarrolla un fallo concreto que investigar. La pregunta cambia: ya no es si un test parece completo, sino por qué ha sobrevivido un cambio concreto.

## Reproducir el ejemplo

El repositorio apunta a Java 11 y mantiene la compilación autocontenida con Docker. Desde su raíz, el README ejecuta tanto los tests unitarios como PIT a través de la fase `test` de Maven:

```bash
docker run --rm \
  -v "$PWD":/workspace \
  -v "$HOME/.m2":/root/.m2 \
  -w /workspace \
  maven:3.9-eclipse-temurin-11 \
  mvn test
```

PIT está configurado en el POM raíz con todos los mutadores activados, y su goal `mutationCoverage` está enlazado a `test`. Los informes se escriben bajo el directorio `target/pit-reports/` de cada módulo. Se puede ejecutar un único módulo con `mvn -pl validators test` o `mvn -pl text-analysis test` dentro del mismo contenedor.

Ejecutar el mutation testing después de que la suite normal esté en verde es importante: PIT modifica el programa deliberadamente. La primera ejecución puede ser lenta, así que empieza por el código que ha cambiado en la tarea actual y usa las funciones incrementales cuando estén disponibles.

## Cómo usar mutation testing con código generado por IA

Sigo este flujo de trabajo cuando un asistente genera una implementación y sus tests.

### 1. Define primero el comportamiento

Escribe las entradas, salidas, errores, efectos secundarios y límites que importan. Puede ser una lista corta o unos cuantos ejemplos. La lista le da a la revisión una referencia independiente del código generado.

Para el validador de corchetes, esa lista debería responder qué ocurre con una entrada vacía, con texto normal, con parejas correctamente anidadas, con parejas que no coinciden, con un corchete de cierre sin pareja y con un corchete de apertura sin pareja. Para el validador de documentos, debería incluir DNI válidos e inválidos, todos los prefijos de NIE, el tratamiento de mayúsculas y minúsculas y las entradas mal formadas.

### 2. Pide al asistente la implementación inicial y los tests

El asistente puede ahorrar tiempo en la preparación, los fixtures y los casos repetitivos. Aun así, leería el código antes de ejecutar el mutation testing. Busca suposiciones sobre redondeo, tratamiento de nulos, tiempo, orden, concurrencia y llamadas externas.

### 3. Ejecuta las comprobaciones habituales

Compila el código y ejecuta la suite de tests normal. El análisis estático y los tests habituales detectan errores de sintaxis, errores de tipos y regresiones conocidas. Ejecuta el mutation testing cuando los tests estén en verde, porque modifica el programa deliberadamente.

### 4. Ejecuta la herramienta de mutación

Herramientas como [PIT](https://pitest.org/) para Java, [Stryker](https://stryker-mutator.io/) para JavaScript y TypeScript, y [mutmut](https://mutmut.readthedocs.io/) para Python pueden generar mutantes y ejecutar la suite de tests contra ellos.

Empieza por el código que ha cambiado en la tarea actual. Excluye el código generado o el pegamento del framework que no contenga decisiones de la aplicación, e inspecciona el informe en lugar de tratar su puntuación como el resultado.

### 5. Lee todos los mutantes supervivientes que sean relevantes

Para cada superviviente, decide qué caso aplica:

1. El comportamiento importa y la suite de tests necesita un test nuevo.
2. El comportamiento importa, pero hay que cambiar la implementación o el test.
3. El mutante es equivalente al código original y debe excluirse.
4. El código es demasiado complicado para probarlo con claridad y debe simplificarse.

Un mutante equivalente produce el mismo comportamiento observable aunque el código fuente haya cambiado. Estos mutantes son una limitación del mutation testing, no una prueba de que la suite sea débil. Exclúyelos documentando el motivo, en lugar de añadir una aserción que solo existe para satisfacer al informe.

### 6. Devuelve los supervivientes al asistente con cuidado

Un informe de mutación es una buena entrada para otra pasada de IA. Pide al asistente que explique el comportamiento que representa un mutante superviviente y que proponga un test para ese comportamiento. Incluye el código original, el diff del mutante y el requisito. Pedir solo una puntuación de mutación más alta puede producir aserciones acopladas a la herramienta en lugar de tests que describan el dominio.

Revisa el test propuesto y vuelve a ejecutar la herramienta de mutación. El test debería fallar contra el mutante por una razón que coincida con el requisito.

## La puntuación de mutación no es un objetivo en sí misma

Una puntuación alta aún puede esconder tests débiles. Algunos mutantes son fáciles de matar sin comprobar un comportamiento significativo, y algunos defectos importantes quedan fuera de los operadores de mutación que tiene activados la herramienta. Una puntuación baja también puede ser aceptable en código con ramas defensivas, fronteras de integración o mutantes equivalentes que son caros de eliminar.

Prefiero usar el mutation testing de tres maneras:

* Como herramienta de revisión para código recién generado o muy modificado.
* Como forma de encontrar tests débiles en lógica de negocio que se espera que cambie.
* Como comprobación de regresión cuando un asistente de IA está reescribiendo una suite de tests.

El objetivo no es que cada línea sobreviva a un número fijo de mutaciones. El objetivo es entender qué cambios detectarían los tests y si esos cambios representan un comportamiento que el sistema promete conservar.

## Conclusión

El ejemplo de `mutant-testing` hace concreta la distinción: ambos módulos alcanzan el 100 % de cobertura de líneas y, aun así, PIT encuentra mutantes supervivientes. Los tests ejecutan el código, pero no especifican del todo sus límites, sus casos negativos ni la variación algorítmica.

Esa distinción importa sobre todo cuando un único asistente de IA ha creado los dos lados del test. Una suite que pasa puede compartir las suposiciones de la implementación. Los mutantes supervivientes dejan esas suposiciones al descubierto, señalan los ejemplos que faltan y generan trabajo concreto para la siguiente revisión.

Usa el informe de mutación como evidencia, no como una puntuación que optimizar a ciegas. Conserva los tests que describen comportamiento real, investiga los supervivientes, documenta los mutantes equivalentes y deja que la decisión final salga de los requisitos que debe cumplir el software.

## Referencias

1. [Repositorio de ejemplo Mutant Testing](https://github.com/tomasalmeida/mutant-testing)
2. [PIT Mutation Testing](https://pitest.org/)
3. [Stryker Mutation Testing](https://stryker-mutator.io/)
4. [Documentación de mutmut](https://mutmut.readthedocs.io/)
