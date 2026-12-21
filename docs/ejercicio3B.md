# Ejercicio 3B: Amplify sin Git

![EcoTech Pulse](assets/img/ecotech.svg){ width="180" }

El sitio **EcoTech Pulse** del ejercicio 3A se despliega en **AWS Amplify sin
Git**: no hay conexión con GitHub, el sitio compilado se sube a mano en un ZIP
y las actualizaciones también son manuales.

**URL del sitio:** <https://staging.d1dwhyoyx0h4o6.amplifyapp.com>

**Repositorio del fuente:** <https://github.com/Alejor07/actividad21-3A>

## Pasos realizados

1. **Compilar el sitio en local:**

    ```bash
    bundle exec jekyll build
    ```

2. **Crear el ZIP con `index.html` en la raíz**, es decir, comprimir el
   contenido de `_site/`, no la carpeta:

    ```bash
    cd _site && zip -r ../ecotech-pulse-3b.zip . && cd ..
    ```

3. **Crear la aplicación en Amplify con despliegue manual** (sin proveedor
   Git). Nombre: `actividad21-3B`; entorno/rama: **`staging`**.

4. **Subir el ZIP** arrastrándolo a la consola de Amplify y esperar a que el
   despliegue termine.

5. **Comprobar** que la URL muestra EcoTech Pulse con sus artículos.

## Actualizaciones

Al no haber Git, cada cambio exige repetir el proceso: compilar, volver a
crear el ZIP y subirlo de nuevo al entorno `staging` desde la consola de
Amplify. Como opción, se puede crear una segunda rama `main` y actualizarla
con la AWS CLI (`aws amplify start-deployment` con el ZIP en S3).
