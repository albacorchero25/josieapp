# Josie · Informe de verificación

Se ejecutó la web en Chrome en un origen local de pruebas, bajo una subcarpeta y con registros temporales. Se utilizaron llamadas a las funciones de la aplicación, eventos DOM y revisión visual. El paquete no contiene datos de prueba.

## Resultados

| Prueba | Resultado observado |
| --- | --- |
| Inicio y navegación | Se cargaron las nueve imágenes principales en los seis temas. Se encontraron 13 imágenes en el menú de añadir. Se revisó visualmente la barra inferior y el arco superior detrás de la planta. |
| Plantas y cuidados | Alta, cambio de nombre y apertura correctos. La posición vertical del panel se mantuvo tras regar y abonar. |
| Sanidad | El estado vacío utilizó el recurso de inicio. Se mostraron diez categorías. Se registró una incidencia desde la planta y otra desde inicio. Ambas aparecieron en la ficha. Resolver una conservó la otra y su historial. |
| Incubadora y Memoria | Alta y apertura de esqueje, promoción a planta y recuperación de una planta archivada con sus incidencias. |
| Economía | Alta, edición y borrado de un gasto. Una compra de 4,23 € y una venta de 10 € dieron 5,77 € de balance. |
| Copias | Se rechazó una copia parcial. Se exportó un JSON de prueba en memoria y se reintrodujo mediante un selector simulado. Tras confirmar y recargar, la planta seguía en IndexedDB. No se usó el selector nativo del móvil. |
| Pantallas | Sin desbordamiento horizontal del documento en las ocho vistas principales a 320, 360, 375, 390, 393, 414, 430, 768 y 1024 px de ancho. |
| Colecciones | Con 100, 500, 1.000 y 5.000 plantas sintéticas sin fotos se observaron 31 elementos .plant-card en la vista inicial en cada caso. Con 5.000, la llamada síncrona de apertura tardó aproximadamente 3 ms frente a 2 ms en el original en una ejecución. No mide pintura, fluidez sostenida ni uso de memoria. |
| Integridad | Se comprobó la sintaxis de JavaScript y la lectura del manifiesto. Se decodificaron 120 WebP externos, 31 imágenes integradas y dos logotipos. Todos contenían píxeles visibles. Las 151 imágenes de interfaz incluían transparencia. Los logos conservan su fondo. |

## Contraste y lectura

Se recorrieron Amanecer, Mañana, Mediodía, Tarde, Atardecer y Noche. Se analizaron Inicio, Plantas, Incubadora, Economía, Compras, Memoria, Perfil y Tareas, además de la navegación y paneles de ficha, sanidad, edición de incidencias, alta de planta, compras, gastos, acciones rápidas, esqueje, tareas, tratamientos y recuerdos.

Se compusieron los colores CSS de fondo de los antecesores sobre la base del tema, teniendo en cuenta sus canales alfa. Se calculó la luminancia relativa del texto frente a ese fondo. Se exigió 4,5 a 1 y, desde 24 px, 3 a 1. Tras corregir el botón sanitario de añadir, se obtuvieron 3.378 comprobaciones sin avisos en esa muestra. El recuento incluye elementos repetidos entre temas y vistas.

La revisión visual incluyó Inicio, Memoria, fichas, listado y control sanitario. La medición automática no reproduce cada punto de los degradados, desenfoques, fotos o animaciones. Tampoco mide todos los trazos SVG, gráficos, campos nativos, marcadores de posición o estados de foco. La decodificación no acredita por sí sola el recorte de cada ilustración. Estas pruebas no certifican conformidad integral WCAG 2.2 AA.

## Antes de sustituir la versión en uso

En el móvil real conviene verificar Safari y Chrome, teclado y áreas seguras, desplazamiento con fotos, contraste sobre la zona más clara y la más oscura de cada fondo, controles gráficos a 3 a 1, zoom de texto, lector de pantalla y movimiento reducido. Comprobar la descarga y selección nativas del JSON con una copia de prueba en un entorno separado. No se ha publicado en GitHub Pages ni se ha probado con la colección privada.
