# Dashboard ASEA-MCB

Sitio estático, sin dependencias, sin instalación ni servidor obligatorio. Abra `index.html` en el navegador. Los cuatro archivos index.html, styles.css, data.js y app.js deben estar juntos.

## Publicar
1. En GitHub, cree un repositorio (por ejemplo dashboard-asea-mcb). Cargue los archivos de esta carpeta en la raíz y confirme los cambios. Si los datos no deben ser públicos, revise permisos antes de publicar: un sitio público permite descargar los datos incluidos.
2. En Vercel, entre en Add New > Project, importe el repositorio y seleccione Other como framework. Deje sin comando de compilación y use la raíz como directorio. Pulse Deploy. Vercel asignará una URL.
3. Los cambios enviados al repositorio pueden desplegarse automáticamente mediante la integración de Vercel.

## Datos
`data.js` contiene exclusivamente los ocho registros del Excel. La fila TOTAL ASEA no se duplica. La hoja 2 está vacía. `year: null` significa gestión no indicada. `pct` está en escala 0–100 y conserva el redondeo original. Los consolidados se calculan como 100 × suma de bautismos / suma de blancos. La fuente registra 107%, el cálculo exacto es 106,8966% (106,9% a un decimal). Semáforo propuesto para visualización: verde ≥100%, amarillo 70–<100%, rojo <70%; no representa una norma oficial. Para añadir otra gestión, agregue registros reales con year numérico, school, target, actual y pct. No duplique registros de una misma unidad y gestión. El indicador selecciona la métrica de ranking y gráfico, y los filtros afectan todo el tablero. No hay sincronización automática con Excel.

## Exportación y proyección
Exportar PDF abre el diálogo de impresión del navegador. Seleccione Guardar como PDF. Proyección activa pantalla completa cuando el navegador lo permite. Los colores azul, celeste y amarillo son una propuesta de identidad visual; el monograma EA es tipográfico, no el logotipo oficial.
