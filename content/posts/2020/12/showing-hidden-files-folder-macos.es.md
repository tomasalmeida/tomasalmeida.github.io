---
title: "Mostrar archivos y carpetas ocultos en el Finder (macOS)"
date: 2020-12-26T11:49:09+01:00
draft: false
tags: ["macOS", "tricks", "terminal"]
categories: ["macOS"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

Una cosa que echo de menos de Windows es el Explorador de Windows (sí, me gusta). El Finder no es tan bueno como el Explorador de Windows...

## Solución permanente

Me gusta ver todos mis archivos, así que, para hacerlo en macOS, abre un terminal y escribe

```shell
defaults write com.apple.Finder AppleShowAllFiles true
killall Finder
```

### Revertir los cambios
Este ajuste se mantiene incluso después de reiniciar, así que si quieres volver al estado anterior (los archivos ocultos vuelven a estar ocultos), abre un terminal otra vez y escribe:

```shell
defaults write com.apple.Finder AppleShowAllFiles false
killall Finder
```

## Atajo de teclado del Finder

1. Abre el Finder
2. Pulsa Cmd + Shift + la tecla del punto (`.`)

### Revertir los cambios

Repite el mismo atajo de teclado

1. Abre el Finder
2. Pulsa Cmd + Shift + la tecla del punto (`.`)
