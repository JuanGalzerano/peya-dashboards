---
name: peya-dashboards
description: Crear o ajustar tableros PedidosYa y DMarts con diseño consistente, filtros buscables, tablas ordenables, BigQuery y caché según volumen y frescura. Conservar los nombres dados y preguntar por la semántica no confirmada.
---

# Tableros PedidosYa

Instrucciones para crear y ajustar tableros en Claude, ChatGPT y Gemini. Usar las herramientas disponibles sin depender de un proveedor.

## Nombres y datos

- Conservar los títulos, etiquetas, métricas, tablas y columnas dados. No inventarlos ni renombrarlos para acomodar una plantilla.
- Leer esquema, consulta y ejemplos. Si no está confirmado el significado de un campo, su unidad, zona horaria, granularidad, ID o fórmula, **preguntar antes de implementar esa parte**. Mientras tanto, avanzar con lo independiente.
- No deducir semántica por el nombre, equiparar IDs distintos, confundir creación con inicio de tarea ni convertir faltantes en cero. Identificar cálculos derivados y confirmar cómo interpretar porcentajes y mejoras.

## Diseño

- Para logo, header e ícono de pestaña usar la **URL pública de PedidosYa** de las etiquetas de abajo. No reemplazarla por una ruta local de assets. Conservar proporciones y colores; no recrearla con letras, CSS o imágenes generadas.
- Crear los estilos en el nuevo tablero: rojo `#EA044E`, texto `#100423`, fondo `#f5f4f7`, tarjetas blancas, bordes `#eceaf0`. Fuente Outfit con fallback `system-ui,sans-serif`; Texta Alt solo si hay una fuente válida disponible. Cuerpo 13 px, título 22–26 px/800, tarjetas de radio 12 px y controles de 32–40 px.
- Header con el nombre y subtítulo indicados por el usuario, logo y acciones claras. No inventar el subtítulo; si hace falta definirlo, preguntar. Mantener la misma identidad en la pestaña y metadata. En Apps Script usar también `setTitle()`, `setFaviconUrl()` y viewport; no asumir que admite cualquier meta tag.
- Filtros con **buscador dentro del desplegable**, selección visible, búsqueda sin mayúsculas/acentos, teclado y Escape. Resolver selecciones inválidas en filtros dependientes.
- Tablas con **búsqueda y orden ascendente/descendente mediante flechas**, botón accesible y `aria-sort`. Ordenar valores originales, no textos formateados. Mantener búsqueda/orden al cambiar la vista.
- Gráficos con fuentes, colores, unidades y tooltips consistentes. Diferenciar carga, vacío y error. Adaptar al móvil y mantener el scroll de tablas dentro de su contenedor.

### Receta visual para que los tableros se parezcan

Resultado esperado: una interfaz interna compacta, con header sobrio, filtros en tarjeta, KPIs y gráficos/tablas en tarjetas. Usar esta misma jerarquía y densidad; no introducir un hero, gradientes, sombras grandes o una barra lateral por iniciativa propia. Si el usuario proporciona una referencia distinta, respetarla.

Crear los elementos con las clases del ejemplo siguiente, o trasladar estos valores a los componentes existentes. Todo el CSS está aquí; no requiere un archivo externo del proyecto:

```css
:root { --red:#EA044E; --ink:#100423; --muted:#6b6577;
  --bg:#f5f4f7; --card:#fff; --line:#eceaf0; --soft:#faf9fb; }
* { box-sizing:border-box; }
body { margin:0; color:var(--ink); background:var(--bg);
  font:13px/1.45 'Outfit',system-ui,sans-serif; }
button,input,select { font:inherit; }
.wrap { width:100%; padding:14px 20px 48px; }
.header { display:flex; flex-wrap:wrap; align-items:flex-end;
  justify-content:space-between; gap:12px; margin-bottom:14px; }
.heading { display:flex; align-items:center; gap:12px; }
.heading img { width:32px; height:32px; object-fit:contain; }
h1 { margin:0; font-size:22px; font-weight:800; letter-spacing:-.02em; }
.subtitle { margin-top:3px; color:var(--muted); font-size:11.5px; }
.actions { display:flex; flex-wrap:wrap; gap:8px; }
.card { padding:14px 16px; margin-bottom:14px; background:var(--card);
  border:1px solid var(--line); border-radius:12px;
  box-shadow:0 1px 2px rgb(16 4 35 / 3%); }
.filters { display:flex; flex-wrap:wrap; align-items:flex-end; gap:12px; }
.field { display:flex; flex:1 1 150px; min-width:0; flex-direction:column; gap:4px; }
.field label { color:var(--muted); font-size:10.5px;
  font-weight:600; text-transform:uppercase; }
.control { width:100%; min-height:32px; padding:6px 10px;
  border:1px solid var(--line); border-radius:8px; background:#fff; color:var(--ink); }
.button { min-height:32px; padding:0 13px; border:1px solid var(--line);
  border-radius:8px; background:#fff; color:var(--ink); font-weight:700; cursor:pointer; }
.button.primary { background:var(--red); border-color:var(--red); color:#fff; }
button:disabled { opacity:.5; cursor:not-allowed; }
:focus-visible { outline:2px solid var(--red); outline-offset:3px; }
.tabs { display:flex; gap:18px; border-bottom:1px solid var(--line); margin-bottom:14px; }
.tab { padding:8px 0; border:0; border-bottom:2.5px solid transparent;
  background:none; color:var(--muted); font-weight:700; }
.tab[aria-selected="true"] { color:var(--red); border-bottom-color:var(--red); }
.kpis { display:grid; grid-template-columns:repeat(auto-fit,minmax(150px,1fr)); gap:10px; }
.kpi-label { color:var(--muted); font-size:10.5px; font-weight:700; text-transform:uppercase; }
.kpi-value { margin-top:4px; font-size:24px; font-weight:800; }
.chart-wrap { position:relative; height:300px; min-width:0; }
.table-tools { display:flex; flex-wrap:wrap; justify-content:space-between; gap:8px; margin-bottom:10px; }
.table-wrap { overflow:auto; border:1px solid var(--line); border-radius:8px; }
table { width:100%; border-collapse:separate; border-spacing:0;
  font-size:11.5px; font-variant-numeric:tabular-nums; }
th,td { padding:8px 10px; border-bottom:1px solid var(--line); text-align:left; }
th { position:sticky; top:0; background:var(--soft); color:var(--muted); }
th button { border:0; padding:0; background:none; color:inherit; font:inherit; cursor:pointer; }
td.numeric { text-align:right; }
tbody tr:hover { background:var(--soft); }
@media(max-width:700px) {
  .wrap { padding:14px 12px 32px; }
  .header { flex-direction:column; align-items:stretch; }
  .field { flex-basis:100%; }
  .kpis { grid-template-columns:repeat(2,minmax(0,1fr)); }
}
```

Mantener un solo tamaño de control dentro de cada tablero. Si se necesita la variante de 40 px, aplicarla a filtros y botones en conjunto. El rojo identifica acciones/selección; usar verde/ámbar para estado solo con el significado acordado. Los KPIs deben mostrar valor, unidad y contexto; no duplicar títulos ni llenar tarjetas con textos decorativos.

### Herramientas concretas

| Necesidad | Elección de partida |
| --- | --- |
| Web App de Apps Script | HTML, CSS y JavaScript nativos, HtmlService y `google.script.run`. No agregar React o un build sin necesidad. Si ya existe un framework, conservarlo. |
| Desplegable buscable | Tom Select con el plugin `dropdown_input`; adaptar su CSS al tema de arriba. |
| Tablas chicas | Tabla HTML, búsqueda local y comparador tipado en JavaScript. |
| Tabla grande o grilla compleja | Evaluar Tabulator para filtros, orden, paginación o virtualización; no cargarlo para una tabla mínima. |
| Barras, líneas y gráficos combinados | Chart.js; reutilizar la librería del proyecto si ya resuelve el caso. |
| Fechas y formato | Inputs nativos cuando alcancen, `Intl.NumberFormat` e `Intl.DateTimeFormat` con locale/zona confirmados. |
| Comprobación | Navegador y DevTools para responsive, teclado, red y errores; axe o Lighthouse como ayuda de accesibilidad si están disponibles. |

Cargar librerías y estilos por HTTPS con versiones fijas comprobadas, nunca `latest`. En Apps Script preferir bundles compatibles con script clásico; cargar Tom Select con el plugin incluido y Chart.js con su bundle UMD. No instalar herramientas ni sumar dependencias que el caso no necesita.

### Cómo hacer el desplegable accesible

Accesible significa que puede operarse con teclado y tiene nombre/estado comprensibles para un lector de pantalla. No se consigue solamente agregando un atributo ARIA.

Partir de un `<select>` con un `<label for="...">` y opciones cuyos valores/etiquetas originales estén confirmados. Después de cargar Tom Select completo:

```javascript
const filterControl = new TomSelect(selectElement, {
  plugins: ['dropdown_input'],
  create: false,
  maxItems: 1,
  searchField: ['text'],
  diacritics: true
});
```

`selectElement` es el select del filtro; los nombres del ejemplo son variables de interfaz, no columnas de negocio. Para multiselección configurar el límite acordado y una forma visible de quitar selecciones.

Adaptar la apariencia de la librería para que no parezca otro producto:

```css
.ts-wrapper { font:inherit; }
.ts-control { min-height:32px; padding:6px 10px; border:1px solid var(--line);
  border-radius:8px; box-shadow:none; color:var(--ink); }
.ts-dropdown { border:1px solid var(--line); border-radius:8px;
  background:#fff; box-shadow:0 6px 18px rgb(16 4 35 / 10%); font:inherit; }
.ts-dropdown .active { background:#fff0f5; color:var(--ink); }
.ts-dropdown .dropdown-input { padding:8px; border:1px solid var(--line); border-radius:6px; }
```

Comprobar: Tab alcanza el control; flechas recorren opciones; Enter selecciona; Escape cierra sin cambiar la selección; el foco queda en un lugar coherente. La selección, la opción activa y el foco deben distinguirse. Probar nombres largos, cero resultados y cambio de filtro padre.

Si se implementa sin librería, seguir el patrón de combobox/listbox de WAI-ARIA: nombre accesible, `aria-expanded`, `aria-controls`, opciones seleccionadas y una gestión consistente del foco o de `aria-activedescendant`. No poner roles a medias ni introducir botones dentro de una opción de listbox. Validar el widget real, también si lo genera una librería.

Referencias: [Tom Select dropdown_input](https://tom-select.js.org/plugins/dropdown-input/), [patrón combobox](https://www.w3.org/WAI/ARIA/apg/patterns/combobox/).

### Cómo ordenar y buscar tablas

Poner un botón en cada cabecera ordenable. Al activarlo, alternar ascendente/descendente, actualizar la flecha y `aria-sort` en el `<th>`, conservando una sola columna activa. La búsqueda filtra las filas; el orden no modifica el valor original.

Para texto, usar `Intl.Collator` con el locale acordado y sensibilidad que permita encontrar acentos/mayúsculas. Para números y fechas, comparar valores tipados. Si pueden llegar cadenas numéricas, convertirlas solo con un contrato de datos confirmado. Definir dónde quedan los nulos y conservar un desempate estable. No ordenar `"1.200 h"` como texto ni confundir un guion con cero.

### Cómo hacer tooltips consistentes

En Chart.js usar una configuración común para todos los gráficos: Outfit, fondo oscuro `#100423`, texto blanco, borde suave y mismo padding. El título del tooltip representa el período/categoría; cada renglón muestra el nombre exacto de la serie, valor formateado y unidad una sola vez.

Ejemplo para barras o líneas **verticales**, con una unidad ya acordada:

```javascript
const formatNumber = new Intl.NumberFormat(localeAcordado, { maximumFractionDigits: 2 });
Chart.defaults.font.family = 'Outfit, system-ui, sans-serif';
const chartOptions = {
  responsive: true,
  maintainAspectRatio: false,
  interaction: { mode: 'index', intersect: false },
  plugins: {
    legend: { position: 'bottom', labels: { usePointStyle: true, boxWidth: 8, padding: 16 } },
    tooltip: {
      backgroundColor: '#100423', titleColor: '#fff', bodyColor: '#fff',
      padding: 10, cornerRadius: 8,
      titleFont: { family: 'Outfit', weight: '600' },
      bodyFont: { family: 'Outfit', size: 12 },
      callbacks: {
        label(context) {
          const value = context.parsed.y;
          const text = value == null ? 'Sin dato' : formatNumber.format(value);
          return `${context.dataset.label}: ${text}${value == null || !unidadAcordada ? '' : ' ' + unidadAcordada}`;
        }
      }
    }
  }
};
```

Adaptar el eje para barras horizontales. Para series con unidades distintas, definir el formato por serie; no asumir una unidad global. No volver a multiplicar porcentajes sin confirmar su escala. Usar hover para detalle, no como único acceso a información esencial: agregar una descripción al canvas y ofrecer los mismos datos en tabla o resumen accesible.

Contenedor con altura definida y `maintainAspectRatio: false`; líneas de 2–3 px, grilla tenue y colores de serie estables entre gráficos. Reducir puntos/etiquetas cuando hay muchos datos; no suavizar o proyectar curvas cambiando su interpretación sin indicarlo.

Referencia: [tooltips de Chart.js](https://www.chartjs.org/docs/latest/configuration/tooltip.html).

Fuente e ícono de la pestaña, dentro de `<head>`:

```html
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">
<link rel="icon" type="image/png" href="https://live.pystatic.com/monolithassets/pwa/manifest/pedidosya/icons/icon-384x384-5.png">
```

Logo visible, dentro del header:

```html
<img src="https://live.pystatic.com/monolithassets/pwa/manifest/pedidosya/icons/icon-384x384-5.png" alt="PedidosYa" width="32" height="32">
```

En el `HtmlOutput` de Apps Script, agregar:

```javascript
.setFaviconUrl('https://live.pystatic.com/monolithassets/pwa/manifest/pedidosya/icons/icon-384x384-5.png')
```

## BigQuery y caché

- Usar parámetros tipados, columnas necesarias y filtros sobre la partición real. Revisar cardinalidad de joins y UNNEST. Un LIMIT no garantiza menos escaneo; un parser no valida resultados de negocio.
- Separar versión de datos —SQL/esquema/revisión de fuente— de la versión visual. Cambiar CSS o presentación no vuelve a consultar. Resolver búsqueda, orden y vistas localmente cuando los datos ya están cargados.
- Persistir datos para reutilizarlos al recargar, incluso con Ctrl+F5. Consultar usa la copia válida; Actualizar datos fuerza renovación. No agregar un fetch oculto en cada carga si se acordó refresco manual.
- Elegir estrategia según costo, bytes escaneados, tamaño de respuesta y actualización real: catálogos con caché propia; históricos cerrados reutilizables; períodos abiertos con vigencia acordada; consultas pesadas con agregación en origen y detalle a demanda. **Preguntar si falta definir la frescura necesaria.**
- Para datos chicos puede bastar JSON/localStorage y caché de servidor. Para más volumen, evaluar IndexedDB, compresión o fragmentos; si es excesivo, reducir en origen. No usar un TTL universal ni crear recursos persistentes sin necesidad y autorización.
- Fragmentos con generación única y manifiesto al final; descartar copias incompletas. Deduplicar trabajos simultáneos, paginar todas las páginas y rechazar respuestas viejas. Respetar el alcance de permisos existente en las claves de caché, sin inventar un sistema de acceso nuevo.
- Mostrar fuente y fecha real de obtención. En Apps Script leer SQL con `createTemplateFromFile(...).getRawContent()`. Verificar límites vigentes de [CacheService](https://developers.google.com/apps-script/reference/cache/cache).

## Verificación

Verificar los datos con casos conocidos y probar filtros, orden, logo, favicon, responsive y recarga sin consultas innecesarias. Entregar archivos/preview y aclarar qué se probó. Respetar el repo, rama y despliegue pedidos; no afirmar ejecución o publicación sin evidencia.

Los encabezados de esta skill organizan instrucciones; no son títulos ni subtítulos para copiar en la página. Los enlaces públicos anteriores se usan directamente: no sustituirlos por rutas de este proyecto.
