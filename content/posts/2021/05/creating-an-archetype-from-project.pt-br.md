---
title: "Criando um archetype a partir de um projeto existente"
date: 2021-05-29T15:13:31+02:00
draft: false
tags: ["maven", "archetypes"]
categories: ["development"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Se você está criando uma nuvem de microsserviços ou trabalha em um ambiente em que precisa gerar vários projetos ou módulos maven, é muito útil criar archetypes para cuidar da criação desses novos módulos/projetos.

## O que é um archetype?
[Um archetype do Maven](https://maven.apache.org/guides/introduction/introduction-to-archetypes.html) é um projeto-modelo. O Maven oferece vários archetypes que permitem criar novos módulos maven prontos para rodar em poucos segundos.

## Como usar um archetype genérico?
[Usar um archetype](https://maven.apache.org/archetype/maven-archetype-plugin/usage.html) é bem simples. Se você quer gerar um archetype da lista padrão, basta rodar:

```
mvn archetype:generate
```
Depois escolha uma das opções, informe os detalhes e confirme. O novo projeto já estará criado.

## Como usar um archetype personalizado?

Nesse caso, precisamos especificar o groupId e o artifactId do archetype para conseguir usar um personalizado. Como exemplo, vamos ver o [archetype fornecido pela Adobe para o AEM](https://github.com/adobe/aem-project-archetype):

```
mvn archetype:generate  \
     -DarchetypeGroupId=com.adobe.aem \
     -D archetypeArtifactId=aem-project-archetype \
     -D archetypeVersion=27
```

Se você rodar o comando, ele vai perguntar algumas propriedades do seu projeto. Algumas propriedades são padrão (`groupId`, `version`, `artifactId` e `package`), mas outras são específicas desse artefato, como `appTitle` ou `sdkVersion`. Essas propriedades ajudam o archetype a gerar um novo projeto para você e, em poucos segundos e sem saber nada de Adobe AEM, você tem seu novo projeto pronto para rodar.

## Como o archetype funciona?

Internamente, um archetype tem todos os arquivos (o pom, as classes, o readme, etc...) com variáveis que serão substituídas durante a geração do projeto. Como exemplo, você pode ver essas variáveis em várias partes do pom abaixo.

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
Exemplo extraído do [projeto adobe/aem-project-archetype do Github](https://github.com/adobe/aem-project-archetype/blob/71d3bbcba7ec37897910ca8042b61004f0963c34/src/main/archetype/core/pom.xml#L17-L28)

O Maven tem uma [boa documentação sobre como organizar e criar o seu archetype](https://maven.apache.org/guides/mini/guide-creating-archetypes.html) do zero.

## Criando um archetype a partir de um projeto

Na maioria dos casos, é difícil manter um archetype porque:
1. Ele não é um projeto de verdade, então você precisa usar o seu archetype para ver se o projeto gerado funciona.
2. Templates são bons, mas são difíceis de ler e você precisa "imaginar" como o código vai ficar depois.
3. Somos preguiçosos, e se algo é difícil de entender, vai ser difícil de manter. As pessoas vão voltar a copiar e colar projetos e substituir o texto.

Uma forma simples de contornar todas essas limitações é criar um archetype a partir de um projeto de exemplo. Nosso projeto de exemplo é um projeto perfeitamente compilável, com todas as configurações que queremos manter nos clones. 

### Crie o seu projeto de exemplo do archetype

Algumas características são desejáveis no projeto de exemplo do archetype:
1. Ele deve ser simples, mas completo. Lembre-se de incluir todas as dependências e um exemplo de cada elemento do seu projeto. Por exemplo, se o projeto é um microsserviço, faz sentido incluir um controller, um service e um repository.
2. Dê nomes coerentes (você vai ver isso nos próximos passos). Eu recomendo, por exemplo, ter um controller chamado `ArchetypeExampleController` que conversa com o `ArchetypeExampleService`.
3. Em cada arquivo, use o mesmo prefixo nas variáveis, para facilitar a substituição. Por exemplo, se você precisa de uma variável para o seu `ArchetypeExampleService`, um bom nome é `archetypeVariableService`.
4. Inclua os dotfiles como parte desse projeto e um bom readme.

### archetype:create-from-project

O goal do maven [archetype:create-from-project](https://maven.apache.org/archetype/maven-archetype-plugin/create-from-project-mojo.html) é a chave para gerar um archetype a partir de um projeto.

Como parte da configuração, você pode passar um arquivo archetype.properties como parâmetro. Esse arquivo de propriedades deve ficar assim:

```properties
# estas são propriedades padrão
package=com.almeida.tomas
groupId=archetype.it
artifactId=basic
version=1.0.0-SNAPSHOT

# aqui adicionamos nossas propriedades personalizadas
defaultClassPrefix=ArchetypeExample
defaultVariablePrefix=archetypeVariable
```

Como você pode ver, incluí apenas a parte que muda nos arquivos ou nas variáveis, e o maven se encarrega de substituí-las para mim.

### Passo a passo

Vamos percorrer todos os passos, do nosso projeto de exemplo até o nosso archetype.

#### 1. Renomeie todos os dotfiles 

É um problema conhecido que os dotfiles não são incluídos no archetype. Então precisamos renomeá-los para que também sejam incluídos no archetype gerado (e no projeto posterior).

```shell
mv .gitignore dot.gitignore
mv .file dot.file
```

#### 2. Chame o goal do maven com os parâmetros desejados. 

```shell
mvn -U clean archetype:create-from-project \
      -Dinteractive=false \
      -DkeepParent=true \
      -DpropertyFile=archetype.properties \
      -DpackageName=com.almeida.tomas \
      -Darchetype.filteredExtensions=java,xml,md
```
Na [documentação](https://maven.apache.org/archetype/maven-archetype-plugin/create-from-project-mojo.html) você pode ver mais parâmetros e por que e quando são usados, mas, resumindo:
- `-Dinteractive=false`: o modo interativo é desativado.
- `-DkeepParent=true`: mantém o parent. 
- `-DpropertyFile=archetype.properties`: usa o nosso arquivo archetype.properties para procurar as variáveis. 
- `-DpackageName=com.almeida.tomas`: o nome do pacote dos fontes java que devem ser incluídos no archetype.
- `-Darchetype.filteredExtensions=java,xml,md`: os arquivos com as extensões indicadas serão verificados, e tanto o conteúdo quanto o nome dos arquivos serão trocados pelas variáveis.

#### 3. Limpe os metadados do archetype gerado

Em alguns casos, a geração inclui um valor padrão para uma propriedade e queremos garantir que todos os valores sejam preenchidos pelo usuário.

```shel
cd target/generated-sources/archetype/
sed -i 's/.*defaultValue.*//g' src/main/resources/META-INF/maven/archetype-metadata.xml 
```

#### 4. Instale ou faça o deploy do archetype
Se você está rodando esses comandos localmente, instale o archetype no seu repositório local:
```shell
# certifique-se de estar na pasta target/generated-sources/archetype
mvn -B -U clean install
```

Minha recomendação é configurar um job do Jenkins, de modo que, toda vez que uma mudança for enviada por push para o projeto, o Jenkins rode os comandos e publique uma nova versão no seu repositório. 

```shell
# faz o deploy do archetype no repositório
mvn -B -U clean deploy
```

## Use o archetype que você criou

O archetype criado terá o mesmo artifactId com o sufixo `-archetype`. Então, seguindo o nosso exemplo:

```shell
mvn archetype:generate \
     -DarchetypeGroupId=tomas.examples \
     -DarchetypeArtifactId=archetypeProject-archetype \
     -DarchetypeVersion=1.0.0-SNAPSHOT
```

Agora vamos precisar informar um valor para as variáveis padrão e as personalizadas:

```shell
Define value for property 'groupId': com.tomas.almeida
Define value for property 'artifactId': demo-project
Define value for property 'version' 1.0-SNAPSHOT: 1.0.0-SNAPSHOT
Define value for property 'package' com.tomas.almeida: com.tomas.almeida.domain 
Define value for property 'defaultClassPrefix': Demo 
Define value for property 'defaultVariablePrefix': demo

```

Confirme se os valores que você digitou estão corretos:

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

Uma nova pasta será criada com o nome do artifactId. No nosso exemplo, `demo-project`.

```shell
cd demo-project
```

Os dotfiles precisam ser renomeados:

```shell
mv dot.gitignore .gitignore
mv dot.file .file
```

Pronto, agora você pode criar vários clones do seu projeto de exemplo do archetype em questão de minutos!

---
Se você encontrou algum erro ou quer me ajudar a melhorar este artigo, por favor [comente no pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/5).
