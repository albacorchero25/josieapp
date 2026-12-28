# Proteger y recuperar tu jardín

## Antes de cambiar la web

1. Abre Josie desde el acceso del móvil donde ves tus plantas. Comprueba el número de plantas, una foto y el saldo. Espera a que termine el guardado y cierra otras pestañas de Josie.
2. En los ajustes de perfil elige «Descargar copia de seguridad». Guarda el JSON con fecha y una segunda copia privada fuera del móvil. Comprueba que se puede abrir como texto y contiene nombres que reconoces. No lo publiques en GitHub ni lo compartas con servicios de validación.
3. Conserva la versión anterior del código y la dirección original. El ZIP de la web no contiene tu jardín.

## Después de actualizar

Abre el mismo acceso y revisa plantas, fotos, tareas, incidencias y saldo. Si todo coincide, no necesitas importar. Si aparece vacío, verifica primero el dominio, el navegador, el perfil y si abriste la web desde el icono instalado. No borres el almacenamiento ni desinstales el acceso anterior.

## Traslado o recuperación

1. Exporta también el destino si tiene registros. Restaurar sustituye datos y no combina colecciones.
2. Abre «Restaurar copia de seguridad», selecciona un JSON de Josie de confianza y confirma. Si hay un guardado en curso, espera y vuelve a intentarlo.
3. Después de la recarga, compara los datos con el origen y abre una foto. Vuelve a entrar antes de retirar la copia anterior. Comprueba las preferencias del dispositivo.
4. Si el archivo se rechaza, conserva el original intacto. Prueba otra exportación completa desde el origen. Si la actualización del código falla, revierte el commit y revisa el almacenamiento antes de restaurar.

La importación admite el formato actual y copias individuales compatibles. Se conserva internamente el estado activo anterior a la última restauración en IndexedDB bajo josie_before_restore. Esa entrada se reemplaza en la siguiente restauración y no dispone de botón de recuperación. Mantén siempre la copia JSON independiente. Si se elimina el almacenamiento local, GitHub Pages no puede reconstruir el jardín.
