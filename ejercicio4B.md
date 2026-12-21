# Ejercicio 4B - Documentación en S3 servida por Amplify y CloudFront

## Resultado

- Bucket S3: `iaw-actividad21-4b-ruiz-alejo` (us-east-1)
- Punto de enlace web del bucket: http://iaw-actividad21-4b-ruiz-alejo.s3-website-us-east-1.amazonaws.com
- Amplify con S3: https://staging.dlanxnyief1nw.amplifyapp.com
- CloudFront: pendiente, bloqueado por permisos del Learner Lab (ver más abajo).

## Pasos realizados

1. Compilar la documentación con MkDocs, lo que genera el sitio en `site/`:

    ```bash
    mkdocs build
    ```

2. Crear el bucket `iaw-actividad21-4b-ruiz-alejo` en us-east-1, desactivar el bloqueo de acceso público, activar el alojamiento de sitios web estáticos con documento índice `index.html` y documento de error `404.html`, y añadir la política pública de lectura (`s3:GetObject` para todo el mundo).

3. Subir el contenido de `site/` a la raíz del bucket, con `index.html` en la raíz:

    ```bash
    aws s3 sync site/ s3://iaw-actividad21-4b-ruiz-alejo --delete
    ```

4. En AWS Amplify, crear una aplicación de alojamiento con despliegue sin Git y método **Amazon S3**, nombre `actividad21-4B`, origen `s3://iaw-actividad21-4b-ruiz-alejo/` (raíz del bucket) y entorno `staging`. La documentación quedó publicada en https://staging.dlanxnyief1nw.amplifyapp.com

## Política del bucket tras conectar Amplify

Al conectar Amplify, AWS modificó la política del bucket añadiendo tres sentencias a la de lectura pública que ya existía. Así quedó (con el identificador de la cuenta sustituido por `<cuenta>`):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::iaw-actividad21-4b-ruiz-alejo/*"
        },
        {
            "Sid": "AllowAmplifyToListPrefix_dlanxnyief1nw_staging_",
            "Effect": "Allow",
            "Principal": { "Service": "amplify.amazonaws.com" },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::iaw-actividad21-4b-ruiz-alejo",
            "Condition": {
                "StringEquals": {
                    "aws:SourceArn": "arn%3Aaws%3Aamplify%3Aus-east-1%3A<cuenta>%3Aapps%2Fdlanxnyief1nw%2Fbranches%2Fstaging",
                    "aws:SourceAccount": "<cuenta>",
                    "s3:prefix": ""
                }
            }
        },
        {
            "Sid": "AllowAmplifyToReadPrefix_dlanxnyief1nw_staging_",
            "Effect": "Allow",
            "Principal": { "Service": "amplify.amazonaws.com" },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::iaw-actividad21-4b-ruiz-alejo/*",
            "Condition": {
                "StringEquals": {
                    "aws:SourceArn": "arn%3Aaws%3Aamplify%3Aus-east-1%3A<cuenta>%3Aapps%2Fdlanxnyief1nw%2Fbranches%2Fstaging",
                    "aws:SourceAccount": "<cuenta>"
                }
            }
        },
        {
            "Sid": "DenyNonSecureTransport_dlanxnyief1nw_staging_",
            "Effect": "Deny",
            "Principal": "*",
            "Action": "s3:*",
            "Resource": [
                "arn:aws:s3:::iaw-actividad21-4b-ruiz-alejo",
                "arn:aws:s3:::iaw-actividad21-4b-ruiz-alejo/*"
            ],
            "Condition": { "Bool": { "aws:SecureTransport": "false" } }
        }
    ]
}
```

Qué hace cada sentencia:

- `PublicReadGetObject`: la que puse yo; permite a cualquiera leer los objetos, necesaria para el alojamiento web del bucket.
- `AllowAmplifyToListPrefix_...`: permite al servicio Amplify listar el bucket, solo desde mi aplicación y rama `staging` (condiciones `aws:SourceArn` y `aws:SourceAccount`), para detectar el contenido a desplegar.
- `AllowAmplifyToReadPrefix_...`: permite a Amplify leer los objetos con las mismas condiciones, para copiarlos a su alojamiento.
- `DenyNonSecureTransport_...`: deniega cualquier acceso que no sea por HTTPS. Es una buena práctica de seguridad, pero en este ejercicio rompe el punto de enlace web del bucket, que solo sirve HTTP, y con él el origen HTTP que el enunciado pide para CloudFront: tras conectar Amplify el endpoint pasó a devolver 403. Por eso retiré solo esa sentencia, conservando las otras tres; el endpoint volvió a responder 200 y Amplify siguió funcionando.

## CloudFront: bloqueado por permisos del laboratorio

La distribución se configuró manualmente como pide el enunciado: origen personalizado `iaw-actividad21-4b-ruiz-alejo.s3-website-us-east-1.amazonaws.com`, protocolo del origen solo HTTP, política del visor «Redirect HTTP to HTTPS», objeto raíz `index.html` y clase de precio `PriceClass_100`. Al crearla, AWS la denegó tanto desde la consola como desde la CLI:

```text
AccessDenied: User ... is not authorized to perform: cloudfront:CreateDistribution
because no identity-based policy allows the cloudfront:CreateDistribution action
```

El rol del Learner Lab de AWS Academy no tiene permiso para crear distribuciones de CloudFront, así que esta parte queda pendiente de que el laboratorio lo permita. En cuanto se pueda, la configuración es la descrita arriba y el dominio resultante `*.cloudfront.net` se anotará aquí y en el documento de entrega.

## Actualizaciones

Para actualizar la documentación: recompilar con `mkdocs build`, sincronizar `site/` con el bucket con `aws s3 sync ... --delete` y volver a desplegar en Amplify desde el origen S3.
