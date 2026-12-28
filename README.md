# josieapp
# Josie · Jardín botánico

Esta edición incorpora los 77 recortes aprobados en las fichas, las miniaturas y los controles de la versión 7. Se han adaptado las rutas del manifiesto y del logo para que funcionen en una subcarpeta como /josie/. Es una web estática. Se puede publicar sin compilar ni instalar dependencias.

Consulta [los cambios](CHANGELOG.md), [las pruebas y sus límites](TESTING.md) y [la guía de recuperación](BACKUP.md) antes de publicar.
## Antes de actualizar

1. En el móvil, abre la web que ya usas. Busca «Copia de seguridad» en los ajustes y pulsa «Descargar copia de seguridad». Guarda el JSON en privado y comprueba que contiene tus plantas. Conserva el acceso anterior hasta terminar.
2. Guarda también una copia del repositorio o anota el último commit que funcionaba.
3. Si ya tienes GitHub Pages, mantén tu dominio, repositorio, ruta y navegador. Comprueba en Settings → Pages la rama y carpeta de publicación. Si hay un flujo de GitHub Actions personalizado, conserva su configuración y usa su carpeta de origen.

## Publicación con GitHub Desktop

1. Descomprime Josie-Release-Final.zip. En GitHub Desktop usa File → Clone repository si todavía no tienes el repositorio en tu ordenador. Selecciónalo y pulsa Fetch origin y, si aparece, Pull origin.
2. En Repository → Show in Explorer o Show in Finder abre la carpeta local. Copia dentro de la carpeta publicada el contenido descomprimido, con index.html y art/ al mismo nivel. Si tu origen es /docs, cópialo allí. Evita anidar otra carpeta Josie-Release-Final. Conserva .git, CNAME y la configuración propia del repositorio. Revisa las diferencias antes de reemplazar modificaciones locales.
3. Revisa Changes. No incluyas copias de seguridad, datos personales ni fotos privadas. Escribe un resumen, confirma el commit en la rama de publicación y pulsa Push origin. Si la rama está protegida, usa una rama nueva y el proceso de revisión del repositorio.
4. Si estrenas repositorio, en GitHub abre Settings → Pages → Build and deployment → Source → Deploy from a branch. Elige main y /(root) si copiaste allí los archivos. Pulsa Save. Si ya funciona, conserva el origen configurado.
5. Espera al despliegue y abre Visit site. La URL habitual es https://USUARIO.github.io/REPOSITORIO/. Abre la web publicada, no la página del código. No subas el ZIP sin extraer.

[Guía de GitHub Pages](https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## En el móvil

En iPhone abre la dirección en Safari, pulsa Compartir y elige Añadir a pantalla de inicio. En Android usa el menú de Chrome y Añadir a pantalla de inicio o Instalar aplicación. El nombre depende de la versión. El acceso abre la web. Esta entrega no garantiza disponibilidad sin conexión.

Los datos se guardan en el navegador mediante IndexedDB y almacenamiento local. GitHub no sincroniza la colección entre dispositivos. Cambiar de dominio, perfil del navegador o abrir desde otro contexto puede mostrar un jardín vacío. Las páginas bajo el mismo dominio pueden compartir almacenamiento aunque cambie la carpeta. Evita hacer pruebas con datos ficticios en el mismo perfil que tu jardín.

Si necesitas trasladar la colección, abre el destino definitivo y comprueba primero si ya aparece. Si está vacío, usa «Restaurar copia de seguridad» y selecciona el JSON. La restauración reemplaza los datos de destino. Haz otra copia antes si allí hay algo que conservar. Comprueba las fichas y fotos antes de retirar el acceso antiguo. No borres los datos del navegador para actualizar el logo.

## Archivos y mantenimiento

- index.html contiene la interfaz, el CSS, el JavaScript y una copia integrada de varios iconos de controles. Sustituir solo imágenes de art/ no cambia todos los controles.
- art/ contiene 120 WebP. detail0–39 y mini0–39 son fichas y miniaturas. p0–15 y root son recursos botánicos. agent, mist y action corresponden a sanidad, pulverizadores y acciones. Conserva los nombres exactos.
- icon.png (512 px) y small.png (192 px) son el logo de instalación. manifest.webmanifest define la entrada, los iconos y el modo de pantalla. Mantén las rutas relativas.
- .nojekyll permite servir archivos estáticos directamente. README.md contiene esta guía.

## Comprobación tras publicar

Abre la dirección de Pages y comprueba el inicio, las tijeras, las semillas y los seis temas. Revisa una ficha y una miniatura. Abre art/detail0.webp y manifest.webmanifest bajo la misma ruta si faltan imágenes. Comprueba que se han publicado los 120 archivos de art/ y que coinciden las mayúsculas. Cierra y vuelve a abrir desde el acceso del móvil. Si la publicación falla, revisa Actions y revierte el commit de actualización. Revertir el código no recupera los datos locales.
