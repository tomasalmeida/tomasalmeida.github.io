---
title: "Crear un archetype a partir de un proyecto existente"
date: 2021-05-29T15:13:31+02:00
draft: false
tags: ["maven", "archetypes"]
categories: ["development"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Si estás creando una nube de microservicios o trabajas en un entorno en el que tienes que generar varios proyectos o módulos maven, resulta muy útil crear archetypes para gestionar la creación de estos nuevos módulos/proyectos.

## ¿Qué es un archetype?
[Un archetype de Maven](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html) es un proyecto plantilla. Maven ofrece varios archetypes que te permiten crear nuevos módulos maven listos para ejecutarse en pocos segundos.

## ¿Cómo usar un archetype genérico?
[Usar un archetype](https://maven.apache.org/archetype/maven-archetype-plugin/usage.html) es bastante sencillo. Si quieres generar un archetype de la lista por defecto, solo tienes que ejecutar:

```
mvn archetype:generate
```
Después elige una de las opciones, introduce los datos y confirma. El nuevo proyecto ya estará creado.

## ¿Cómo usar un archetype personalizado?

En este caso, tenemos que especificar el groupId y el artifactId del archetype para poder usar uno personalizado. Como ejemplo, veamos el [archetype que ofrece Adobe para AEM](https://github.com/adobe/aem-project-archetype):

```
mvn archetype:generate  \
     -DarchetypeGroupId=com.adobe.aem \
     -D archetypeArtifactId=aem-project-archetype \
     -D archetypeVersion=27
```

Si ejecutas el comando, te preguntará por algunas propiedades de tu proyecto. Algunas propiedades son estándar (`groupId`, `version`, `artifactId` y `package`), pero otras son específicas de este artefacto, como `appTitle` o `sdkVersion`. Estas propiedades ayudan al archetype a generar un nuevo proyecto por ti y, en pocos segundos y sin saber nada de Adobe AEM, tienes tu nuevo proyecto listo para ejecutarse.

## ¿Cómo funciona el archetype?

Internamente, un archetype tiene todos los ficheros (el pom, las clases, el readme, etc...) con variables que se sustituyen durante la generación del proyecto. Como ejemplo, puedes ver estas variables en varias partes del pom que aparece a continuación.

```xml

<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>${groupId}</groupId>
        <artifactId>${rootArtifactId}</artifactId>
        <version>${version}</version>
        <relativePath>../pom.xml</relativePath>
    </parent>
    <artifactId>${artifactId}</artifactId>
    <name>${appTitle} - Core</name>
    <description>Core bundle for ${appTitle}</description>
...
```
Ejemplo extraído del [proyecto adobe/aem-project-archetype de Github](https://github.com/adobe/aem-project-archetype/blob/71d3bbcba7ec37897910ca8042b61004f0963c34/src/main/archetype/core/pom.xml#L17-L28)

Maven tiene una [buena documentación sobre cómo organizar y crear tu archetype](https://maven.apache.org/guides/mini/guide-creating-archetypes.html) desde cero.

## Crear un archetype a partir de un proyecto

En la mayoría de los casos, es difícil mantener un archetype porque:
1. No es un proyecto en sí, así que tienes que usar tu archetype para ver si el proyecto generado funciona.
2. Las plantillas están bien, pero son difíciles de leer y tienes que "imaginarte" cómo quedará el código después.
3. Somos vagos, y si algo es difícil de entender, será difícil de mantener. La gente volverá a copiar y pegar proyectos y a reemplazar el texto.

Una forma sencilla de evitar todas estas limitaciones es crear un archetype a partir de un proyecto de ejemplo. Nuestro proyecto de ejemplo es un proyecto perfectamente compilable con todas las configuraciones que queremos mantener en los clones. 

### Crea tu proyecto de ejemplo para el archetype

Conviene que el proyecto de ejemplo del archetype tenga algunas características:
1. Debe ser simple, pero completo. Acuérdate de incluir todas las dependencias y un ejemplo de cada elemento de tu proyecto. Por ejemplo, si el proyecto es un microservicio, tiene sentido incluir un controller, un service y un repository.
2. Ponle nombres coherentes (lo verás en los siguientes pasos). Por ejemplo, te recomiendo tener un controller llamado `ArchetypeExampleController` que hable con `ArchetypeExampleService`.
3. En cada fichero, usa el mismo prefijo en las variables, para que sea fácil reemplazarlas. Por ejemplo, si necesitas una variable para tu `ArchetypeExampleService`, un buen nombre es `archetypeVariableService`.
4. Incluye los dotfiles como parte de este proyecto y un buen readme.

### archetype:create-from-project

El goal de maven [archetype:create-from-project](https://maven.apache.org/archetype/maven-archetype-plugin/create-from-project-mojo.html) es la clave para generar un archetype a partir de un proyecto.

Como parte de la configuración, puedes pasar como parámetro un fichero archetype.properties. Este fichero de propiedades debería tener este aspecto:

```properties
# estas son propiedades estándar
package=com.almeida.tomas
groupId=archetype.it
artifactId=basic
version=1.0.0-SNAPSHOT

# aquí añadimos nuestras propiedades personalizadas
defaultClassPrefix=ArchetypeExample
defaultVariablePrefix=archetypeVariable
```

Como ves, solo he incluido la parte que cambia de los ficheros o las variables, y maven se encargará de reemplazarlas por mí.

### Paso a paso

Repasemos todos los pasos desde nuestro proyecto de ejemplo hasta nuestro archetype.

#### 1. Renombra todos los dotfiles 

Es un problema conocido que los dotfiles no se incluyen en el archetype. Así que tenemos que renombrarlos para que también se incluyan en el archetype generado (y en el proyecto posterior).

```shell
mv .gitignore dot.gitignore
mv .file dot.file
```

#### 2. Llama al goal de maven con los parámetros deseados. 

```shell
mvn -U clean archetype:create-from-project \
      -Dinteractive=false \
      -DkeepParent=true \
      -DpropertyFile=archetype.properties \
      -DpackageName=com.almeida.tomas \
      -Darchetype.filteredExtensions=java,xml,md
```
En la [documentación](https://maven.apache.org/archetype/maven-archetype-plugin/create-from-project-mojo.html) puedes ver más parámetros y por qué y cuándo se usan, pero, en resumen:
- `-Dinteractive=false`: el modo interactivo está desactivado.
- `-DkeepParent=true`: mantiene el parent. 
- `-DpropertyFile=archetype.properties`: usa nuestro fichero archetype.properties para buscar las variables. 
- `-DpackageName=com.almeida.tomas`: el nombre del paquete de las fuentes java que deben incluirse en el archetype.
- `-Darchetype.filteredExtensions=java,xml,md`: se revisarán los ficheros con las extensiones indicadas y se cambiarán por las variables tanto su contenido como el nombre de los ficheros.

#### 3. Limpia los metadatos del archetype generado

En algunos casos, la generación incluye un valor por defecto de una propiedad y queremos asegurarnos de que el usuario rellene todos los valores.

```shel
cd target/generated-sources/archetype/
sed -i 's/.*defaultValue.*//g' src/main/resources/META-INF/maven/archetype-metadata.xml 
```

#### 4. Instala o despliega el archetype
Si estás ejecutando estos comandos en local, instala el archetype en tu repositorio local:
```shell
# asegúrate de estar en la carpeta target/generated-sources/archetype
mvn -B -U clean install
```

Mi recomendación es configurar un job de Jenkins, de forma que cada vez que se haga push de un cambio al proyecto, Jenkins ejecute los comandos y suba una nueva versión a tu repositorio. 

```shell
# despliega el archetype en el repositorio
mvn -B -U clean deploy
```

## Usa el archetype que has creado

El archetype creado tendrá el mismo artifactId con el sufijo `-archetype`. Así que, siguiendo nuestro ejemplo:

```shell
mvn archetype:generate \
     -DarchetypeGroupId=tomas.examples \
     -DarchetypeArtifactId=archetypeProject-archetype \
     -DarchetypeVersion=1.0.0-SNAPSHOT
```

Ahora nos pedirá un valor para las variables por defecto y las personalizadas:

```shell
Define value for property 'groupId': com.tomas.almeida
Define value for property 'artifactId': demo-project
Define value for property 'version' 1.0-SNAPSHOT: 1.0.0-SNAPSHOT
Define value for property 'package' com.tomas.almeida: com.tomas.almeida.domain 
Define value for property 'defaultClassPrefix': Demo 
Define value for property 'defaultVariablePrefix': demo

```

Confirma que los valores que has introducido son correctos:

```shell
Confirm properties configuration:
groupId: com.tomas.almeida
artifactId: demo-project
version: 1.0.0-SNAPSHOT
package: com.tomas.almeida.domain 
defaultClassPrefix: Demo
defaultVariablePrefix: demo
 Y: : Y
```

Se creará una nueva carpeta con el nombre del artifactId. En nuestro ejemplo, `demo-project`.

```shell
cd demo-project
```

Hay que renombrar los dotfiles:

```shell
mv dot.gitignore .gitignore
mv dot.file .file
```

¡Ya puedes crear varios clones de tu proyecto de ejemplo del archetype en cuestión de minutos!

---
Si encuentras algún error o quieres ayudarme a mejorar este artículo, por favor [comenta en la pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/5).
