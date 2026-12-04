# Especificación de requisitos no funcionales

**Proyecto:** ComuniApp – Red de Servicios Comunitarios  
**Periodo:** 2026-2  
**Versión:** 1.0  
**Identificador:** ERS-RQNF

## 1. Propósito

Establecer condiciones de calidad para la interacción, rendimiento, compatibilidad, accesibilidad, fiabilidad, seguridad y mantenibilidad de ComuniApp.

## 2. Convenciones

RQNF identifica requisitos no funcionales y CV-NF sus criterios de verificación. Los umbrales son objetivos de calidad, no resultados de evaluación. La prioridad alta corresponde a condiciones esenciales y la media a condiciones complementarias.

## 3. Catálogo de requisitos

| Código | Requisito | Atributo | Prioridad |
|---|---|---|---|
| [RQNF-001](#rqnf-001---usabilidad) | Usabilidad | Capacidad de interacción | Alta |
| [RQNF-002](#rqnf-002---consistencia-visual) | Consistencia visual | Capacidad de interacción | Media |
| [RQNF-003](#rqnf-003---claridad-de-la-información) | Claridad de la información | Capacidad de interacción | Alta |
| [RQNF-004](#rqnf-004---retroalimentación-de-operaciones) | Retroalimentación de operaciones | Capacidad de interacción | Alta |
| [RQNF-005](#rqnf-005---tiempo-de-respuesta) | Tiempo de respuesta | Eficiencia de desempeño | Alta |
| [RQNF-006](#rqnf-006---compatibilidad-de-navegadores) | Compatibilidad de navegadores | Flexibilidad | Alta |
| [RQNF-007](#rqnf-007---diseño-adaptable) | Diseño adaptable | Capacidad de interacción | Alta |
| [RQNF-008](#rqnf-008---accesibilidad-web) | Accesibilidad web | Capacidad de interacción | Alta |
| [RQNF-009](#rqnf-009---integridad-de-la-información-local) | Integridad de la información local | Fiabilidad | Alta |
| [RQNF-010](#rqnf-010---restricción-de-acceso-a-operaciones) | Restricción de acceso a operaciones | Seguridad | Alta |
| [RQNF-011](#rqnf-011---modularidad-del-código) | Modularidad del código | Mantenibilidad | Media |
| [RQNF-012](#rqnf-012---capacidad-de-prueba) | Capacidad de prueba | Mantenibilidad | Media |

## 4. Especificación de requisitos

<table>
<tr>
<td>

### RQNF-001 - Usabilidad

| Campo | Valor |
|---|---|
| Atributo de calidad | Capacidad de interacción |
| Prioridad | Alta |
| Alcance | Flujos principales |
| Indicador | Tasa de tareas completadas sin asistencia |
| Umbral de aceptación | ≥90 % |
| Método de evaluación | Pruebas de usuario y observación |

**Descripción**

La interfaz debe permitir realizar operaciones principales sin conocimientos técnicos especializados.

**Condiciones de aceptación**

- Identificar opciones principales de navegación.
- Comprender búsqueda, consulta y administración.
- Completar al menos el 90 % de tareas sin asistencia.

**Criterios de verificación**

- CV-NF-001.01: Evaluar búsqueda, consulta y contacto con residentes.
- CV-NF-001.02: Evaluar administración con emprendedores.
- CV-NF-001.03: Calcular tasa de finalización e identificar dificultades.

**Referencias y consideraciones:** RQF-001 a RQF-016

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-002 - Consistencia visual

| Campo | Valor |
|---|---|
| Atributo de calidad | Capacidad de interacción |
| Prioridad | Media |
| Alcance | Componentes e interfaces |
| Indicador | Conformidad con guía visual |
| Umbral de aceptación | 100 % de elementos evaluados |
| Método de evaluación | Inspección visual |

**Descripción**

Mantener uniformidad de estilos y patrones de interacción.

**Condiciones de aceptación**

- Botones equivalentes con patrones consistentes.
- Formularios, tarjetas y mensajes uniformes.
- Tipografía y colores acordes con identidad visual.

**Criterios de verificación**

- CV-NF-002.01: Comparar componentes con guía de estilos.
- CV-NF-002.02: Identificar inconsistencias entre vistas.
- CV-NF-002.03: Calcular porcentaje conforme.

**Referencias y consideraciones:** src/components/common/ y src/components/layout/

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-003 - Claridad de la información

| Campo | Valor |
|---|---|
| Atributo de calidad | Capacidad de interacción |
| Prioridad | Alta |
| Alcance | Catálogo, detalle y formularios |
| Indicador | Disponibilidad de información esencial |
| Umbral de aceptación | 100 % de elementos esenciales definidos |
| Método de evaluación | Inspección y pruebas de usuario |

**Descripción**

Presentar información organizada para identificar y comparar servicios.

**Condiciones de aceptación**

- Presentar datos esenciales según vista.
- Expresar precios en COP.
- Diferenciar títulos, descripciones, categorías y contacto.
- Identificar campos obligatorios e instrucciones.

**Criterios de verificación**

- CV-NF-003.01: Comprobar información en tarjetas y detalle.
- CV-NF-003.02: Evaluar identificación de precios y características.
- CV-NF-003.03: Comprobar etiquetas e instrucciones.

**Referencias y consideraciones:** RQF-005, 008, 009, 011, 012 y 016

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-004 - Retroalimentación de operaciones

| Campo | Valor |
|---|---|
| Atributo de calidad | Capacidad de interacción |
| Prioridad | Alta |
| Alcance | Operaciones interactivas |
| Indicador | Operaciones con retroalimentación adecuada |
| Umbral de aceptación | 100 % de operaciones evaluadas que la requieran |
| Método de evaluación | Pruebas funcionales |

**Descripción**

Comunicar resultados, errores y estados de forma clara.

**Condiciones de aceptación**

- Confirmación identificable en operaciones exitosas.
- Errores que expliquen la condición impeditiva.
- No depender exclusivamente del color.
- Estado comprensible sin coincidencias.

**Criterios de verificación**

- CV-NF-004.01: Evaluar mensajes de éxito.
- CV-NF-004.02: Evaluar mensajes de datos inválidos.
- CV-NF-004.03: Comprobar estados sin resultados.
- CV-NF-004.04: Comprobar significado independiente del color.

**Referencias y consideraciones:** RQF-018 y operaciones interactivas

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-005 - Tiempo de respuesta

| Campo | Valor |
|---|---|
| Atributo de calidad | Eficiencia de desempeño |
| Prioridad | Alta |
| Alcance | Carga inicial e interacciones |
| Indicador | Tiempo por operación |
| Umbral de aceptación | Inferior a 3 segundos |
| Método de evaluación | Herramientas de rendimiento del navegador |

**Descripción**

Responder oportunamente a las operaciones principales.

**Condiciones de aceptación**

- Carga inicial utilizable en menos de 3 segundos bajo condiciones registradas.
- Búsqueda, filtrado y CRUD reflejan resultado en menos de 3 segundos.
- Registrar dispositivo, navegador, conectividad y almacenamiento.

**Criterios de verificación**

- CV-NF-005.01: Medir carga inicial cinco veces con caché deshabilitada.
- CV-NF-005.02: Medir cinco ejecuciones por operación.
- CV-NF-005.03: Registrar tiempos individuales, promedio, máximo y excedencias.

**Referencias y consideraciones:** RQF-005, 006, 007, 011, 012 y 013

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-006 - Compatibilidad de navegadores

| Campo | Valor |
|---|---|
| Atributo de calidad | Flexibilidad |
| Prioridad | Alta |
| Alcance | Aplicación web |
| Indicador | Casos esenciales aprobados por navegador |
| Umbral de aceptación | 100 % |
| Método de evaluación | Pruebas cruzadas |

**Descripción**

Ejecutar funciones esenciales en versiones estables de Chrome, Firefox y Edge disponibles durante evaluación.

**Condiciones de aceptación**

- Flujos esenciales correctos en los tres navegadores.
- Sin errores visuales impeditivos.
- Registrar versiones y sistema operativo.

**Criterios de verificación**

- CV-NF-006.01: Ejecutar casos esenciales en Chrome.
- CV-NF-006.02: Repetir en Firefox.
- CV-NF-006.03: Repetir en Edge.
- CV-NF-006.04: Registrar diferencias e incompatibilidades.

**Referencias y consideraciones:** RQF-001 a RQF-018

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-007 - Diseño adaptable

| Campo | Valor |
|---|---|
| Atributo de calidad | Capacidad de interacción |
| Prioridad | Alta |
| Alcance | Vistas principales |
| Indicador | Conformidad por resolución |
| Umbral de aceptación | 100 % de combinaciones evaluadas |
| Método de evaluación | Inspección responsive |

**Descripción**

Adaptar interfaz conservando legibilidad y disponibilidad funcional.

**Condiciones de aceptación**

- Evaluar anchos de 360, 768, 1024 y 1440 píxeles CSS.
- Sin desbordamiento horizontal general impeditivo.
- Controles esenciales visibles y utilizables.
- Formularios, menús, tarjetas y diálogos adaptados.

**Criterios de verificación**

- CV-NF-007.01: Evaluar vistas en cuatro resoluciones.
- CV-NF-007.02: Comprobar controles esenciales.
- CV-NF-007.03: Evaluar formularios y diálogos.
- CV-NF-007.04: Registrar problemas de distribución e interacción.

**Referencias y consideraciones:** src/components/ y src/views/

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-008 - Accesibilidad web

| Campo | Valor |
|---|---|
| Atributo de calidad | Capacidad de interacción |
| Prioridad | Alta |
| Alcance | Contenido e interfaces |
| Indicador | Criterios seleccionados satisfechos |
| Umbral de aceptación | 100 % de criterios seleccionados aplicables |
| Método de evaluación | Inspección manual y automatizada |

**Descripción**

Considerar diferentes capacidades y tecnologías de asistencia.

**Condiciones de aceptación**

- Alternativas textuales apropiadas para imágenes informativas.
- Contraste de texto normal 4,5:1 y grande 3:1 cuando corresponda.
- Controles esenciales operables con teclado.
- Foco identificable.
- Etiquetas y errores comprensibles.
- Nombres, roles y estados adecuados.

**Criterios de verificación**

- CV-NF-008.01: Inspeccionar alternativas textuales.
- CV-NF-008.02: Medir contraste.
- CV-NF-008.03: Recorrer flujos con teclado.
- CV-NF-008.04: Comprobar foco.
- CV-NF-008.05: Inspeccionar etiquetas, errores y propiedades de accesibilidad.
- CV-NF-008.06: Ejecutar herramientas automatizadas y contrastar manualmente.

**Referencias y consideraciones:** [WCAG 2.2](https://www.w3.org/TR/WCAG22/), criterios seleccionados A y AA. No implica conformidad integral.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-009 - Integridad de la información local

| Campo | Valor |
|---|---|
| Atributo de calidad | Fiabilidad |
| Prioridad | Alta |
| Alcance | Datos locales |
| Indicador | Registros recuperados correctamente |
| Umbral de aceptación | 100 % de registros evaluados |
| Método de evaluación | Pruebas de persistencia |

**Descripción**

Conservar consistencia de datos tras operaciones y recarga.

**Condiciones de aceptación**

- Conservar cuentas, perfiles, publicaciones y reseñas.
- Mantener asociaciones con propietarios y usuarios.
- No modificar involuntariamente otros registros.

**Criterios de verificación**

- CV-NF-009.01: Comparar datos antes y después de recarga.
- CV-NF-009.02: Comprobar asociaciones.
- CV-NF-009.03: Evaluar conservación de registros no involucrados.

**Referencias y consideraciones:** RQF-017. La eliminación de datos locales impide garantizar su recuperación.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-010 - Restricción de acceso a operaciones

| Campo | Valor |
|---|---|
| Atributo de calidad | Seguridad |
| Prioridad | Alta |
| Alcance | Vistas y operaciones restringidas |
| Indicador | Intentos no permitidos rechazados |
| Umbral de aceptación | 100 % de casos evaluados mediante flujos de aplicación |
| Método de evaluación | Pruebas negativas |

**Descripción**

Restringir operaciones según sesión, rol y propiedad.

**Condiciones de aceptación**

- Impedir acceso sin sesión a vistas protegidas.
- Impedir administración por residentes.
- Impedir modificación o eliminación de publicaciones ajenas.
- Impedir reseñas propias.

**Criterios de verificación**

- CV-NF-010.01: Evaluar acceso sin sesión.
- CV-NF-010.02: Evaluar administración como residente.
- CV-NF-010.03: Evaluar modificación o eliminación ajena.
- CV-NF-010.04: Evaluar valoración propia.

**Referencias y consideraciones:** RQF-004, 012, 013 y 014. Los controles y credenciales son locales; no equivalen a autorización de servidor. No utilizar credenciales reales ni información sensible.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-011 - Modularidad del código

| Campo | Valor |
|---|---|
| Atributo de calidad | Mantenibilidad |
| Prioridad | Media |
| Alcance | Código fuente |
| Indicador | Conformidad con organización arquitectónica |
| Umbral de aceptación | 100 % de responsabilidades evaluadas |
| Método de evaluación | Inspección estática |

**Descripción**

Separar responsabilidades para facilitar mantenimiento y reutilización.

**Condiciones de aceptación**

- Diferenciar componentes reutilizables y vistas.
- Organizar estado compartido en contextos.
- Identificar módulos de persistencia, validación y utilidades.
- Centralizar rutas.

**Criterios de verificación**

- CV-NF-011.01: Inspeccionar componentes y vistas.
- CV-NF-011.02: Inspeccionar estado y persistencia.
- CV-NF-011.03: Comprobar validadores y utilidades.
- CV-NF-011.04: Comprobar centralización de rutas.

**Referencias y consideraciones:** src/components/, src/views/, src/context/, src/services/, src/utils/ y src/routes/

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQNF-012 - Capacidad de prueba

| Campo | Valor |
|---|---|
| Atributo de calidad | Mantenibilidad |
| Prioridad | Media |
| Alcance | Código y flujos funcionales |
| Indicador | Pruebas aprobadas y cobertura |
| Umbral de aceptación | 100 % de pruebas aprobadas y ≥80 % por métrica |
| Método de evaluación | Vitest y cobertura V8 |

**Descripción**

Disponer de pruebas automatizadas para componentes, utilidades y flujos.

**Condiciones de aceptación**

- Ejecutar comandos definidos.
- Aprobar totalidad de pruebas ejecutadas.
- Alcanzar 80 % de líneas, funciones, ramas y sentencias.
- Registrar resultados.

**Criterios de verificación**

- CV-NF-012.01: Ejecutar npm test.
- CV-NF-012.02: Ejecutar npm run test:coverage.
- CV-NF-012.03: Comparar métricas con umbrales.
- CV-NF-012.04: Registrar resultados y fallos.

**Referencias y consideraciones:** TESTING.md, package.json, vite.config.js y archivos de pruebas

</td>
</tr>
</table>

## 5. Verificación y trazabilidad

Registrar condiciones de evaluación, indicadores, evidencias y estado de cumplimiento. Relacionar incumplimientos con incidencias o limitaciones. La matriz de trazabilidad vinculará requisitos, historias de usuario y casos de prueba.
