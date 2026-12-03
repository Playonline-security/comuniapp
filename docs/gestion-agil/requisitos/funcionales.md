# Especificación de requisitos funcionales

**Proyecto:** ComuniApp – Red de Servicios Comunitarios  
**Periodo:** 2026-2  
**Versión:** 1.0  
**Identificador:** ERS-RQF

## 1. Propósito

Definir el comportamiento funcional de la plataforma para residentes y emprendedores de Mistrató. La aplicación opera con almacenamiento y autenticación locales, sin backend ni sincronización remota.

## 2. Convenciones

RQF identifica requisitos funcionales; M identifica módulos; CV identifica criterios de verificación. La prioridad alta corresponde a funciones esenciales y la media a funciones complementarias.

## 3. Catálogo de requisitos

| Código | Requisito | Módulo | Prioridad |
|---|---|---|---|
| [RQF-001](#rqf-001---registro-de-usuarios) | Registro de usuarios | M01 | Alta |
| [RQF-002](#rqf-002---inicio-de-sesión) | Inicio de sesión | M01 | Alta |
| [RQF-003](#rqf-003---cierre-de-sesión) | Cierre de sesión | M01 | Alta |
| [RQF-004](#rqf-004---control-de-acceso-según-rol) | Control de acceso según rol | M01 | Alta |
| [RQF-005](#rqf-005---visualización-del-catálogo) | Visualización del catálogo | M02 | Alta |
| [RQF-006](#rqf-006---búsqueda-de-servicios) | Búsqueda de servicios | M02 | Alta |
| [RQF-007](#rqf-007---filtrado-y-ordenamiento) | Filtrado y ordenamiento | M02 | Alta |
| [RQF-008](#rqf-008---consulta-detallada-de-servicios) | Consulta detallada de servicios | M03 | Alta |
| [RQF-009](#rqf-009---consulta-de-medios-de-contacto) | Consulta de medios de contacto | M03 | Alta |
| [RQF-010](#rqf-010---consulta-de-publicaciones-propias) | Consulta de publicaciones propias | M04 | Alta |
| [RQF-011](#rqf-011---creación-de-publicaciones) | Creación de publicaciones | M04 | Alta |
| [RQF-012](#rqf-012---edición-de-publicaciones) | Edición de publicaciones | M04 | Alta |
| [RQF-013](#rqf-013---eliminación-de-publicaciones) | Eliminación de publicaciones | M04 | Alta |
| [RQF-014](#rqf-014---registro-de-reseñas-y-calificaciones) | Registro de reseñas y calificaciones | M05 | Media |
| [RQF-015](#rqf-015---consulta-de-reseñas-y-calificaciones) | Consulta de reseñas y calificaciones | M05 | Media |
| [RQF-016](#rqf-016---gestión-del-perfil-de-usuario) | Gestión del perfil de usuario | M06 | Media |
| [RQF-017](#rqf-017---persistencia-local-de-información) | Persistencia local de información | M07 | Alta |
| [RQF-018](#rqf-018---validaciones-y-retroalimentación) | Validaciones y retroalimentación | M07 | Alta |

## 4. Especificación de requisitos

<table>
<tr>
<td>

### RQF-001 - Registro de usuarios

| Campo | Valor |
|---|---|
| Módulo | M01 |
| Actores | Residente y emprendedor |
| Prioridad | Alta |
| Precondición | Sin sesión activa. |
| Postcondición | Cuenta creada y sesión iniciada. |

**Descripción**

Crear una cuenta mediante nombre, correo, contraseña, confirmación y rol.

**Reglas de negocio**

- Nombre obligatorio y correo válido y único.
- Contraseña de al menos seis caracteres y confirmación coincidente.
- Seleccionar residente o emprendedor.

**Criterios de verificación**

- CV-001.01: Registrar una cuenta válida y comprobar acceso a inicio.
- CV-001.02: Rechazar correo duplicado.
- CV-001.03: Rechazar campos inválidos o vacíos.
- CV-001.04: Rechazar contraseñas no coincidentes.

**Referencias técnicas:** AuthContext, RegisterView.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-002 - Inicio de sesión

| Campo | Valor |
|---|---|
| Módulo | M01 |
| Actores | Residente y emprendedor |
| Prioridad | Alta |
| Precondición | Cuenta existente. |
| Postcondición | Sesión activa. |

**Descripción**

Acceder mediante credenciales registradas.

**Reglas de negocio**

- Correo comparado sin distinguir mayúsculas.
- Credenciales válidas y campos obligatorios.

**Criterios de verificación**

- CV-002.01: Acceder con credenciales válidas.
- CV-002.02: Rechazar credenciales incorrectas.
- CV-002.03: Rechazar campos vacíos.

**Referencias técnicas:** AuthContext, LoginView.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-003 - Cierre de sesión

| Campo | Valor |
|---|---|
| Módulo | M01 |
| Actores | Usuario autenticado |
| Prioridad | Alta |
| Precondición | Sesión activa. |
| Postcondición | Sesión eliminada y retorno a bienvenida. |

**Descripción**

Finalizar la sesión activa.

**Reglas de negocio**

- Eliminar sesión local sin eliminar cuentas.

**Criterios de verificación**

- CV-003.01: Cerrar sesión.
- CV-003.02: Comprobar retorno a bienvenida.
- CV-003.03: Intentar acceder a una ruta protegida.

**Referencias técnicas:** AuthContext, Navbar.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-004 - Control de acceso según rol

| Campo | Valor |
|---|---|
| Módulo | M01 |
| Actores | Visitante, residente y emprendedor |
| Prioridad | Alta |
| Precondición | Ruta solicitada. |
| Postcondición | Acceso permitido o redirección. |

**Descripción**

Restringir vistas y operaciones según sesión y rol.

**Reglas de negocio**

- Catálogo y perfil requieren sesión.
- Administración de publicaciones exclusiva del emprendedor.
- Detalle accesible sin sesión; control ejecutado en cliente.

**Criterios de verificación**

- CV-004.01: Acceder sin sesión a ruta protegida.
- CV-004.02: Intentar administración como residente.
- CV-004.03: Acceder al detalle sin sesión.

**Referencias técnicas:** AppRoutes, ProtectedRoute.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-005 - Visualización del catálogo

| Campo | Valor |
|---|---|
| Módulo | M02 |
| Actores | Residente y emprendedor |
| Prioridad | Alta |
| Precondición | Sesión activa. |
| Postcondición | Catálogo visible. |

**Descripción**

Consultar publicaciones mediante tarjetas.

**Reglas de negocio**

- Mostrar imagen, título, precio, emprendedor y valoración.
- Precio en COP; tarjetas enlazadas al detalle.

**Criterios de verificación**

- CV-005.01: Comprobar información de tarjetas.
- CV-005.02: Comprobar formato monetario.
- CV-005.03: Abrir detalle desde tarjeta.

**Referencias técnicas:** HomeView, ServiceCard.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-006 - Búsqueda de servicios

| Campo | Valor |
|---|---|
| Módulo | M02 |
| Actores | Residente y emprendedor |
| Prioridad | Alta |
| Precondición | Catálogo disponible. |
| Postcondición | Resultados actualizados. |

**Descripción**

Localizar servicios por texto.

**Reglas de negocio**

- Buscar título, descripción y nombre del emprendedor sin distinguir mayúsculas.
- Combinar búsqueda con filtros.

**Criterios de verificación**

- CV-006.01: Buscar por título.
- CV-006.02: Buscar por descripción o emprendedor.
- CV-006.03: Combinar búsqueda y filtro.
- CV-006.04: Comprobar estado sin resultados y limpiar búsqueda.

**Referencias técnicas:** HomeView, serviceHelpers.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-007 - Filtrado y ordenamiento

| Campo | Valor |
|---|---|
| Módulo | M02 |
| Actores | Residente y emprendedor |
| Prioridad | Alta |
| Precondición | Catálogo disponible. |
| Postcondición | Resultados organizados. |

**Descripción**

Organizar el catálogo por categoría y criterios de orden.

**Reglas de negocio**

- Categoría específica o todas.
- Orden por nombre y precio ascendente o descendente, y valoración descendente.

**Criterios de verificación**

- CV-007.01: Filtrar categoría.
- CV-007.02: Ordenar por nombre.
- CV-007.03: Ordenar por precio y valoración.
- CV-007.04: Combinar filtro y búsqueda.

**Referencias técnicas:** HomeView, serviceHelpers.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-008 - Consulta detallada de servicios

| Campo | Valor |
|---|---|
| Módulo | M03 |
| Actores | Visitante, residente y emprendedor |
| Prioridad | Alta |
| Precondición | Identificador de servicio. |
| Postcondición | Detalle o mensaje de inexistencia. |

**Descripción**

Consultar información ampliada de una publicación.

**Reglas de negocio**

- Mostrar imagen, descripción, precio, datos de atención y emprendedor según disponibilidad.

**Criterios de verificación**

- CV-008.01: Abrir detalle válido.
- CV-008.02: Comprobar información esencial.
- CV-008.03: Consultar identificador inexistente.
- CV-008.04: Comprobar navegación de retorno.

**Referencias técnicas:** ServiceDetailView, ImageGallery.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-009 - Consulta de medios de contacto

| Campo | Valor |
|---|---|
| Módulo | M03 |
| Actores | Visitante, residente y emprendedor |
| Prioridad | Alta |
| Precondición | Servicio existente. |
| Postcondición | Modal de contacto o aviso. |

**Descripción**

Consultar medios de contacto del proveedor.

**Reglas de negocio**

- Mostrar teléfono y WhatsApp según disponibilidad.
- WhatsApp enlazado cuando hay número válido; redes sociales informativas.
- Avisar cuando no hay teléfono ni WhatsApp.

**Criterios de verificación**

- CV-009.01: Abrir contacto disponible.
- CV-009.02: Comprobar enlace WhatsApp.
- CV-009.03: Comprobar información de redes sociales.
- CV-009.04: Evaluar ausencia de contacto.

**Referencias técnicas:** ContactModal, ServiceDetailView.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-010 - Consulta de publicaciones propias

| Campo | Valor |
|---|---|
| Módulo | M04 |
| Actores | Emprendedor |
| Prioridad | Alta |
| Precondición | Sesión de emprendedor. |
| Postcondición | Panel de publicaciones propias. |

**Descripción**

Consultar y administrar publicaciones propias.

**Reglas de negocio**

- Mostrar únicamente registros del propietario.
- Ofrecer acciones de creación, edición y eliminación.

**Criterios de verificación**

- CV-010.01: Consultar publicaciones propias.
- CV-010.02: Comprobar exclusión de publicaciones ajenas.
- CV-010.03: Comprobar acciones disponibles.

**Referencias técnicas:** EntrepreneurDashboardView.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-011 - Creación de publicaciones

| Campo | Valor |
|---|---|
| Módulo | M04 |
| Actores | Emprendedor |
| Prioridad | Alta |
| Precondición | Sesión de emprendedor. |
| Postcondición | Publicación asociada al propietario. |

**Descripción**

Registrar una publicación de producto o servicio.

**Reglas de negocio**

- Título de 3 a 100 caracteres; descripción de 10 a 500.
- Precio positivo, categoría y una imagen obligatoria.
- Horario y dirección opcionales; al menos una modalidad de atención.

**Criterios de verificación**

- CV-011.01: Crear publicación válida.
- CV-011.02: Rechazar datos inválidos.
- CV-011.03: Comprobar restricción de imagen.
- CV-011.04: Comprobar propietario y aparición en catálogo.

**Referencias técnicas:** ServiceForm, ServiceContext, validators.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-012 - Edición de publicaciones

| Campo | Valor |
|---|---|
| Módulo | M04 |
| Actores | Emprendedor |
| Prioridad | Alta |
| Precondición | Publicación propia existente. |
| Postcondición | Registro actualizado. |

**Descripción**

Modificar una publicación propia.

**Reglas de negocio**

- Precargar datos y mantener validaciones.
- Restringir edición a propietario; conservar identidad del registro.

**Criterios de verificación**

- CV-012.01: Abrir formulario precargado.
- CV-012.02: Guardar cambios válidos.
- CV-012.03: Rechazar datos inválidos.
- CV-012.04: Comprobar que no se duplica el registro.

**Referencias técnicas:** ServiceFormView, ServiceContext.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-013 - Eliminación de publicaciones

| Campo | Valor |
|---|---|
| Módulo | M04 |
| Actores | Emprendedor |
| Prioridad | Alta |
| Precondición | Publicación propia existente. |
| Postcondición | Registro eliminado o conservado al cancelar. |

**Descripción**

Eliminar una publicación propia previa confirmación.

**Reglas de negocio**

- Solo propietario; solicitar confirmación.

**Criterios de verificación**

- CV-013.01: Abrir confirmación.
- CV-013.02: Cancelar y conservar registro.
- CV-013.03: Confirmar eliminación.
- CV-013.04: Comprobar ausencia en catálogo y panel.

**Referencias técnicas:** EntrepreneurDashboardView, ServiceContext.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-014 - Registro de reseñas y calificaciones

| Campo | Valor |
|---|---|
| Módulo | M05 |
| Actores | Residente y emprendedor |
| Prioridad | Media |
| Precondición | Sesión activa y servicio ajeno. |
| Postcondición | Reseña asociada al servicio y usuario. |

**Descripción**

Valorar servicios y registrar comentarios.

**Reglas de negocio**

- Calificación entera de 1 a 5.
- Comentario de 10 a 500 caracteres.
- No valorar publicaciones propias.

**Criterios de verificación**

- CV-014.01: Registrar reseña válida.
- CV-014.02: Rechazar calificación inválida.
- CV-014.03: Rechazar comentario inválido.
- CV-014.04: Impedir reseña propia.
- CV-014.05: Comprobar asociación de reseña.

**Referencias técnicas:** ReviewForm, ServiceContext.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-015 - Consulta de reseñas y calificaciones

| Campo | Valor |
|---|---|
| Módulo | M05 |
| Actores | Visitante, residente y emprendedor |
| Prioridad | Media |
| Precondición | Servicio existente. |
| Postcondición | Reseñas y promedio visibles. |

**Descripción**

Consultar comentarios y valoración agregada.

**Reglas de negocio**

- Promedio redondeado a un decimal.
- Actualizar valoración tras nueva reseña; contemplar ausencia de reseñas.

**Criterios de verificación**

- CV-015.01: Consultar reseñas existentes.
- CV-015.02: Comprobar promedio.
- CV-015.03: Comprobar actualización.
- CV-015.04: Evaluar servicio sin reseñas.

**Referencias técnicas:** ReviewList, RatingStars, serviceHelpers.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-016 - Gestión del perfil de usuario

| Campo | Valor |
|---|---|
| Módulo | M06 |
| Actores | Residente y emprendedor |
| Prioridad | Media |
| Precondición | Sesión activa. |
| Postcondición | Perfil actualizado. |

**Descripción**

Actualizar información del perfil.

**Reglas de negocio**

- Nombre obligatorio y correo de solo lectura.
- Permitir teléfono, biografía, foto y redes sociales.
- Permitir nombre comercial al emprendedor.

**Criterios de verificación**

- CV-016.01: Actualizar nombre y datos personales.
- CV-016.02: Comprobar correo no editable.
- CV-016.03: Actualizar foto.
- CV-016.04: Actualizar contacto y redes.
- CV-016.05: Comprobar nombre comercial según rol.

**Referencias técnicas:** ProfileEditView, AuthContext.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-017 - Persistencia local de información

| Campo | Valor |
|---|---|
| Módulo | M07 |
| Actores | Residente y emprendedor |
| Prioridad | Alta |
| Precondición | Almacenamiento disponible. |
| Postcondición | Datos recuperables en el mismo navegador y origen. |

**Descripción**

Conservar información mediante almacenamiento local.

**Reglas de negocio**

- Persistir cuentas, sesión, perfiles, publicaciones y reseñas.
- No existe sincronización entre dispositivos; eliminar almacenamiento implica pérdida de datos.

**Criterios de verificación**

- CV-017.01: Recargar y recuperar cuenta y sesión.
- CV-017.02: Recuperar perfil.
- CV-017.03: Recuperar publicaciones.
- CV-017.04: Recuperar reseñas.

**Referencias técnicas:** useLocalStorage, storage.

</td>
</tr>
</table>

<table>
<tr>
<td>

### RQF-018 - Validaciones y retroalimentación

| Campo | Valor |
|---|---|
| Módulo | M07 |
| Actores | Residente y emprendedor |
| Prioridad | Alta |
| Precondición | Operación interactiva. |
| Postcondición | Resultado o mensaje identificable. |

**Descripción**

Validar entradas y comunicar resultados.

**Reglas de negocio**

- Aplicar reglas de campos según requisito.
- Aceptar archivos de imagen según tipo MIME.
- Comunicar éxito, error y estados de búsqueda y filtrado.

**Criterios de verificación**

- CV-018.01: Evaluar campos obligatorios y formatos.
- CV-018.02: Rechazar archivo no admitido.
- CV-018.03: Comprobar confirmaciones de operaciones.
- CV-018.04: Comprobar actualización visual de resultados.

**Referencias técnicas:** validators, ToastContext, ServiceForm.

</td>
</tr>
</table>

## 5. Verificación y trazabilidad

Los criterios establecen comprobaciones previstas, no resultados de ejecución. La matriz de trazabilidad relacionará requisitos, historias de usuario, casos de prueba e incidencias.
