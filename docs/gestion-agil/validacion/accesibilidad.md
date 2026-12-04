# Evaluación de accesibilidad de ComuniApp

Evaluación técnica del 03/12/2026, versión 1.0.0 (main, fd85cdd5 según informe de ejecución). Objetivo: RQNF-008 y TASK-007. Referencia técnica: [WCAG 2.2](https://www.w3.org/TR/WCAG22/). Los identificadores WCAG siguientes orientan la trazabilidad; no se declara conformidad integral.

| Caso | Aspecto | Criterio de referencia | Evidencia | Estado revisado |
|---|---|---|---|---|
| ACC-001 | Alternativas textuales | 1.1.1 | Lighthouse image-alt=1 en página auditada | Parcial |
| ACC-002 | Contraste | 1.4.3 | Lighthouse color-contrast=0 | Fallido |
| ACC-003 | Teclado | 2.1.1 | Tab desplaza foco en bienvenida | Parcial |
| ACC-004 | Foco visible | 2.4.7 | Anillo observado en un enlace | Parcial |
| ACC-005 | Etiquetas | 3.3.2 | Etiquetas de correo y contraseña | Parcial |
| ACC-006 | Errores | 3.3.1 | No se identificó mensaje en prueba de login | Parcial |
| ACC-007 | Diálogos | 2.1.2, 2.4.3, 4.1.2 | Apertura, foco inicial y Escape; restauración no acreditada en navegador | Parcial |
| ACC-008 | Redistribución | 1.4.10 | Bienvenida y catálogo sin overflow a 360, 768, 1024 y 1440 px; no se evaluó 320 px | Parcial |
| ACC-009 | Nombre, función y estado | 4.1.2 | Lighthouse button-name y link-name=1 | Parcial |
| ACC-010 | Mensajes de estado | 4.1.3 | Inspección de role=alert; sin lector de pantalla | Parcial |

## Resultados y limitaciones

Lighthouse: 91/100 en la página auditada. El contraste insuficiente se conserva como observación de accesibilidad, sin abrir una nueva incidencia ni modificar el diseño. La evaluación de imágenes, teclado y demás controles es representativa, no exhaustiva. No se realizaron sesiones nuevas con usuarios de tecnologías de asistencia.

Las correcciones históricas relacionadas con accesibilidad se encuentran en [INC-003](https://github.com/Playonline-security/comuniapp/issues/3) e [INC-004](https://github.com/Playonline-security/comuniapp/issues/4). El resultado global de RQNF-008 no alcanza su objetivo de cumplimiento de todos los criterios seleccionados. Se conserva el producto evaluado sin cambios.

Fuente de resultados: paquete local comuniapp-validation, resultados-accesibilidad.csv y reporte Lighthouse. Las evidencias originales no se publican.

[Volver al índice](../README.md)
