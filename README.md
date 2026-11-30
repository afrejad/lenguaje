# Área de Lenguaje · UPTC

Sitio de promoción de la Maestría en Lingüística y el Doctorado en Lenguaje y Cultura.

Dirección: https://lenguajeuptc.org/

- Maestría: https://lenguajeuptc.org/maestria/
- Doctorado: https://lenguajeuptc.org/doctorado/

## Actualizar contenido

Los datos de los programas y del calendario están en `content.json`. Los textos y la estructura de las páginas están en `generate.py`. Para generar las páginas con Python 3:

```sh
python3 generate.py
```

Publicación en GitHub Pages desde la carpeta `docs` de la rama `main`. Dominio personalizado `lenguajeuptc.org`, configurado en GitHub Pages y en `docs/CNAME`. Los enlaces internos y las tipografías usan la raíz del dominio.

## Archivos

- `docs/maestria/`: Maestría en Lingüística.
- `docs/doctorado/`: Doctorado en Lenguaje y Cultura.
- `docs/assets/`: imágenes, logotipos, tipografías y calendario académico.

Los logotipos pertenecen a la UPTC y a sus programas. Las licencias de las tipografías están en `docs/assets/fonts/`. Los videos se reproducen desde sus canales institucionales de YouTube.
