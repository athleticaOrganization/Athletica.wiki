# 1. Tercera versión (final) del Caso de Negocio


| **Categoría**              | **Detalle** |
|--------------------------|-------------|
| **Viabilidad técnica** | La arquitectura basada en Flutter/Dart, Django REST Framework y PostgreSQL demuestra una base técnica sólida y escalable. Además, la implementación de CI/CD con GitHub Actions, herramientas de calidad y seguridad (Ruff, Bandit, Safety, Dart Analyzer) y pruebas automatizadas de integración y E2E evidencian buenas prácticas de desarrollo y una entrega funcional verificable. |
| **Viabilidad operativa** | El crecimiento proyectado del mercado fitness tanto en España como en Latinoamérica demuestra una oportunidad real de negocio. Además, la estrategia enfocada en entrenadores personales como multiplicadores de usuarios, junto con el análisis estructurado de riesgos y las pruebas de usabilidad realizadas, evidencian un proyecto con visión operativa, capacidad de mejora continua y potencial de escalabilidad. |


# 2. Resultados Pruebas de Usabilidad

Se aplicaron las 6 tareas definidas en el Protocolo del Sprint 2 , con los escenarios en lenguaje natural y sin revelar nombres de botones ni flujos. Las sesiones se realizaron con participantes del público objetivo definido: atletas y Entrenadores.

Al finalizar las tareas se aplicó la entrevista de cierre , recopilando observaciones sobre dificultades encontradas, confusiones con la interfaz y sugerencias de los participantes.

## Tarea 1 — Crear un perfil

La tarea fue ejecutada correctamente por los participantes sin fricción, errores críticos ni necesidad de intervención del moderador.

Hipótesis: El flujo de onboarding de una decisión por pantalla permite completarlo en menos de 5 minutos sin asistencia.

Resultado: Confirmada. La tarea fue completada sin fricción ni intervención del moderador.

## Tarea 2 — Registrar una sesión de entrenamiento

Al iniciar el entrenamiento, el participante quiso añadir más series pero no encontró la opción. La configuración de series no esta disponible desde la vista de iniciar el entrenamiento. 

Hipótesis: El flujo por pasos permite completar el registro en menos de 8 minutos sin asistencia, porque cada pantalla tiene una sola acción principal.

Resultado: Parcialmente completada. El flujo de registro en sí fue completado, pero la configuración de series no está disponible desde la vista de ejecución, lo que generó bloqueo

## Tarea 3 — Crear una rutina

Cuando se inicio la creación de la rutina todo iba bien, pero al añadir un ejercicio, el participante no encontró el botón correspondiente para poder agregar los ejercicios a la rutina. Observación: el botón debe estar más cercano y visible dentro de la pantalla

Hipótesis: La creación de rutinas se completa en menos de 7 minutos gracias a la búsqueda rápida de ejercicios y la vista de días.

Resultado: Parcialmente completada. El flujo inicial fue correcto, pero el botón para añadir ejercicios a la rutina no fue encontrado, lo que interrumpió la tarea. El supuesto de que la búsqueda rápida es descubrible no se sostuvo.

## Tarea 5 — Registrar las comidas del día

El campo solo muestra “nombre del alimento”. El participante no encontró cómo agregar más de un alimento en la misma entrada.

No hay indicación clara de cómo ingresar la porción ni las calorías. La ausencia de esos campos impidió completar el guardado.
"¿Tiene que ser la primera? ¿Cómo pongo más de uno? No sé cómo poner la porción ni las calorías."

Hipótesis: La búsqueda de alimentos es el principal punto de fricción porque la base de datos requiere nombres exactos.

Resultado: Parcialmente confirmada, pero incompleta. La fricción real fue más profunda: el formulario no permite múltiples alimentos, los campos de porción y calorías no son visibles y los principiantes no tienen el conocimiento. El problema no es solo la búsqueda, sino la arquitectura completa del módulo.

## Tarea 6 — Gestionar grupos de entrenamiento

La sección de búsqueda de atletas o grupos solo muestra rutinas creadas por usuarios, no atletas ni grupos. El coach esperaba un directorio de personas, no de contenido.

No encontró la opción para crear un grupo. El punto de entrada no es visible ni intuitivo desde el panel del coach.

No pudo ver cuántas repeticiones están haciendo los atletas del grupo; solo aparece la mejor marca. Descubrió que iniciando un entrenamiento podía modificar pesos y repeticiones, pero el camino no era intuitivo.

Hipótesis: Los entrenadores necesitarán más de 2 pasos para navegar entre deportistas, lo que genera frustración porque no hay selector rápido.

Resultado: Confirmada. El problema fue más grave de lo anticipado: el coach no pudo crear un grupo, la búsqueda mostraba contenido incorrecto (rutinas en vez de atletas) y las repeticiones individuales no eran visibles. La hipótesis se acerco a los problemas estructurales del modulo.


## Tarea 7 — Visualizar las rachas de entrenamiento

La tarea fue ejecutada correctamente por los participantes sin fricción, errores críticos ni necesidad de intervención del moderador.

Hipótesis: La visualización es comprensible a primera vista, pero el cálculo de la racha generará dudas en al menos el 40% de los participantes.

Resultado: Refutada favorablemente. La tarea fue completada sin fricción ni intervención. El cálculo no generó las dudas anticipadas; la convención visual resultó más clara de lo esperado.

## Resumen de resultados

 | # | Tarea | Principal incidencia | Resultado | Gravedad | Afecta a |
|---|-------|----------------------|-----------|----------|----------|
| 1 | Crear un perfil | Sin incidencias |  Completada | Baja | Atletas |
| 2 | Registrar sesión | Botón añadir no encontrado; series no visibles en ejecución |  Con dificultad | Alta | Atletas |
| 3 | Crear una rutina | Sin incidencias |  Completada | Baja | Atletas |
| 5 | Registrar comidas | Texto confuso; no se pueden añadir múltiples alimentos ni porciones | No completada | Crítica | Atletas |
| 6 | Gestionar grupos | Búsqueda incorrecta; crear grupo no encontrado; repeticiones invisibles | No completada | Crítica | Coaches |
| 7 | Visualizar rachas | Sin incidencias |  Completada | Baja | Atletas |

## Conclusiónes

La arquitectura del módulo de nutrición no está alineada con el modelo mental del usuario: espera agregar múltiples alimentos con porción y calorías visibles desde el inicio.
El panel del coach está concebido con la misma lógica que el panel de atleta; el coach necesita un flujo centrado en personas (atletas), no en contenido (rutinas).
La visibilidad de acciones secundarias como ‘añadir series’ y ‘añadir ejercicio’ es insuficiente; deben estar más expuestas en la jerarquía visual.
Los flujos de onboarding, creación de rutinas, inicio de entrenamiento y rachas funcionan correctamente y no requieren cambios estructurales.

## Historias de usuario para Sprint 4

|HU | Historia de usuario | Descripción del rediseño | Tarea afectada | Complejidad
-- | -- | -- | -- | --
|HU-01 | Rediseñar módulo de registro de comidas | Rediseñar el flujo completo: múltiples alimentos por comida, campos de porción y calorías visibles, autocompletado y comidas frecuentes guardadas. | T5 | Alta
|HU-02 | Rediseñar panel del coach centrado en atletas | Separar la vista del coach del modelo de atleta. Búsqueda debe mostrar tarjetas de atletas y grupos. Acceso directo a métricas individuales (series, repeticiones, cargas). | T6 | Alta
|HU-03 | Flujo de creación de grupos para coach | Diseñar el flujo completo: nombre, invitación de atletas, asignación de rutinas grupales y vista de progreso consolidado del grupo. | T6 | Alta
|HU-04 | Vista de repeticiones y cargas por atleta en el panel grupal | Incorporar en la ficha individual del atleta (vista coach) el detalle de repeticiones y cargas por ejercicio en cada sesión, no solo la mejor marca. | T6 | Media

</div></b>

# 3. Manual de Usuario

# 4. Despliegue de la Aplicación

# 5. Desarrollo de código

Entregable asociado: Un desarrollo funcional mínimo viable (MVP) que contenga
las funcionalidades de la solución planeadas en el Sprint 3 en el repositorio.

Desarrollo Sprint 3

Cumplimiento
funcional

● ¿Las historias de usuario planeadas para el Sprint 3 fueron
implementadas correctamente en el MVP?

Gestión
técnica del
desarrollo

● ¿Se usaron adecuadamente las herramientas de desarrollo
como Git?
● ¿El repositorio contiene todo el código correspondiente al
MVP?
