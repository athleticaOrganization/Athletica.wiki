# 1. Tercera versión (final) del Caso de Negocio


## Sección 6. Viabilidad del Proyecto

### Análisis
**¿El análisis demuestra si el proyecto es viable técnica y operativamente según la información presentada?**

Sí, el análisis demuestra viabilidad de forma sólida, especificamente:

**Viabilidad técnica:**

La arquitectura está basada en Flutter/Dart para el frontend, Django REST Framework para el backend y PostgreSQL para la persistencia, sobre un diseño cliente-servidor de tres capas bien definido. La viabilidad técnica se sostiene además en evidencia de entrega funcional real:

- El pipeline de CI/CD con GitHub Actions ejecuta dos jobs en paralelo —backend quality con Python 3.12 y frontend quality con Flutter stable— activándose automáticamente ante push o Pull Request a `main` y `dev`.
- Se implementaron herramientas de seguridad y calidad: Ruff y Bandit para el backend (linting, formateo y análisis estático de seguridad), Safety para análisis de vulnerabilidades en dependencias, y Dart Analyzer para el frontend.
- Las pruebas automáticas de integración y E2E de backend cubren funcionalidades como registro de ejercicios y asignación de rutinas por entrenador, con al menos un happy path y un flujo alternativo por funcionalidad.

**Viabilidad operativa:**

El mercado de apps de fitness en España —mercado principal de Athletica— fue valorado en USD 224.1 millones en 2024, con proyección a USD 761.4 millones para 2033 (CAGR 14.4%). El mercado latinoamericano, mercado secundario, se proyecta desde USD 0.67 mil millones a USD 6.13 mil millones para 2033 (CAGR 27.88%). Hay mercado real y creciente.

La estrategia operativa tiene además un mecanismo de apalancamiento claro: adquirir un entrenador personal equivale a adquirir entre 5 y 20 usuarios adicionales simultáneamente, convirtiendo al entrenador en el segmento de mayor palanca de crecimiento.

El análisis de riesgos identificó 14 riesgos categorizados (seguridad, técnico, legal, operativo, negocio, financiero, usabilidad, humano, datos, competencia), cada uno evaluado por probabilidad e impacto (R = P × I), con clasificación en niveles de mínimo a extremo. Esto evidencia un análisis operativo consciente.

Las pruebas de usabilidad del Entregable 4 aportan además evidencia empírica: tareas como crear un perfil, crear una rutina y visualizar rachas fueron completadas sin fricción, mientras que módulos de nutrición y gestión de grupos del coach presentaron problemas estructurales ya identificados y priorizados en historias de usuario para el siguiente sprint. Esto muestra un ciclo de mejora continua activo.

---



# 2. Resultados Pruebas de Usabilidad

Se aplicaron las 6 tareas principales definidas en el Protocolo del Sprint 2 , con los escenarios en lenguaje natural y sin revelar nombres de botones ni flujos. Las sesiones se realizaron con participantes del público objetivo definido: atletas y Entrenadores.

Al finalizar las tareas se aplicó la entrevista de cierre , recopilando observaciones sobre dificultades encontradas, confusiones con la interfaz y sugerencias de los participantes.

## Tarea 1 — Crear un perfil (Tiempo promedio: 3:20 min)

La tarea fue ejecutada correctamente por los participantes sin fricción, errores críticos ni necesidad de intervención del moderador.

Los participantes consideraron que el proceso es fácil de completar y que la información solicitada está acorde al tipo de aplicación. Sin embargo, se observó que la opción de “Registrarse” debería tener mayor visibilidad en la pantalla inicial y diferenciarse mejor de la opción de iniciar sesión. Algunos participantes sugirieron incluir un mensaje más claro como: “¿Quieres iniciar sesión o registrarte?” para orientar mejor el flujo inicial.

Hipótesis: El flujo de onboarding de una decisión por pantalla permite completarlo en menos de 5 minutos sin asistencia.

Resultado: Confirmada. La tarea fue completada sin fricción ni intervención del moderador. La estructura paso a paso resultó comprensible y el tiempo promedio se mantuvo por debajo de lo esperado.

## Tarea 2 — Registrar una sesión de entrenamiento

Al iniciar el entrenamiento, el participante quiso añadir más series pero no encontró la opción. La configuración de series no esta disponible desde la vista de iniciar el entrenamiento. 

Hipótesis: El flujo por pasos permite completar el registro en menos de 8 minutos sin asistencia, porque cada pantalla tiene una sola acción principal.

Resultado: Parcialmente completada. El flujo de registro en sí fue completado, pero la configuración de series no está disponible desde la vista de ejecución, lo que generó bloqueo.

## Tarea 3 — Crear una rutina

Cuando se inicio la creación de la rutina todo iba bien, pero al añadir un ejercicio, el participante no encontró el botón correspondiente para poder agregar los ejercicios a la rutina. Observación: el botón debe estar más cercano y visible dentro de la pantalla.

Adicionalmente, otros participantes mencionaron que una vez encontrada la opción de crear la rutina, el flujo resulta fácil e intuitivo. También percibieron como sencillo el proceso de agregar ejercicios. Durante una de las pruebas ocurrió un problema de carga relacionado con los ejercicios, lo que afectó parcialmente la experiencia.

Hipótesis: La creación de rutinas se completa en menos de 7 minutos gracias a la búsqueda rápida de ejercicios y la vista de días.

Resultado: Parcialmente completada. El flujo inicial fue correcto, pero el botón para añadir ejercicios a la rutina no fue encontrado por algunos participantes, lo que interrumpió la tarea. Sin embargo, quienes lograron identificar la acción percibieron el flujo como intuitivo y fácil de completar.

## Tarea 4 — Registrar las comidas del día (Tiempo promedio: 1:10 min)

El campo solo muestra “nombre del alimento”. El participante no encontró cómo agregar más de un alimento en la misma entrada.

No hay indicación clara de cómo ingresar la porción ni las calorías. La ausencia de esos campos impidió completar el guardado.

"¿Tiene que ser la primera? ¿Cómo pongo más de uno? No sé cómo poner la porción ni las calorías."

Otros participantes mencionaron que el flujo es fácil de encontrar y completar inicialmente, pero percibieron que ingresar toda la información manualmente para cada comida requiere demasiado esfuerzo. Sugirieron incorporar una biblioteca o base de alimentos precargados para agilizar el proceso y reducir la cantidad de información manual ingresada por el usuario.

Hipótesis: La búsqueda de alimentos es el principal punto de fricción porque la base de datos requiere nombres exactos.

Resultado: Parcialmente confirmada, pero incompleta. La fricción real fue más profunda: el formulario no permite múltiples alimentos, los campos de porción y calorías no son visibles y los principiantes no tienen el conocimiento. El problema no es solo la búsqueda, sino la arquitectura completa del módulo. Además, los participantes esperan funcionalidades más automatizadas como sugerencias o bibliotecas de alimentos.

## Tarea 5 — Gestionar grupos de entrenamiento (Tiempo promedio: 5 min)

La sección de búsqueda de atletas o grupos solo muestra rutinas creadas por usuarios, no atletas ni grupos. El coach esperaba un directorio de personas, no de contenido.

No encontró la opción para crear un grupo. El punto de entrada no es visible ni intuitivo desde el panel del coach.

No pudo ver cuántas repeticiones están haciendo los atletas del grupo; solo aparece la mejor marca. Descubrió que iniciando un entrenamiento podía modificar pesos y repeticiones, pero el camino no era intuitivo.

Otros participantes mencionaron que inicialmente es difícil y confuso crear un grupo de entrenamiento. Sugirieron incluir recomendaciones automáticas o una lista visible de usuarios disponibles dentro de la aplicación para facilitar la creación del grupo.

Una vez agregado el grupo de atletas, los entrenadores indicaron que asignar rutinas o planes de alimentación sí resulta sencillo e intuitivo.

También se mencionó que debería existir la posibilidad de acceder directamente a la información individual de cada atleta al seleccionar su nombre dentro del grupo, en lugar de visualizar únicamente información general desde el tablero principal.

Hipótesis: Los entrenadores necesitarán más de 2 pasos para navegar entre deportistas, lo que genera frustración porque no hay selector rápido.

Resultado: Confirmada. El problema fue más grave de lo anticipado: el coach no pudo crear un grupo, la búsqueda mostraba contenido incorrecto (rutinas en vez de atletas) y las repeticiones individuales no eran visibles. La hipótesis se acercó a los problemas estructurales del módulo.

## Tarea 6 — Visualizar las rachas de entrenamiento (Tiempo promedio: -30 s)

La tarea fue ejecutada correctamente por los participantes sin fricción, errores críticos ni necesidad de intervención del moderador.

Algunos participantes esperaban encontrar la información principal de la racha en la parte superior derecha de la pantalla principal. También mencionaron que existen varios elementos relacionados con rachas y estadísticas que podrían simplificarse o unificarse para mejorar la claridad visual.

Hipótesis: La visualización es comprensible a primera vista, pero el cálculo de la racha generará dudas en al menos el 40% de los participantes.

Resultado: Refutada favorablemente. La tarea fue completada sin fricción ni intervención. El cálculo no generó las dudas anticipadas; la convención visual resultó más clara de lo esperado, aunque se identificaron oportunidades de simplificación visual.

## Tarea adicional — Crear un plan de comidas (Entrenador) (Tiempo promedio: 2:40 min)

Los participantes encontraron fácilmente la opción para crear planes de alimentación y consideraron sencillo completar la información solicitada.

Sin embargo, surgieron dudas relacionadas con la claridad de los campos. Los entrenadores esperaban instrucciones más explícitas sobre qué tipo de información ingresar, por ejemplo: límites de ingesta, objetivos para aumentar o reducir peso, o indicaciones relacionadas con el propósito nutricional del plan.

También se sugirió incorporar más características dentro del plan alimenticio, como recomendaciones de hidratación u otros parámetros complementarios.

Hipótesis: Los entrenadores podrán configurar un plan alimenticio básico sin asistencia gracias a la estructura guiada del formulario.

Resultado: Parcialmente confirmada. Aunque el flujo es intuitivo y fácil de encontrar, los participantes requieren mayor contextualización y orientación sobre los datos nutricionales esperados y las funcionalidades disponibles.

## Tarea adicional — Editar datos del perfil

Los participantes encontraron fácilmente la opción de editar perfil y no presentaron dificultades al modificar la información.

Sin embargo, mencionaron que el formulario debería mostrar más claramente toda la información base previamente ingresada para facilitar la edición. También se sugirió ampliar la cantidad de datos visibles dentro del perfil, especialmente para cuentas de entrenador, incluyendo información adicional como el género y otros datos personales relevantes para los atletas.

Hipótesis: Los usuarios podrán modificar la información de su perfil sin asistencia gracias a la accesibilidad del módulo de configuración.

Resultado: Confirmada. La edición del perfil fue intuitiva y fácil de completar, aunque se identificaron oportunidades de mejora relacionadas con la cantidad y claridad de la información mostrada.

## Resumen de resultados

| # | Tarea | Principal incidencia | Resultado | Gravedad | Afecta a |
|---|-------|----------------------|-----------|----------|----------|
| 1 | Crear un perfil | Baja visibilidad de la opción registrarse | Completada | Baja | Atletas |
| 2 | Registrar sesión | Botón añadir no encontrado; series no visibles en ejecución | Con dificultad | Alta | Atletas |
| 3 | Crear una rutina | Botón de agregar ejercicios poco visible | Con dificultad | Media | Atletas |
| 5 | Registrar comidas | Texto confuso; no se pueden añadir múltiples alimentos ni porciones | No completada | Crítica | Atletas |
| 6 | Gestionar grupos | Búsqueda incorrecta; crear grupo no encontrado; repeticiones invisibles | No completada | Crítica | Coaches |
| 7 | Visualizar rachas | Elementos visuales repetidos o dispersos | Completada | Baja | Atletas |
| 8 | Crear plan de comidas | Falta de contexto e instrucciones en campos nutricionales | Con dificultad | Media | Coaches |
| 9 | Editar perfil | Información de perfil insuficiente o poco visible | Completada | Baja | Atletas y Coaches |

## Conclusiónes

La arquitectura del módulo de nutrición no está alineada con el modelo mental del usuario: espera agregar múltiples alimentos con porción y calorías visibles desde el inicio.

Los participantes esperan herramientas más automatizadas dentro del registro nutricional, como bibliotecas de alimentos, recomendaciones o autocompletado para reducir el esfuerzo manual.

El panel del coach está concebido con la misma lógica que el panel de atleta; el coach necesita un flujo centrado en personas (atletas), no en contenido (rutinas).

La creación de grupos y la navegación entre atletas presentan problemas de descubribilidad y organización de información, especialmente en tareas relacionadas con seguimiento individual.

La visibilidad de acciones secundarias como ‘añadir series’ y ‘añadir ejercicio’ es insuficiente; deben estar más expuestas en la jerarquía visual.

Los usuarios valoraron positivamente los flujos de onboarding, edición de perfil, creación de rutinas y visualización de rachas, los cuales fueron percibidos como intuitivos y fáciles de completar.

Aunque la visualización de rachas fue entendida correctamente, los participantes consideran que algunos elementos estadísticos podrían simplificarse o agruparse mejor visualmente.

Los formularios del entrenador requieren más contextualización y explicación sobre los datos esperados, especialmente en módulos relacionados con nutrición y configuración de planes.

## Historias de usuario para Sprint 4

|HU | Historia de usuario | Descripción del rediseño | Tarea afectada | Complejidad
-- | -- | -- | -- | --
|HU-01 | Rediseñar módulo de registro de comidas | Rediseñar el flujo completo: múltiples alimentos por comida, campos de porción y calorías visibles, autocompletado y comidas frecuentes guardadas. | T5 | Alta
|HU-02 | Rediseñar panel del coach centrado en atletas | Separar la vista del coach del modelo de atleta. Búsqueda debe mostrar tarjetas de atletas y grupos. Acceso directo a métricas individuales (series, repeticiones, cargas). | T6 | Alta
|HU-03 | Flujo de creación de grupos para coach | Diseñar el flujo completo: nombre, invitación de atletas, asignación de rutinas grupales y vista de progreso consolidado del grupo. | T6 | Alta
|HU-04 | Vista de repeticiones y cargas por atleta en el panel grupal | Incorporar en la ficha individual del atleta (vista coach) el detalle de repeticiones y cargas por ejercicio en cada sesión, no solo la mejor marca. | T6 | Media

</div></b>

# 3. Manual de Usuario
📘 Manual de Usuario – Athletica

Diseñamos esta guía para que conozcas a fondo el funcionamiento de la aplicación. Aquí encontrarás el paso a paso detallado para navegar por la interfaz, gestionar entrenamientos y aprovechar al máximo cada sección de la plataforma.

[https://drive.google.com/file/d/1U8v6QFIdGtbo_RlaUXf-2BT0kJY_HIgV/view?usp=sharing](https://drive.google.com/file/d/1U8v6QFIdGtbo_RlaUXf-2BT0kJY_HIgV/view?usp=sharing)


# 4. Despliegue de la Aplicación

Aplicación Web (Frontend): [https://athletica-flutter.vercel.app](https://www.google.com/url?sa=E&source=gmail&q=https://athletica-flutter.vercel.app)

API / Backend (Servicios): [https://athletica-backend.onrender.com](https://www.google.com/search?q=https://athletica-backend.onrender.com)


Frontend (Interfaz de Usuario): Desarrollado en Flutter Web. Esta tecnología nos permite tener una única base de código que se compila para múltiples plataformas. En esta fase, he desplegado la versión web en Vercel, lo que garantiza una carga rápida global mediante su red de distribución de contenido (CDN).

Backend (Lógica y Datos): Implementado en Django (Python). Se encarga de la gestión de la lógica de negocio y la persistencia de datos. Este backend está desplegado en Render, operando como una API RESTful que permite la comunicación segura con el frontend.

Integración y Seguridad: La comunicación entre el frontend y el backend se realiza mediante peticiones HTTP. He configurado políticas de CORS (Cross-Origin Resource Sharing) en Django para permitir la interacción segura y autorizada entre los dominios de Vercel y Render, asegurando la integridad de los datos durante el proceso de registro."


# 5. Pruebas del proyecto Athletica

Este documento describe las pruebas automatizadas que existen actualmente en el proyecto, que tipo de pruebas son y para que sirve cada grupo.

## Resumen general

El proyecto tiene pruebas en dos partes principales:

- Backend: Django + Django REST Framework, ejecutado principalmente con `pytest` y tambien con clases `TestCase` de Django.
- Frontend: Flutter, ejecutado con `flutter test`.

Cantidad aproximada de pruebas encontradas:

- Backend: 101 pruebas.
- Frontend: 17 pruebas.
- Total: 118 pruebas.

## Configuracion de pruebas

### Backend

Archivo de configuracion: `backend/pytest.ini`

```ini
[pytest]
DJANGO_SETTINGS_MODULE = backend.settings
python_files = tests.py test_*.py *_test.py
```

Esto indica que:

- Las pruebas usan la configuracion Django definida en `backend.settings`.
- Pytest descubre archivos llamados `tests.py`, archivos que empiezan por `test_` y archivos que terminan en `_test.py`.
- Por eso se ejecutan tanto pruebas ubicadas en `backend/tests/` como pruebas dentro de apps, por ejemplo `users/tests.py` y `nutrition/tests.py`.

Comando sugerido para ejecutar todas las pruebas del backend:

```bash
cd backend
pytest
```

### Frontend

Las pruebas del frontend estan en:

- `frontend/test/widget_test.dart`
- `frontend/test/reminders_test.dart`

Comando sugerido:

```bash
cd frontend
flutter test
```

## Tipos de pruebas presentes

### 1. Pruebas unitarias

Validan piezas pequenas de logica sin recorrer todo el sistema.

Ejemplos:

- Serializacion y deserializacion de `ReminderModel` en Flutter.
- Manejo de fechas, recurrencia, zona horaria y valores por defecto en el modelo de recordatorios.
- Fallback del servicio de recomendaciones de IA cuando la API externa falla.

Sirven para verificar que funciones, modelos o servicios aislados se comporten correctamente.

### 2. Pruebas de integracion

Validan que varias capas trabajen juntas: endpoints, serializers, modelos y base de datos de prueba.

Ejemplos:

- Crear metas desde `/api/athlete/goals/`.
- Registrar comidas desde `/api/nutrition/meals/`.
- Crear sesiones de entrenamiento desde `/api/sessions/`.
- Registrar series desde `/api/sets/`.
- Crear grupos de entrenamiento desde `/api/groups/`.

Sirven para comprobar que el backend responde bien cuando se usa como API real.

### 3. Pruebas de API

Son una forma especifica de prueba de integracion. Usan `APIClient` de Django REST Framework para hacer peticiones HTTP simuladas.

Validan:

- Codigos de respuesta, como `200`, `201`, `204`, `400`, `401`, `403` y `404`.
- Permisos por rol, por ejemplo atleta vs coach.
- Respuestas JSON.
- Filtros por usuario autenticado.
- Persistencia en base de datos.

### 4. Pruebas de autorizacion y permisos

Validan que un usuario no pueda acceder o modificar informacion que no le corresponde.

Ejemplos:

- Un atleta no puede ver recordatorios de otro atleta.
- Un atleta no puede editar metas de otro atleta.
- Un coach no puede editar grupos de otro coach.
- Un atleta no puede crear grupos ni asignar rutinas.
- Un coach distinto no puede asignar planes de nutricion ajenos.

Sirven para proteger la privacidad y la seguridad de la aplicacion.

### 5. Pruebas end-to-end parciales

No son E2E de navegador completo, pero si recorren flujos completos de backend usando varios endpoints.

Ejemplos:

- Login de coach, creacion de rutina, asignacion a atleta y consulta de rutina activa.
- Creacion de sesion de entrenamiento y registro de series.

Sirven para validar que un flujo de usuario importante funciona de principio a fin dentro de la API.

### 6. Pruebas de widget en Flutter

Validan que una parte visual de Flutter se renderice correctamente.

Ejemplo:

- La app `WorkoutApp` debe mostrar la pantalla de login por defecto con textos como `BIENVENIDO` y `Usuario o Email`.

Sirven para asegurar que la interfaz inicial cargue sin romperse.

## Pruebas del backend

## Recordatorios

Archivo: `backend/tests/test_reminders.py`

Cantidad: 27 pruebas.

Tipo principal:

- Integracion.
- API.
- Persistencia.
- Autorizacion.

Estas pruebas cubren la funcionalidad de recordatorios de entrenamiento y nutricion.

### Casos cubiertos

- Crear recordatorio de entrenamiento con fecha y hora futura.
- Crear recordatorio de alimentacion.
- Crear recordatorios con recurrencia:
  - Sin recurrencia.
  - Diaria.
  - Semanal.
  - Mensual.
- Validar que no se pueda crear un recordatorio sin `activity_type`.
- Validar que no se pueda crear un recordatorio sin `remind_at`.
- Validar que no se pueda crear un recordatorio con fecha pasada.
- Listar recordatorios propios del atleta autenticado.
- Retornar lista vacia cuando el atleta no tiene recordatorios.
- Evitar que un atleta vea recordatorios de otro atleta.
- Editar:
  - Hora del recordatorio.
  - Tipo de actividad.
  - Recurrencia.
  - Zona horaria.
- Eliminar un recordatorio propio.
- Evitar eliminar recordatorios de otro atleta.
- Obtener recordatorios vencidos desde `/api/reminders/due/`.
- Excluir recordatorios ya notificados.
- Excluir recordatorios inactivos.
- Excluir recordatorios futuros.
- Marcar recordatorios vencidos como notificados usando `notified_at`.
- Verificar persistencia en base de datos.
- Verificar independencia entre recordatorios de usuarios distintos.
- Bloquear creacion y listado para usuarios no autenticados.
- Verificar que un coach no vea recordatorios de atletas si no le pertenecen.

### Para que sirven

Garantizan que el sistema de recordatorios funcione como una agenda segura por usuario, que respete fechas futuras, recurrencias, zonas horarias y estados de notificacion.

## Metas de atleta

Archivo: `backend/tests/test_goals.py`

Cantidad: 11 pruebas.

Tipo principal:

- Integracion.
- API.
- Autorizacion.

Estas pruebas cubren el CRUD de metas del atleta.

### Casos cubiertos

- Crear una meta con todos los campos:
  - Tipo de meta.
  - Descripcion.
  - Valor objetivo.
  - Valor actual.
  - Fecha limite.
- Rechazar creacion de meta sin `goal_type`.
- Listar metas propias.
- Retornar lista vacia cuando no hay metas.
- Consultar el detalle de una meta.
- Retornar `404` si la meta no existe.
- Editar una meta propia.
- Evitar editar metas de otro atleta.
- Eliminar una meta propia.
- Retornar `404` al eliminar una meta inexistente.
- Evitar eliminar metas de otro atleta.

### Para que sirven

Validan que cada atleta pueda gestionar sus objetivos personales y que las metas no sean visibles ni modificables por otros usuarios.

## Grupos de entrenamiento

Archivo: `backend/tests/test_groups.py`

Cantidad: 10 pruebas.

Tipo principal:

- Integracion.
- API.
- Permisos por rol.

Estas pruebas cubren la gestion de grupos por parte de entrenadores.

### Casos cubiertos

- Coach crea un grupo con nombre valido.
- Rechazar creacion de grupo sin nombre.
- Coach agrega atletas a un grupo existente.
- Retornar `404` al agregar atletas a un grupo inexistente.
- Coach consulta miembros de su grupo.
- Grupo sin miembros retorna lista vacia.
- Coach edita el nombre de su grupo.
- Coach no puede editar grupos de otro coach.
- Coach lista solo sus propios grupos.
- Atleta no puede crear grupos.

### Para que sirven

Garantizan que la administracion de grupos sea exclusiva del coach propietario y que un atleta no pueda acceder a acciones administrativas.

## Dashboard de grupos

Archivo: `backend/tests/test_group_dashboard.py`

Cantidad: 11 pruebas.

Tipo principal:

- Integracion.
- API.
- Agregacion de datos.
- Permisos.

Estas pruebas validan el tablero que ve un coach sobre los atletas de un grupo.

### Casos cubiertos

- Coach puede ver el dashboard de su grupo.
- Grupo inexistente retorna `404`.
- El dashboard muestra el ultimo peso registrado del atleta.
- Atleta sin pesos muestra `latest_weight` en `null`.
- Tendencia de peso:
  - Baja.
  - Sube.
  - Estable.
  - Sin datos.
- Mostrar meta activa del atleta.
- Atleta sin meta activa muestra `active_goal` en `null`.
- Otro coach no puede ver el dashboard de un grupo ajeno.
- Un atleta no puede ver el dashboard de grupo.

### Para que sirven

Comprueban que el coach pueda consultar informacion resumida y confiable de su grupo sin exponer datos a usuarios no autorizados.

## Estadisticas comparativas

Archivo: `backend/tests/test_comparative_stats.py`

Cantidad: 2 pruebas.

Tipo principal:

- Integracion.
- Calculo de metricas.
- API.

### Casos cubiertos

- Estadisticas mensuales:
  - Compara entrenamientos del periodo actual contra el anterior.
  - Calcula porcentaje de cambio.
  - Compara promedio de peso.
  - Usa registros de comida para calorias.
- Estadisticas trimestrales:
  - Verifica que la respuesta incluya `workouts`, `calories_daily_avg` y `weight_avg`.

### Para que sirven

Validan que el endpoint de estadisticas consolide correctamente datos de entrenamientos, peso y nutricion para mostrar progreso.

## Recomendaciones de IA

Archivo: `backend/tests/test_ai_recommendations.py`

Cantidad: 3 pruebas.

Tipo principal:

- API.
- Unitaria con mocks.
- Manejo de errores.

### Casos cubiertos

- Endpoint de recomendaciones responde correctamente cuando el servicio de IA entrega ejercicios recomendados.
- Si el usuario no tiene perfil de atleta, retorna `400`.
- Si el modelo externo de IA falla, el servicio usa recomendaciones de respaldo en vez de romper el flujo.

### Para que sirven

Protegen la funcionalidad de recomendaciones para que funcione incluso si el proveedor externo falla o si faltan datos del atleta.

## Configuracion de perfil

Archivo: `backend/users/tests.py`

Cantidad: 4 pruebas.

Tipo principal:

- Integracion.
- API.
- Persistencia.
- Validacion.

### Casos cubiertos

- Obtener configuracion de perfil para atleta.
- Actualizar datos del atleta:
  - Nombre.
  - Edad.
  - Altura.
  - Peso.
  - Objetivo de entrenamiento.
- Verificar que el cambio de peso cree un `WeightLog`.
- Verificar que el objetivo actualizado cree o active una meta.
- Actualizar configuracion de perfil para coach.
- Validar tipos incorrectos, por ejemplo `age` como texto.

### Para que sirven

Aseguran que la pantalla de configuracion de perfil lea y guarde datos correctamente segun el rol del usuario.

## Nutricion: registros de comida

Archivo: `backend/nutrition/tests.py`

Clase: `MealRecordTestCase`

Cantidad: 7 pruebas.

Tipo principal:

- Integracion.
- API.
- Persistencia.
- Filtros.
- Autorizacion por usuario.

### Casos cubiertos

- Registrar comida asociada a una fecha.
- Registrar tipo de comida, porcion y calorias.
- Verificar que el registro se guarde en base de datos.
- Listar registros de alimentacion.
- Filtrar registros por fecha exacta.
- Asegurar que un atleta solo vea sus propios registros.
- Filtrar registros por rango con `start_date` y `end_date`.

### Para que sirven

Validan el registro diario de alimentacion y evitan que un atleta vea informacion nutricional de otros usuarios.

## Nutricion: planes alimenticios

Archivo: `backend/nutrition/tests.py`

Clase: `NutritionPlanTestCase`

Cantidad: 6 pruebas.

Tipo principal:

- Integracion.
- API.
- Permisos por rol.
- Autorizacion por propietario.

### Casos cubiertos

- Coach puede crear un plan nutricional.
- Atleta no puede crear planes nutricionales.
- Coach puede asignar un plan a un atleta.
- Otro coach no puede asignar un plan que no le pertenece.
- Coach puede actualizar un plan.
- Coach puede eliminar un plan.

### Para que sirven

Garantizan que los planes de nutricion sean gestionados por entrenadores y que no se puedan modificar planes ajenos.

## Rutinas: creacion

Archivo: `backend/tests/routine/create_routine_test.py`

Cantidad: 2 pruebas.

Tipo principal:

- Integracion.
- API.
- Persistencia.

### Casos cubiertos

- Crear una rutina con datos validos y un ejercicio existente.
- Verificar que la rutina quede asignada al usuario creador.
- Verificar que se cree la relacion `RoutineExercise`.
- Evitar que el mismo usuario cree dos rutinas con el mismo titulo.

### Para que sirven

Validan la creacion correcta de rutinas y previenen duplicados por usuario.

## Rutinas: registro y gestion de ejercicios

Archivo: `backend/tests/routine/exercise_registration_test.py`

Cantidad: 4 pruebas.

Tipo principal:

- Integracion.
- API.
- Persistencia.
- Flujo parcial end-to-end.

### Casos cubiertos

- Agregar un ejercicio a una rutina.
- Crear una sesion de entrenamiento.
- Registrar series, repeticiones y peso.
- Verificar que las series se guarden en `SetLog`.
- Rechazar datos invalidos, como repeticiones negativas.
- Eliminar un ejercicio de una rutina.

### Para que sirven

Comprueban que el usuario pueda construir una rutina, iniciar entrenamiento y registrar el trabajo realizado.

## Rutinas: registro de entrenamiento

Archivo: `backend/tests/routine/register_training_test.py`

Cantidad: 2 pruebas.

Tipo principal:

- Integracion.
- API.
- Validacion.

### Casos cubiertos

- Registrar una sesion y una serie con repeticiones y peso positivos.
- Rechazar repeticiones negativas.
- Rechazar peso negativo.

### Para que sirven

Protegen la calidad de los datos del entrenamiento, evitando registros fisicamente invalidos.

## Rutinas: asignacion a atletas

Archivo: `backend/tests/routine/routine_assignment_test.py`

Cantidad: 8 pruebas.

Tipo principal:

- Integracion.
- API.
- Permisos por rol.
- Flujo end-to-end parcial.

### Casos cubiertos

- Coach asigna una rutina a un atleta.
- Al asignar una nueva rutina activa, reemplaza la anterior.
- Atleta no puede asignar rutinas.
- Consultar la rutina activa de un atleta.
- Coach sin rutinas obtiene lista vacia.
- Asignar desde rutina inexistente retorna `404`.
- Coach sin rutinas no puede asignar.
- Flujo completo:
  - Login del coach.
  - Creacion de rutina.
  - Asignacion al atleta.
  - Consulta como atleta de la rutina activa.

### Para que sirven

Validan uno de los flujos principales del sistema: que un coach pueda preparar y asignar una rutina, y que el atleta pueda verla como rutina activa.

## Rutinas: historial de entrenamientos

Archivo: `backend/tests/routine/workout_history_test.py`

Cantidad: 4 pruebas.

Tipo principal:

- Integracion.
- API.
- Filtros.
- Paginacion.
- Autorizacion por usuario.

### Casos cubiertos

- Filtrar historial por rango de fechas.
- Ordenar resultados por fecha descendente.
- No retornar sesiones de otros usuarios.
- Soportar parametros de paginacion `page` y `page_size`.
- Retornar `400` cuando faltan fechas o las fechas son invalidas.

### Para que sirven

Garantizan que el historial de entrenamientos sea consultable por fecha, paginado y privado por usuario.

## Frontend

## Widget principal

Archivo: `frontend/test/widget_test.dart`

Cantidad: 1 prueba.

Tipo principal:

- Widget test.
- Renderizado basico de UI.

### Caso cubierto

- Renderiza `WorkoutApp`.
- Usa `SharedPreferences.setMockInitialValues({})` para evitar dependencias reales de persistencia.
- Verifica que aparezca la pantalla de login por defecto con:
  - `BIENVENIDO`.
  - `Usuario o Email`.

### Para que sirve

Comprueba que la aplicacion Flutter arranque y muestre la pantalla inicial esperada sin fallar por almacenamiento local.

## Modelo de recordatorios en Flutter

Archivo: `frontend/test/reminders_test.dart`

Cantidad: 16 pruebas.

Tipo principal:

- Unitarias.
- Modelo/serializacion.
- Casos borde.

### Casos cubiertos

- `ReminderModel.fromJson` crea una instancia desde JSON.
- Convierte fechas UTC a hora local.
- Maneja `notified_at` cuando viene informado.
- Usa `recurrence = none` por defecto cuando no llega ese campo.
- Usa `timezone = UTC` por defecto cuando no llega ese campo.
- `ReminderModel.toJson` serializa correctamente.
- Convierte hora local a UTC al serializar.
- Compara valores equivalentes entre dos recordatorios.
- Soporta tipos de actividad:
  - `training`.
  - `nutrition`.
- Soporta recurrencias:
  - `none`.
  - `daily`.
  - `weekly`.
  - `biweekly`.
  - `monthly`.
- Maneja formatos comunes de zona horaria:
  - `UTC`.
  - `America/Bogota`.
  - `America/New_York`.
  - `Europe/London`.
  - `Asia/Tokyo`.
- Verifica el campo `is_active`.
- Diferencia recordatorios con y sin `notified_at`.
- Maneja fechas de ano bisiesto.
- Preserva precision de hora y minuto.
- Prueba ida y vuelta de serializacion.

### Para que sirven

Garantizan que el frontend entienda correctamente los recordatorios que llegan del backend y que envie fechas, recurrencias y zonas horarias en el formato esperado.

## Cobertura funcional por modulo

| Modulo | Archivos de prueba | Tipo predominante | Que valida |
| --- | --- | --- | --- |
| Recordatorios | `backend/tests/test_reminders.py`, `frontend/test/reminders_test.dart` | API, integracion, unitarias | Crear, listar, editar, eliminar, notificar y serializar recordatorios |
| Metas | `backend/tests/test_goals.py` | API, integracion | CRUD de metas y privacidad por atleta |
| Grupos | `backend/tests/test_groups.py` | API, permisos | Creacion, edicion, miembros y propiedad del coach |
| Dashboard de grupos | `backend/tests/test_group_dashboard.py` | API, agregacion | Pesos, tendencias, metas activas y permisos |
| Estadisticas | `backend/tests/test_comparative_stats.py` | Integracion, calculos | Comparativas mensuales y trimestrales |
| IA | `backend/tests/test_ai_recommendations.py` | API, mocks | Recomendaciones y fallback ante error externo |
| Perfil | `backend/users/tests.py` | API, persistencia | Obtener y actualizar configuracion de perfil |
| Nutricion | `backend/nutrition/tests.py` | API, permisos, filtros | Comidas y planes nutricionales |
| Rutinas | `backend/tests/routine/*.py` | API, integracion, E2E parcial | Creacion, asignacion, sesiones, series e historial |
| UI Flutter | `frontend/test/widget_test.dart` | Widget test | Renderizado inicial de pantalla de login |

