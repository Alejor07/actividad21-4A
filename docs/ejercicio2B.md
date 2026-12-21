# Ejercicio 2B: Amplify con Git (CI/CD)

El blog con el tema **Lagrange** del ejercicio 2A se despliega en **AWS
Amplify conectado a GitHub**: cada push a `main` compila y publica el sitio
automáticamente.

**URL del sitio:** <https://main.d2i6xfp1of29w5.amplifyapp.com>

**Repositorio:** <https://github.com/Alejor07/actividad21-2A>

## Pasos realizados

1. **Preparar el repositorio.** Amplify compila el sitio, así que en el
   repositorio quedan:

    - `amplify.yml` con los comandos de compilación.
    - `vendor/` excluido en `_config.yml` (las gemas se instalan en la nube).
    - La compilación usa `--baseurl ""`, porque en Amplify el sitio se sirve
      desde la raíz.

    ```yaml
    version: 1
    frontend:
      phases:
        preBuild:
          commands:
            - bundle config set --local path vendor/bundle
            - rm -f Gemfile.lock
            - bundle config set --local deployment false
            - bundle config set --local frozen false
            - bundle install
        build:
          commands:
            - bundle exec jekyll build --baseurl ""
      artifacts:
        baseDirectory: _site
        files:
          - '**/*'
      cache:
        paths:
          - vendor/bundle/**/*
    ```

2. **Crear la aplicación en Amplify** desde GitHub, autorizando el acceso solo
   al repositorio `actividad21-2A`, rama `main`. Nombre de la aplicación:
   `actividad21-2B`.

3. **Desplegar.** Amplify detecta el `amplify.yml`, instala las gemas en
   `vendor/bundle`, compila con Jekyll y publica `_site`.

## Problemas encontrados y solución

La primera compilación falló con
`Could not find gem 'jekyll-feed (~> 0.17)' in locally installed gems`:
el `Gemfile.lock` del repositorio no incluía `jekyll-feed`, que sí estaba en
el `Gemfile`. Se añadió `rm -f Gemfile.lock` al `amplify.yml` para regenerarlo.

La segunda falló con `Could not find gem 'jekyll-remote-theme' in locally
installed gems` y un aviso de que el `Gemfile` no incluía una fuente global:
faltaba la primera línea `source "https://rubygems.org"`. Al añadirla (y
desactivar los modos `deployment`/`frozen` de Bundler), la compilación terminó
bien y el blog quedó publicado.
