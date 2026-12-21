---
title: "Migrando para o GitHub Actions"
date: 2024-01-15T21:54:45+01:00
draft: false
tags: ["hugo", "travis-ci", "github", "actions"]
categories: ["development"]
ShowToc: true
TocOpen: true
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

## Por quê

O Travis CI está impedindo que este blog seja gerado, por quê? Não sei; eu tenho créditos, mas não consigo usá-los, então fui forçado a riscar uma tarefa da minha lista e migrar para o GitHub Actions.

## Desativando o Travis CI

### Removendo a integração GitHub <-> Travis CI

1. Vá para https://github.com/settings/installations
2. Procure por "Travis CI" e clique em Configure
3. Role até o final e clique no botão "Uninstall"
4. Vá para https://github.com/settings/apps/authorizations
5. Procure por "Travis CI" e clique em Revoke

###  Excluindo o Travis CI

1. De acordo com [esta pergunta no fórum](https://travis-ci.community/t/account-removal/13164), não existe uma opção na interface.
2. Envie um e-mail para support@travis-ci.com pedindo a exclusão da conta.

## Adicionando o GitHub Actions

Essa é a parte mais fácil, já que o Hugo criou um [ótimo tutorial](https://gohugo.io/hosting-and-deployment/hosting-on-github/). Eu o segui e é por isso que você consegue ler este post do blog.
