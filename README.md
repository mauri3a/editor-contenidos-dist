# Editor de contenidos: descargas

Página: https://mauri3a.github.io/editor-contenidos-dist/

| Archivo | Para qué |
|---|---|
| [claude-editor-zen.xpi](https://github.com/mauri3a/editor-contenidos-dist/raw/main/claude-editor-zen.xpi) | Extensión para Zen/Firefox (última versión) |
| [claude-editor-chrome.zip](https://github.com/mauri3a/editor-contenidos-dist/raw/main/claude-editor-chrome.zip) | La misma extensión para Chrome/Edge |
| [editor-contenidos.html](https://github.com/mauri3a/editor-contenidos-dist/raw/main/editor-contenidos.html) | Lector EPUB (se abre en el navegador) |

## Zen: instalar una vez y se actualiza sola

1. `about:config` → `xpinstall.signatures.required` = **false**.
2. Descargar `claude-editor-zen.xpi` → `about:addons` → rueda dentada → **Instalar complemento desde archivo**.

A partir de ahí Zen comprueba este repositorio (`updates.json`) y se actualiza sola, normalmente una vez al día.
Para no esperar: `about:addons` → rueda dentada → **Buscar actualizaciones**, y recargar la pestaña de Claude.
