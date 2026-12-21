---
title: "Creando un blog con Hugo, travis-ci y Github pages"
date: 2020-12-24T12:58:00+01:00
draft: false
tags: ["hugo", "travis-ci", "github", "themes"]
categories: ["web", "installation"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._
# Cómo creé este blog

Igual que nacen y mueren muchos blogs de github, mi primer post trata de cómo creé este blog usando hugo como generador de páginas estáticas, travis-ci como CI/CD y github pages como alojamiento de la página.

Como no quiero tener 2 repositorios separados, como propone Claudio Jolowicz [en su tutorial](https://cjolowicz.github.io/posts/hosting-a-hugo-blog-on-github-pages-with-travis-ci/), usaré la posibilidad de alojar el código fuente en `main` y la página en sí en otra rama. Github propone como estándar usar `gh-pages` para el contenido, así que lo seguiré.


## Configuración de Github
### Crea tu repositorio de github

En tu cuenta de github, crea un repositorio nuevo con el formato `<USERNAME>.github.io` (en mi caso es `tomasalmeida.github.io`). Ojo: el repositorio tiene que ser público. Yo lo probé como privado y no funcionó, así que, si a ti te funciona, mejor :-)

![Creando el repositorio de la página en github](creating-repository.png)

### Configura gh-pages como rama de contenido
Ahora vamos a crear la rama `gh-pages` que necesitamos y a configurarla como el contenedor de contenido por defecto. Para ello, tenemos que iniciar el repo en local y hacer push de los cambios. Yo hice un commit de prueba, pero tú puedes crear directamente tu contenido de hugo si prefieres...

#### Crea el repo en local

Vamos a crear el repositorio en local y a añadir algo de contenido
```shell
mkdir tomasalmeida.github.io
cd $_
echo "# Visit https://tomasalmeida.github.io" >> README.md
git init
git add README.md
git commit -m "Here a new blog is born"
```

#### Crea las ramas necesarias
```shell
git branch -M main # I follow github naming and I use main instead of master
git branch gh-pages # the content branch
```

#### Enlaza el repositorio local con el remoto y haz push de todo
```shell
git remote add origin git@github.com:tomasalmeida/tomasalmeida.github.io.git
git push origin '*:*'
git push origin --all # just a double check
```

#### Cambia la rama de contenido de github

Vuelve a tu repositorio de github y entra en settings. Ahí, baja hasta la sección **GitHub Pages** y cambia la rama de `main` a `gh-pages`. Guarda los cambios.

![usando la rama gh-pages para github pages](using-gh-pages-for-github-pages.png)

> Puedes encontrar una explicación más detallada de cómo cambiar la rama de tu página de github en la documentación de github:
>
> [Configuring a publishing source for your GitHub Pages site](https://docs.github.com/en/free-pro-team@latest/github/working-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

### Opcional: define main como rama protegida

Vamos a evitar commits inesperados en la rama `main`. Para ello:

1. Ve a tu repositorio y luego a Settings. La url es `https://github.com/<USERNAME>/<USERNAME>.github.io/settings`
2. Elige la opción Branches
3. Add rule
    1. En "Branch name pattern", escribe `main`
    2. Marca "Require pull request reviews before merging"
    3. Marca "Require status checks to pass before merging"
        1. Marca "Require branches to be up to date before merging"
        2. Marca "  Page Build"
        3. Marca "github/pages"
    4. "Create" y después "Save changes".

> De nuevo, hay una explicación más detallada en la documentación de github:
>
> [Configuring protected branches](https://docs.github.com/en/free-pro-team@latest/github/administering-a-repository/configuring-protected-branches)

## Configuración de Travis

### Configura tu cuenta de travis-ci

> 1. Go to Travis-ci.com and Sign up with GitHub.
> 2. Accept the Authorization of Travis CI. You’ll be redirected to GitHub. For any doubts on the Travis CI GitHub Authorized OAuth App access rights message, please read more details below
> 3. Click on your profile picture in the top right of your Travis Dashboard, click Settings and then the green Activate button, and select the repositories you want to use with Travis CI.
>
> Extracted from [Travis CI Tutorial](https://docs.travis-ci.com/user/tutorial/#to-get-started-with-travis-ci-using-github)

En nuestro caso, queremos asegurarnos de que `<username>.github.io está activado.

### Token de Github

Creo que una de las claves de mi éxito son los pasos descritos por CreatureSurvive en su post, muy conciso y útil, [Hugo on GitHub Pages using Travis-CI for deployment](https://creaturesurvive.github.io/repo/blog/hugo-on-github-pages-using-travis-ci-for-deployment). Toda la información necesaria está ahí, pero voy a reformular y detallar algunos pasos a continuación.

Los tokens de github son una forma de dar permisos a otros agentes para acceder a tus repositorios y actuar en ellos sin darles tu contraseña.

#### Crea un nuevo token de github

1. Para generar un token nuevo, ve a [tu Settings (haz clic en tu avatar arriba a la derecha y luego en Settings) -> opción "Developer settings" -> opción "Personal access tokens" -> botón "Generate new token"](https://github.com/settings/tokens/new).

2. Elige un nombre (te recomiendo algo con sentido como `travis-ci-token`) y marca la casilla repo (travis hará commits por ti).

![Creando un token en github](creating-token-in-github.png)

3. Genera el token (botón de abajo) y guarda el valor.

### Configura el token de github en travis

1. Ve a `https://travis-ci.com/github/<USERNAME>/<USERNAME>.github.io` y en "more options" elige Settings.
2. Añade una variable de entorno nueva llamada `GITHUB_TOKEN` e introduce el valor del token.
    1. Asegúrate de que Display value in build log está desmarcado.
    2. Opcionalmente: puedes restringir el acceso a la rama `main`.
    3. Guárdala.

![Configurando el token como variable de entorno en travis](setting-token-as-env-variable-on-travis.png)

## Configuración de Hugo

Hugo ofrece una excelente [guía de inicio rápido](https://gohugo.io/getting-started/quick-start/), pero, para tener todo en un único tutorial, detallaré aquí los pasos.

### Instala Hugo

En macOS, recomiendo usar [Homebrew](https://brew.sh/). Para windows o linux, echa un vistazo a la [documentación de instalación de Hugo](https://gohugo.io/getting-started/installing).
```shell
brew install hugo
```

### Crea el blog

Como ya hemos preparado [nuestro repositorio en local](#crea-el-repo-en-local), ahora vamos a configurar hugo en él

```shell
cd tomasalmeida.github.io
hugo new site --force ./ # --force is needed as the folder is not empty
```

### Define un tema

En https://themes.gohugo.io tienes varias opciones para elegir. Yo usaré el mismo que en el tutorial de Hugo: [Ananke Gohugo Theme](https://themes.gohugo.io/gohugo-theme-ananke/) 

```shell
git submodule add https://github.com/budparr/gohugo-theme-ananke.git themes/ananke
git add themes 
git commit -m "Adding a submodule for the theme ananke" 
```

### Define una configuración básica para el sitio

Vamos a añadir la configuración básica del blog, como la url, el título y el tema que descargamos en el paso anterior.

Para ello, abre `config.toml` y edítalo para que quede parecido a:

```text
baseURL = "https://tomasalmeida.github.io/"
languageCode = "en-us"
title = "Tomás Dias Almeida notes"
theme = "ananke"
```

Haz commit de los cambios:
```shell
git add config.toml
git commit -m "Adding blog basic configuration"
```

## Crea la configuración de Travis

La parte final y más fácil: vamos a conectarlo todo. En la raíz de tu proyecto, crea el fichero `.travis.yml` con este contenido:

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

Gracias de nuevo a CreatureSurvive y a su útil post [Hugo on GitHub Pages using Travis-CI for deployment](https://creaturesurvive.github.io/repo/blog/hugo-on-github-pages-using-travis-ci-for-deployment).

Haz commit del fichero de configuración de travis:

```shell
git add .travis.yml
git commit -m "Travis ci configuration"
```

## Crea tu primer post

Bueno, estoy creando este post ahora mismo. Como ves, me gusta tener la fecha en el nombre por organización. Creo que va en contra del SEO, pero así es más fácil mantener el control de los posts.

```shell
hugo new posts/2020/12/creating-blog-using-hugo-travis-github.md
```

Como ves, se crea un fichero nuevo con algo como esto:
```text
---
title: "Creating Blog Using Hugo Travis Github"
date: 2020-12-24T12:58:00+01:00
draft: true
---
```

Breve explicación:
* **title**: es un título autogenerado para tu post.
* **date**: cuándo se creó el fichero.
* **draft**: true significa que no se publique.

Si quieres ver los cambios directamente en [http://localhost:1313](http://localhost:1313/), puedes ejecutar

```shell
hugo server -D
```

Cuando termines tu post, es hora de hacer commit de todo (no olvides cambiar la opción draft a false)

Haz commit y push de los cambios:
```shell
git add .
git commit -m "My first blog post about creating a blog and its first blog post"
git push --set-upstream origin main
```

### Job de build de Travis

Cuando haces push de los cambios, travis lanzará un build nuevo. Puedes revisarlo en `https://travis-ci.com/github/<USERNAME>/<USERNAME>.github.io`

¡Una vez terminado el build, tu web será visible en unos segundos!

## Referencias:
1. [Hosting a Hugo blog on GitHub Pages with Travis CI](https://cjolowicz.github.io/posts/hosting-a-hugo-blog-on-github-pages-with-travis-ci/)
2. [Hugo on GitHub Pages using Travis-CI for deployment](https://creaturesurvive.github.io/repo/blog/hugo-on-github-pages-using-travis-ci-for-deployment/)
3. [Hugo on GitHub Pages with Travis CI](https://www.sidorenko.io/post/2018/12/hugo-on-github-pages-with-travis-ci/)
4. [Hugo: Quick Start](https://gohugo.io/getting-started/quick-start/)
