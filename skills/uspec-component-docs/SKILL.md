---
name: uspec-component-docs
description: "Genera documentación Markdown trazable de componentes Figma a partir de una extracción vigente de uSpec Extract. Úsala solo después de validar el UI Kit."
---

# uSpec Component Docs

Esta skill documenta componentes fuente ya validados; no crea ni modifica componentes en Figma. Requiere el plugin **uSpec Extract** y un proyecto configurado para uSpec. El ejecutor compatible con uSpec se instala por separado: no se distribuye dentro de esta skill.

## Preflight obligatorio

Para cada componente aprobado, comprueba antes de empezar:

- fuente de componente o component set estable en Figma;
- enlace Figma y URL(s) públicas de evidencia;
- `_base.json` actual exportado por uSpec Extract;
- `uspecs.config.json` en el proyecto de documentación;
- herramienta/orquestador uSpec compatible disponible en el entorno.

Si falta la extracción o está desactualizada, pide al usuario abrir la fuente en Figma, ejecutar **uSpec Extract** y facilitar la ruta del `_base.json`. No reconstruyas el archivo desde HTML, capturas o inferencias.

## Generación

1. Ejecuta el preflight del orquestador uSpec contra el `_base.json` y conserva el manifiesto, hash y ruta de salida.
2. Interpreta API, estructura, color/tokens y voz/lectores de pantalla a partir de la extracción. Distingue evidencia observada de recomendaciones de accesibilidad.
3. Produce un Markdown autocontenido por componente con: propósito, anatomía, API/propiedades, variantes y estados, tamaños, slots, tokens/estilos, comportamiento responsive, interacción/foco, semántica y enlaces de evidencia.
4. Valida que la documentación corresponda al hash de extracción actual y enlázala desde el ledger de cobertura. Si el UI Kit cambia, solicita una extracción nueva antes de regenerarla.

## Fallos y límites

Si el plugin, el preflight o cualquier interpretación falla, marca el componente como `pendiente de documentación` con causa y no presentes un Markdown manual como fuente de verdad uSpec. No ejecutes skills de anotación visual `create-*` para sustituir esta salida Markdown.
