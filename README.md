# Actividad 2.1 - Ejercicio 4A: documentación con MkDocs

Documentación de los ejercicios 1B, 2B, 3B y 4B de la Actividad 2.1
(Jekyll y MkDocs), generada con MkDocs y el tema Material.

- **GitHub Pages:** https://alejor07.github.io/actividad21-4A/
- **Cloudflare Pages:** https://actividad21-4a-70w.pages.dev

## Uso en local

```bash
python3 -m venv actividad21-4A
source actividad21-4A/bin/activate
pip install -r requirements.txt
mkdocs serve   # http://127.0.0.1:8000
mkdocs build   # genera site/
```

El despliegue en GitHub Pages se hace con GitHub Actions
(`.github/workflows/mkdocs.yml`) en cada push a `main`.
