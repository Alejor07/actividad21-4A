# Documentación de la Actividad 2.1

![Nota musical](assets/img/nota-musical.svg){ width="220" }

Soy **Alejo Ruiz**, alumno de 2º de ASIR. En esta actividad he instalado,
configurado y desplegado sitios web estáticos con el generador **Jekyll** y he
generado esta documentación con **MkDocs** (tema Material).

Este sitio documenta los ejercicios **1B, 2B, 3B y 4B**: cómo se ha publicado
cada sitio, con qué comandos y en qué URL se puede comprobar el resultado.

## Resumen de despliegues

| Ejercicio | Sitio | Despliegue | URL |
| --- | --- | --- | --- |
| 1A | Blog de Alejo (Jekyll, Minima) | GitHub Pages con GitHub Actions | <https://alejor07.github.io/actividad21-1A/> |
| 1B | Blog de Alejo | Amazon S3 (sitio web estático) | <http://iaw-actividad21-1b-ruiz-alejo.s3-website-us-east-1.amazonaws.com> |
| 2A | Blog de Alejo (tema Lagrange) | GitHub Pages desde `main` `/docs` | <https://alejor07.github.io/actividad21-2A/> |
| 2B | Blog de Alejo (tema Lagrange) | AWS Amplify con Git (CI/CD) | <https://main.d2i6xfp1of29w5.amplifyapp.com> |
| 3A | EcoTech Pulse (Just the Docs) | Netlify desde GitHub | <https://actividad21-3a-alejo.netlify.app> |
| 3B | EcoTech Pulse | AWS Amplify sin Git (ZIP) | <https://staging.d1dwhyoyx0h4o6.amplifyapp.com> |
| 4A | Esta documentación (MkDocs) | GitHub Pages con GitHub Actions y Cloudflare Pages | <https://alejor07.github.io/actividad21-4A/> |

## Cómo se ha hecho esta documentación (4A)

En el nodo-1 se instala Python, pip y el módulo de entornos virtuales; se crea
el entorno `actividad21-4A`, se activa y se instala MkDocs con el tema
Material:

```bash
sudo apt install python3 python3-pip python3-venv
python3 -m venv actividad21-4A
source actividad21-4A/bin/activate
pip install mkdocs-material
mkdocs new .          # estructura inicial
mkdocs serve          # vista previa en http://127.0.0.1:8000
mkdocs build          # genera el sitio en site/
```

El archivo `mkdocs.yml` personaliza el nombre del sitio, el autor, la URL, el
tema (Material, en español, esquema oscuro) y la navegación. El fuente se sube
a la rama `main` del repositorio
[actividad21-4A](https://github.com/Alejor07/actividad21-4A) y se despliega en
**GitHub Pages con GitHub Actions** y también en **Cloudflare Pages**.
