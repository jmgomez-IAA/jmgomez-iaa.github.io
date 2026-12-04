# Cuaderno de bitácora

Blog técnico de Juan Manuel Gómez López: <https://jmgomez-iaa.github.io/>

Sistemas empotrados, FPGA y software espacial, Linux y herramientas. Las entradas antiguas se conservan con su fecha original; algunas describen versiones de herramientas ya superadas.

## Estructura

| Ruta | Contenido |
|---|---|
| `_posts/` | Entradas (`AAAA-MM-DD-titulo.md`, categoría `blog`) |
| `_pages/` | Sobre mí, Proyectos, Series y archivos por año y etiqueta |
| `_data/navigation.yml` | Menú superior |
| `assets/images/` | Imágenes de las entradas |
| `_config.yml` | Configuración |

El diseño es el tema [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes), cargado como `remote_theme`: el repositorio solo contiene el contenido. Para actualizar el tema, cambiar la versión en `_config.yml`.

## Probar en local

```sh
bundle install
bundle exec jekyll serve
```

GitHub Pages publica automáticamente cada push a `master`.
