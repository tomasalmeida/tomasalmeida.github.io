---
title: "Mostrando arquivos e pastas ocultos no Finder (macOS)"
date: 2020-12-26T11:49:09+01:00
draft: false
tags: ["macOS", "tricks", "terminal"]
categories: ["macOS"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Uma coisa de que sinto falta no Windows é o Windows Explorer (sim, eu gosto dele). O Finder não é tão bom quanto o Windows Explorer...

## Solução permanente

Eu gosto de ver todos os meus arquivos, então, para fazer isso no macOS, abra um terminal e digite

```shell
defaults write com.apple.Finder AppleShowAllFiles true
killall Finder
```

### Reverter as alterações
Essa configuração é mantida mesmo depois de reiniciar, então, se você quiser voltar ao estado anterior (arquivos ocultos escondidos), abra o terminal novamente e digite:

```shell
defaults write com.apple.Finder AppleShowAllFiles false
killall Finder
```

## Atalho do Finder

1. Abra o Finder
2. Pressione Cmd + Shift + a tecla de ponto (`.`)

### Reverter as alterações

Repita o mesmo atalho

1. Abra o Finder
2. Pressione Cmd + Shift + a tecla de ponto (`.`)
