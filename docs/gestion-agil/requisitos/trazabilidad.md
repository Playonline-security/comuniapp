# Matriz de trazabilidad de requisitos

**Proyecto:** ComuniApp – Red de Servicios Comunitarios  
**Corte de verificación:** 03/12/2026  
**Versión evaluada:** 1.0.0, main `fd85cdd5` según registro técnico.

La matriz relaciona requisitos, planificación y evidencias. Los sprints y sesiones QA corresponden a la línea base, no a fechas acreditadas de ejecución. Los vínculos transversales complementan las relaciones directas del Product Backlog. La implementación no implica aceptación integral.

**Estados:** satisfactoria (objetivo acreditado); parcial (evidencia incompleta); no satisfactoria (incumplimiento observado); no acreditada (sin resultado suficiente para evaluar el indicador). La clasificación es conservadora y no sustituye la verificación individual de los CV.

## 1. Trazabilidad funcional

| Requisito | Historias y tareas | Sprint previsto | Evidencia y reserva | Estado |
|---|---|---|---|---|
| [RQF-001](funcionales.md#rqf-001---registro-de-usuarios) | [HU-001](https://trello.com/c/BJeOo14i) | 1 | Registro y suite; campos vacíos sin mensaje visible. | Parcial |
| [RQF-002](funcionales.md#rqf-002---inicio-de-sesión) | [HU-002](https://trello.com/c/VvG3rDaL) | 1 | Acceso demo y suite; acceso manual no confirmado. | Parcial |
| [RQF-003](funcionales.md#rqf-003---cierre-de-sesión) | [HU-003](https://trello.com/c/C7nTQqJe) | 1 | Salida ejecutada; retorno a login en vez de bienvenida en registro. | Parcial |
| [RQF-004](funcionales.md#rqf-004---control-de-acceso-según-rol) | [HU-002](https://trello.com/c/VvG3rDaL), [HU-003](https://trello.com/c/C7nTQqJe), [HU-004](https://trello.com/c/OKnLFg0a), [HU-007](https://trello.com/c/WPaQuWuJ), [HU-009](https://trello.com/c/6o7cp8aV); [TASK-006](https://trello.com/c/vepNHgFZ) | 1, 2, 3 | Rutas y roles implementados; no consta cobertura individual de todos los CV. | Parcial |
| [RQF-005](funcionales.md#rqf-005---visualización-del-catálogo) | [HU-004](https://trello.com/c/OKnLFg0a) | 1 | Catálogo y detalle en flujo esencial; formato y todos los datos no acreditados individualmente. | Parcial |
| [RQF-006](funcionales.md#rqf-006---búsqueda-de-servicios) | [HU-005](https://trello.com/c/vovLiNz2), [HU-006](https://trello.com/c/fn6u0Mgx) | 2 | Búsqueda y suite; combinaciones y campos no acreditados individualmente. | Parcial |
| [RQF-007](funcionales.md#rqf-007---filtrado-y-ordenamiento) | [HU-006](https://trello.com/c/fn6u0Mgx) | 2 | Selector presente; ordenamiento completo no acreditado. | Parcial |
| [RQF-008](funcionales.md#rqf-008---consulta-detallada-de-servicios) | [HU-007](https://trello.com/c/WPaQuWuJ) | 2 | Detalle en flujo esencial; caso inexistente y todos los campos no acreditados individualmente. | Parcial |
| [RQF-009](funcionales.md#rqf-009---consulta-de-medios-de-contacto) | [HU-008](https://trello.com/c/Kwp59EQx) | 2 | Modal y pruebas de componente; medios y ausencia de contacto no acreditados exhaustivamente. | Parcial |
| [RQF-010](funcionales.md#rqf-010---consulta-de-publicaciones-propias) | [HU-009](https://trello.com/c/6o7cp8aV) | 3 | Panel implementado y suite; exclusión y acciones no acreditadas individualmente. | Parcial |
| [RQF-011](funcionales.md#rqf-011---creación-de-publicaciones) | [HU-010](https://trello.com/c/Huhvws7w); [TASK-005](https://trello.com/c/5lJVKZ2W) | 3 | Creación evaluada; reglas y propietario no acreditados exhaustivamente. | Parcial |
| [RQF-012](funcionales.md#rqf-012---edición-de-publicaciones) | [HU-011](https://trello.com/c/gJskx3Ih); [TASK-005](https://trello.com/c/5lJVKZ2W), [TASK-006](https://trello.com/c/vepNHgFZ) | 3 | Edición evaluada; validaciones y no duplicación no acreditadas individualmente. | Parcial |
| [RQF-013](funcionales.md#rqf-013---eliminación-de-publicaciones) | [HU-012](https://trello.com/c/UtEWyjfn); [TASK-006](https://trello.com/c/vepNHgFZ) | 3 | Cancelación acreditada; eliminación efectiva no confirmada. | Parcial |
| [RQF-014](funcionales.md#rqf-014---registro-de-reseñas-y-calificaciones) | [HU-013](https://trello.com/c/t5YuOglq); [TASK-006](https://trello.com/c/vepNHgFZ) | 4 | Suite de reseñas; todos los casos negativos no acreditados individualmente. | Parcial |
| [RQF-015](funcionales.md#rqf-015---consulta-de-reseñas-y-calificaciones) | [HU-014](https://trello.com/c/oeeJdB5y) | 4 | Suite de reseñas; promedio, actualización y estado vacío no acreditados individualmente. | Parcial |
| [RQF-016](funcionales.md#rqf-016---gestión-del-perfil-de-usuario) | [HU-015](https://trello.com/c/88WRH50v), [HU-016](https://trello.com/c/6G9UeeHK) | 4 | Actualización de perfil; fotografía y contacto no acreditados individualmente. | Parcial |
| [RQF-017](funcionales.md#rqf-017---persistencia-local-de-información) | [HU-001](https://trello.com/c/BJeOo14i), [HU-002](https://trello.com/c/VvG3rDaL), [HU-003](https://trello.com/c/C7nTQqJe), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-012](https://trello.com/c/UtEWyjfn), [HU-013](https://trello.com/c/t5YuOglq), [HU-015](https://trello.com/c/88WRH50v), [HU-016](https://trello.com/c/6G9UeeHK); [TASK-003](https://trello.com/c/vJC85khM) | 1, 3, 4 | Caso transversal de persistencia; no consta recuperación individual de todos los tipos. | Parcial |
| [RQF-018](funcionales.md#rqf-018---validaciones-y-retroalimentación) | [HU-001](https://trello.com/c/BJeOo14i), [HU-002](https://trello.com/c/VvG3rDaL), [HU-005](https://trello.com/c/vovLiNz2), [HU-006](https://trello.com/c/fn6u0Mgx), [HU-008](https://trello.com/c/Kwp59EQx), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-012](https://trello.com/c/UtEWyjfn), [HU-013](https://trello.com/c/t5YuOglq), [HU-015](https://trello.com/c/88WRH50v), [HU-016](https://trello.com/c/6G9UeeHK); [TASK-005](https://trello.com/c/5lJVKZ2W) | 1, 2, 3, 4 | Validadores y suite; mensajes de campos vacíos y cobertura de todas las operaciones pendientes de acreditar. | Parcial |

Fuente de resultados: [validación técnica](../validacion/pruebas-usuario.md#7-resultados-técnicos-actuales). Sesiones previstas por sprint: [QA-001](https://trello.com/c/587YBsjz), [QA-002](https://trello.com/c/mXFDfylI), [QA-003](https://trello.com/c/ZqEqGUOM), [QA-004](https://trello.com/c/ytmGVjW4).

## 2. Trazabilidad no funcional

| Requisito | Historias y tareas relacionadas | QA prevista | Evidencia y reserva | Estado |
|---|---|---|---|---|
| [RQNF-001](no-funcionales.md#rqnf-001---usabilidad) | [HU-001](https://trello.com/c/BJeOo14i), [HU-002](https://trello.com/c/VvG3rDaL), [HU-003](https://trello.com/c/C7nTQqJe), [HU-004](https://trello.com/c/OKnLFg0a), [HU-005](https://trello.com/c/vovLiNz2), [HU-006](https://trello.com/c/fn6u0Mgx), [HU-007](https://trello.com/c/WPaQuWuJ), [HU-008](https://trello.com/c/Kwp59EQx), [HU-009](https://trello.com/c/6o7cp8aV), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-013](https://trello.com/c/t5YuOglq), [HU-014](https://trello.com/c/oeeJdB5y), [HU-015](https://trello.com/c/88WRH50v), [HU-016](https://trello.com/c/6G9UeeHK); [TASK-004](https://trello.com/c/VttT8ZFX) | [QA-001](https://trello.com/c/587YBsjz), [QA-002](https://trello.com/c/mXFDfylI), [QA-003](https://trello.com/c/ZqEqGUOM), [QA-004](https://trello.com/c/ytmGVjW4) | Maze sobre prototipo; no hay tasa autónoma del MVP. | No acreditada |
| [RQNF-002](no-funcionales.md#rqnf-002---consistencia-visual) | [HU-004](https://trello.com/c/OKnLFg0a); [TASK-002](https://trello.com/c/QcpMf07B), [TASK-004](https://trello.com/c/VttT8ZFX) | — | Componentes y ajustes documentados; no consta inspección integral. | Parcial |
| [RQNF-003](no-funcionales.md#rqnf-003---claridad-de-la-información) | [HU-001](https://trello.com/c/BJeOo14i), [HU-004](https://trello.com/c/OKnLFg0a), [HU-007](https://trello.com/c/WPaQuWuJ), [HU-008](https://trello.com/c/Kwp59EQx), [HU-009](https://trello.com/c/6o7cp8aV), [HU-014](https://trello.com/c/oeeJdB5y), [HU-015](https://trello.com/c/88WRH50v) | [QA-001](https://trello.com/c/587YBsjz), [QA-002](https://trello.com/c/mXFDfylI), [QA-003](https://trello.com/c/ZqEqGUOM), [QA-004](https://trello.com/c/ytmGVjW4) | Flujos esenciales y hallazgos históricos; no consta evaluación integral. | Parcial |
| [RQNF-004](no-funcionales.md#rqnf-004---retroalimentación-de-operaciones) | [HU-001](https://trello.com/c/BJeOo14i), [HU-002](https://trello.com/c/VvG3rDaL), [HU-005](https://trello.com/c/vovLiNz2), [HU-006](https://trello.com/c/fn6u0Mgx), [HU-008](https://trello.com/c/Kwp59EQx), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-012](https://trello.com/c/UtEWyjfn), [HU-013](https://trello.com/c/t5YuOglq), [HU-016](https://trello.com/c/6G9UeeHK); [TASK-005](https://trello.com/c/5lJVKZ2W) | — | Notificaciones implementadas; campos vacíos sin mensaje visible. | Parcial |
| [RQNF-005](no-funcionales.md#rqnf-005---tiempo-de-respuesta) | [HU-004](https://trello.com/c/OKnLFg0a), [HU-005](https://trello.com/c/vovLiNz2), [HU-006](https://trello.com/c/fn6u0Mgx), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-012](https://trello.com/c/UtEWyjfn); [TASK-008](https://trello.com/c/WZPIjLdg) | — | 30 tiempos inferiores a 3 s; eliminación sin efecto confirmado. | Parcial |
| [RQNF-006](no-funcionales.md#rqnf-006---compatibilidad-de-navegadores) | [TASK-007](https://trello.com/c/CY7OkxEh) | — | Flujo esencial aprobado en Chrome, Edge y Firefox de Playwright; alcance completo no acreditado. | Parcial |
| [RQNF-007](no-funcionales.md#rqnf-007---diseño-adaptable) | [HU-004](https://trello.com/c/OKnLFg0a), [HU-007](https://trello.com/c/WPaQuWuJ); [TASK-004](https://trello.com/c/VttT8ZFX), [TASK-007](https://trello.com/c/CY7OkxEh) | — | 8 comprobaciones sin desbordamiento; bienvenida y catálogo. | Parcial |
| [RQNF-008](no-funcionales.md#rqnf-008---accesibilidad-web) | [HU-008](https://trello.com/c/Kwp59EQx); [TASK-007](https://trello.com/c/CY7OkxEh) | — | Contraste insuficiente; demás criterios con evidencia parcial. | No satisfactoria |
| [RQNF-009](no-funcionales.md#rqnf-009---integridad-de-la-información-local) | [HU-001](https://trello.com/c/BJeOo14i), [HU-002](https://trello.com/c/VvG3rDaL), [HU-003](https://trello.com/c/C7nTQqJe), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-012](https://trello.com/c/UtEWyjfn), [HU-013](https://trello.com/c/t5YuOglq), [HU-015](https://trello.com/c/88WRH50v), [HU-016](https://trello.com/c/6G9UeeHK); [TASK-003](https://trello.com/c/vJC85khM), [TASK-006](https://trello.com/c/vepNHgFZ) | — | Persistencia transversal; recuperación completa no acreditada. | Parcial |
| [RQNF-010](no-funcionales.md#rqnf-010---restricción-de-acceso-a-operaciones) | [HU-002](https://trello.com/c/VvG3rDaL), [HU-003](https://trello.com/c/C7nTQqJe), [HU-009](https://trello.com/c/6o7cp8aV), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-012](https://trello.com/c/UtEWyjfn), [HU-013](https://trello.com/c/t5YuOglq); [TASK-006](https://trello.com/c/vepNHgFZ) | — | Controles locales implementados; no consta totalidad de pruebas negativas. | Parcial |
| [RQNF-011](no-funcionales.md#rqnf-011---modularidad-del-código) | [TASK-001](https://trello.com/c/gVRFAijV), [TASK-002](https://trello.com/c/QcpMf07B), [TASK-003](https://trello.com/c/vJC85khM), [TASK-009](https://trello.com/c/4l0YVcpS) | — | Separación de responsabilidades observable; no consta evaluación formal del 100 %. | Parcial |
| [RQNF-012](no-funcionales.md#rqnf-012---capacidad-de-prueba) | [TASK-008](https://trello.com/c/WZPIjLdg) | — | 102/102 pruebas; cobertura 89,14 % sentencias, 80,37 % ramas, 89,52 % funciones, 90,78 % líneas. | Satisfactoria |

Consultar [validación técnica](../validacion/pruebas-usuario.md) y [accesibilidad](../validacion/accesibilidad.md). RQNF-006, 007, 008, 011 y 012 se consideran transversales según las condiciones de finalización aplicables.

## 3. Trazabilidad de cambios e incidencias

| Cambio | Requisitos afectados | Incidencias relacionadas | Resultado |
|---|---|---|---|
| [CAM-001](../seguimiento/cambios.md#registro-de-cambios-implementados) | [RQF-004](funcionales.md#rqf-004---control-de-acceso-según-rol), [RQF-016](funcionales.md#rqf-016---gestión-del-perfil-de-usuario), [RQNF-001](no-funcionales.md#rqnf-001---usabilidad), [RQNF-007](no-funcionales.md#rqnf-007---diseño-adaptable) | [INC-002](https://github.com/Playonline-security/comuniapp/issues/2) | Implementado; valor cualitativo, sin medición comparativa posterior |
| [CAM-002](../seguimiento/cambios.md#registro-de-cambios-implementados) | [RQNF-002](no-funcionales.md#rqnf-002---consistencia-visual), [RQNF-007](no-funcionales.md#rqnf-007---diseño-adaptable) | [INC-002](https://github.com/Playonline-security/comuniapp/issues/2), [INC-006](https://github.com/Playonline-security/comuniapp/issues/6) | Implementado; valor cualitativo, sin medición comparativa posterior |
| [CAM-003](../seguimiento/cambios.md#registro-de-cambios-implementados) | [RQF-010](funcionales.md#rqf-010---consulta-de-publicaciones-propias), [RQF-011](funcionales.md#rqf-011---creación-de-publicaciones), [RQF-012](funcionales.md#rqf-012---edición-de-publicaciones), [RQF-013](funcionales.md#rqf-013---eliminación-de-publicaciones), [RQNF-001](no-funcionales.md#rqnf-001---usabilidad), [RQNF-003](no-funcionales.md#rqnf-003---claridad-de-la-información) | [INC-005](https://github.com/Playonline-security/comuniapp/issues/5) | Implementado; valor cualitativo, sin medición comparativa posterior |
| [CAM-004](../seguimiento/cambios.md#registro-de-cambios-implementados) | [RQF-006](funcionales.md#rqf-006---búsqueda-de-servicios), [RQF-007](funcionales.md#rqf-007---filtrado-y-ordenamiento), [RQF-018](funcionales.md#rqf-018---validaciones-y-retroalimentación) | — | Implementado; valor cualitativo, sin medición comparativa posterior |
| [CAM-005](../seguimiento/cambios.md#registro-de-cambios-implementados) | [RQF-008](funcionales.md#rqf-008---consulta-detallada-de-servicios), [RQF-009](funcionales.md#rqf-009---consulta-de-medios-de-contacto), [RQNF-003](no-funcionales.md#rqnf-003---claridad-de-la-información) | [INC-003](https://github.com/Playonline-security/comuniapp/issues/3) | Implementado; valor cualitativo, sin medición comparativa posterior |
| [CAM-006](../seguimiento/cambios.md#registro-de-cambios-implementados) | [RQF-014](funcionales.md#rqf-014---registro-de-reseñas-y-calificaciones), [RQF-015](funcionales.md#rqf-015---consulta-de-reseñas-y-calificaciones) | — | Implementado; valor cualitativo, sin medición comparativa posterior |
| [CAM-007](../seguimiento/cambios.md#registro-de-cambios-implementados) | [RQF-018](funcionales.md#rqf-018---validaciones-y-retroalimentación), [RQNF-002](no-funcionales.md#rqnf-002---consistencia-visual), [RQNF-004](no-funcionales.md#rqnf-004---retroalimentación-de-operaciones) | [INC-001](https://github.com/Playonline-security/comuniapp/issues/1), [INC-004](https://github.com/Playonline-security/comuniapp/issues/4) | Implementado; valor cualitativo, sin medición comparativa posterior |

| Incidencia | Requisito principal | Actividad | Estado GitHub | Verificación |
|---|---|---|---|---|
| [INC-001](https://github.com/Playonline-security/comuniapp/issues/1) | [RQNF-004](no-funcionales.md#rqnf-004---retroalimentación-de-operaciones) | [HU-001](https://trello.com/c/BJeOo14i), [HU-002](https://trello.com/c/VvG3rDaL), [HU-010](https://trello.com/c/Huhvws7w) | Abierta | Parcial |
| [INC-002](https://github.com/Playonline-security/comuniapp/issues/2) | [RQNF-007](no-funcionales.md#rqnf-007---diseño-adaptable) | [TASK-004](https://trello.com/c/VttT8ZFX) | Cerrada | Satisfactoria en el alcance evaluado |
| [INC-003](https://github.com/Playonline-security/comuniapp/issues/3) | [RQNF-008](no-funcionales.md#rqnf-008---accesibilidad-web) | [HU-008](https://trello.com/c/Kwp59EQx) | Cerrada | Satisfactoria en el alcance evaluado |
| [INC-004](https://github.com/Playonline-security/comuniapp/issues/4) | [RQNF-008](no-funcionales.md#rqnf-008---accesibilidad-web) | [TASK-007](https://trello.com/c/CY7OkxEh) | Abierta | Parcial |
| [INC-005](https://github.com/Playonline-security/comuniapp/issues/5) | [RQF-013](funcionales.md#rqf-013---eliminación-de-publicaciones) | [HU-012](https://trello.com/c/UtEWyjfn) | Abierta | Parcial |
| [INC-006](https://github.com/Playonline-security/comuniapp/issues/6) | [RQNF-007](no-funcionales.md#rqnf-007---diseño-adaptable) | [HU-004](https://trello.com/c/OKnLFg0a) | Cerrada | Satisfactoria en el alcance evaluado |
| [INC-007](https://github.com/Playonline-security/comuniapp/issues/7) | [RQNF-001](no-funcionales.md#rqnf-001---usabilidad) | [TASK-004](https://trello.com/c/VttT8ZFX) | Abierta | Parcial |

## 4. Consolidación

| Indicador | Cantidad |
|---|---:|
| Requisitos funcionales relacionados | 18/18 |
| Requisitos no funcionales relacionados | 12/12 |
| Historias de usuario relacionadas | 16/16 |
| Tareas técnicas relacionadas | 9/9 |
| Sesiones QA previstas relacionadas | 4/4 |
| Cambios registrados | 7/7 |
| Incidencias relacionadas | 7/7 |

La cobertura documental de requisitos es del 100 %. No equivale a cobertura de pruebas ni a cumplimiento funcional. Los estados se asignan con la evidencia consolidada disponible, sin inferir aprobación individual a partir de los 102 resultados automatizados o los 22 escenarios de navegador. Las incidencias abiertas tienen correcciones implementadas y verificación parcial; no implican necesariamente defectos vigentes.

[Product Backlog](https://trello.com/b/WxjjpLCy) · [Cronograma](../planificacion/README.md) · [Índice](../README.md)
