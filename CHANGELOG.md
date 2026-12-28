# Josie · Cambios de la entrega final

Se ha trabajado sobre una copia de Josie-GitHub-Final.zip. Se conservan el manifiesto, los dos tamaños del logotipo y todos los archivos de art/.

## Interfaz

- El arco de evolución pasa por detrás de la ilustración, en la parte superior de plantas y esquejes. La navegación inferior conserva una única superficie flotante.
- Memoria hereda los colores del tema. Se han ajustado la jerarquía tipográfica, el texto secundario, las etiquetas y el contraste de los controles, incluido el botón sanitario de añadir en los dos temas oscuros.
- Se ha afinado la luz ambiental y la respuesta a la pulsación. La aplicación vuelve a evaluar el tema al recuperar visibilidad y respeta la preferencia de movimiento reducido.
- Se centraliza la selección de ilustraciones por concepto y se reutilizan las imágenes integradas. El estado vacío de plagas y el acceso de inicio comparten el mismo recurso. Se mantienen los símbolos SVG de interfaz para controles sin ilustración propia.

## Datos y navegación

- La ficha y el control sanitario comparten catálogo e incidencias. La ficha preselecciona la planta. Las alertas anteriores se tienen en cuenta y se conserva el historial al resolver un caso.
- Se ha revisado la relación entre seguimiento, revisiones y tareas. Al recuperar una planta desde Memoria se conservan sus datos asociados.
- Se ha ajustado la relación entre compras y gastos vinculados, incluida la edición de importes. Se mantiene la carga por lotes de la colección.
- La importación comprueba la estructura antes de escribir, rechaza copias incompletas y agrupa la restauración en una transacción de IndexedDB. No hay migración remota ni envío de la colección al repositorio.
