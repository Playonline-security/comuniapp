# Gestión de cambios y adaptación

## Propósito y procedimiento

La evolución del MVP de ComuniApp responde a necesidades identificadas en entrevistas, pruebas de usabilidad, observaciones internas y restricciones técnicas. El registro siguiente consolida decisiones ya implementadas y las relaciona con la planificación vigente. No constituye una solicitud de modificación del producto.

Para gestionar cambios se establece el siguiente flujo: identificar la necesidad y su evidencia; analizar impacto en alcance, requisitos, dependencias y capacidad del sprint; priorizar con el Product Owner; actualizar Product Backlog y criterios de aceptación; implementar y verificar; revisar el incremento y registrar el resultado. Los Developers valoran el esfuerzo y las alternativas técnicas; el Scrum Master facilita la coordinación. Si un cambio afecta el Sprint Goal, se negocia su incorporación sin comprometer el objetivo. Este procedimiento es la política de gestión; no acredita reuniones o aprobaciones históricas específicas.

## Registro de cambios implementados

| Código | Necesidad y decisión | Requisitos afectados | Actividad asociada | Valor esperado |
|---|---|---|---|---|
| CAM-001 | Saturación de navegación: agrupar acciones de usuario en menú desplegable | RQNF-001, 007; RQF-004, 016 | [TASK-004](https://trello.com/c/VttT8ZFX), [HU-015](https://trello.com/c/88WRH50v) | Localizar acciones permitidas con mayor facilidad |
| CAM-002 | Distribución comprimida en móviles: reorganizar tarjetas, navegación y filtros | RQNF-002, 007 | [TASK-004](https://trello.com/c/VttT8ZFX), [HU-004](https://trello.com/c/OKnLFg0a) | Mejor legibilidad y acceso en pantallas pequeñas |
| CAM-003 | Gestión de publicaciones poco clara: centralizar operaciones en Mis publicaciones e incorporar estado vacío | RQF-010 a 013; RQNF-001, 003 | [HU-009](https://trello.com/c/6o7cp8aV), [HU-010](https://trello.com/c/Huhvws7w), [HU-011](https://trello.com/c/gJskx3Ih), [HU-012](https://trello.com/c/UtEWyjfn) | Facilitar administración de la oferta |
| CAM-004 | Necesidad de comparar alternativas: ordenar por nombre, precio y valoración, e informar ausencia de resultados | RQF-006, 007, 018 | [HU-005](https://trello.com/c/vovLiNz2), [HU-006](https://trello.com/c/fn6u0Mgx) | Comparación y localización de servicios |
| CAM-005 | Información agrupada y acciones de contacto poco diferenciadas: reorganizar detalle y contacto | RQF-008, 009; RQNF-003 | [HU-007](https://trello.com/c/WPaQuWuJ), [HU-008](https://trello.com/c/Kwp59EQx) | Comprender la oferta e identificar al emprendedor |
| CAM-006 | Desconfianza al contratar sin referencias: incorporar reseñas y calificaciones | RQF-014, 015 | [HU-013](https://trello.com/c/t5YuOglq), [HU-014](https://trello.com/c/oeeJdB5y) | Disponer de referencias para decidir |
| CAM-007 | Diferencias entre pantallas y retroalimentación: unificar componentes, validaciones y notificaciones | RQF-018; RQNF-002, 004 | [TASK-002](https://trello.com/c/QcpMf07B), [TASK-005](https://trello.com/c/5lJVKZ2W) | Coherencia de interacción y claridad del resultado |

## Evidencias y evaluación del impacto

| Cambio | Evidencia de implementación o validación | Alcance |
|---|---|---|
| CAM-001 | Navbar.jsx; [INC-002](https://github.com/Playonline-security/comuniapp/issues/2) | Navegación y escenario móvil evaluado |
| CAM-002 | ServiceCard.jsx; [INC-006](https://github.com/Playonline-security/comuniapp/issues/6) | Ocho comprobaciones responsive en bienvenida y catálogo |
| CAM-003 | EntrepreneurDashboardView.jsx; [INC-005](https://github.com/Playonline-security/comuniapp/issues/5) | Suite automatizada satisfactoria; eliminación efectiva en navegador no acreditada |
| CAM-004 | HomeView.jsx; HomeFilter.test.jsx | Suite satisfactoria; cobertura funcional de ordenamiento parcial |
| CAM-005 | ServiceDetailView.jsx y ContactModal.jsx; [INC-003](https://github.com/Playonline-security/comuniapp/issues/3) | Flujo esencial y pruebas de componente |
| CAM-006 | ReviewForm.jsx, ReviewList.jsx y ReviewFlow.test.jsx | Implementación y suite satisfactoria; confianza percibida no medida nuevamente |
| CAM-007 | Button.jsx, Input.jsx, ToastContainer.jsx; [INC-001](https://github.com/Playonline-security/comuniapp/issues/1), [INC-004](https://github.com/Playonline-security/comuniapp/issues/4) | Verificación parcial de notificaciones y foco |

La incorporación de reseñas amplió el alcance funcional original; los demás ajustes refinan requisitos de navegación, gestión, búsqueda, detalle y calidad de interacción. La planificación actual recoge estos cambios en las historias y tareas asociadas. No se dispone de estimaciones históricas comparables de esfuerzo ni de mediciones antes/después de satisfacción o tiempo de tarea; por ello el valor se expresa cualitativamente y no se atribuyen mejoras cuantitativas sin evidencia.

## Fuentes y seguimiento

- Actividad 3 – Sitio Web, apartado Evolución del MVP y decisiones de diseño, pp. 52–56 (2026).
- [Requisitos funcionales](../requisitos/funcionales.md) y [no funcionales](../requisitos/no-funcionales.md).
- [Pruebas con usuarios y resultados técnicos](../validacion/pruebas-usuario.md).
- [Evaluación de accesibilidad](../validacion/accesibilidad.md).
- [Product Backlog](https://trello.com/b/WxjjpLCy) y [cronograma](../planificacion/README.md).

[Volver al índice](../README.md)
