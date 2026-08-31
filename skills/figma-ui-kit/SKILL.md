---
name: figma-ui-kit
description: "Guía portable para construir y validar un UI Kit atomizado en Figma a partir de evidencia web. Úsala antes de escribir componentes, tokens o specimens en Figma."
---

# Figma UI Kit

Esta skill complementa `web-ui-kit-audit`. No incluye ni instala un MCP: verifica primero que el entorno tenga una integración de Figma con lectura y escritura y que el usuario haya escogido la cuenta y el archivo de destino.

## Antes de escribir

1. Si el entorno exige una skill previa para su herramienta Figma (por ejemplo, `figma-use` antes de `use_figma`), cárgala y cumple sus reglas. No llames a una API de Figma sin su prerrequisito de plataforma.
2. Inspecciona el archivo: páginas, librerías, componentes, variables, estilos tipográficos y convenciones de nombres. Reutiliza lo equivalente; no sobrescribas una librería compartida para ajustar una web.
3. Trabaja por incrementos. Tras cada operación, conserva los IDs/nodos modificados, comprueba metadatos y realiza una revisión visual. Si una escritura falla, lee el error y corrígelo antes de reintentar.

## Construcción

- Orden: foundations/tokens → átomos → componentes compuestos → secciones → plantillas.
- Usa variantes para diferencias reales de estructura o apariencia; propiedades de texto para copy, booleanos para presencia y `INSTANCE_SWAP` para iconos/slots. No multipliques variantes por contenido.
- Vincula colores, texto, espaciado, radios y efectos a variables o estilos existentes cuando la API lo permita. Todo token nuevo requiere nombre semántico, valor, modo, alcance y motivo.
- Las fuentes y sus variantes permanecen visibles en la página de familia. Un componente compuesto debe contener instancias de los átomos, no copias sueltas.

## Matrices de specimen

- Muestra las fuentes reales en una matriz: tipos o tamaños en filas, estados en columnas.
- Los rótulos de tipo y estado son de 24 px y quedan fuera del auto-layout que distribuye las variantes.
- El grupo de componentes usa borde discontinuo `#8A38F5` y al menos 32 px de padding en los cuatro lados. Es un recurso de documentación, no un token de producto.
- Overview, specimen, matriz, filas y wrappers verticales usan auto-layout y altura HUG. No fijes la altura de un contenedor que pueda cortar copy, focus rings, sombras o variantes.
- Deja margen para outlines y halos; no ocultes fuentes detrás de una preview ni coloques componentes en absoluto fuera de su celda.

## Validación final por familia

Comprueba en estructura y captura que no existan capas ocultas, fuentes sueltas, recortes, solapes, tamaños verticales fijos que corten contenido ni colores/textos sin el binding aplicable. Cambia realmente Size, State, Icon y booleanos de instancias de prueba para confirmar que las propiedades propaguen al consumidor.
