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

Diseñamos esta guía rápida para que conozcas a fondo el funcionamiento de la aplicación. Aquí encontrarás el paso a paso detallado para navegar por la interfaz, gestionar entrenamientos y aprovechar al máximo cada sección de la plataforma.

[https://drive.google.com/file/d/1U8v6QFIdGtbo_RlaUXf-2BT0kJY_HIgV/view?usp=sharing](https://drive.google.com/file/d/1U8v6QFIdGtbo_RlaUXf-2BT0kJY_HIgV/view?usp=sharing)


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
