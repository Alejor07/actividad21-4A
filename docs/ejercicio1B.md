# Ejercicio 1B: el blog en Amazon S3

![Nota musical](assets/img/nota-musical.svg){ width="180" }

El mismo blog Jekyll del ejercicio 1A se publica como **sitio web estático en
Amazon S3**, sin CDN, sin HTTPS y sin compilación en la nube: el sitio se
compila en local y se sube ya generado.

**URL del sitio:** <http://iaw-actividad21-1b-ruiz-alejo.s3-website-us-east-1.amazonaws.com>

## Pasos realizados

1. **Compilar con la configuración del bucket.** En S3 el sitio se sirve desde
   la raíz, así que `baseurl` debe ser vacío y `url` el punto de enlace del
   bucket. Para no tocar el `_config.yml` de GitHub Pages se usa un archivo de
   configuración adicional:

    ```yaml
    # _config_s3.yml
    baseurl: ""
    url: "http://iaw-actividad21-1b-ruiz-alejo.s3-website-us-east-1.amazonaws.com"
    ```

    ```bash
    bundle exec jekyll build --config _config.yml,_config_s3.yml
    ```

2. **Crear el bucket** `iaw-actividad21-1b-ruiz-alejo` en la región del
   laboratorio, **us-east-1**, siguiendo el patrón
   `iaw-actividad21-1B-apellido-nombre` en minúsculas.

3. **Desactivar el bloqueo de acceso público** (Block Public Access) del
   bucket, confirmando el aviso.

4. **Activar el alojamiento de sitios web estáticos** en Propiedades, con
   documento índice `index.html` y documento de error `404.html`. El punto de
   enlace resultante es el de la URL de arriba.

5. **Añadir la política pública de lectura** en Permisos:

    ```json
    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Sid": "PublicReadGetObject",
          "Effect": "Allow",
          "Principal": "*",
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::iaw-actividad21-1b-ruiz-alejo/*"
        }
      ]
    }
    ```

6. **Subir el contenido de `_site/`** (no la carpeta, su contenido, para que
   `index.html` quede en la raíz del bucket). Se puede hacer desde la consola
   de S3 o con la AWS CLI:

    ```bash
    aws s3 sync _site/ s3://iaw-actividad21-1b-ruiz-alejo --delete
    ```

7. **Comprobar** que el punto de enlace muestra el blog con sus artículos.

!!! nota
    El alojamiento web de S3 solo sirve por HTTP; por eso el enunciado pide
    sin HTTPS y sin CDN en este ejercicio.
