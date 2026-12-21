---
title: "Migrando a GitHub Actions"
date: 2024-01-15T21:54:45+01:00
draft: false
tags: ["hugo", "travis-ci", "github", "actions"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

## Por qué

Travis CI me impide generar este blog, ¿por qué? No lo sé; tengo créditos, pero no se pueden usar, así que me veo obligado a tachar una tarea de mi lista y migrar a GitHub Actions.

## Deshabilitar Travis CI

### Eliminar la integración GitHub <-> Travis CI

1. Ve a https://github.com/settings/installations
2. Busca "Travis CI" y haz clic en Configure
3. Baja hasta el final y haz clic en el botón "Uninstall"
4. Ve a https://github.com/settings/apps/authorizations
5. Busca "Travis CI" y haz clic en Revoke

###  Eliminar Travis CI

1. Según [esta pregunta del foro](https://travis-ci.community/t/account-removal/13164), no hay ninguna opción en la interfaz.
2. Envía un correo a support@travis-ci.com solicitando la eliminación de la cuenta.

## Añadir GitHub Actions

Esa es la parte más fácil, ya que Hugo creó un [buen tutorial](https://gohugo.io/hosting-and-deployment/hosting-on-github/). Lo seguí y por eso puedes leer este post del blog.
