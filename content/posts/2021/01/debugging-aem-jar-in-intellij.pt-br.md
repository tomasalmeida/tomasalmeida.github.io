---
title: "Depurando AEM: código java no IntelliJ"
date: 2021-01-31T19:38:11+01:00
draft: false
tags: ["IntelliJ", "tricks", "java"]
categories: ["debug"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Quando você trabalha com Adobe AEM, normalmente precisa depurar alguma classe do sling ou do OSGi para entender o que está acontecendo "por trás dos panos". O IntelliJ permite baixar o código-fonte e anexá-lo, mas às vezes isso não é possível (você está sem acesso à internet, a sua vpn para o nexus caiu, etc...). 

Este truque permite importar os jars dos bundles no IntelliJ e depurá-los sem baixar os fontes!

# Descubra qual bundle do AEM tem...

## A classe que você quer depurar

Você está depurando o seu código e, de repente, ele chama um código do Sling/OSGi que você quer depurar. Então, vá até a pasta do seu servidor e digite:

```shell
find crx-quickstart/launchpad/felix -name '*.jar' -exec grep -Hls <CLASS> {} \;
```

Substitua `<CLASS>` pela classe que você quer encontrar. Os resultados serão algo assim:

```shell
find crx-quickstart/launchpad/felix -name '*.jar' -exec grep -Hls ImportantClass {} \;
crx-quickstart/launchpad/felix/bundle12/version0.0/bundle.jar
crx-quickstart/launchpad/felix/bundle145/version0.0/bundle.jar
crx-quickstart/launchpad/felix/bundle200/version0.0/bundle.jar
```

Agora você sabe que os bundles 12, 145 e 200 têm a classe que você quer depurar. 

## A mensagem que você vê nos logs

Às vezes você vê uma mensagem e não sabe qual classe a enviou. Então vamos procurar o bundle que contém essa mensagem:

```shell
find crx-quickstart/launchpad/felix -name "*.jar" -exec zipgrep "<MESSAGE>" '{}' \;
```

De novo, o resultado será parecido com:

```shell
find crx-quickstart/launchpad/felix -name "*.jar" -exec zipgrep "found element" '{}' \;
crx-quickstart/launchpad/felix/bundle11/version0.0/bundle.jar
```

Agora você sabe que o bundle 11 tem a classe que você quer depurar.

# Adicione o bundle ao IntelliJ

1. Vá ao IntelliJ e abra o seu projeto.
2. Clique com o botão direito no módulo principal > Open Module Settings
3. Abra Libraries
4. Clique no botão + (New Project Library)
5. Adicione uma nova biblioteca (botão + na parte de baixo da tela)
6. Abra o bundle que você encontrou nos passos anteriores.
7. Salve tudo

# Busque a sua classe

Agora você pode usar shift + shift para abrir a janela de busca (marque "Include non-project items").


# Alternativas nativas

O [chrwal](https://github.com/chrwal) recomendou, em um comentário, uma alternativa que pode ser instalada no Apache felix e já oferece tudo isso diretamente: https://github.com/neva-dev/felix-search-webconsole-plugin. Nunca usei, mas os screenshots são bonitos :-)


---
Se você encontrou algum erro ou quer me ajudar a melhorar este artigo, por favor [comente no pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/3).
