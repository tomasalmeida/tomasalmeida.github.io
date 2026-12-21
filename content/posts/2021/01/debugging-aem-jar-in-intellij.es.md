---
title: "Depurando AEM: código java en IntelliJ"
date: 2021-01-31T19:38:11+01:00
draft: false
tags: ["IntelliJ", "tricks", "java"]
categories: ["debug"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Cuando trabajas con Adobe AEM, normalmente tienes que depurar alguna clase de sling u OSGi para entender qué está pasando "entre bastidores". IntelliJ te permite descargar el código fuente y asociarlo, pero a veces no se puede (no tienes acceso a internet, tu vpn al nexus está caída, etc...). 

¡Este truco te permite importar los jars de los bundles en IntelliJ y depurarlos sin descargar las fuentes!

# Encuentra qué bundle de AEM tiene...

## La clase que quieres depurar

Estás depurando tu código y, de repente, hace una llamada a código de Sling/OSGi que quieres depurar. Pues bien, ve a la carpeta de tu servidor y escribe:

```shell
find crx-quickstart/launchpad/felix -name '*.jar' -exec grep -Hls <CLASS> {} \;
```

Sustituye `<CLASS>` por la clase que quieres encontrar. Los resultados serán algo así:

```shell
find crx-quickstart/launchpad/felix -name '*.jar' -exec grep -Hls ImportantClass {} \;
crx-quickstart/launchpad/felix/bundle12/version0.0/bundle.jar
crx-quickstart/launchpad/felix/bundle145/version0.0/bundle.jar
crx-quickstart/launchpad/felix/bundle200/version0.0/bundle.jar
```

Ahora ya sabes que los bundles 12, 145 y 200 tienen la clase que quieres depurar. 

## El mensaje que ves en los logs

A veces ves un mensaje y no sabes qué clase lo ha enviado. Así que vamos a buscar el bundle que contiene ese mensaje:

```shell
find crx-quickstart/launchpad/felix -name "*.jar" -exec zipgrep "<MESSAGE>" '{}' \;
```

De nuevo, el resultado será parecido a:

```shell
find crx-quickstart/launchpad/felix -name "*.jar" -exec zipgrep "found element" '{}' \;
crx-quickstart/launchpad/felix/bundle11/version0.0/bundle.jar
```

Ahora ya sabes que el bundle 11 tiene la clase que quieres depurar.

# Añade el bundle a IntelliJ

1. Ve a IntelliJ y abre tu proyecto.
2. Haz clic derecho en el módulo principal > Open Module Settings
3. Abre Libraries
4. Haz clic en el botón + (New Project Library)
5. Añade una nueva librería (botón + en la parte inferior de la pantalla)
6. Abre el bundle que encontraste en los pasos anteriores.
7. Guarda todo

# Busca tu clase

Ahora puedes usar shift + shift para abrir la ventana de búsqueda (marca "Include non-project items").


# Alternativas integradas

[chrwal](https://github.com/chrwal) recomendó en un comentario una alternativa que se puede instalar en Apache felix y que te da todo esto directamente: https://github.com/neva-dev/felix-search-webconsole-plugin. Nunca la he usado, pero las capturas de pantalla tienen buena pinta :-)


---
Si encuentras algún error o quieres ayudarme a mejorar este artículo, por favor [comenta en la pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/3).
