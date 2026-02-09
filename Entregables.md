<details>
<summary> 🌟 Deliverable 1 </summary>

# **Documento maestro - Sprint 0**

# <a name="_heading=h.gjdgxs"></a>**Notas importantes:**
- Por cada sprint es necesario tener un repositorio de las ceremonias hechas al interior del equipo, con sus respectivas evidencias *(grabaciones, fotos, actas de reuniones)*. Estas evidencias tendrán un peso en la rúbrica de evaluación.
- En este documento se enuncian los contenidos de cada entrega, pero no serán documentos en Word, sino que serán secciones dentro de una Wiki *(o su elemento homólogo en la herramienta de gestión del proyecto que se esté trabajando)*.
- En cada entrega hay una presentación, y cada presentación tiene contenidos asociados.
- La sustentación de cada entrega es de carácter obligatorio. Ojo: si un integrante no asiste a la sustentación tendrá 0.0 en la nota completa del sprint.
- Este documento estará disponible en Teams.


# **Entrega Sprint 0**
A continuación, encontrarán todos los ítems evaluables para el **Sprint 0**.

Recuerden que toda la entrega debe diligenciarse en la plataforma de gestión de proyectos que se esté utilizando. NO se recibe un documento por aparte; SOLO SE REVISA LA HERRAMIENTA DE GESTIÓN DE PROYECTOS**.**

En este Sprint nos centramos en la definición del producto. NO SE ESPERAN AVANCES A NIVEL DE DESARROLLO.

## **Entregables:**
- Repositorios creados.
- Acuerdos con el cliente.
- Evidencias de las ceremonias.
- Definición del Producto.
- Diseño de la Arquitectura.
- Mockups de las Interfaces de la aplicación a construir.
- Sustentación *(hay sustentación para clientes, y para los profesores)*.

|<a name="_heading=h.1fob9te"></a>**Entregable**|**Peso en la nota**|
| :-: | :-: |
|Repositorios, Wiki, Acuerdos con el cliente, y Evidencias de las ceremonias|10|
|Definición del Producto|20|
|Diseño de la Arquitectura|30|
|Mockups de las Interfaces|20|
|Presentación|20|


# <a name="_heading=h.35nkun2"></a>**Definición del Producto**

## **Sección 1. Generalidades del Proyecto**

### **1.1 Descripción del problema y su solución software**

<p>La <strong>problemática</strong> que abordamos es la dificultad que enfrentan muchas personas al momento de monitorear su rendimiento físico en el gimnasio a lo largo del tiempo. Actualmente, la mayoría de deportistas registran sus entrenamientos de manera informal en cuadernos o aplicaciones de notas, lo cual resulta poco eficiente, propenso a errores y con alto riesgo de pérdida de información. Esta falta de organización limita la posibilidad de analizar el progreso y tomar decisiones basadas en datos.</p>

<p>Como <strong>solución</strong>, proponemos <strong>Athletica</strong>, una aplicación móvil que permite a los usuarios llevar un registro estructurado de sus entrenamientos, rutinas y alimentación, generando estadísticas y visualizaciones que faciliten la toma de decisiones orientadas a mejorar el rendimiento físico. Además, la plataforma busca simplificar la experiencia mediante funciones como la posibilidad de guardar y compartir rutinas creadas por otros usuarios, evitando comenzar desde cero y aportando un enfoque tipo comunidad. Asimismo, Athletica incluirá herramientas para la gestión de grupos de entrenamiento, permitiendo que entrenadores accedan al progreso y métricas de sus deportistas de forma centralizada.
</p>

### **1.2 Personas y roles del proyecto**

| Nombre | Correo | Rol |
| :-: | :-: | :-: |
| Sahian Salome Gutierrez Ossa | ssgutierro@eafit.edu.co | Desarrollador |
| Alejandro Arteaga | aarteagah@eafit.edu.co | Desarrollador |
| Daniela Salazar | dsalazara1@eafit.edu.co | Desarrollador |
| Laura Marin | lmarinv2@eafit.edu.co | Desarrollador |
| Juan Pablo Gaviria | jjgaviriaa@eafit.edu.co | Desarrollador |

### **1.3 Público objetivo y contexto**

<a href="https://lucid.app/lucidchart/9a0046dd-6f6b-4cc8-8bfe-33d5a50fe309/edit?viewport_loc=-43%2C97%2C1767%2C687%2C0_0&invitationId=inv_551c0c38-4623-4821-a969-5ddd6f2f4eb6">Diagrama de contexto:</a>

<img width="1740" height="560" alt="Diag  de contexto - Athletica" src="https://github.com/user-attachments/assets/a3a99567-bce1-40c3-8b47-d249d050fcc9" />

<h4>Agentes externos:</h4>

**1. Deportista (Usuario final)**

<p>Es el actor principal del sistema. Interactúa con Athletica registrando sus entrenamientos, rutinas, cargas de trabajo y alimentación diaria. Además, consulta estadísticas, historial y métricas de progreso que le permiten optimizar su rendimiento físico y mantener constancia en sus objetivos.</p>

**2. Entrenador**

<p>Actor encargado de supervisar y gestionar el progreso de uno o varios deportistas. A través de Athletica, puede acceder a reportes de rendimiento, asignar rutinas, monitorear grupos de entrenamiento y apoyar el seguimiento personalizado de sus atletas mediante datos centralizados.</p>

**3. Servicio de Autenticación (Firebase Auth / Google Login)**

<p>Entidad externa encargada de gestionar el acceso seguro a la plataforma. Permite el registro e inicio de sesión de usuarios mediante credenciales verificadas, garantizando la autenticación y protección de la información personal dentro de Athletica.</p>

**4. Catálogo Externo de Ejercicios (API de ejercicios)**

<p>Servicio externo que proporciona información estructurada sobre ejercicios disponibles, incluyendo descripciones, categorías musculares y características técnicas. Athletica puede consumir este catálogo para facilitar la creación de rutinas sin necesidad de construir una base de datos desde cero.</p>

**5. Servicio de Notificaciones (Firebase Cloud Messaging)**

<p>Sistema externo utilizado para el envío de recordatorios y alertas al usuario. Permite notificar eventos relevantes como entrenamientos programados, seguimiento de hábitos o actualizaciones dentro de la aplicación, mejorando la interacción y retención del usuario.</p>

### **1.4 Descripción del proceso de interacción**

**Interacción del Deportista con el sistema**

<p>El deportista utiliza Athletica como herramienta principal para registrar y monitorear su progreso físico. A través de la aplicación, ingresa datos relacionados con sus entrenamientos, como rutinas, ejercicios realizados, series, repeticiones y pesos utilizados, así como información sobre su alimentación diaria. El sistema procesa estos registros y le devuelve estadísticas, visualizaciones e historial de rendimiento, permitiéndole evaluar su evolución y tomar decisiones orientadas a mejorar sus resultados deportivos.</p>

**Interacción del Entrenador con el sistema**

<p>El entrenador interactúa con Athletica como un usuario con funciones de supervisión y gestión. Mediante la plataforma, puede acceder al progreso y métricas de sus deportistas, asignar rutinas de entrenamiento, administrar grupos y realizar seguimiento centralizado del rendimiento físico de sus atletas. El sistema le proporciona reportes y datos estructurados que facilitan la planificación, el control y la optimización del entrenamiento personalizado.</p>

### **1.5 Glosario de términos**

**- Ejercicio:** Actividad física individual dentro de una rutina, orientada al trabajo de un grupo muscular o habilidad específica (por ejemplo, press banca o sentadillas).

**- Registro de entrenamiento:** Entrada de datos realizada por el usuario que almacena la información de un ejercicio ejecutado, incluyendo peso, repeticiones, series y fecha.

**- Progreso físico:** Evolución del rendimiento del usuario a lo largo del tiempo, medida mediante cambios en cargas, volumen de entrenamiento, consistencia y otros indicadores.

**- Volumen de entrenamiento:** Métrica que representa la carga total de trabajo realizada, calculada comúnmente como series × repeticiones × peso.

**- Historial de entrenamientos:** Conjunto de registros almacenados que permite consultar sesiones pasadas y analizar la evolución del usuario.

**- Seguimiento nutricional:** Proceso de registrar y controlar la alimentación diaria del usuario, con el fin de complementar el rendimiento deportivo.

**- Comida (registro alimenticio):** Entrada que representa un alimento o conjunto de alimentos consumidos, asociada a datos nutricionales como calorías o macronutrientes.

**- Macronutrientes:** Componentes principales de la dieta: proteínas, carbohidratos y grasas, utilizados para evaluar el aporte energético y nutricional.

**- Estadísticas de rendimiento:** Indicadores generados por el sistema a partir de los registros del usuario, como progresión de fuerza, frecuencia de entrenamiento y metas alcanzadas.

**- Grupo de entrenamiento:** Conjunto de usuarios organizados bajo la supervisión de un entrenador, utilizado para gestionar rutinas y monitorear el rendimiento colectivo.

**- Entrenador:** Usuario con permisos adicionales dentro del sistema, encargado de asignar rutinas y consultar métricas de progreso de sus deportistas.

**- Deportista (usuario final):** Usuario principal de Athletica que registra sus entrenamientos y alimentación para monitorear su progreso físico.

**- Catálogo de ejercicios:** Repositorio de ejercicios disponibles en la aplicación, utilizados como base para crear rutinas y registrar sesiones.

**- Notificación:** Mensaje enviado al usuario desde el sistema para recordatorios, alertas o eventos relevantes relacionados con entrenamientos o hábitos.

Laura Marin

|**Sección 2. Determinación de necesidades**||
| :-: | :- |
|**Requisitos Funcionales**|<p>Utilizar técnicas para la Elicitación de Requerimientos, para determinar los principales requisitos funcionales.</p><p>Se debe documentar todo el proceso: técnicas usadas, quienes participaron, cuando se realizó; se debe adjuntar evidencias.</p>|
|**Análisis de la competencia**|<p>Identifique por lo menos 3 aplicaciones que tengan funcionalidades similares a las que se tiene planeado implementar en el proyecto.</p><p>Por cada aplicación identificada identificar: cuál empresa la ofrece, su costo, y una breve descripción del factor que diferencia la solución propuesta por ustedes.</p>|



|**Sección 3. *User Story Mapping* y *Backlog* del Producto -> Juan Pablo**||
| :-: | :- |
|***Story Mapping***|<p>Realice el Story Mapping del sistema que se va a desarrollar.</p><p>Se puede realizar en páginas externas como Canva o Miro.</p>|
|***Backlog***|<p>Diligenciar el Backlog del producto en la plataforma de gestión de proyectos, y agregar un link en la Wiki.</p><p>Deben ser al menos 20 historias de usuario, reunidas en épicas.</p><p>Usaremos para planeacion el metodo moscow, que cada integrante haga n requisitos para sprint 1</p>|
|**Sprint 1 *Planning***|<p>Detalle las historias de usuario asignadas para el **Sprint 1**.<br>Cada historia debe de incluir:</p><p>- Lista de tareas que se deben de cumplir</p><p>- Criterios de aceptación</p><p>- Estimación de esfuerzo</p><p>- Responsable</p>|

# **Diseño de la Arquitectura -> Salome**

|**Alcance**|Se refiere al alcance que tendrá el MVP a desarrollar con respecto a la solución completa planteada.|
| :-: | :- |
|**Dimensiones del sistema y Requisitos no funcionales**|<p>Descripción de tiempos esperados en el sistema, cantidad de usuarios que lo usaran, peticiones a recibir por segundo, y otras dimensiones y medidas que den claridad sobre el tamaño de los escenarios donde será usado el sistema.</p><p>Adicionar cualesquiera otros requisitos no funcionales a tener en cuenta, como seguridad, accesibilidad, usabilidad, etc.</p>|
|**Modelado del dominio**|<p>Enumerar y describir las principales entidades que componen el dominio del negocio y la solución planteada.</p><p>Incluir algún diagrama que muestre cómo se relacionan estas entidades. Por ejemplo: diagrama de clases, diagrama entidad relación, diagrama de contextos acotados, etc.</p>|
|**Descripción de los componentes**|<p>Enumerar y describir los componentes y subsistemas de la arquitectura del proyecto. Especificar las tecnologías que se van a utilizar para implementar dicho componente.</p><p>Un componente es una parte modular, que desempeña una función específica dentro de un sistema y puede interactuar con otros componentes a través de interfaces.</p>|
|**Diagrama de componentes del sistema**|<p>Diagrama que muestre la solución arquitectónica del sistema.</p><p>Justifique el diseño propuesto, acorde al tipo de aplicación y los requisitos no funcionales prioritarios.</p>|

### **Alcance**
*Objetivo Principal del MVP:* El objetivo principal del MVP de Athletica es desarrollar una versión funcional, usable y técnicamente viable de la aplicación que permita validar el núcleo de la solución propuesta: el registro estructurado y el seguimiento del rendimiento físico y nutricional de los usuarios.

Esta versión inicial se enfoca en proporcionar a los deportistas herramientas confiables para registrar sus entrenamientos, rutinas y alimentación diaria, así como visualizar su progreso a través de métricas y estadísticas básicas que faciliten la toma de decisiones orientadas a mejorar el desempeño físico.

Asimismo, el MVP busca establecer una base sólida para la interacción entre deportistas y entrenadores, permitiendo la asignación de rutinas y la consulta centralizada del progreso, sin incorporar aún funcionalidades avanzadas de comunicación o comunidad. 

De manera complementaria, el sistema integrará una primera aproximación de inteligencia artificial orientada a la recomendación de ejercicios, utilizando el historial de entrenamiento y el nivel del usuario como referencia, garantizando que dichas recomendaciones sean informativas y no clínicas, en concordancia con los límites definidos en los requisitos del proyecto.

## **Dimensiones del sistema**

**En desarrollo**

Athletica, en su versión MVP, está diseñada para operar en un entorno de uso controlado y de carga moderada, propio de una aplicación en etapa inicial sin base de usuarios previa.
 Métricas Objetivo (Fase de Prueba)
- Usuarios de prueba: 5-7 (equipo de desarrollo y evaluadores)
- Datos simulados: 50-100 perfiles mock para demostración
- Carga en pruebas: < 5 RPS (peticiones por segundo)

**Estimación en producción (Post-MVP)**

Dado que el lanzamiento del MVP se realiza sin estrategias de difusión masiva, se asume un crecimiento orgánico. Por esta razón, se estima que el sistema tendrá entre 50 y 200 usuarios registrados durante su primera etapa de uso.
No todos los usuarios utilizarán la aplicación de forma constante Por ello, se espera que aproximadamente entre 40% y 60% de los usuarios registrados se mantengan activos semanalmente, lo que equivale a entre 20 y 120 usuarios activos.
El uso del sistema se concentrará principalmente en horarios asociados a las rutinas de entrenamiento, como las mañanas y las noches, momentos en los que se estima que alrededor del 10% de los usuarios activos estarán conectados al mismo tiempo, es decir, entre 5 y 15 usuarios concurrentes.
Para estimar la carga del sistema, se consideró el comportamiento típico de un usuario durante una sesión, en la cual realiza acciones como iniciar sesión, consultar rutinas, registrar entrenamientos y alimentación, y revisar su progreso. Estas interacciones generan entre 5 y 10 acciones por sesión, lo que permite estimar una carga aproximada de 5 a 15 peticiones por segundo en los momentos de mayor actividad.
La aplicación garantizará tiempos de respuesta óptimos para una experiencia fluida:
Operaciones simples (login, registro básico): < 2 segundos
Consultas con procesamiento (historial, métricas): 1-3 segundos
Funcionalidades con IA/servicios externos: ≤ 4 segundos


El volumen de datos por usuario será bajo (principalmente registros numéricos), asegurando estabilidad en el MVP y facilitando escalabilidad futura.


# **Diseño de Interfaces -> Alejandro**

|**Prototipo**|Presentar un prototipo dinámico *(tipo mockup-interactivo)* que permita las primeras pruebas de aceptación por parte del usuario.|
| :-: | :- |
|**Prueba de prototipo**|Incluir una sesión con casos de pruebas iniciales para la aplicación, indicar si el usuario ha aceptado el diseño y el desarrollo.|

# **Sustentación**
Es de carácter obligatorio para todos los integrantes; Si un integrante no asiste ni presenta la sustentación tendrá una nota de 0,0 EN EL SPRINT. 
## <a name="_heading=h.ri1nicig35nb"></a>**Para el cliente y profesor**
La sustentación del **Sprint 0** debe cubrir los siguientes ítems:

- Problemática que se está abordando. Obligatorio mencionar cifras y estadísticas que sustenten la problemática.
- Presentar la solución propuesta y explicar cómo ésta resolvería o ayudaría a resolver la problemática.
  - Exponer la arquitectura planteada para la solución.
  - Enumerar las tecnologías que se van a usar para el desarrollo de la aplicación *(lenguajes de programación, frameworks, bibliotecas, bases de datos, etc)*.
  - Explicar las principales funcionalidades que tendrá el sistema en relación a la solución.
  - Enseñar los prototipos, preferiblemente si son interactivos.
- Identificar y exponer aplicaciones similares que ya existan en el mercado y hablar sobre la ventaja competitiva que el sistema que el equipo va a desarrollar tenga sobre dichas aplicaciones.
- Mostrar el *backlog.*
- Se sugiere que sea tipo *pitch*.

</details>
