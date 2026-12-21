---
title: "Criando um blog com Hugo, travis-ci e Github pages"
date: 2020-12-24T12:58:00+01:00
draft: false
tags: ["hugo", "travis-ci", "github", "themes"]
categories: ["web", "installation"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._
# Como eu criei este blog

Assim como muitos blogs do github nascem e morrem, meu primeiro post é sobre como criei este blog usando o hugo como gerador de páginas estáticas, o travis-ci como CI/CD e o github pages como hospedagem da página.

Como não quero ter 2 repositórios separados, como propõe Claudio Jolowicz [no tutorial dele](https://cjolowicz.github.io/posts/hosting-a-hugo-blog-on-github-pages-with-travis-ci/), vou usar a possibilidade de hospedar o código-fonte em `main` e a página em si em outra branch. O Github propõe como padrão usar `gh-pages` para o conteúdo, então vou seguir isso.


## Configuração do Github
### Crie seu repositório no github

Na sua conta do github, crie um novo repositório usando o formato `<USERNAME>.github.io` (no meu caso é `tomasalmeida.github.io`). Atenção: o repositório precisa ser público. Eu tentei com ele privado e não funcionou, mas se funcionar para você, melhor ainda :-)

![Criando o repositório da página no github](creating-repository.png)

### Defina gh-pages como a branch de conteúdo
Agora vamos criar a branch `gh-pages`, de que precisamos, e defini-la como o contêiner de conteúdo padrão. Para isso, precisamos iniciar o repo localmente e fazer push das mudanças. Eu fiz um commit de teste, mas você pode criar direto o seu conteúdo do hugo, se preferir...

#### Crie o repo localmente

Vamos criar o repositório localmente e adicionar algum conteúdo
```shell
mkdir tomasalmeida.github.io
cd $_
echo "# Visit https://tomasalmeida.github.io" >> README.md
git init
git add README.md
git commit -m "Here a new blog is born"
```

#### Crie as branches necessárias
```shell
git branch -M main # I follow github naming and I use main instead of master
git branch gh-pages # the content branch
```

#### Conecte o repositório local ao remoto e faça push de tudo
```shell
git remote add origin git@github.com:tomasalmeida/tomasalmeida.github.io.git
git push origin '*:*'
git push origin --all # just a double check
```

#### Mude a branch de conteúdo do github

Volte ao seu repositório no github e entre em settings. Lá, role até a seção **GitHub Pages** e mude a branch de `main` para `gh-pages`. Salve.

![usando a branch gh-pages para o github pages](using-gh-pages-for-github-pages.png)

> Uma explicação mais detalhada sobre como mudar a branch da sua página do github pode ser encontrada na documentação do github:
>
> [Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

### Opcional: defina main como branch protegida

Vamos evitar commits inesperados na branch `main`. Então:

1. Vá ao seu repositório e depois a Settings. A url é `https://github.com/<USERNAME>/<USERNAME>.github.io/settings`
2. Escolha a opção Branches
3. Add rule
    1. Em "Branch name pattern", coloque `main`
    2. Marque "Require pull request reviews before merging"
    3. Marque "Require status checks to pass before merging"
        1. Marque "Require branches to be up to date before merging"
        2. Marque "  Page Build"
        3. Marque "github/pages"
    4. "Create" e depois "Save changes".

> Novamente, há uma explicação mais detalhada na documentação do github:
>
> [Configuring protected branches](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/configuring-protected-branches)

## Configuração do Travis

### Configure sua conta do travis-ci

> 1. Go to Travis-ci.com and Sign up with GitHub.
> 2. Accept the Authorization of Travis CI. You’ll be redirected to GitHub. For any doubts on the Travis CI GitHub Authorized OAuth App access rights message, please read more details below
> 3. Click on your profile picture in the top right of your Travis Dashboard, click Settings and then the green Activate button, and select the repositories you want to use with Travis CI.
>
> Extracted from [Travis CI Tutorial](https://docs.travis-ci.com/user/tutorial/#to-get-started-with-travis-ci-using-github)

No nosso caso, queremos ter certeza de que `<username>.github.io está ativado.

### Token do Github

Acredito que uma das chaves do meu sucesso foram os passos descritos por CreatureSurvive no post dele(a), muito conciso e útil, [Hugo on GitHub Pages using Travis-CI for deployment](https://creaturesurvive.github.io/repo/blog/hugo-on-github-pages-using-travis-ci-for-deployment). Toda a informação necessária está lá, mas vou reformular e detalhar alguns passos abaixo.

Tokens do github são uma forma de dar permissão a outros agentes para acessar/agir nos seus repositórios sem dar a eles a sua senha.

#### Crie um novo token do github

1. Para gerar um novo token, vá em [suas Settings (clique no seu avatar no canto superior direito e depois em Settings) -> opção "Developer settings" -> opção "Personal access tokens" -> botão "Generate new token"](https://github.com/settings/tokens/new).

2. Escolha um nome (recomendo algo significativo como `travis-ci-token`) e marque a caixa repo (o travis vai fazer commits por você).

![Criando um token no github](creating-token-in-github.png)

3. Gere o token (botão na parte de baixo) e guarde o valor.

### Configure o token do github no travis

1. Vá em `https://travis-ci.com/github/<USERNAME>/<USERNAME>.github.io` e, em "more options", escolha Settings.
2. Adicione uma nova variável de ambiente chamada `GITHUB_TOKEN` e insira o valor do token.
    1. Garanta que Display value in build log esteja desmarcado.
    2. Opcionalmente: você pode restringir o acesso à branch `main`.
    3. Salve.

![Configurando o token como variável de ambiente no travis](setting-token-as-env-variable-on-travis.png)

## Configuração do Hugo

O Hugo oferece um excelente [guia de início rápido](https://gohugo.io/getting-started/quick-start/), mas, para manter tudo em um único tutorial, vou detalhar os passos aqui.

### Instale o Hugo

No macOS, recomendo usar o [Homebrew](https://brew.sh/). Para windows ou linux, dê uma olhada na [documentação de instalação do Hugo](https://gohugo.io/getting-started/installing).
```shell
brew install hugo
```

### Crie o blog

Como já preparamos [nosso repositório localmente](#crie-o-repo-localmente), agora vamos configurar o hugo nele

```shell
cd tomasalmeida.github.io
hugo new site --force ./ # --force is needed as the folder is not empty
```

### Defina um tema

Em https://themes.gohugo.io você tem várias opções para escolher. Vou usar o mesmo do tutorial do Hugo: [Ananke Gohugo Theme](https://themes.gohugo.io/gohugo-theme-ananke/) 

```shell
git submodule add https://github.com/budparr/gohugo-theme-ananke.git themes/ananke
git add themes 
git commit -m "Adding a submodule for the theme ananke" 
```

### Defina uma configuração básica para o site

Vamos adicionar a configuração básica do blog, como a url, o título e o tema que baixamos no passo anterior.

Para isso, abra o `config.toml` e edite para algo parecido com:

```text
baseURL = "https://tomasalmeida.github.io/"
languageCode = "en-us"
title = "Tomás Dias Almeida notes"
theme = "ananke"
```

Faça commit das mudanças:
```shell
git add config.toml
git commit -m "Adding blog basic configuration"
```

## Crie a configuração do Travis

A última e mais fácil parte: vamos conectar tudo. Na raiz do seu projeto, crie o arquivo `.travis.yml` com este conteúdo:

```yaml
---
install:
  - curl -LO https://github.com/gohugoio/hugo/releases/download/v0.79.1/hugo_0.79.1_Linux-64bit.deb
  - sudo dpkg -i hugo_0.79.1_Linux-64bit.deb

script:
  - hugo

deploy:
  provider: pages
  skip_cleanup: true
  local_dir: public
  github_token: $GITHUB_TOKEN # already Set in travis-ci.org dashboard
  on:
    branch: main
```

Obrigado de novo ao CreatureSurvive e ao útil post [Hugo on GitHub Pages using Travis-CI for deployment](https://creaturesurvive.github.io/repo/blog/hugo-on-github-pages-using-travis-ci-for-deployment).

Faça commit do arquivo de configuração do travis:

```shell
git add .travis.yml
git commit -m "Travis ci configuration"
```

## Crie seu primeiro post

Bem, estou criando este post agora mesmo. Como você pode ver, gosto de ter a data no nome por organização. Acho que isso vai contra o SEO, mas é mais fácil manter o controle dos posts.

```shell
hugo new posts/2020/12/creating-blog-using-hugo-travis-github.md
```

Como você pode ver, um novo arquivo é criado com algo assim:
```text
---
title: "Creating Blog Using Hugo Travis Github"
date: 2020-12-24T12:58:00+01:00
draft: true
---
```

Breve explicação:
* **title**: é um título gerado automaticamente para o seu post.
* **date**: quando o arquivo foi criado.
* **draft**: true significa não publicar.

Se você quiser ver as mudanças diretamente em [http://localhost:1313](http://localhost:1313/), pode rodar

```shell
hugo server -D
```

Quando terminar o seu post, é hora de fazer commit de tudo (não esqueça de mudar a opção draft para false)

Faça commit e push das mudanças:
```shell
git add .
git commit -m "My first blog post about creating a blog and its first blog post"
git push --set-upstream origin main
```

### Job de build do Travis

Quando você faz push das mudanças, o travis dispara um novo build. Você pode acompanhá-lo em `https://travis-ci.com/github/<USERNAME>/<USERNAME>.github.io`

Quando o build terminar, seu site fica visível em alguns segundos!

## Referências:
1. [Hosting a Hugo blog on GitHub Pages with Travis CI](https://cjolowicz.github.io/posts/hosting-a-hugo-blog-on-github-pages-with-travis-ci/)
2. [Hugo on GitHub Pages using Travis-CI for deployment](https://creaturesurvive.github.io/repo/blog/hugo-on-github-pages-using-travis-ci-for-deployment/)
3. [Hugo on GitHub Pages with Travis CI](https://www.sidorenko.io/post/2018/12/hugo-on-github-pages-with-travis-ci/)
4. [Hugo: Quick Start](https://gohugo.io/getting-started/quick-start/)
