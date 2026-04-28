```markdown
# Vermicultura en Truchas — Infografía Interactiva de Datos

Infografía estadística interactiva sobre el uso de la lombricultura como alternativa de alimentación sostenible en la crianza de truchas arcoíris. Los datos se revelan progresivamente al interactuar con cada tarjeta, manteniendo un diseño visual limpio en su estado inicial.

---

## Vista previa

El diseño sigue un modelo de **revealed-on-interaction**: las tarjetas muestran únicamente el ícono temático, el título y una línea de resumen. Al pasar el cursor (escritorio) o tocar (móvil), se despliegan las métricas principales, los gráficos SVG y el detalle analítico mediante una sombra interior que simula profundidad.

---

## Estructura del proyecto

```
infografia-vermicultura/
│
├── index.html              ← Punto de entrada. Contiene toda la estructura
│                              semántica, los 8 SVG de iconos embebidos y
│                              los gráficos de datos inline.
│
├── css/
│   └── estilos.css          ← (Opcional) Hoja de estilos extraída del
│                              bloque <style> de index.html.
│
├── js/
│   └── interacciones.js     ← (Opcional) Lógica de interacción extraída
│                              del bloque <script> de index.html.
│                              Usa defer para no bloquear el renderizado.
│
├── datos/
│   └── tarjetas.json        ← (Opcional) Fuente de datos externa en
│                              formato JSON. La función fetch está
│                              preparada y comentada en el JS.
│
├── assets/
│   └── iconos/              ← (Opcional) Carpeta para SVG de iconos
│                              como archivos separados, si se prefiere
│                              referenciarlos con <img> o <use>.
│
└── README.md                ← Este archivo.
```

### Estado actual

El archivo `index.html` es **autocontenido**: incluye los estilos CSS, el JavaScript de interacción, los 8 iconos SVG y los 8 gráficos de datos miniatura, todo en un solo archivo. Esto permite abrirlo directamente en cualquier navegador sin servidor ni dependencias.

Los archivos externos (`estilos.css`, `interacciones.js`, `tarjetas.json`) son **opcionales** y están preparados como puntos de extensión. En el HTML y JS se encuentran comentarios que indican exactamente dónde descomentar las líneas para activarlos.

---

## Tecnologías utilizadas

| Tecnología | Uso | Detalle |
|---|---|---|
| **HTML5** | Estructura | Semántica con `<article>`, `<section>`, `<header>`, `<footer>`, atributos ARIA (`aria-expanded`, `aria-hidden`, `role="button"`) |
| **CSS3 puro (Vanilla)** | Estilos y animaciones | Variables CSS personalizadas, Grid Layout, Flexbox, `@media (hover: hover)` para diferenciar escritorio/touch, `@media (prefers-reduced-motion)` para accesibilidad |
| **JavaScript vanilla** | Interacción | Toggle de tarjetas por clic/touch, soporte de teclado (Enter, Espacio, Escape), detección de hover media query |
| **SVG inline** | Iconos y gráficos | 8 iconos temáticos proporcionados por el equipo + 8 gráficos de datos (barras, anillos de progreso, flechas de tendencia) dibujados manualmente |
| **Google Fonts** | Tipografía | Sora (títulos, métricas) + DM Sans (cuerpo de texto), cargadas con `preconnect` para optimizar rendimiento |

### Lo que NO se utiliza

- No se usan frameworks CSS (Bootstrap, Tailwind, Foundation).
- No se usan frameworks JS (React, Vue, jQuery).
- No se usan bibliotecas de gráficos (Chart.js, D3.js).
- No se usan dependencias de npm ni bundlers.

---

## Cómo visualizar localmente

### Opción 1 — Doble clic (la más rápida)

Simplemente haz doble clic sobre el archivo `index.html`. Se abrirá en tu navegador predeterminado y funcionará correctamente, ya que no depende de ningún servidor ni API.

### Opción 2 — Servidor local (recomendada)

Abrir el archivo mediante un servidor local evita restricciones del protocolo `file://` y es necesario si se habilita la carga de datos desde `tarjetas.json` con `fetch`.

Con **Python 3** (ya instalado en la mayoría de sistemas):

```bash
# Desde la raíz del proyecto
cd infografia-vermicultura
python3 -m http.server 8080
```

Luego abre `http://localhost:8080` en tu navegador.

Con **Node.js** (usando npx, sin instalar nada):

```bash
npx serve .
```

Con **VS Code**:

Instala la extensión "Live Server", haz clic derecho sobre `index.html` y selecciona "Open with Live Server".

### Opción 3 — Vista previa en vivo

Si clonas el repositorio en GitHub, puedes usar **GitHub Pages** habilitándolo en Settings → Pages → Source: main branch. O usar servicios como [Netlify Drop](https://app.netlify.com/drop) arrastrando la carpeta completa.

---

## Arquitectura de interacción

```
ESTADO INICIAL                ESTADO REVELADO
┌──────────────────┐          ┌──────────────────┐
│  ┌───┐  01       │          │  ┌───┐  01       │
│  │ 🧬│           │  hover/  │  │ 🧬│  (fondo   │
│  └───┘           │  clic →  │  └───┘   color)  │
│  Título          │          │  Título          │
│  Resumen de 1 línea│        │  Resumen         │
│                   │          │  ─ ─ ─ ─ ─ ─ ─ ─│
│                   │          │  ████░░  63%     │
│                   │          │  Métrica grande  │
│                   │          │  Etiqueta        │
│                   │          │  Detalle textual │
└──────────────────┘          └──────────────────┘
  Sombra base                   Sombra elevada
  Borde gris                    Borde + acento
  Fondo blanco                  Sombra interior (inset)
```

### Efectos CSS implementados

- **#15 Tarjetas de la misma altura**: En escritorio (4 columnas), las tarjetas usan `display: flex; flex-direction: column` para igualar alturas visualmente.
- **#39 Sombra interior**: Al activarse, se aplica `box-shadow: inset 0 -50px 40px -15px` con el color temático suave de cada tarjeta, creando la ilusión de que el contenido emerge desde la profundidad del card.
- **Transiciones fluidas**: Todas las animaciones usan `transition: all 0.4s cubic-bezier(0.25, 0.46, 0.45, 0.94)` para evitar efectos bruscos o mareantes.

### Comportamiento por dispositivo

| Dispositivo | Activación | Cierre |
|---|---|---|
| Escritorio (ratón) | Hover sobre la tarjeta | Al salir del área o clic fuera |
| Móvil / tablet (touch) | Toque sobre la tarjeta | Toque en otra tarjeta o toque fuera |
| Teclado | `Enter` o `Espacio` con foco | `Escape` |

---

## Paleta de colores

Los tres colores se asignan a las tarjetas mediante el atributo `data-color` y se inyectan como variables CSS (`--accent`, `--accent-suave`):

| Color | Hex | Uso temático | Tarjetas asignadas |
|---|---|---|---|
| Azul agua | `#005B96` | Calidad del agua, estanques | 1, 3, 6 |
| Verde biológico | `#2E8B57` | Sostenibilidad, ecología | 2, 5, 8 |
| Naranja tierra | `#D2691E` | Lombrices, vermicompost | 4, 7 |

---

## Cómo extender el proyecto

### Cargar datos desde un JSON externo

1. Crea el archivo `datos/tarjetas.json` con el formato documentado en los comentarios del JS.
2. Mueve la lógica del `<script>` a `js/interacciones.js`.
3. Descomenta la función `cargarDatosExternos()` y la referencia al script externo en el HTML.
4. Implementa una función `renderizarTarjetas(datos)` que genere el HTML dinámicamente.

### Usar los iconos como archivos separados

1. Extrae cada bloque `<svg>...</svg>` a archivos individuales dentro de `assets/iconos/` (ej: `molecule.svg`).
2. Reemplaza el SVG inline por `<img src="assets/iconos/molecule.svg" alt="...">` o usa `<svg><use href="assets/iconos/molecule.svg#Capa_1"></use></svg>`.
3. Nota: al usar `<img>`, se pierde la herencia de `currentColor` y será necesario aplicar el color por otros medios.

### Añadir más tarjetas

Duplica cualquier bloque `<article class="tarjeta">` y asigna `data-color="azul"`, `"verde"` o `"naranja"`. La grilla se redistribuye automáticamente. No es necesario modificar CSS.

---

## Accesibilidad

- Todas las tarjetas son focleables con `tabindex="0"` y responden a Enter/Espacio.
- `aria-expanded` indica si los datos están visibles.
- `aria-hidden` marca el contenido profundo como oculto para lectores de pantalla hasta que se revela.
- `prefers-reduced-motion` desactiva todas las animaciones y transiciones.
- Contraste de texto verificado sobre fondos blancos y de color.

---

## Créditos

**Contenido e investigación:**
- Stanford University Open Virtual Assistant Lab. (2024). *Analysis of trout farming in ponds using vermiculture as sustainable feed, focusing on growth, efficiency, and environmental impact.* Recuperado de https://storm.genie.stanford.edu/article/1570905
- Landa Quispe, A. F., Oyola Zavaleta, M. S., Avila Palomino, R. R., & Regalado Salas, J. D. M. (2026). *Brief profesional para infografía: Uso de vermicultura en la crianza de truchas: crecimiento, eficiencia y sostenibilidad* [Tarea Académica 1]. Universidad Tecnológica del Perú.

**Diseño y desarrollo:**
- Ruben Rodrigo Avila Palomino

**Iconografía SVG:**
- Proporcionada por el equipo de diseño del proyecto (vectores originales creados en Adobe Illustrator 29.3.1).
```

---

El README cubre los seis puntos clave que un desarrollador o evaluador necesitaría: qué es el proyecto, cómo está organizado físicamente, qué tecnologías usa (y cuáles NO), cómo correrlo en tres niveles de complejidad, cómo funciona la interacción a nivel técnico, y cómo extenderlo sin romper nada. Los bloques de código con `bash` están listos para copiar y pegar en terminal.