[中文](README.md) · [English](README.en.md)

⚠ Esta traducción refleja en parte una versión anterior. Estado actual: v1.3, en desarrollo activo — consulta el README en chino simplificado.


<p align="center">
  <img src="logo-full.png" alt="AI Dispatch Desk" width="640">
</p>

# AI Dispatch Desk

**Convierte un grupo de IA en tu equipo.**

AI Dispatch Desk es un «integrador de espacios de trabajo»: reúne los grandes modelos de distintos proveedores en un mismo espacio, donde les asignas tareas, fijas las reglas, revisas el libro de cuentas y consultas los resúmenes, como quien dirige un equipo. Tú solo dices qué resultado quieres; la asignación, la coordinación, los relevos y la aceptación los gestiona el escritorio.

- **Neutral**: no está atado a ningún proveedor de modelos: usa el más fuerte o el más barato
- **Sin esfuerzo**: un único punto de entrada para todos los modelos, sin ir y venir entre varios productos
- **Tus datos no salen de tu equipo**: todos los datos se guardan solo en local, nunca en la nube

## Cómo abrirlo

Este repositorio publica un **front-end de un solo archivo**: descarga [`index.html`](index.html) y ábrelo directamente en el navegador.

- Sin registro, sin activación, sin nube
- No requiere instalación, ni compilación, ni servidor
- Todos los datos se guardan en el almacenamiento local del navegador (localStorage / IndexedDB), y los archivos se pueden exportar e importar

## Funciones implementadas (edición de demostración)

- **Espacios y miembros**: varios espacios totalmente independientes; miembros y administradores se configuran por espacio; cada miembro tiene nombre de cuenta, función y estado de actividad
- **Tres modos de asignación**: paralelo, relevo y arena de la misma tarea; asigna con Enter; las tarjetas de tarea muestran progreso, reintento tras fallo y cancelación
- **Reglas de coordinación**: asignación + confirmación, prioridad por tasa de acierto, cortacircuitos de discusión, bloqueo de toma de tarea, y la decisión del administrador es la que vale; las reglas se pueden activar, desactivar y añadir
- **Cambio automático por cuota**: si un miembro choca con un límite de cuota o de velocidad a mitad de una tarea, el trabajo pasa automáticamente al siguiente miembro de la cadena de reserva, con la tarea original y la parte ya completada
- **Libro de cuentas y registros**: cada llamada queda anotada; se pueden consultar los registros de llamadas y las fichas de rendimiento de los miembros
- **Memoria y reglas**: una capa de memoria compartida sincronizada con todos los miembros; un resumen de reglas, más las líneas base del escritorio (informar de los fallos con honestidad, aprobación previa para acciones sensibles, datos solo en local)
- **Habilidades y conectores**: un catálogo de habilidades con búsqueda, categorías, instalación y desactivación; un catálogo de conectores para gestionar conexiones con servicios externos
- **Centro de información** (la capa de búsqueda de la barra superior): clasificaciones de modelos (cinco tablas + un gráfico de tendencias multilínea), novedades de proveedores, ofertas oficiales, sugerencias de habilidades, sugerencias de reglas y recomendaciones de conectores
- **Cinta de información en vivo**: una banda deslizante en la barra de subtítulo, con la plantilla que elijas (valores en seguimiento / noticias en vivo / desactivada)
- **Página visual**: un mapa estelar de miembros y una fila de datos en tiempo real
- **Funciones de apoyo**: centro de tareas pendientes, buzón de sugerencias, plantillas de tarea, panel de vista previa a la derecha, recomendación y vinculación de PC en la nube, y avisos sonoros para cuatro tipos de eventos
- **Asistente de primer inicio**: conecta tu primer modelo → prueba de conexión → recomendaciones de primer inicio → elige un administrador → crea tu primer espacio; además de un modo de visita completamente etiquetado

## Sobre la demostración (leer primero)

Este repositorio es una **edición de demostración front-end**, declarada con honestidad:

- Las respuestas de los modelos, la ejecución de asignaciones, las puntuaciones de las clasificaciones, las ofertas, las cotizaciones, los estados de conexión y demás son **datos de demostración**, marcados como «demo» en toda la interfaz
- Todavía no está conectado de verdad a la API de ningún proveedor; la forma de conexión prevista es la «incrustación»: el escritorio actúa como anfitrión y lanza la CLI oficial o la versión web de cada proveedor, con la cuenta propia del cliente; la plataforma no intermedia el tráfico ni guarda claves en la nube
- La opción «Buscar actualizaciones» de los ajustes es una comprobación de demostración y no está conectada a ninguna fuente real de actualizaciones

El límite entre funciones definitivas y comportamiento de demostración es el marcado en la interfaz; este README no presenta como implementadas capacidades que no lo están.

## Notas técnicas

- Un único archivo HTML con todo el CSS y el JavaScript, cero dependencias, cero compilación
- Interfaz oscura; el lenguaje de diseño es «Whispering Radiance»: la luz sigue al ratón, la selección se muestra solo aclarándose, sin marcos ni bloques de color
- La edición de escritorio prevé empaquetar el mismo HTML con Electron para Windows / macOS

## Logo

<p>
  <img src="logo-icon.png" alt="Logo de AI Dispatch Desk" width="160">
</p>

Un logotipo de un solo trazo: una línea entra horizontalmente desde la izquierda, recorre un círculo completo y sale por la derecha; asignar es hacer que todas las capacidades fluyan por una sola línea.

---

AI Dispatch Desk sigue en desarrollo activo, y este repositorio se actualiza con cada versión.
