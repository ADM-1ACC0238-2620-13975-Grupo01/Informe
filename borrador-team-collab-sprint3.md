# Borrador: Team Collaboration Insights del Sprint 3

> **Esto es un prototipo para que cada integrante lo edite.** La columna «Contribución» sale de las tareas que cada uno tiene asignadas en el Sprint Backlog 3 (sección 4.2.3.3). Las columnas «Evidencia» y «Reflexión» son un punto de partida: **reescríbelas con lo que hiciste de verdad, en tus palabras**. Lo que no hiciste o no puedes demostrar, bórralo.
>
> Cuando el texto esté listo, se pega en `markdown/content/chapter-4/4-2-3-Sprint3.md`, en la sección 4.2.3.9, reemplazando la tabla de «Pendiente de completar por el equipo». Luego se ejecuta `python generar_reporte_completo.py`.

## Cómo editar tu fila (3 pasos)

1. **Contribución:** deja las tareas de tu fila que sí hiciste y corrige la descripción. Si hiciste algo que no está en la tabla, agrégalo.
2. **Evidencia:** pon lo que se puede comprobar: números de tarea, commits o ramas (`git log --author=<tu usuario>`), capturas, pull requests o el enlace al archivo. Si no tienes commits, di qué otra evidencia hay (capturas, documentos, reuniones).
3. **Reflexión:** 3 o 4 frases en primera persona. Responde: *¿qué aprendí?, ¿qué me costó?, ¿qué haría distinto?* Las ideas de abajo salen del proyecto, úsalas solo si te pasó.

## Tabla (formato final)

| Integrante | Productos / aspectos | Contribución en el sprint | Evidencia | Reflexión |
|---|---|---|---|---|
| Sebastian Martin Beingolea Montalvo | Backend; despliegue | Backend: consentimiento veterinario con sus estados (Pending, Accepted, Rejected y Revoked), claves de idempotencia para no duplicar operaciones y versiones de los registros con ETag e If-Match, con sus migraciones. Tiene asignadas también la protección de las credenciales y los datos, el redespliegue en Render y la corrección de registros sanitarios (US-018), que sigue pendiente. | Tareas T-062, T-063, T-064, T-078, T-079 y T-080. Commits: pendiente de completar. | [Escribe 3 o 4 frases sobre lo que aprendiste en el backend. Ver ideas abajo.] |
| Josep Eliu Melgarejo Quiroz | Android; Flutter (veterinario); documentación | Android: una clave de idempotencia por operación guardada en la cola, pantalla de consentimiento del ganadero y resolución de conflictos con diálogo de tres salidas. Flutter: inicio del veterinario, pacientes e historial clínico. Documentó el Sprint 3 en el informe. | Tareas T-065, T-066, T-067, T-076 y T-084. Commits: pendiente de completar. | [Escribe 3 o 4 frases sobre lo que aprendiste.] |
| Saul Ortega Muñoz | Android (recordatorios); Flutter | Android: recordatorios locales con WorkManager a las 08:00 y permiso de notificaciones. Flutter: base local con drift, cola de operaciones con conflictos, navegación por rol, pagos con Stripe y escáner QR. | Tareas T-068, T-077, T-081 y T-086. Commits: pendiente de completar. | [Escribe 3 o 4 frases sobre lo que aprendiste.] |
| Luciana Celeste Sanchez Silva | UX/UI; Android; Flutter | Android: acciones de atender, reprogramar y cancelar una actividad, próximo control como actividad, contraste WCAG AA y nombres accesibles. Flutter: fincas, corrales y animales (lista, formulario, lote y foto), finanzas, analíticas y dispositivos. | Tareas T-069, T-070, T-071, T-072, T-082 y T-085. Commits: pendiente de completar. | [Escribe 3 o 4 frases sobre lo que aprendiste.] |
| Giuseppe Villanueva Rodriguez | Testing; Flutter; documentación y despliegue | Android: revisión de accesibilidad documentada, pruebas de integración con servidor falso y pruebas de interfaz de punta a punta. Flutter: sanidad, actividades y recordatorios, envío en segundo plano, accesibilidad, pruebas automáticas y la versión 1.1.0. | Tareas T-073, T-074, T-075, T-083, T-087 y T-088. Commits: pendiente de completar. | [Escribe 3 o 4 frases sobre lo que aprendiste.] |

## Ideas para la columna «Reflexión»

Son lecciones reales del proyecto en este sprint. Elige las que te tocaron y cuéntalas con tus palabras:

- **Backend (Sebastian):** un reintento sin clave de idempotencia puede duplicar un registro; con una clave por operación el servidor responde lo mismo la segunda vez. Para detectar ediciones simultáneas, el servidor compara la versión que llega en `If-Match` con la actual y, si no coinciden, responde 412 con la copia vigente. Las migraciones se aplican al iniciar el servicio en Render.
- **Android (Josep):** la clave se crea antes del primer intento y se conserva en la cola, de modo que no cambia entre reintentos. El diálogo de conflicto muestra lo que difiere y deja elegir. Reproducir los flujos en el emulador descubrió defectos que las pruebas unitarias no veían.
- **Notificaciones (Saul):** WorkManager no garantiza la hora exacta; en Flutter la persistencia local con drift obligó a pensar qué se encola sin conexión y qué no. Si dos procesos abren la misma base de SQLite, aparece «database is locked».
- **Accesibilidad (Luciana):** el verde principal sobre crema tenía contraste de 3,46:1 y hubo que oscurecer el verde de los textos pequeños (5,7:1) para llegar a WCAG AA. Con el texto al 200 % algunas filas se desbordan.
- **Pruebas y despliegue (Giuseppe):** una prueba de integración con un servidor falso que sigue las reglas del API detecta errores que las unitarias no ven. Hay que comprobar que la actualización de la app conserva la sesión y la cola pendiente.

## Antes de pegarlo en el informe

- [ ] Cada integrante revisó su fila y quitó lo que no hizo.
- [ ] La columna «Evidencia» tiene algo que se pueda comprobar.
- [ ] La columna «Reflexión» está en primera persona y sin corchetes.
- [ ] Se completaron los commits por producto si se quieren citar (`git log --author=...`).
- [ ] Se eliminó este archivo o se dejó fuera de `markdown/content/` (el generador falla si hay `.md` sin incluir ahí).
