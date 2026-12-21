# Ejercicio 4B: documentación en S3, Amplify y CloudFront

Esta misma documentación MkDocs, compilada en `site/`, se publica de dos
formas: servida por **AWS Amplify desde un bucket S3** y a través de una
distribución de **Amazon CloudFront** creada manualmente.

!!! aviso "En curso"
    Esta página se completa con las URL reales al terminar el ejercicio 4B.

## Pasos previstos

1. **Compilar la documentación:**

    ```bash
    mkdocs build   # genera site/
    ```

2. **Crear el bucket** `iaw-actividad21-4b-ruiz-alejo`, desactivar el bloqueo
   de acceso público, activar el alojamiento web estático
   (`index.html`/`404.html`) y subir el contenido de `site/`:

    ```bash
    aws s3 sync site/ s3://iaw-actividad21-4b-ruiz-alejo --delete
    ```

3. **Amplify desde S3:** crear la aplicación de Amplify eligiendo Amazon S3
   como origen y el bucket anterior. Amplify ajusta la política del bucket
   para poder servirlo; esa política se copia y se explica en
   `ejercicio4B.md` del repositorio.

4. **CloudFront manual:** crear la distribución usando como origen el
   **punto de enlace web del bucket** (origen HTTP, no el endpoint REST de
   S3), con redirección del visor de HTTP a HTTPS. El nombre de dominio de la
   distribución (`*.cloudfront.net`) es la segunda URL de entrega.

5. **Comprobar las actualizaciones:** modificar una página, recompilar,
   volver a sincronizar con S3 y verificar que Amplify y CloudFront sirven el
   cambio (en CloudFront puede hacer falta invalidar la caché).
