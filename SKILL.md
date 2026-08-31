---
name: web-ui-kit-audit
description: "Audit a public website from its URLs and generate verified captures and, when requested, an atomic Figma UI kit with states, breakpoints, tokens and optional uSpec documentation."
---

# Web UI Kit Audit

Genera un benchmark visual verificable: cada URL solicitada se captura a página completa y se entrega en el destino elegido, normalmente Figma, con su etiqueta y su enlace real. También puede generar un UI Kit y documentación técnica de sus componentes con uSpec, pero solo tras una petición y confirmación explícitas del usuario.

## Selección inicial obligatoria

No inicies el rastreo ni escribas en Figma hasta acordar el alcance. Usa el formulario/selector nativo cuando esté disponible y permitido para preguntas de alcance; para permisos o conexiones, pregunta directamente. No repitas preguntas ni aprobaciones resueltas en la conversación. Si solo se está editando esta skill, no ejecutes su flujo sobre ninguna web o Figma.

Explica antes de preguntar: **capturas + UI Kit**, **UI Kit** y la documentación uSpec requieren más navegación, análisis de HTML/CSS, validación de estados y operaciones en Figma; por tanto, consumen más tiempo y uso de ChatGPT que capturas solas.

Recoge, sin volver a preguntar lo ya resuelto:

1. **Entregable.** `Solo capturas`, `Solo UI Kit` o `Capturas + UI Kit`. Nunca generes el UI Kit como añadido implícito de un benchmark.
2. **Destino.** Un archivo Figma concreto (pide URL) o un Draft nuevo. Si se elige Draft, consulta la cuenta conectada mediante el MCP de Figma. Si no hay cuenta, acceso o plan inequívoco, detente y pide conectar/elegirlo.
3. **Alcance de URLs.** URLs concretas o todas las rutas del sitemap. Si hay capturas, pregunta después si necesita `solo desktop` o `desktop y mobile`.

Para DS/UI Kit, analiza desktop y mobile por defecto, además de los breakpoints de transición que afecten a sus componentes; respeta una restricción explícita del usuario. Pedir capturas finales solo desktop no elimina por sí solo la inspección responsive del UI Kit. Aclara idioma, dominios y exclusiones relevantes, sin inferir acceso a áreas privadas.

Si el usuario elige UI Kit, pregunta además antes de escribir en Figma si hay estilos/tokens o una librería existente que deba reutilizar (URL de Figma, variables, estilos o ZIP). Si no los proporciona, usa únicamente los estilos/tokens detectables en el destino elegido y declara cualquier token nuevo que sea imprescindible.

Si el usuario elige UI Kit, pregunta también si quiere **documentación Markdown de componentes con uSpec, en el formato de especificación solicitado**. Ofrece `No`, `Solo componentes nuevos o ampliados` o `Componentes concretos / todos los aprobados`. No generes documentación por defecto ni la confundas con los Specimen visibles de Figma: es un entregable adicional y requiere extraer cada fuente de componente con el plugin uSpec Extract.

Si aporta cobertura adicional, ofrece el análisis auxiliar con SkillUI y explica sus dependencias y limitaciones. No vuelvas a pedir autorización si ya se aprobó. Usar herramientas conectadas dentro del alcance es parte del trabajo; nuevas conexiones, servicios de pago o transferencias de contenido privado requieren resolver su autorización antes de ejecutarse.

## Herramientas y orden de trabajo

Lee [references/herramientas-y-extractores.md](references/herramientas-y-extractores.md) antes de elegir herramientas. Descubre las herramientas realmente disponibles; no presupongas que un MCP está conectado porque se mencione aquí. Prioriza la sesión de navegador pertinente, Playwright/DOM para medir y Computer Use para interacciones visuales, DevTools o plugins cuando proceda, leyendo antes la skill del entorno elegido. Para trabajo de Figma, lee primero [skills/figma-ui-kit/SKILL.md](skills/figma-ui-kit/SKILL.md). No saltes las restricciones de un entorno cambiando de herramienta.

Orden: alcance → arquitectura de URLs → inventario DOM/CSS responsive → estados y specs → mapa de tokens/dependencias → componentes atomizados → QA visual y estructural → uSpec opcional. Las capturas completas limpias se obtienen cuando corresponda; las capturas técnicas de estados van separadas. Una importación editable sirve de referencia, no acredita que exista un DS reutilizable.

## Arquitectura previa obligatoria

Una vez confirmada la selección inicial, y antes de iniciar capturas o escribir en Figma, genera un Markdown de arquitectura que será la fuente de verdad de URLs para el resto del proceso. También es obligatorio para un UI Kit basado en una web: permite que el agente recorra exactamente las rutas aprobadas y no invente pantallas o componentes.

- Guarda el artefacto en `docs/arquitectura-web-<dominio>-<YYYY-MM-DD>.md` y comunica su ruta al usuario y a los agentes que continúen el trabajo.
- Obtén las rutas desde fuentes públicas disponibles (sitemap, enlaces internos y rutas publicadas), sin inventarlas. Conserva URL solicitada, URL final si redirige, etiqueta/título, idioma y estado de validación.
- Si está disponible, usa Firecrawl `map` como descubrimiento inicial y `crawl` acotado como complemento. Contrasta con sitemap/robots y enlaces renderizados: un mapa rápido no demuestra exhaustividad. Guarda fuente de descubrimiento, límites y páginas pendientes; respeta la lista de dominios, idiomas y rutas aprobados.
- Incluye un árbol de contenido navegable con cada elemento como `Nombre — [URL](URL)`, más un índice plano de URLs. No sustituyas una URL original por su canónica sin conservar ambas; elimina únicamente duplicados idénticos.
- Separa las rutas no válidas, redirigidas o pendientes de validación de las rutas capturables e indica el motivo. No las pases a Figma como benchmark válido.
- El bloque `## URLs capturables` del Markdown debe ser una lista o tabla inequívoca y ordenada. La fase de captura debe iterar exclusivamente ese bloque, no reconstruir ni adivinar la lista desde memoria.

## UI Kit opcional

Ejecuta esta sección únicamente si el usuario eligió `Solo UI Kit` o `Capturas + UI Kit`. Las capturas son evidencia para el UI Kit, no autorización para crear componentes no solicitados.

Lee y aplica íntegramente [references/deteccion-componentes-estados.md](references/deteccion-componentes-estados.md) antes de inspeccionar o construir el DS/UI Kit. Define el inventario por URL/viewport, las pruebas de estados, las specs, los bindings y la atomización. Cumplir solo una inspección visual o una importación no completa esta fase.

- Recorre exclusivamente las `## URLs capturables` del Markdown de arquitectura. Contrasta capturas completas, HTML/CSS y estados interactivos reales: hover, focus, active, disabled, selected, expanded, errores de validación, menús, tabs, carruseles, acordeones, carga de archivos y overlays que formen parte intencional de la experiencia.
- Distingue fallos de infraestructura/publicidad de patrones intencionales del producto. Un banner de consentimiento o modal de validación/success/error propio puede formar parte del UI Kit si se acredita en DOM/CSS; se documenta aparte de la captura limpia. Un rate limit, error de navegador o bloqueo no se convierte en componente.
- Usa y respeta los tokens existentes del destino. Vincula fills, strokes, tipografía, espaciado y radios a variables/estilos. Si debes crear un token, que sea necesario, con nombre consistente y decláralo al final.
- Organiza el resultado con una página índice `COMPONENTES` y páginas por familia. Como estructura por defecto: `Actions`, `Inputs`, `Navigation`, `Feedback`, `Data display`, `Overlays`, `Icons`, `Navigation sections`, `Banners & hero`, `Content sections`, `Card layouts`, `Forms` y `Templates`. Adapta o reutiliza la estructura existente si el archivo ya define una convención.
- Crea componentes locales y component sets con propiedades útiles (por ejemplo Type, Size, State, Selected, Expanded, Icon y texto) solo cuando estén respaldadas por la evidencia. No multipliques variantes por contenido o iconos que deban ser propiedades.
- Para componentes con estados, crea un `Specimen / <nombre>` que muestre columnas de estado y filas de configuración. El frame contenedor y la matriz deben usar auto-layout HUG; ninguna celda puede recortar texto o contenido.
- Mantén una jerarquía limpia: cada familia tiene un `Specimen` titulado dentro de su `… / Overview` o la sección equivalente existente. Las fuentes reales y sus variantes deben estar visibles en su matriz, nunca en una capa oculta detrás de previews ni sueltas a nivel de página.
- Verifica visualmente cada familia creada y comprueba en Figma que no haya fills/strokes sólidos sin token, textos sin estilo tipográfico o Specimen con ancho/alto fijo que pueda cortar contenido.

## Documentación de componentes con uSpec (opcional)

Ejecuta esta fase solo si el usuario eligió explícitamente documentación uSpec junto al UI Kit. Su finalidad es crear un Markdown autocontenido por componente con API, estructura, color y comportamiento de lector de pantalla, usando el formato de `create-component-md`; no sustituye el UI Kit ni crea o modifica componentes en Figma.

1. **Delimita el conjunto.** Documenta únicamente los componentes que el usuario haya aprobado (`nuevos o ampliados`, una lista concreta o todos los aprobados). Parte del ledger de cobertura: cada componente debe contar con evidencia pública, estados validados y una fuente de componente estable en Figma. No documentes una composición, captura o sección que todavía no sea un componente fuente.
2. **Comprueba los prerrequisitos antes de generar.** Para cada fuente de componente, busca un `_base.json` vigente exportado por el plugin **uSpec Extract** y comprueba que el proyecto tenga `uspecs.config.json`. Si ambos existen, conserva para cada uno: nombre del componente, enlace Figma, ruta absoluta del `_base.json`, URL(s) públicas que lo evidencian y contexto opcional relevante.
3. **Pide la extracción cuando falte.** Si no hay `_base.json`, está desactualizado respecto al componente o falta la configuración uSpec, pausa únicamente la documentación de ese componente y pide al usuario esta acción concreta: abrir la fuente o component set en Figma, ejecutar **uSpec Extract**, completar la clasificación de instancias si el plugin la pide y facilitar la ruta del `_base.json` generado. No intentes reconstruir ese JSON desde capturas, HTML, Figma MCP ni una especificación manual. Si no existe `uspecs.config.json`, pide además que se inicialice/configure uSpec antes de continuar.
4. **Genera el Markdown con el orquestador correcto.** Cuando el `_base.json` y la configuración estén disponibles, lee y aplica [skills/uspec-component-docs/SKILL.md](skills/uspec-component-docs/SKILL.md) con `baseJsonPath`, `figmaLink` y el contexto recopilado. Respeta su preflight, plantillas, validación de integridad y sus interpretaciones de API, estructura, color y voz. No llames a otros skills `create-*` que renderizan paneles en Figma desde esta fase. La documentación lee la extracción; no modifica las fuentes del DS. Si el DS cambió después del JSON, solicita una extracción actualizada antes de documentarlo.
5. **No fuerces resultados.** Si uSpec Extract, `component-md prepare` o cualquiera de las fases de extracción falla, registra el componente como `pendiente de documentación` con el motivo y no entregues un Markdown parcial como fuente de verdad. Sigue con los demás componentes independientes cuando sea seguro.
6. **Conecta la evidencia.** Añade al ledger de cobertura la ruta del Markdown generado, su enlace Figma, las URL(s) públicas y el estado. Incluye la documentación producida, pendiente o fallida en el cierre, separada de la cobertura del UI Kit.

## Auditoría de patrones y cobertura

Antes de crear o ampliar componentes, realiza una pasada de inventario. No te limites a los bloques más visibles de las capturas: busca también átomos, elementos repetitivos y patrones de interacción que se repitan entre rutas.

1. **Contrasta tres fuentes de evidencia.** Revisa las capturas completas aprobadas, el DOM/snapshot accesible y, cuando aplique, las interacciones reales. Usa al menos una ruta representativa por familia de contenido y comprueba los elementos globales en la navegación y el footer. Si el alcance es todo el sitemap, las capturas aprobadas de todas las URLs son el inventario visual; no fuerces peticiones simultáneas ni inventes cobertura tras un timeout.
2. **Separa la cromática global del contenido.** Inspecciona explícitamente skip link, enlaces de utilidad, selector de idioma, enlaces sociales, header desktop/mobile, búsqueda, menú o dropdown de área privada, footer, grupos de enlaces colapsables, tarjeta de soporte y retorno a inicio. No presupongas que un `Header` textual cubre una cabecera de navegación completa ni que un footer de una línea cubre sus grupos y estados mobile.
3. **Busca patrones dentro de las páginas.** Revisa hero de vídeo, banners promocionales o informativos, texto+media, CTA de contacto/acceso, tarjetas editoriales/de producto/de valor, paneles CTA enlazables, carruseles, controles prev/next, indicadores y contador de diapositivas, cintas o tickers de temas, breadcrumbs, listas, enlaces de documento/PDF/externos, contenido legal enriquecido, tablas, divisores, descargas, estados vacíos y de ayuda.
4. **Fuerza los estados que sean seguros.** Abre/cierra acordeones, menús, búsqueda, selectores, tabs y carruseles; valida focus visible en controles relevantes; comprueba validación y estados de formularios sin enviar datos reales. Registra únicamente estados observables. No intentes iniciar sesión, completar procesos financieros ni enviar formularios para descubrir una variante.
5. **Trata cookies y feedback con dos finalidades distintas.** Para una captura benchmark, rechaza/cierra el banner antes de capturar. Para un UI Kit, inspecciona el consentimiento y los estados de feedback propios antes de descartarlos y documenta su evidencia por separado. No modeles publicidad ajena, fallos de infraestructura ni rate limits como componentes.

Clasifica cada hallazgo antes de escribir en Figma:

| Clasificación | Cuándo usarla | Ejemplos orientativos |
|---|---|---|
| Átomo | Unidad pequeña con semántica o estado propio | skip link, enlace documental, icono funcional, divisor, badge |
| Componente | Unidad reutilizable con API o estados | grupo de footer, card de valor, selector, upload, disclosure |
| Sección | Composición de componentes que se repite entre páginas | header global, footer, hero, banner, CTA, bloque texto+media |
| Plantilla | Estructura de página, no un componente reutilizable | landing, listado, artículo, legal, formulario |

- Crea una familia nueva solo si el patrón tiene comportamiento, estructura o estados propios y está respaldado por la evidencia. Un patrón único también puede ser válido si es transversal, crítico para la experiencia o tiene interacciones propias.
- Antes de crearla, inspecciona el UI Kit existente. Amplía el component set actual cuando la diferencia sea una propiedad razonable (`Type`, `State`, `Expanded`, `Viewport`, `Icon`); crea otra familia solo si cambia la semántica o la estructura. No dupliques un `Card`, `Disclosure`, `Field` o `Link` existente por cambiar únicamente el contenido.
- Para cada decisión, conserva un ledger breve: nombre propuesto, clasificación, URLs o capturas que lo evidencian, estados encontrados y decisión (`creado`, `ampliado`, `cubierto por …` o `no componente`). Inclúyelo en el cierre para que el usuario pueda revisar las ausencias deliberadas.
- Da prioridad a los patrones repetidos o transversales antes que a variantes decorativas. El copy, las imágenes y los iconos concretos deben ser propiedades o contenido de ejemplo; no variantes separadas salvo que cambien la estructura o el comportamiento.

### Inventario auxiliar desde URL con SkillUI

Aplica las condiciones y límites de SkillUI en [references/herramientas-y-extractores.md](references/herramientas-y-extractores.md). Es opcional y no bloquea la inspección directa. Registra `candidato de SkillUI → decisión final`, con evidencia independiente, sin aceptar sus muestras como cobertura de todo el sitemap.

### Estados, CSS efectivo y tokens

Cuando el UI Kit documente estados visuales, el HTML y el CSS de producción son la fuente de verdad; una captura sirve para localizar el patrón, no para deducir sus pseudoestados.

1. **Relaciona componente y selector.** Para cada botón, enlace, input, control de navegación o elemento interactivo que vaya a tener variantes, identifica la clase o combinación de selectores que lo estiliza. Si varios contextos aplican al mismo elemento, conserva la relación contexto-selector en el ledger.
2. **Comprueba el estilo calculado final.** Inspecciona el resultado de `:hover`, `:focus`/`:focus-visible`, `:active`, `:disabled`, `aria-disabled`, `selected`, `expanded` u otros estados relevantes en un navegador real cuando sea seguro. Ten en cuenta la cascada, media queries, reglas posteriores, `!important` y estilos del navegador: no copies una regla intermedia si otra la sobrescribe.
3. **Transcribe el resultado, no una aproximación.** Documenta fills, bordes, outline, outline-offset, box-shadow, color, peso tipográfico, subrayado, opacidad, icono y transformaciones que cambien. En Figma representa el resultado con la construcción más fiel posible; si una propiedad CSS no existe de forma nativa (por ejemplo, un outline separado), conserva la geometría y el contraste perceptible y deja constancia de esa equivalencia.
4. **No inventes estados.** Crea solo los estados que existan en código o que se hayan observado en interacción. Si un componente tiene una regla `:disabled`, inclúyela aunque no aparezca en la captura; si no hay evidencia de hover o disabled, no lo añadas por simetría.
5. **Revisa estados compuestos.** No reduzcas un patrón compuesto a uno de sus átomos. Un carrusel puede requerir controles anterior/siguiente, indicadores, progreso, contador o stepper; un selector puede combinar estado de apertura, foco y opción activa. Modela el patrón compuesto cuando la estructura se repita y su API sea propia.

Audita los colores antes de crear variables:

- Extrae la paleta usada por los selectores de componentes y por sus estados; no conviertas en tokens todos los colores de dependencias, campañas o contenido editorial que no formen parte del sistema reutilizable.
- Reutiliza variables y estilos existentes cuando coincidan función, valor y modo. Si difieren del CSS, registra el conflicto; no sobrescribas un token compartido o de librería para ajustar una web. Usa una alternativa local justificada o pide la decisión de fuente de verdad cuando afecte al sistema existente.
- Crea un token nuevo solo cuando un valor se repite o representa una función de UI reutilizable. Nómbralo por función, aplica los scopes adecuados y enlázalo a fills, strokes y texto. Declara el nombre, valor y motivo al cerrar.
- Verifica que no queden fills, strokes o textos sólidos sin binding cuando exista un token aplicable. Los activos oficiales importados, imágenes y efectos que el API de Figma no permita vincular deben anotarse como excepciones justificadas.

### Reglas adicionales de composición en Figma

- Todas las páginas deben mostrar las fuentes de componentes dentro de su familia y matriz. Las composiciones usan instancias anidadas de átomos reales, con propiedades expuestas y vinculadas. No crees una biblioteca oculta y una segunda copia visual desvinculada.
- Conserva columnas de estado y filas de tipo/tamaño, con leyendas de 24 px fuera del auto-layout que distribuye variantes; el wrapper global puede usar auto-layout. Mantén un borde discontinuo `#8A38F5` para el grupo de componentes y un mínimo de 32 px de padding superior, inferior y lateral. Es cromática de documentación, no un token del producto por defecto.
- El `Overview`, el `Specimen`, la matriz, filas y wrappers verticales deben usar auto-layout y altura HUG. Puede fijarse el ancho de una composición o el tamaño intrínseco de un medio/activo, pero no una altura de contenedor que pueda cortar texto, estados o variantes.
- Valida tras crear o ampliar una familia: jerarquía, fuente anidada, HUG vertical, bindings de tokens/estilos y captura visual sin solapes, recortes ni variantes fuera del bloque correspondiente.
- Para estados interactivos, valida además una matriz visible de configuración × estado, la correspondencia con el CSS calculado y que outlines, halos, subrayados o cambios de peso no queden cortados por el contenedor.

### Iconos y activos originales

Aplica estas reglas solo cuando el alcance aprobado incluya UI Kit o componentes que contengan iconos.

1. **Inventario desde la web real.** Recorre las rutas y estados aprobados para identificar iconos funcionales, logotipos de plataforma, badges y otros activos repetibles. Usa Browser Use para inspeccionar los recursos que renderiza la web y descargar los assets originales disponibles. Registra para cada activo el nombre, la URL/recurso de origen, el contexto donde aparece y los componentes que lo reutilizan.
2. **No los reconstruyas ni los sustituyas.** Un icono funcional no puede ser un carácter de texto, emoji, glifo de fuente, SVG/vector redibujado ni una aproximación creada por el agente. Usa exclusivamente el recurso original de la web. Solo convierte formato cuando no altere el contenido visual del activo y conserve su procedencia; no traces ni generes nuevos paths.
3. **Biblioteca local reutilizable.** Si el usuario facilita una biblioteca o componente base de iconos, úsalo como fuente prioritaria y respeta sus tamaños y propiedades. En otro caso, crea o amplía `Icon / Asset / <nombre>` con el recurso original importado en su formato compatible, visible, proporcionado y sin recortes. Usa instancias en los consumidores, `INSTANCE_SWAP` para intercambiarlos y booleanos para su presencia. No crees dos bibliotecas ni variantes duplicadas solo por contenido; no reconstruyas SVG paths de recursos no obtenidos.
4. **Errores de descarga y procedencia.** Si Browser Use devuelve `403`, bloqueo, timeout u otro fallo al recuperar un asset, no lo sustituyas por un icono externo ni lo redibujes. Conserva la URL y el error en el registro. Como alternativa, puedes usar una captura raster del asset **realmente renderizado por la web** si permite preservar fielmente el original y dejar su procedencia documentada. Si tampoco puede obtenerse así, deja el icono pendiente y repórtalo como excepción; no simules su presencia.
5. **Composición y bindings.** El tamaño intrínseco del activo puede ser fijo, pero sus wrappers y Specimen siguen las reglas de auto-layout y HUG. Mantén el ajuste `FIT` y deja márgenes suficientes para outlines de foco. Los assets importados que Figma no permita vincular a una variable se documentan como excepción, no como motivo para crear una versión vectorial alternativa.
6. **Validación específica.** Antes de cerrar, cuenta los contenedores de icono del alcance, las instancias vinculadas a componentes `Icon / Asset`, los vectores locales y los nodos de texto usados como iconos. Cada contenedor funcional elegible debe contener una instancia del asset compartido; cualquier excepción debe figurar con motivo y procedencia. Confirma visualmente que los iconos no se deforman, cortan ni quedan fuera de su componente.

## Captura

- Usa el Markdown de arquitectura generado en la fase previa como inventario operativo de URLs y actualízalo si una validación descubre una redirección, una duplicidad o un fallo.
- Usa un navegador real y captura **página completa**, no solo el viewport. Conserva las capturas locales como respaldo hasta finalizar la entrega.
- **Limpia las interferencias antes de capturar.** Tras cada navegación, y antes de decidir si la URL es válida, inspecciona el DOM/snapshot y la vista para detectar elementos superpuestos visibles: banners o paneles de cookies, modales de error, pop-ups publicitarios o promocionales, interstitials y overlays equivalentes.
  - Para cookies, prioriza `Rechazar`, `Solo necesarias` o una acción equivalente; no aceptes cookies de analítica/publicidad solo para conseguir la captura. Si el banner ofrece cierre sin aceptación, úsalo cuando deje el contenido accesible.
  - Cierra pop-ups de publicidad/promoción mediante su acción explícita de cierre. No cierres modales que sean contenido intencional de la URL o parte del flujo que el usuario haya pedido capturar.
  - Un modal de error, mantenimiento, rate limit o timeout no es una interferencia que pueda ocultarse: invalida la candidata, aplica la política de reintentos y registra el fallo.
  - Después de actuar, vuelve a hacer snapshot y revisión visual. Solo captura cuando no quede una capa visible que oculte, cubra o desplace el contenido de la página.
  - Si un banner o modal no se puede cerrar/rechazar de forma segura y sigue tapando contenido, no generes una captura limpia artificialmente: marca esa URL/dispositivo como pendiente o fallida y explica el bloqueo.
- Si se pidió sitemap, descubre las rutas desde las fuentes publicadas disponibles y registra las URLs que no cargan. No inventes rutas ni sustituyas una URL solicitada por una canónica sin conservar la URL original en la etiqueta.
- **Valida cada candidata antes de aceptarla o subirla.** Tras navegar, comprueba el resultado disponible de la navegación, el título y el texto visible mediante snapshot, y revisa visualmente la captura. Debe corresponder al contenido de la URL, no a una pantalla del navegador o a una plantilla de error.
- Rechaza como inválida cualquier captura con error de red, timeout, HTTP 4xx/5xx cuando sea observable, o mensajes como `Request temporarily limited`, `Too many requests`, `rate limit`, `timeout`, `temporarily unavailable` o una página de error equivalente. Una imagen no es válida solo porque el archivo PNG exista.
- Ante un límite temporal o timeout, no sobrescribas una captura buena anterior ni subas la candidata fallida a Figma. Reduce la cadencia, espera y vuelve a comprobar la misma URL. Como norma, limita el proceso a tres intentos por URL y dispositivo, con esperas crecientes; si persiste, regístrala como fallida y entrega el estado parcial en lugar de mostrar la página de error como benchmark.
- Para cada URL, conserva en el registro la URL solicitada, la URL final si hubo redirección, el dispositivo, el resultado de validación y el motivo de cualquier fallo.
- Para desktop y mobile, captura ambas variantes de cada URL y etiquétalas explícitamente.

## Entrega en Figma

- Para cualquier operación con `use_figma`, aplica primero [skills/figma-ui-kit/SKILL.md](skills/figma-ui-kit/SKILL.md) y las reglas obligatorias del entorno de Figma. Para crear un archivo nuevo, usa la cuenta y el plan escogidos por el usuario.
- Crea un frame independiente por URL y dispositivo. El nombre del frame debe incluir el índice, el label y la URL. Dentro, muestra el label, la URL y la captura completa.
- Convierte la URL visible en un enlace clicable a esa misma URL.
- Inserta la captura como imagen con ajuste `FIT`, preservando su proporción; no la recortes para que encaje.
- Prefiere frames para contener capturas completas. Usa Sections de Figma solo como agrupadores de canvas y valida que no generen áreas vacías ni desplacen el contenido.
- Organiza los frames según la instrucción del usuario. Si no indica distribución, usa una secuencia horizontal ordenada por URL; separa desktop y mobile de forma inequívoca.
- No dejes assets sueltos, frames sin etiqueta, URLs sin enlace o nodos de carga temporales en el canvas.

## Validación y entrega

Antes de darlo por terminado, comprueba que existe el Markdown de arquitectura y el registro del alcance revisado. Si se pidieron capturas, verifica además mediante Figma que:

- existe el Markdown de arquitectura y las URLs capturadas coinciden con su bloque `## URLs capturables`;
- el número de frames coincide con el alcance aprobado;
- cada frame tiene una captura, label, URL y enlace válido;
- cada captura aceptada pasó la comprobación de respuesta, texto visible y revisión visual; no contiene límites temporales, timeouts, páginas de error, modales de error, publicidad ni capas de cookies visibles;
- las imágenes usan `FIT` y no quedan cortadas;
- no hay assets sueltos ni páginas/idiomas fuera del alcance;
- una muestra visual representativa, incluida la última URL, se ve correctamente.

Si se solicitó UI Kit, verifica además que:

- se ha completado el registro URL × viewport y familia × estado de la referencia de detección; se declaran las rutas bloqueadas y los estados no reproducibles, sin prometer exhaustividad desconocida;
- se probaron los breakpoints, propiedades expuestas e instancias anidadas; cambiar Size, State o Icon modifica realmente el consumidor sin romper el layout;
- cada familia creada está dentro de su `… / Overview`, sin capas o component sets sueltos a nivel de página;
- sus fuentes y variantes están visibles, ordenadas en matrices con leyendas, stroke y padding acordados; una métrica de visibilidad no sustituye la revisión visual de todas las familias modificadas;
- los estados y configuraciones mostrados proceden de las rutas, capturas o HTML/CSS revisados;
- cada estado de un elemento interactivo se contrastó con el CSS calculado final, no solo con una regla aislada o una interpretación de la captura;
- los Specimen y sus matrices usan HUG y no cortan contenido;
- los componentes, textos, fills, strokes, radios y espaciados aplicables están vinculados a los tokens/estilos acordados; los tokens nuevos o excepciones de binding están declarados.
- los iconos funcionales proceden de assets originales de la web, no de texto ni de vectores reconstruidos, y los contenedores elegibles usan instancias de la biblioteca local compartida; las excepciones de descarga, procedencia o binding están registradas.

Informa de la ruta del Markdown de arquitectura, el inventario de cobertura/specs y mapa de tokens, la cuenta usada para un Draft nuevo, el entregable elegido, las URLs revisadas/capturadas, los viewports, incidencias, familias creadas/ampliadas y su enlace directo Figma, iconos incorporados/pendientes y tokens nuevos o conflictos. Separa documentación uSpec generada y pendiente. No declares una captura válida si solo se verificó la estructura y no su contenido visual. No publiques la librería ni borres trabajo ajeno sin autorización.
