# Pruebas con usuarios de ComuniApp

## 1. Antecedentes

El registro histórico de usabilidad del proyecto documenta pruebas Goal-Based en Maze sobre el prototipo de alta fidelidad, con perfiles residente y emprendedor. Se contemplaron éxito, tiempo, clics incorrectos y preguntas cualitativas. Los resultados narrativos indican facilidad general de acceso y navegación, con oportunidades de mejora. No se extrapolan estos resultados al MVP actual ni se atribuyen a los sprints de la línea base 2026-2.

| Hallazgo | Evidencia histórica | Mejora reportada | Relación |
|---|---|---|---|
| HAZ-001 | Clics adicionales para localizar contacto y acciones | Jerarquía visual, posición, tamaño, contraste y texto | HU-008 |
| HAZ-002 | Dudas en campos de creación de publicaciones | Reorganización de campos | HU-010 |
| HAZ-003 | Clics adicionales en perfil y accesos secundarios | Iconografía y navegación | HU-015, TASK-004 |

Fuente: registro histórico de usabilidad del prototipo (documentación interna del proyecto). Beneficios esperados, no medición comparativa posterior.

## 2. Protocolo de validación del MVP

Seleccionar participantes de ambos perfiles, registrar experiencia digital y dispositivo sin datos identificables, solicitar consentimiento y utilizar cuentas y publicaciones de prueba. Proponer tareas sin indicar pasos. Registrar éxito autónomo, éxito con ayuda, fallo o no ejecutado; tiempo, clics incorrectos, observaciones y comentarios. No incluir casos no ejecutados en el denominador; informar su cantidad por separado. Tasa de éxito autónomo = tareas completadas sin ayuda / tareas ejecutadas × 100. Objetivo RQNF-001: al menos 90 %. Registrar por perfil y sesión. No hay resultados nuevos acreditados.

## 3. Sesiones previstas

| QA | Fecha prevista | Tareas | Perfil |
|---|---|---|---|
| [QA-001](https://trello.com/c/587YBsjz) | 29/10/2026 | Crear cuenta, iniciar sesión, consultar catálogo, cerrar sesión (HU-001–004) | Ambos |
| [QA-002](https://trello.com/c/mXFDfylI) | 12/11/2026 | Buscar, filtrar/ordenar, consultar detalle, localizar contacto (HU-005–008) | Ambos |
| [QA-003](https://trello.com/c/ZqEqGUOM) | 26/11/2026 | Consultar publicaciones propias, crear, editar y eliminar una publicación de prueba (HU-009–012) | Emprendedor |
| [QA-004](https://trello.com/c/ytmGVjW4) | 10/12/2026 | Registrar y consultar reseñas, editar perfil, actualizar fotografía y contacto (HU-013–016) | Ambos |

Las fechas son de planificación, no constancia de ejecución. Confirmar disponibilidad de cada incremento antes de probar. Usar datos de prueba locales; no enviar mensajes reales ni eliminar publicaciones ajenas.

## 4. Registro de ejecución

| Sesión | Fecha real | Versión | Participante anónimo | Tarea | Resultado | Tiempo | Clics incorrectos | Observación / evidencia |
|---|---|---|---|---|---|---|---|---|
| Pendiente | — | — | — | — | No ejecutado en esta revisión | — | — | — |

Preguntas posteriores: ¿Qué acción fue más difícil de localizar? ¿Qué información o campo resultó confuso? ¿Qué cambiaría del diseño o funcionamiento?

## 5. Seguimiento

Presentar resultados en Sprint Review cuando estén disponibles; registrar incidencias en [GitHub Issues](https://github.com/Playonline-security/comuniapp/issues) y vincular tarjetas. Repetir tareas afectadas tras correcciones. Mantener pendientes los criterios no comprobados.

## 6. Antecedentes técnicos

El registro histórico de validación técnica reporta pruebas unitarias y de integración correctas en autenticación, búsqueda, publicaciones, reseñas, contacto y navegación. Cobertura histórica: sentencias 89,64 %, ramas 80,00 %, funciones 86,92 %, líneas 90,68 %. No constituye una ejecución actual. Consultar [TESTING.md](../../../TESTING.md) y [TASK-008](https://trello.com/c/WZPIjLdg). Para verificar la versión actual, ejecutar npm ci y npm run test:coverage en una copia local, registrar SHA, entorno, resultados y cobertura. Medir rendimiento por separado conforme a TASK-008.

[Volver al índice](../README.md)

## 7. Resultados técnicos actuales

Evaluación del 03/12/2026, versión 1.0.0, main fd85cdd5 según informe. Fuente: paquete local comuniapp-validation (no publicado).

| Indicador | Resultado |
|---|---|
| Vitest | 29 archivos, 102/102 pruebas aprobadas |
| Cobertura | Sentencias 89,14 %, ramas 80,37 %, funciones 89,52 %, líneas 90,78 % |
| ESLint / build | Sin errores reportados / exitoso |
| Escenarios de navegador | 20 aprobados y 2 parciales según el informe de ejecución, 22 en total |
| Compatibilidad | Flujo acceso-catálogo-detalle-salida aprobado en Chrome, Edge y Firefox de Playwright |
| Responsive | 8 comprobaciones sin desbordamiento en bienvenida y catálogo |
| Rendimiento | 30 tiempos inferiores a 3 s; cinco de eliminación sin confirmación de efecto |

RQNF-012: aprobado para suite y cobertura ejecutadas. RQNF-005, 006 y 007: evidencia parcial respecto al alcance completo. Los 22 escenarios no equivalen a los 99 CA. No se calcula porcentaje de aceptación global.

Reservas funcionales: HU-001 y HU-002 campos vacíos sin mensaje visible; login manual no confirmado; HU-003 retorna a login en registro de prueba, no bienvenida; HU-006 solo acredita presencia de selector; HU-012 acredita cancelación, no eliminación efectiva; HU-016 no acredita individualmente foto y contacto. El caso identificado como HU-017.01 en el registro de pruebas se reclasifica como persistencia transversal (RQF-017/RQNF-009), no nueva historia.

Las cinco mediciones de eliminación indican antes=1 después=1. No acreditan la operación completa. Los tiempos se conservan como observaciones de GitHub Pages, sin extrapolarlos a otros entornos. No se realizaron nuevas pruebas con participantes humanos ni se acredita el objetivo del 90 % de éxito autónomo del MVP.

Consultar [evaluación de accesibilidad](accesibilidad.md).
