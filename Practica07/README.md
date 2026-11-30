# Práctica 07 — Mi ruta NEXT 2026

Aplicación web interactiva para registrar una ruta personal de aprendizaje a partir de las actividades de **NEXT 2026**. La interfaz presenta una línea de tiempo por día, permite escribir reflexiones de cada actividad y conserva el avance directamente en el navegador.

## Contenido

| Archivo | Descripción |
| --- | --- |
| `index.html` | Aplicación completa, con estructura, estilos, lógica JavaScript, catálogo de actividades e imágenes integrados. |

## Funcionalidades

- Visualiza las actividades de la semana del 23 al 27 de noviembre en una línea de tiempo.
- Filtra la ruta por tipo de actividad y por día.
- Agrega o elimina actividades del catálogo disponible.
- Edita los datos del estudiante, el compromiso final y una reflexión para cada actividad.
- Muestra una galería de ponentes y permite ampliar sus fotografías.
- Exporta la bitácora a un archivo JSON e importa una copia previamente guardada.
- Incluye una vista de impresión optimizada para generar evidencia o entregar la bitácora.
- Se adapta a pantallas de escritorio, tabletas y teléfonos.

## Persistencia de datos

Los cambios se guardan en el almacenamiento local (`localStorage`) del navegador, con la clave `next-utxj-bitacora-2026-v2`. Por ello, la información permanece al recargar la página en el mismo navegador y equipo.

Para conservar una copia o mover el avance a otro equipo, usa el botón **Guardar datos** para descargar el JSON y después **Importar** para restaurarlo.

## Cómo ejecutar

No requiere instalación, servidor ni dependencias externas.

1. Abre `index.html` en un navegador web moderno o visita la [versión publicada en GitHub Pages](https://br1anj3sus3b.github.io/Practicas_Integradora_Brian-230308/Practica07/).
2. Actualiza los datos del estudiante y el compromiso desde los botones de la página.
3. Agrega actividades y completa tus reflexiones.
4. Exporta los datos o utiliza la opción de impresión cuando necesites una evidencia.

## Tecnologías

- HTML5
- CSS3 responsivo, con estilos específicos para impresión
- JavaScript nativo
- Web Storage API (`localStorage`)

## Notas

- Las fotografías de la galería son parte de la interfaz y no constituyen registro de asistencia.
- Al restaurar el ejemplo o importar una bitácora, se reemplaza el contenido guardado actualmente en el navegador.
