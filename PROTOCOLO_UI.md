# Protocolo visual y UX de OrtoSistema v2

## Principio

La interfaz debe verse moderna, densa pero legible, y caber completa al **100 % de zoom** en una pantalla de escritorio. La navegación nunca debe dejar un vacío: entre secciones se muestra un **skeleton** ligero mientras se redibuja la página.

---

## 1. Tokens y medidas compactas

El bloque final de `static/index.html` (`Sistema visual 2026`) manda sobre el CSS anterior y define:

- `--side-w: 224px` (sidebar).
- `--top-h: 52px` (barra superior y sticky de la cabecera del paciente).
- Body: `13.5px / 1.45`.
- Inputs y botones: `min-height: 36px`.
- Tablas: celdas `8px`, fuente `12.5px`.
- Tarjetas: padding `14px 16px`, radio `12px`.
- `.pg`: `padding: 14px 20px 40px`, sin ancho máximo (aprovecha todo el main).

**Regla:** cualquier ajuste visual nuevo se agrega al bloque final, no se dispersa entre las reglas antiguas.

---

## 2. Skeleton de transición

- `skelOn()` crea `#skelLayer` en `document.body` antes de redibujar y registra `dataset.inicio`.
- `go()` lo activa solo cuando cambia de módulo.
- `draw()` siempre llama a `skelOff()` al terminar; el overlay permanece visible al menos `SKEL_MIN = 180 ms` y luego se desvanece en 220 ms. Así el skeleton sí se ve aunque `draw()` sea síncrono.
- El DOM se actualiza de forma síncrona: ningún código posterior a `go()` necesita esperar.
- Con `prefers-reduced-motion: reduce`, el skeleton no se muestra.
- El marcador inicial de carga ya es un skeleton, no el texto «Cargando…».

**Prohibido:** hacer `draw()` asíncrono dentro de `go()`. Varios flujos consultan el DOM inmediatamente después de navegar.

### Navegación dentro del perfil del paciente

- `vExp()` genera la cabecera del paciente y un contenedor estable `#xpZone` con pestañas, descripción, contenido y botones Anterior/Siguiente.
- Al cambiar de `p-<id>-<tab>` a otra pestaña **del mismo paciente**, `go()` llama a `actualizarExpTab()` y reemplaza solo `#xpZone`. **No se llama a `draw()`**, por lo que no se redibujan sidebar, barra superior ni la ficha del paciente.
- `skelTabPulse()` muestra un skeleton local dentro de `#xpZone` durante 180 ms + 220 ms de fade. Nunca tapa la cabecera.
- Las pestañas del expediente son píldoras (`border-radius:999px`) dentro de un marco de esquinas redondeadas pero **menos ovalado** (`border-radius:14px`); el estado activo usa un azul ligeramente atenuado y transiciones suaves de fondo, borde y sombra para identificar la sección actual.
- Si el usuario está desplazado por debajo de las pestañas, se hace scroll suave al inicio de `#xpZone`; si ya está arriba, se conserva la posición.
- Cambiar a otro paciente o usar la barra lateral sigue usando `draw()` completo.
- La cabecera puede verificarse comparando el nodo `.card.ph` antes y después: debe ser el mismo elemento (`isSameNode === true`).

### Barra de paciente activo y acciones de Pacientes

- `banner()` genera `.ab` con `data-pid="<id>"`.
- Al navegar entre módulos con el **mismo paciente activo**, `go()` llama a `draw({keepChrome:true})`: se conservan los nodos `.top` y `.ab` y solo se sustituye `.pg`. El skeleton es local sobre `.pg`, no global.
- Cualquier cambio de datos llama a `draw()` sin opciones, por lo que la barra se regenera y refleja alergias, atención, autorización, etc.
- En la lista de Pacientes, las acciones `Activar/Activo`, `Abrir expediente` y `Eliminar` son botones `.icb` icon-only dentro de `.acts-pac` (`inline-flex`, `flex-wrap:nowrap`), con `data-tip` y `aria-label`. Así permanecen alineados aunque cambie el ancho de las columnas.
- En el Resumen del expediente, `Editar datos del paciente` (lápiz) y `Editar antecedentes` (portapapeles) también son `.icb` icon-only dentro de `.acts-edit`, conservando `data-a="epac:<id>"` y `data-a="ant"`.

### Estados médicos y ruta clínica

- `EA` amplía la atención con estados médicos: `Evaluación completada`, `Estudios indicados`, `Estudios revisados`, `Diagnóstico definido`, `Tratamiento indicado`, `En tratamiento`, `Cirugía programada`, `Postoperatorio`, `Órtesis indicada`, `En rehabilitación` y `En control`. Se guardan en `estado_atencion`; no requieren migración.
- `TA` define transiciones válidas desde cada estado. `NEXT`/`NL` se mantienen para los botones rápidos de la agenda.
- `ETAPAS` y `FLUJO` derivan la etapa del proceso, la sección sugerida y el texto de ayuda desde `p.ea`. **No se guarda un campo nuevo**: los registros antiguas siguen funcionando.
- El stepper de seguimiento (`rutaHtml`) y sus botones «Ir a …» se retiraron de `#xpZone`: el proceso se muestra únicamente con `barraProceso(p)` en la cabecera del paciente. La pestaña sugerida conserva la clase `sug`.
- `barraProceso(p)` dibuja la barra de avance del perfil: nueve segmentos, etapa actual resaltada, nombre de la etapa y «Proceso N de 9». Se muestra en la cabecera del paciente (`.card.ph` → `.ph-proc`), debajo de `.ph-head`; la tarjeta «Estado del paciente» conserva solo el chip de atención, el texto de la ruta, el último cambio y la tabla de autorización. `.ph-proc .proc` ocupa todo el ancho disponible.
- Al guardar un registro, `avanzarProceso()` aplica el protocolo automático con el mapa `AUTO_ETAPA`: evaluación → «Evaluación completada», estudio indicado → «Estudios indicados», estudio revisado → «Estudios revisados», diagnóstico → «Diagnóstico definido», receta/procedimientos → «Tratamiento indicado», cirugía → «Cirugía programada» (omite canceladas), órtesis → «Órtesis indicada», sesión/PROM → «En rehabilitación». El avance es **solo hacia adelante** (nunca retrocede), registra una entrada en `historial` y persiste con `editarK("P",p)`; no requiere «Cambiar estado».
- `aplicarAvance()` decide en memoria y `avanzarProceso()` guarda; la barra del encabezado se refresca con `actualizarBarraProceso()` cuando la navegación por pestañas no redibuja la cabecera.
- `banner()` y `listaP()` muestran la etapa actual. Tras guardar `fEst()` se llama a `draw()` completo para que cabecera y barra se actualicen; la navegación por pestañas sigue siendo parcial.

### Flujo continuo del consultorio

- `PASOS_CLINICOS` define el orden de trabajo: Citas → Evaluación → Estudios → Diagnóstico → Recetas → Procedimientos → Rehabilitación → Documentos.
- Con un paciente activo, las flechas **Anterior/Siguiente** del banner usan `tabDeRuta()` y `ETAPA_TAB` para continuar desde la pestaña o etapa actual; sin paciente activo siguen recorriendo los módulos. El `title` de cada flecha anuncia el destino.
- Al guardar, el sistema conduce al siguiente paso sin añadir botones debajo de la ficha: el diagnóstico pasa a Recetas; la receta a Procedimientos; la cirugía, los procedimientos y la órtesis sugieren Rehabilitación; la sesión/PROM sugiere Citas de seguimiento; la cita nueva sugiere la Evaluación. Las sugerencias son avisos clicables (`sugerirPaso`/`continuarProceso`), no un stepper.
- Marcar un estudio como revisado sugiere el Diagnóstico; cambiar el estado de atención desde «Cambiar estado» también sugiere la pestaña de la nueva etapa.
- Los botones «Anterior/Siguiente» del expediente conservan su recorrido por todas las subpestañas visibles; no se reintroduce el stepper ni los botones «Ir a …».

---

## 2.1 Reorganización en 7 módulos (menú y expediente)

El menú lateral y las pestañas del expediente comparten el mismo esquema de 7 módulos. No se eliminaron rutas ni datos: las claves antiguas siguen resolviendo.

| Módulo | Menú lateral (`NAV_GROUPS`) | Pestañas del paciente (`TAB_GROUPS`) |
|---|---|---|
| Paciente | Pacientes · Nuevo paciente · Datos generales | `datos` |
| Expediente | Historia clínica | `historia` (`resumen`) |
| Examen Ortopédico | Evaluación médica · Evaluación física y clínica · Estudios e imágenes | `examen` (`evaluacion`, `estudios`, `clinica`) |
| Diagnóstico | Diagnóstico CIE-10 | `diagnostico` |
| Tratamiento | Recetas · Procedimientos · Órtesis · Rehabilitación · Quirófano | `tratamiento` (`recetas`, `procedimientos`, `ortasis`, `rehab`, `citas`) |
| Documentos | Documentos · Referimientos · Recetas e informes | `docs` (`documentos`, `gestion`) |
| Administración | Agenda · Estadísticas · Usuarios · Funciones · Seguridad · WhatsApp · Autorizaciones · Facturación | — |

**Menú lateral**

- `NAV_GROUPS` define los 7 grupos; cada grupo es plegable (`data-a="navg:<clave>"`) y su encabezado usa `.navgrp`/`.nav-chev`.
- El estado abierto/cerrado vive en `S.nav` (por grupo). El grupo activo se abre solo (`navGroupActive()`), y `navg` re-renderiza **solo `#side`** sin redibujar la página ni navegar.
- La agrupación es solo de presentación: se mantienen `M`, `AD`, `MOD` y las claves de permisos. Estudios, Quirófano, Autorizaciones y Facturación siguen accesibles dentro de sus grupos.
- Los enlaces a pestañas del paciente usan `data-a="pt:<tab>"`; si no hay paciente activo, avisan y abren la lista de Pacientes.

**Pestañas del expediente**

- `TAB_GROUPS` agrupa las subpestañas; `resolverTab()` traduce una clave (grupo o subpestaña antigua) a `{group, sub}`.
- Cada grupo recuerda la última subpestaña vista en `S.xpSub[grupo]`. Las claves antiguas (`p-<id>-resumen`, `-estudios`, `-ortasis`, …) siguen funcionando y abren el grupo correcto con la subpestaña resaltada.
- `tabVisible()`/`primerTabVisible()`/`grupoCount()` son conscientes de grupos y permisos; al cambiar de pestaña dentro del paciente se refresca solo `#xpZone` y `#side` (para el estado activo del menú), sin redibujar la cabecera.
- Nuevos grupos válidos de ruta: `p-<id>-datos`, `-historia`, `-examen`, `-diagnostico`, `-tratamiento`, `-docs`.
- La pestaña Diagnóstico (`B2.diagnostico`) permite CIE-10 o texto libre y guarda con `guardarDiagnostico()` (botón `data-a="dxsave:<id>"`, con `.cargando` y sin doble envío), avanzando el proceso con `aplicarAvance(p,"diagnostico",…)` y `editarK("P",p)`.

---

## 3. Correcciones aplicadas

- Se eliminaron `@keyframes` duplicados (`fadeInUp`, `slideInLeft`, `scaleIn`, `shimmer`, `pulse`, `bounceIn`).
- Se unificaron las definiciones duplicadas de `.nav-ic` y del fondo de `.lg`.
- Se redujo la animación de entrada de 1 s a 280 ms para evitar sensación de lentitud.
- Los tooltips de `.icb` usan `display:none` fuera de `:hover`/`:focus-visible`, por lo que no generan scroll horizontal; al mostrarse usan `tipIn` y texto con salto de línea.
- `.pcell` recorta los nombres largos de pacientes con elipsis para no empujar el ancho de la tabla.
- `iconize()` convierte en icono X todo botón cuyo texto sea exactamente «Cancelar» o «Cerrar» (tooltip «Cerrar» y hover rojo). No toca «Cancelar cita», «Cerrar paciente» ni «Cerrar sesión».
- Los modales que no traen ningún cierre reciben un `.mdclose` flotante en la esquina superior derecha; `.md.has-close` reserva el espacio para que no tape el título.
- Todo botón cuyo texto empiece por «Guardar» muestra `.cargando` (giro, `aria-busy`, sin doble envío). El estado se retira al aparecer un aviso, al cambiar un error de validación, al cerrarse el modal o tras 15 s de respaldo.
- `iconize()` convierte en icono con tooltip las acciones exactas «Editar», «Eliminar/Borrar/Quitar», «Verificar», «Descargar», «Quitar/Cancelar verificación», «Ver», «Ver/Imprimir», «Imprimir», «Imprimir/Enviar» y «Cancelar cita». Por seguridad conservan su texto «Eliminar definitivamente», «Eliminar seleccionados», «Eliminar registro», «Cerrar paciente», «Cerrar sesión» y «Cancelar cita» dentro del pie de un modal. Los iconos de fila miden 30 px; los de modal, 34 px.
- El catálogo de facturación usa `data-a="ep"`/`ep:<i>`; su acción quedó restaurada a `fProc` (antes la sobrescribía por error `fEditPac`).
- Los formularios de datos del paciente («Nuevo paciente» y «Editar datos del paciente») usan `.fg.fgstack`: etiqueta y campo en `display:block`, etiqueta con separación de `3.5px` y fecha de nacimiento en tres columnas flexibles para que ningún campo invada al vecino.

---

## 4. Verificación obligatoria

Después de cualquier cambio visual:

1. Abrir con `?v=<nuevo>` y entrar como `admin`.
2. Comprobar que no hay scroll horizontal: `document.documentElement.scrollWidth === innerWidth`.
3. Medir sidebar ≈ `224px` y barra superior ≈ `52px`.
4. Navegar entre módulos: debe aparecer el skeleton completo ~180 ms + 220 ms y desaparecer sin dejar capa.
5. Navegar entre pestañas del mismo paciente: `#xpZone` cambia, pero `.card.ph` sigue siendo el mismo nodo; solo aparece `#xpSkel` local.
6. En Pacientes, confirmar que los tres iconos de acción siguen en una sola línea (`flex-wrap:nowrap`).
7. Navegar entre módulos con paciente activo: `.ab` debe ser el mismo nodo (`isSameNode === true`).
8. En el Resumen, confirmar que los dos iconos de edición están en una sola línea y que abren `fEditPac` y `fAnt`.
9. Cambiar el estado a «Estudios indicados»: la pestaña sugerida se marca, la barra del perfil muestra «Estudios · Proceso 3 de 9» y el banner del paciente refleja la etapa. No debe aparecer ningún stepper ni botón «Ir a …» debajo de la ficha. La barra debe estar en la cabecera del paciente, no en la tarjeta «Estado del paciente».
10. Revisar consola: cero errores.
11. Probar con `prefers-reduced-motion`: sin skeleton y sin animaciones.
12. Abrir modales con y sin cabecera de cierre: debe haber un solo icono X visible, sin botones de texto «Cancelar»/«Cerrar», y el X debe cerrar la ventana.
13. Guardar con un campo obligatorio vacío: aparece el giro, se muestra el error y el giro desaparece sin bloquear el botón.
14. En el catálogo de facturación, el icono Editar abre el procedimiento correcto y su Eliminar pide confirmación; en Documentos, Ver, Descargar, Quitar verificación y Eliminar ejecutan su acción con tooltip visible.
15. En «Nuevo paciente», comprobar que el campo Edad no se superpone con la fecha de nacimiento y que cada etiqueta queda sobre su campo; repetir en «Editar datos del paciente».
16. En el Resumen, comprobar que la barra de avance aparece en la cabecera del paciente (`.ph-proc`), con el nombre de la etapa, el número de proceso correcto («Proceso N de 9») y nueve segmentos; la tarjeta «Estado del paciente» no debe repetirla.
17. En las pestañas del expediente, confirmar que los botones conservan forma de píldora, que el marco que los contiene tiene esquinas menos ovaladas (`border-radius:14px`) y que al cambiar de sección el resaltado se desplaza con transición suave, sin saltos ni parpadeos.
18. Guardar una evaluación, un estudio, un estudio revisado, un diagnóstico, una receta, una cirugía, una órtesis o una sesión/PROM: la barra debe avanzar sola a la etapa correspondiente, sin pulsar «Cambiar estado», y nunca retroceder al guardar algo de una etapa anterior. El cambio debe quedar en el historial del paciente.
19. En el menú lateral deben verse los 7 módulos plegables; al entrar en una sección se abre solo su grupo. Pulsar un encabezado de grupo no debe navegar: solo abre/cierra sus enlaces.
20. En el expediente deben verse 6 pestañas de módulo (Paciente, Expediente, Examen Ortopédico, Diagnóstico, Tratamiento, Documentos); los grupos con varias subpestañas muestran la barra de subpestañas y recuerdan la última vista.
21. Rutas antiguas (`p-<id>-resumen`, `-estudios`, `-ortasis`) deben abrir el grupo y la subpestaña correctos. En la ruta `p-<id>-diagnostico`, el botón «Guardar diagnóstico» debe existir con `data-a="dxsave:<id>"`, mostrar giro y no permitir doble envío.
22. La paleta (Ctrl+K) debe encontrar los 7 módulos y, con paciente activo, las entradas «Paciente activo · <módulo>».
23. Facturas, recetas, constancias, licencias, pre-autorizaciones, expediente, estadísticas y recordatorios de WhatsApp deben mostrar el nombre del centro elegido al iniciar sesión, no «OrtoSistema». «OrtoSistema» se conserva solo como marca de la interfaz (barra lateral, acceso y título de la página).
24. Al agendar o editar una cita, «Tipo de cita» debe ofrecer el catálogo ampliado y «Motivo de la cita» debe sugerir las razones frecuentes sin impedir escribir una razón propia.
25. Con un paciente activo, las flechas del banner deben anunciar y abrir el paso clínico siguiente (Citas → Evaluación → Estudios → Diagnóstico → Recetas → Procedimientos → Rehabilitación → Documentos). Al guardar un diagnóstico debe abrir Recetas; al revisar un estudio, asignar procedimientos, cirugía u órtesis, o guardar una sesión/PROM, debe aparecer el aviso clicable del paso siguiente. No debe aparecer ningún stepper ni botón «Ir a …» debajo de la ficha del paciente.

---

## Historial

| Commit | Cambio |
|---|---|
| este commit | Sistema visual 2026: compactación, tokens finales, skeleton y limpieza de CSS duplicado. |
| este commit | Navegación por pestañas del paciente sin redibujar la ficha; skeleton local y tabs con estilo propio. |
| este commit | Acciones de edición icon-only en el Resumen y estados médicos con ruta clínica derivada del estado de atención. |
| este commit | Cierre universal en icono X y estado de carga con giro en los botones Guardar. |
| este commit | Acciones de fila solo con icono y tooltip; restauración del mapeo `ep` del catálogo. |
| este commit | El estado del perfil pasa a barra de avance con etapa actual y paso del proceso clínico. |
| este commit | Se retira el stepper de seguimiento y sus botones bajo la ficha; queda solo la barra de avance. |
| este commit | La barra de avance queda únicamente en la tarjeta «Estado del paciente»; se retira de la cabecera. |
| este commit | Pestañas del expediente ovaladas, con resaltado atenuado y transición suave. |
| este commit | La barra vuelve a la cabecera del paciente y el proceso avanza automáticamente al guardar cada registro (solo hacia adelante, con historial). |
| este commit | El marco de las pestañas del expediente pasa a esquinas menos ovaladas y la barra de proceso muestra «Proceso N de 9». |
| este commit | Menú lateral y expediente reorganizados en los 7 módulos (Paciente, Expediente, Examen Ortopédico, Diagnóstico, Tratamiento, Documentos, Administración), con grupos plegables, subpestañas y rutas antiguas compatibles. |
| este commit | El nombre del centro seleccionado se usa en facturas, recetas, constancias, licencias, pre-autorizaciones, expediente, estadísticas y WhatsApp; «OrtoSistema» queda como marca de la interfaz. |
| este commit | Catálogo ampliado de tipos y razones de cita, con sugerencias editables del motivo. |
| este commit | Flujo continuo del consultorio: las flechas del banner recorren la ruta clínica y cada guardado conduce o sugiere el paso siguiente (diagnóstico → recetas, estudios revisados → diagnóstico, procedimientos/órtesis/cirugía → rehabilitación, rehabilitación → seguimiento), sin stepper ni botones «Ir a …». |
