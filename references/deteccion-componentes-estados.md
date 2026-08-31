# Detección, specs y DS/UI Kit atomizado

Obligatorio cuando el alcance incluye DS/UI Kit. La meta es cubrir las rutas, viewports y estados verificables aprobados, con trazabilidad hasta componentes editables y sus tokens. Una web pública expone DOM/CSS y recursos publicados, no necesariamente los componentes fuente, props o lógica del repositorio. Nombra las familias inferidas como propuestas de diseño; no atribuyas clases a componentes React/Vue sin evidencia.

## 1. Registro de trabajo y cobertura

Tras el Markdown de arquitectura, crea o actualiza en la carpeta del proyecto:

- `inventario-componentes.md`: familias, clasificación, dependencias, rutas, decisiones y enlaces Figma.
- `evidencia-componentes.json`: registros por URL, viewport, componente y estado, con specs medidos; permite reanudar sin volver a rastrear todo.
- `mapa-tokens.md`: CSS observado → variable/estilo Figma, modos, IDs/keys, valores, decisión y conflictos.

Reutiliza archivos equivalentes existentes y sus convenciones. No dupliques documentos ni sobrescribas evidencia de una captura buena con un fallo posterior. Guarda HTML/CSS/snapshots/capturas como archivos y devuelve resúmenes, no todo el DOM al contexto. No almacenes secretos, valores personales de formularios o cabeceras autenticadas.

Cada registro de evidencia conserva:

| Campo | Contenido |
|---|---|
| Fuente | URL solicitada/final, fecha, idioma, contexto y estado de carga |
| Entorno | Navegador, viewport CSS width × height, DPR, orientación, touch/pointer/hover y preferencias emuladas relevantes |
| Elemento | ID estable de familia, selector reproducible, tag/role, clases, contexto y fragmento DOM pertinente |
| Estado | Nombre, precondición, acción o modificación temporal, comprobación de activación y restauración |
| CSS y specs | Recurso/selector/media o container query de origen, valores calculados, unidades, pseudo-elementos y geometría |
| Evidencia | Rutas a captura de contexto/detalle, snapshot y resultado; diferencia respecto a default |
| Cobertura | `observado`, `forzado-local-con-respaldo`, `solo-regla`, `no-aplicable` o `bloqueado`; motivo si no se verifica |
| Destino | Component set/variant/node URL, propiedades y token/estilo aplicado; decisión `cubierto`, `ampliado`, `nuevo`, `no componente` o `pendiente` |

Toda URL aprobada debe tener inspección DOM y visual desktop/mobile si ambos están en alcance. Deduplicar familias no autoriza saltarse páginas. Reutiliza pruebas profundas solo cuando se compruebe que comparten estructura, CSS, contexto y comportamiento; inspecciona las diferencias y registra esa equivalencia.

## 2. Descubrimiento más allá de lo visible

1. Valida carga real y aplica limpieza de capturas. Espera hidratación, fuentes e imágenes pertinentes; recorre el scroll para cargar contenido diferido. Limita listas infinitas al alcance aprobado y registra el límite. Un HTTP 200 no descarta una pantalla de error.
2. Recorre DOM, árbol accesible, CSS público y recursos; no uses solo un snapshot accesible, porque omite elementos cerrados/decorativos. Inspecciona Shadow DOM abierto e iframes accesibles cuando sean pertinentes. Si un frame cross-origin, shadow root cerrado o control nativo no puede inspeccionarse con las herramientas permitidas, declara el hueco.
3. Busca familias por estructura de hijos, semántica, clases, atributos `data-*`/ARIA, estilos y comportamiento. Agrupa entre páginas ignorando copy/URLs/IDs volátiles, pero conserva diferencias de variante. Las utilidades Tailwind comunes no demuestran por sí solas el mismo componente. Un elemento único o pequeño también puede ser un átomo válido.
4. Revisa explícitamente: enlaces/skip links, botones y botones de icono, badges/store badges, headings y texto resaltado, divisores, campos y grupos, labels/ayudas/errores, upload, checkbox/radio/switch, select/combobox, header/footer, breadcrumbs, tabs, menús, búsqueda, acordeones, paginación, carruseles completos (flechas, stepper, progreso, contador, dots), cards clicables/no clicables, banners, tablas/listas, imágenes, vídeo/documentos, consentimiento y overlays intencionales.
5. Localiza contenido latente: `hidden`, `display:none`, `visibility`, `inert`, templates, `dialog`, `details`, `aria-controls`, `aria-expanded`, `data-state`, clases de apertura y selectores de estado. Busca handlers/configuración publicados solo cuando ayuden a reproducirlo. No declares funcionalidad por un nombre de clase suelto.
6. Separa componentes propios, componentes de terceros embebidos y UI del navegador/sistema. Documenta el contenedor/launcher propio; no inventes controles internos de terceros ni conviertas el diálogo nativo de archivos en un componente web.

## 3. Desktop, mobile y puntos de transición

- Extrae `@media`, `@container`, tamaños fluidos (`clamp`, `%`, `vw`, min/max), cambios de grid/flex, tipografía, visibilidad y orden. Conserva condiciones completas, incluidas `hover`, `pointer`, orientación y preferencias; no reduzcas todo a anchura.
- Como arranque, si no hay medidas acordadas, usa 1440 × 900 y 390 × 844 CSS px, más comprobación estrecha a 320 px. Son viewports de prueba, no tokens ni tamaños de componentes inferidos. Ajusta la muestra a la web y registra los valores.
- Para cada breakpoint que cambie un componente, prueba justo antes, en el umbral y justo después, además de un ancho intermedio en cada intervalo. En container queries cambia y registra el ancho del contenedor relevante, no solo el viewport. Mantén las unidades originales y su resolución efectiva.
- En mobile comprueba condiciones touch/coarse/no-hover con emulación permitida; redimensionar desktop no prueba touch. Si la herramienta solo permite resize, declara la limitación. Separa emulación de validación en dispositivo físico.
- Comprueba menú móvil/desktop, footer colapsable, cards en grid/stack, tablas con scroll, carruseles, modales/drawers, orden visual/DOM, wrapping y CTA. No crees un componente duplicado por un cambio de ancho; usa layout fluido o `Viewport` solo si cambia estructura/comportamiento.
- Si existen reglas de esquema de color, contraste forzado o movimiento reducido, inspecciona su efecto sobre las familias afectadas y registra lo no verificable. No inventes modos de Figma por simetría.

## 4. Estados: activar, medir, restaurar

Para cada familia y breakpoint relevante: capturar default → activar un estado → comprobar DOM/ARIA/pseudoestado → esperar que el render se estabilice → medir CSS y geometría → capturar contexto y detalle → restaurar. Aísla estados para evitar confundir hover+focus con focus solo. Registra también las combinaciones que cambian realmente el resultado, por ejemplo selected+hover, expanded+focus o error+focus.

| Patrón | Estados a buscar, solo si aplican |
|---|---|
| Botón/enlace/control de icono | default, hover, focus-visible, active/pressed, disabled, loading/toggled si existen |
| Campo/select/combobox/upload | vacío, con valor, placeholder, hover/focus, readonly/disabled, requerido, error/valid, open/closed, opción activa/seleccionada y archivo adjunto cuando se pueda probar sin upload |
| Checkbox/radio/switch | checked/unchecked, indeterminate cuando exista, foco, hover, disabled y error de grupo |
| Tabs/menú/accordion | selected/current, open/closed, expanded/collapsed, foco de teclado, item activo y disabled |
| Carrusel/paginación | inicial/intermedio/final, anterior/siguiente habilitados o deshabilitados, indicador/stepper/progreso/contador, pausa si existe y touch si está disponible |
| Overlay/consentimiento/feedback | cerrado/abierto, tipos realmente presentes, configuración del consentimiento, scroll largo, cierre, foco inicial y retorno |

- Prueba hover con puntero y focus-visible con teclado real (Tab/Shift+Tab y flechas según patrón). `focus()` por sí solo no prueba `:focus-visible`. Comprueba `document.activeElement`, `matches(':focus-visible')` u observación equivalente permitida.
- Para active, captura mientras se mantiene presionado el puntero/tecla solo si no ejecuta una acción peligrosa; si no, usa pseudoestado forzado permitido. No confundas `:active`, `aria-pressed`, `selected` y `current`.
- Primero usa interacción real. Si un estado no es alcanzable sin enviar datos, permite cambios locales reversibles respaldados por DOM/CSS real: atributos/clases existentes, `open` de un `details`/`dialog`, pseudoestados de DevTools o contenido fixture local. Guarda original, modifica solo lo necesario y restaura al terminar o recarga la pestaña de prueba.
- Forzar HTML/CSS sirve para mostrar estados existentes, no para inventar diseño: no pintes un halo, mensaje o color inexistente. Si abres un modal cambiando clases, ajusta solo las precondiciones que el código real requiere. Etiqueta `forzado-local-con-respaldo` y no afirmes que has probado el flujo, la gestión de foco o una respuesta backend real.
- No envíes formularios, no provoques operaciones financieras, no inicies sesión ni fuerces un error de servidor para obtener success/error/loading. Para uploads, usa únicamente un fixture inocuo en un entorno sin subida automática comprobada; en caso contrario inspecciona el markup/estilos y marca la prueba pendiente.
- Si solo existe una regla sin elemento/estado reproducible, registra `solo-regla`, no la presentes como variante validada. No cambies código del proyecto o producción para esta inspección. No evadas CAPTCHA, rate limits ni controles de acceso.

## 5. CSS efectivo y especificación por familia

- Identifica reglas que realmente afectan al elemento y descendientes, incluyendo cascada, herencia, specificity, `!important`, capas, imports, variables, media/container queries, estilos inline y defaults del navegador. No atribuyas todos los estilos a la primera clase encontrada.
- Extrae variables de `:root` y de los scopes del componente/tema; sigue alias hasta su valor resuelto. Si CSSOM impide leer una hoja cross-origin, usa recursos públicos/DevTools solo cuando esté permitido; declara lo que no se pudo resolver.
- Mide `getComputedStyle` o equivalente para raíz, elementos internos y `::before`/`::after` pertinentes. Conserva tanto la regla/unidad/token de origen como el resultado renderizado. Registra también valores eliminados (`none`, sin sombra/outline), no solo valores nuevos.
- La spec incluye anatomía/dependencias, semántica y nombre accesible observado, props posibles, estados y combinaciones, tamaños y comportamiento responsive, content slots y límites de contenido. La accesibilidad propuesta se distingue de la implementada; Figma no demuestra cumplimiento WCAG de la web.
- Propiedades visuales a medir: color/fill/opacidad/gradiente; stroke/outline y offset/radius/shadow; font family y fuente cargada, size/weight/line-height/letter-spacing/decoration; padding/gap/margin/alineación/grid/flex; width/height/min/max y sizing; icono e imagen (FIT/COVER, ratio y crop); transform/transition/duración y movimiento reducido cuando aplique. Evita confundir píxeles de screenshot con CSS px.
- Captura outlines y sombras con espacio alrededor: un recorte al bounding box del elemento puede ocultar el foco. Preserva specs divergentes desktop/mobile y lo que no puede representarse directamente en Figma como nota de implementación.

## 6. Conciliación de tokens Figma antes de construir

1. Lee colecciones/variables accesibles, modos, alias, scopes, estilos de texto/efecto y librerías/componentes existentes. Incluye ZIP/tokens del usuario cuando se hayan facilitado; no inventes acceso a una librería privada.
2. Crea el mapa CSS → Figma: nombre, ID/key, colección, tipo, modo, valor/alias, uso semántico y consumidores. Reutiliza cuando coincidan significado y valores/modos. Igual hex no obliga a fusionar tokens semánticamente distintos.
3. Ante un conflicto entre web y tokens del usuario, conserva ambos en el registro y no sobrescribas la librería. Si cabe una ampliación local no destructiva, créala y documéntala; si requiere redefinir un token compartido, pide la decisión concreta.
4. Crea solo tokens necesarios: primitivos donde faltan valores base y alias semánticos para superficie, texto, borde, acción y estados; usa la nomenclatura existente. Añade color, tamaño/espaciado/radio o tipografía solo con soporte real de la API. Sombras compuestas y tipografía pueden requerir estilos, no una variable única; documenta los bindings que la API no soporte.
5. Vincula fills, strokes, texto y propiedades numéricas compatibles, y aplica estilos de texto/efecto. Audita por nodo/propiedad, no por número de variables creadas. Declara tokens nuevos con nombre, valor, modo, procedencia y consumidores, más excepciones justificadas para assets.

## 7. Atomización y propiedades que funcionan

- Construye por dependencias: foundations/tokens → átomos → componentes compuestos → secciones → plantillas. Un átomo tiene identidad reutilizable (icono, control, badge, label/ayuda cuando proceda); no conviertas cada wrapper o texto en componente sin utilidad.
- Reutiliza fuentes existentes. Los compuestos deben contener instancias de los átomos, no copias de vectores/textos que se desincronicen. Los componentes independientes referenciados mantienen su propia API; el padre expone solo las propiedades necesarias.
- Usa variantes para diferencias estructurales/visuales reales (`Type`, `Size`, `State`, `Viewport`), texto para copy, booleanos para elementos opcionales e instance swap para iconos/slots. Separa selected/expanded de estado interactivo si son independientes. No generes el producto cartesiano de todas las propiedades si incluye combinaciones imposibles.
- Si se separan tamaños y tipos de icono/control en fuentes distintas, expón la propiedad de la instancia anidada y configura el wrapper para adaptarse al tamaño. Verifica que cambiar Size modifica icono y consumidor realmente; no basta con crear dos propiedades homónimas ni una propiedad que no esté vinculada.
- Usa la biblioteca de iconos indicada por el usuario; en su ausencia importa los assets originales. Mantén proporción, padding interno y tamaños consistentes; no uses texto/emoji como icono ni reconstruyas activos ajenos.
- Crea matrices con las variantes fuente reales visibles, estados en columnas y tipos/tamaños en filas. Cuando la API de Figma no permita wrappers entre un component set y sus variantes, conserva sus hijos COMPONENT directos y usa las opciones de layout soportadas; no rompas la relación de variantes para dibujar una tabla.
- El grupo de componentes conserva stroke dashed `#8A38F5`, leyendas de 24 px y padding mínimo 32 px por lado. Las leyendas se sitúan fuera del auto-layout que distribuye los componentes y fuera de los límites del component set, sin desplazar sus celdas. Los componentes sí participan en el layout; no los reveles colocándolos en posición absoluta fuera de su celda.
- Overview, Specimen y wrappers de contenido usan auto-layout y HUG vertical, con ancho Fill/Hug según contrato. Tamaños intrínsecos de iconos, ratios de imágenes o viewports de demo pueden ser fijos con justificación; un contenedor de documentación no fija altura para recortar contenido. Reserva espacio para foco/sombras. No fuerces HUG en propiedades no soportadas por el tipo de nodo.

## 8. Cierre verificable

Comprueba por familia creada o modificada, usando metadatos y captura de Figma:

- fuentes visibles y anidadas en su apartado, matrices completas y rótulos correctos; sin duplicados ocultos, variantes huérfanas, solapes o clips;
- bindings por propiedad y modo; tokens nuevos/conflictos declarados;
- instancias de prueba: cambiar tamaño, tipo, estado, icono y booleanos; probar copy corto/largo y campos opcionales sin romper HUG, wrapping o espaciado;
- diferencias reales entre estados y viewports coincidentes con la evidencia; variantes locales forzadas diferenciadas de flujos probados;
- enlaces a fuente Figma y evidencia pública/spec por familia; retirar solo instancias temporales propias identificadas al finalizar la comprobación.

Cruza URL × viewport y familia × estado/breakpoint: todo ítem debe estar verificado, no aplicable con motivo o pendiente con causa. Informa de cantidades y de las ausencias conocidas. Si quedan rutas bloqueadas o estados pendientes, entrega cobertura parcial; no digas «todos los componentes/todos los estados de la web» sin delimitar lo comprobado. uSpec es una fase posterior y opcional, sobre la fuente Figma ya validada.
