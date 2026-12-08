# Escribir en el blog

Desde `blog`:

```sh
hugo new content posts/mi-entrada/index.md
hugo server -D
```

Abre [la vista previa de la entrada](http://localhost:1313/posts/mi-entrada/).
Cada entrada tiene su propia carpeta en `content/posts/`. Escribe en `index.md` y guarda las imágenes y los HTML en la misma carpeta.

| Para escribir | En `index.md` |
| --- | --- |
| Texto | Markdown normal |
| Fórmula en línea | `\(E = mc^2\)` |
| Fórmula en bloque | Pon `$$` en la línea anterior y en la siguiente |
| Imagen | `![Descripción](grafico.png)` |
| HTML incrustado | `{{< embed "grafico.html" >}}` |
| HTML con altura en píxeles | `{{< embed "grafico.html" 650 >}}` |

Si el HTML necesita archivos JS o CSS, guárdalos junto a él y usa rutas relativas.

Cuando la entrada esté lista, cambia `draft = true` a `draft = false` (o `draft: false` en una cabecera YAML). Ejecuta `hugo` para generar el sitio en `public/`.

La entrada local `content/posts/ejemplos/` reúne estos ejemplos. Está en borrador y Git ignora esa carpeta. Las entradas y pruebas anteriores se guardaron en el archivo local `.local/`.
