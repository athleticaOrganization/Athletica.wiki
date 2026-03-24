<details>
<summary> 🌟 Entregable 1 </summary>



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


---
# Sección 2. Determinación de necesidades 

## 2.1 Funcionalidades esenciales para el funcionamiento del sistema.

<p>Los requisitos del sistema Athletica fueron priorizados mediante la técnica MoSCoW, permitiendo organizar las funcionalidades según su criticidad, valor para el usuario y viabilidad técnica, garantizando el desarrollo progresivo del producto.</p>

<img width="300" height="432" alt="image" src="https://github.com/user-attachments/assets/acb7c9cf-3005-409b-a9b5-87ad878c2f8f" />

<img width="300" height="432" alt="IMG_0076" src="https://github.com/user-attachments/assets/4918589a-581d-41f7-a678-e3c47e0f42e0" />


**Must Have**

**RF-01 – Registro e inicio de sesión**  
El sistema deberá proporcionar el registro e inicio de sesión con validación segura de credenciales, si y solo si los datos ingresados son válidos.

**RF-02 – Gestión de perfil**  
El sistema deberá permitir la creación, edición y eliminación del perfil personal con información básica y datos físicos.

**RF-04 – Registro de rutinas**  
El sistema deberá almacenar cada rutina personalizada con fecha, duración y tipo de entrenamiento.

**RF-05 – Registro de ejercicios**  
El sistema deberá almacenar cada ejercicio con series, repeticiones y peso.

**RF-06 – Consulta de historial**  
El sistema deberá mostrar el historial completo de entrenamientos entre fechas seleccionadas.

**RF-07 – Registro de alimentación**  
El sistema deberá almacenar la alimentación diaria con porciones y calorías.

**RF-08 – Métricas de progreso**  
El sistema deberá generar métricas físicas mediante gráficas y estadísticas.

**RF-09 – Búsqueda con filtros**  
El sistema deberá mostrar resultados con filtros por palabra clave.

**RF-10 – Asignación de rutinas por entrenador**  
El sistema deberá permitir la asignación de rutinas del entrenador al usuario.

**RF-11 – Asignación de planes de alimentación**  
El sistema deberá permitir la asignación de planes de alimentación del entrenador al usuario.

**RF-12 – Reportes de progreso**  
El sistema deberá mostrar el progreso del usuario mediante reportes detallados para el entrenador.

**RF-13 – Definición de metas**  
El sistema deberá registrar los objetivos personales con fechas y valores esperados.

**Should Have**

**Funcionalidades importantes pero no críticas para la primera versión.**

**RF-14 – Estadísticas comparativas**  
El sistema debería generar estadísticas automáticas con gráficos comparativos.

**RF-15 – Exportación de reportes**  
El sistema debería generar informes periódicos con opción de exportación.

**RF-16 – Recordatorios**  
El sistema debería enviar recordatorios dentro de los horarios definidos por el usuario.

**RF-17 – Recomendación de ejercicios**  
El sistema debería recomendar ejercicios de acuerdo con las necesidades del usuario.

**RF-18 – Mensajería directa**  
El sistema debería permitir mensajería directa entre usuario y entrenador.

**RF-19 – Publicación de rutinas**  
El sistema debería permitir la publicación de rutinas con permisos configurables.

**Could Have**

**Funcionalidades complementarias que aportan valor adicional.**

**RF-20 – Comunidad**  
El sistema podría permitir la interacción interna mediante comentarios y reacciones.

**RF-21 – Insignias digitales**  
El sistema podría otorgar logros y reconocimientos mediante insignias digitales.

**RF-22 – Compartir en redes sociales**  
El sistema podría publicar estadísticas en redes sociales autorizadas.

**RF-23 – Personalización avanzada**  
El sistema podría permitir la personalización avanzada del perfil con temas y estilos.

**RF-24 – Seguimiento de entrenadores**  
El sistema podría permitir el seguimiento de entrenadores con notificaciones asociadas.

**RF-25 – Biblioteca de rutinas externas**  
El sistema podría almacenar rutinas externas en una biblioteca personal.

**RF-26 – Gamificación**  
El sistema podría incluir mecanismos de gamificación como niveles y retos.

**Won't have**

**Funcionalidades excluidas del alcance actual del proyecto.**

**RF-27 – Inteligencia artificial avanzada**  
El sistema no deberá proporcionar planes personalizados de alimentación mediante inteligencia artificial.

**RF-28 – Videollamadas**  
El sistema no deberá permitir videollamadas con entrenadores.

**RF-29 – Integración con dispositivos externos**  
El sistema no deberá integrar dispositivos inteligentes externos.

**RF-30 – Asesoría médica**  
El sistema no deberá proporcionar asesoría médica profesional.

---
## **2.1 Análisis de la competencia**


 **1. Garmin Connect**

 **Empresa:** Garmin Ltd.  
 **Costo:**  
 - Aplicación gratuita.  
 - Requiere dispositivo Garmin (reloj o banda), el cual tiene costo adicional según el modelo.

 **Descripción**
 Garmin Connect es una plataforma de seguimiento de actividad física y salud que recopila datos provenientes de dispositivos Garmin,      como relojes deportivos o bandas de actividad. Permite visualizar métricas avanzadas como distancia, frecuencia cardíaca, pasos, sueño      y actividades específicas (carrera, ciclismo, natación, entre otras).

 Diferenciador frente a Athletica: 
 Garmin Connect se enfoca principalmente en el monitoreo de actividades deportivas generales y métricas fisiológicas, apoyándose en     hardware especializado.  

  Athletica, en cambio, está diseñada para:
  - Seguimiento estructurado de entrenamientos de fuerza en gimnasio.
  - Registro detallado de series, repeticiones y peso.
  - Integración directa con planes de alimentación.
  - Uso independiente de dispositivos externos.


  **2. Samsung Health**

  **Empresa:** Samsung Electronics  
  **Costo:**  
  - Gratuita.  
  - Preinstalada en dispositivos Samsung y disponible para Android.  
  - Algunas funciones requieren dispositivos adicionales como Galaxy Watch.

  **Descripción**
  Samsung Health es una aplicación integral de salud que permite monitorear actividad física, hábitos de sueño, pasos, frecuencia     cardíaca y registro básico de nutrición. Puede integrarse con otros dispositivos y aplicaciones conectadas.

  Diferenciador frente a Athletica:
  Samsung Health ofrece un seguimiento general de salud y actividad física, pero:

  - No está especializada en el registro detallado de rutinas de fuerza con control de series y pesos.
  - No integra de forma estructurada planes personalizados entrenador–usuario.
  - No está enfocada específicamente en rendimiento físico en gimnasio.

  Athletica propone una solución especializada en entrenamiento de fuerza y nutrición personalizada, orientada a objetivos de   rendimiento.


 **3. Apple Salud (Apple Health)**

  **Empresa:** Apple Inc.  
  **Costo:**  
  - Gratuita.  
  - Incluida en dispositivos Apple (iPhone, Apple Watch).  
  - Algunas funciones dependen del uso de Apple Watch u otros sensores.

   **Descripción**
   Apple Salud actúa como una plataforma centralizadora de datos de salud. Permite recopilar métricas de actividad física, sueño,       nutrición, frecuencia cardíaca y otros indicadores desde múltiples aplicaciones y dispositivos conectados.

  Diferenciador frente a Athletica: 
  Apple Salud se centra en la integración y visualización de datos de salud general. Sin embargo:

  - No está diseñada específicamente para la gestión estructurada de rutinas de entrenamiento de fuerza.
  - No ofrece un sistema detallado de progresión con series, repeticiones y pesos.
  - No integra de manera directa planes de alimentación personalizados enfocados en rendimiento deportivo.

   Athletica, por su parte, se enfoca específicamente en objetivos fitness y rendimiento en gimnasio, integrando entrenamiento y    nutrición en una sola plataforma sin depender de múltiples aplicaciones externas.


### **Conclusión Comparativa**

Aunque Garmin Connect, Samsung Health y Apple Salud ofrecen funcionalidades relacionadas con el monitoreo de actividad y salud, ninguna integra de manera especializada:

- Gestión estructurada de rutinas de fuerza.
- Registro detallado de progresión (series, repeticiones, peso).
- Integración directa de planes nutricionales personalizados.
- Enfoque específico en rendimiento físico.

Athletica se diferencia al ofrecer una solución centrada en entrenamiento de fuerza y nutrición integrada, accesible sin necesidad obligatoria de dispositivos externos.

---
## **Sección 3. *User Story Mapping* y *Backlog* del Producto**

### ***Story Mapping***

![User Story Mapping](https://github.com/user-attachments/assets/1d090d05-b4fc-4eb1-b4b1-bb53af197e85)


### ***Backlog***

- Backlog del proyecto [aquí](https://github.com/users/dsalazar444/projects/3)

### **Sprint 1 *Planning***

Para el desarrollo del proyecto registramos los requisitos funcionales en el Backlog y en los detalles de cada requisito podemos encontrar la descripción, criterios de aceptación, etiquetas sobre la épica, la dificultad usando T-Shirt size y priorización MosCoW. 
Link del Backlog en el punto anterior 👆

# **Sección 4. Diseño de la Arquitectura**

### **4.1 Alcance**
*Objetivo Principal del MVP:* El objetivo principal del MVP de Athletica es desarrollar una versión funcional, usable y técnicamente viable de la aplicación que permita validar el núcleo de la solución propuesta: el registro estructurado y el seguimiento del rendimiento físico y nutricional de los usuarios.

Esta versión inicial se enfoca en proporcionar a los deportistas herramientas confiables para registrar sus entrenamientos, rutinas y alimentación diaria, así como visualizar su progreso a través de métricas y estadísticas básicas que faciliten la toma de decisiones orientadas a mejorar el desempeño físico.

Asimismo, el MVP busca establecer una base sólida para la interacción entre deportistas y entrenadores, permitiendo la asignación de rutinas y la consulta centralizada del progreso, sin incorporar aún funcionalidades avanzadas de comunicación o comunidad. 

De manera complementaria, el sistema integrará una primera aproximación de inteligencia artificial orientada a la recomendación de ejercicios, utilizando el historial de entrenamiento y el nivel del usuario como referencia, garantizando que dichas recomendaciones sean informativas y no clínicas, en concordancia con los límites definidos en los requisitos del proyecto.

### **4.2 Dimensiones del sistema**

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

### **4.2.1 Requisitos no funcionales**


**1. Seguridad**

* RNF-01: El sistema deberá implementar autenticación mediante Firebase Auth, con contraseñas de al menos 8 caracteres que incluyan mayúsculas, minúsculas y números.

* RNF-02: Toda comunicación cliente-servidor deberá usar HTTPS con TLS 1.2+, protegiendo credenciales y registros de entrenamiento.

* RNF-03: Los datos sensibles de los usuarios (peso, progresos, historial) deberán almacenarse encriptados en reposo en la base de datos.

**2.  Usabilidad**

* RNF-04: La interfaz debe cumplir con Material Design (Android) y Human Interface Guidelines (iOS), asegurando coherencia visual entre plataformas.

* RNF-05: Las pantallas deberán adaptarse a diferentes tamaños de dispositivo, manteniendo legibilidad, consistencia y funcionalidad.


**3. Rendimiento**

* RNF-06: La aplicación debe iniciar completamente en menos de 2 segundos en dispositivos de gama media 

* RNF-07: Consultas de historial y métricas deben ejecutarse en menos de 3 segundos

**4. Accesibilidad**

* RNF-08: La interfaz debe ser clara y legible, con botones de al menos 44x44 píxeles para facilitar la interacción durante entrenamientos.

**5. Disponibilidad**

* RNF-9: Datos de usuario críticos deberán replicarse con mecanismos de respaldo diario y posibilidad de restauración en caso de fallo.

### **4.3 Modelado del Dominio**

Principales entidades que componen el dominio del negocio y la solución planteada.


**1. Usuario**

Entidad base que representa a cualquier persona que accede a la plataforma Athletica. Contiene la información general de identificación, credenciales y preferencias del sistema. A partir de esta entidad se derivan los distintos roles del sistema.


**2. Deportista**

Representa al usuario final que utiliza la aplicación para registrar y monitorear su actividad física y alimentación. Almacena información personal y física relevante, como peso, altura, nivel de experiencia y objetivos, permitiendo el seguimiento del progreso deportivo a lo largo del tiempo.

**3. Entrenador**

Entidad que representa al usuario con permisos avanzados para supervisar deportistas. Puede gestionar grupos de entrenamiento, asignar rutinas y planes de alimentación, así como consultar reportes y métricas del rendimiento de sus atletas de forma centralizada.

**4. Grupo de Entrenamiento**

Agrupa a varios deportistas bajo la supervisión de un entrenador. Facilita la organización de usuarios, la asignación de rutinas comunes y el seguimiento colectivo del progreso físico.

 **5. Rutina**

Conjunto estructurado de ejercicios planificados para una sesión o periodo de entrenamiento. Define el tipo de entrenamiento, duración estimada y objetivos específicos, y puede ser reutilizada, compartida o asignada por un entrenador.

**6. Ejercicio**

Entidad que representa un ejercicio base del catálogo de la aplicación. Contiene información general como nombre, descripción, grupo muscular y tipo de ejercicio, y sirve como referencia para la construcción de rutinas.

**7. Ejercicio Rutina**

Representa la configuración específica de un ejercicio dentro de una rutina determinada. Define parámetros como orden, series, repeticiones y tiempo de descanso, adaptando el ejercicio base a un plan de entrenamiento concreto.

**8. Serie Ejecutada**

Entidad que registra la ejecución real de un ejercicio durante una sesión de entrenamiento. Almacena datos como número de repeticiones, peso utilizado, tiempo de descanso y orden dentro del ejercicio, permitiendo un seguimiento detallado del rendimiento.

**9. Registro de Entrenamiento**

Representa una sesión de entrenamiento realizada por el deportista en una fecha determinada. Agrupa las series ejecutadas y almacena información general como duración, calorías estimadas y estado de finalización.

**10. Registro de Comida**

Entidad encargada de almacenar la información de la alimentación diaria del usuario. Incluye datos como fecha, alimentos consumidos, porciones, calorías y macronutrientes, permitiendo el seguimiento nutricional complementario al entrenamiento.

 **11. Estadística**

Entidad que representa los indicadores generados a partir del análisis de los registros del usuario. Incluye métricas como volumen de entrenamiento, progresión de fuerza, calorías consumidas y frecuencia de entrenamiento, facilitando la evaluación del progreso físico.

**12. Reporte**

Representa un resumen estructurado del rendimiento del usuario durante un periodo determinado. Contiene estadísticas consolidadas y es utilizado tanto por el deportista como por el entrenador para analizar resultados y tomar decisiones.

**13. Objetivo**

Entidad que define metas personales del usuario relacionadas con su rendimiento físico, como aumento de fuerza, reducción de peso o mejora de resistencia. Incluye valores esperados y fechas límite para evaluar su cumplimiento.

**14. Publicación**

Permite a los usuarios compartir contenido dentro de la comunidad Athletica, como rutinas o avances personales. Facilita la interacción social, el intercambio de conocimiento y la motivación entre usuarios.

 **15. Mensaje**

Entidad que representa la comunicación directa entre usuarios dentro del sistema. Permite la interacción entre deportistas y entrenadores mediante conversaciones privadas.

 **16. Conversación**

Agrupa los mensajes intercambiados entre dos o más usuarios. Permite mantener un historial organizado de la comunicación dentro de la plataforma.

**17. Notificación**

Entidad encargada de informar al usuario sobre eventos relevantes, como entrenamientos programados, recordatorios, metas o mensajes recibidos. Mejora la interacción y la adherencia al uso de la aplicación.

 **18. Logro**

Representa reconocimientos otorgados al usuario por cumplir metas o hitos específicos dentro de la aplicación. Se utiliza como mecanismo de motivación y gamificación.

**19. Preferencia**

Entidad que almacena las configuraciones personalizadas del usuario, como idioma, formato de notificaciones y opciones visuales de la aplicación.


### **4.3.1 Diagrama del Dominio**
<img alt="Clase UML" src="https://github.com/user-attachments/assets/486e1711-88fa-4f5e-adf2-9d6dcc1ed2fd" />



- **[Link](https://lucid.app/lucidchart/e07fde2e-7d4b-4882-a576-011f889e3f23/edit?viewport_loc=-727%2C120%2C4395%2C2062%2C2siqD6Z4m8hI&invitationId=inv_c6ba0b8e-a19b-4301-95b1-0c449e553ae2)** 



### **4.4 Descripción de los Componentes del Sistema Athletica**


El diseño del sistema Athletica se basa en una arquitectura cliente–servidor de tres capas: presentación, lógica de negocio y datos. 

La capa de presentación está representada por la aplicación móvil, encargada de la interacción con el usuario. La capa de lógica de negocio corresponde al backend desarrollado en Django, que centraliza las reglas del sistema y actúa como único intermediario entre el cliente, la base de datos y los servicios externos. La capa de datos se encarga de la persistencia de la información mediante una base de datos relacional.

Aunque el sistema incluye múltiples componentes funcionales (autenticación, notificaciones, comunidad e inteligencia artificial), estos no constituyen capas independientes, sino servicios y subsistemas integrados dentro de la capa de lógica de negocio o consumidos como servicios cloud externos (SaaS). Dichos servicios cloud permiten delegar funcionalidades complejas (como autenticación, mensajería o análisis inteligente) a plataformas especializadas, mantenimiento y escalabilidad del sistema.

| Componente | Descripción | Responsabilidades | Tecnologías |
|-----------|-------------|-------------------|-------------|
| 1. Frontend (Aplicación Móvil) | Interfaz de usuario que permite la interacción directa de deportistas y entrenadores con la aplicación Athletica. | Autenticación e inicio de sesión del usuario<br>Registro y edición del perfil<br>Gestión de rutinas, ejercicios y entrenamientos<br>Visualización de estadísticas y reportes<br>Registro de alimentación y metas<br>Interacción social (publicaciones, mensajes y notificaciones) | Flutter<br>Dart<br>HTTP / REST<br>Charts (Flutter packages)<br>Firebase Cloud Messaging (FCM) |
| 2. Backend (API de Negocio) | Subsistema central encargado de la lógica de negocio, validación de datos y orquestación de procesos mediante una API REST. | Gestión de usuarios, deportistas y entrenadores<br>Administración de rutinas, ejercicios y entrenamientos<br>Procesamiento de estadísticas y reportes<br>Gestión de planes de alimentación y objetivos<br>Control de permisos y roles<br>Integración con servicios externos | Django<br>Django REST Framework<br>Python<br>JWT |
| 3. Persistencia de Datos | Subsistema responsable del almacenamiento y gestión de la información del sistema, garantizando integridad y consistencia. | Almacenamiento de usuarios, entrenamientos y rutinas<br>Persistencia de datos nutricionales y estadísticas<br>Gestión de relaciones entre entidades del dominio | PostgreSQL<br>Django ORM |
| 4. Autenticación y Seguridad | Componente encargado de garantizar el acceso seguro a la plataforma y la protección de la información sensible. | Registro e inicio de sesión de usuarios<br>Validación de credenciales<br>Gestión de tokens de acceso<br>Protección de endpoints | Firebase Authentication<br>JWT<br>HTTPS |
| 5. Notificaciones | Subsistema encargado de la gestión y envío de notificaciones y recordatorios relevantes para los usuarios. | Envío de recordatorios de entrenamientos<br>Alertas de metas, logros y mensajes<br>Notificaciones de actividades del entrenador | Firebase Cloud Messaging (FCM)<br>Django Tasks / Celery |
| 6. Comunidad y Comunicación | Subsistema que permite la interacción social entre los usuarios de la plataforma. | Gestión de publicaciones y rutinas compartidas<br>Sistema de mensajería privada<br>Gestión de comentarios y reacciones | Django REST Framework |
| 7. Inteligencia Artificial (IA) | Componente encargado del análisis de datos del usuario y generación de recomendaciones personalizadas mediante servicios de IA externos. | Análisis del historial de entrenamientos y progreso<br>Generación de recomendaciones personalizadas<br>Soporte a la toma de decisiones del deportista | APIs externas de IA<br>HTTP / REST<br>Django como intermediario<br>JSON |


### **4.5 Diagrama de componentes del sistema**

<img  alt="image" src="https://github.com/user-attachments/assets/3395f79c-f361-4620-95d3-08ab31a77b28" />

- **[Link](https://app.creately.com/d/a6Xw27Pr9mn/edit
)** 


## **Sección 5. Diseño de Interfaces**

<img width="900" height="700" alt="Prototipos" src="https://github.com/user-attachments/assets/8dd7ed38-4bb3-4071-9e3d-dd550a476982" />

**Link:** Demo Figma [aquí](https://www.figma.com/make/bW1o2RyLs23eo0JhEaV6dP/Fitness-app-design-Athletica?fullscreen=1&t=xvkwaSWUjLup2GnT-1)

### **Sección 5.1 Pruebas de uso con 2 personas probando el demo (no el PO)**


Feedback general, la pantalla de comunidad puede generar confusión si hago parte de un grupo de entrenamiento, cambiar a Blog.

Mejorar la disposición de información en el perfil para que sea mas claro y fácil de encontrar todo.

Podríamos omitir algunas funcionalidades para un usuario entrenador y para este tipo de usuario centrar los datos que se presentan mas en los grupos de trabajo de tiene y sus ejercicios asigandos

|<a name="_heading=h.1fob9te"></a>**Tarea**|**Feedback**|
| :-: | :-: |
|**Tipo cliente**|**Usuario**|
|Llega a la sección de comida|Es fácil llegar porque el acceso es directo y lineal, las acciones que tengo que hacer son intuitivas |
|Encontrar ejercicios asignados|Es difícil encontrar porque está muy escondido, debería estar en la pestaña de ejercicios o en el perfil pero de manera más visible|
|Compartir métricas con el entrenador|La opción de compartir métricas también debería estar en ejercicios, tiene que ser más visible|
|**Tipo cliente**|**Entrenador**|
|Completar datos iniciales |El usuario entrenador no debería llenar un formulario igual al de usuario ya que siente que no son muy necesario para alguien como entrenador|
|Buscar dónde está el grupo de entrenamiento|Llega a esta sección luego de investigar la página de entrenamientos, tiene más sentido que esté en esta página|


</details>


<details>
<summary> 🌟 Entregable 2 </summary>

# Caso de Negocio – Sprint 1

## Sección 1. Descripción del Negocio (Juan Pablo)

| **Categoría**              | **Detalle** |
|--------------------------|-------------|
| **Descripción del Negocio** | • Athletica es una aplicación móvil orientada al fitness y bienestar físico que busca centralizar en una sola plataforma las herramientas necesarias para que los usuarios gestionen su proceso de entrenamiento y salud. La aplicación está dirigida tanto a personas que entrenan de forma independiente como a entrenadores personales que desean gestionar el progreso de múltiples clientes. |
| **Misión y Visión**       | • A largo plazo, Athletica busca consolidarse como una plataforma integral de bienestar físico en mercados de habla hispana, iniciando en España y expandiéndose progresivamente a Latinoamérica. La solución propuesta es coherente con esta dirección, ya que integra en un solo ecosistema funcionalidades clave como gestión de rutinas, seguimiento del progreso y registro de alimentación, respondiendo a la necesidad actual de centralización en el sector fitness.<br>la propuesta de valor es clara al ofrecer una experiencia accesible, personalizada y unificada que elimina la dependencia de múltiples herramientas externas, permitiendo tanto a deportistas como a entrenadores gestionar y optimizar su rendimiento desde una sola plataforma. En el futuro, Athletica busca fortalecer esta propuesta mediante la incorporación de analítica avanzada, inteligencia artificial y conexión con dispositivos wearables, aumentando el nivel de personalización y el valor entregado al usuario. |

---
## Sección 2. Análisis del Mercado
---

### 2.1. Investigación de Mercado

#### Tamaño y crecimiento del mercado global de apps de fitness

El mercado global de apps de fitness fue valorado en USD 12.91 mil millones en 2025, con una proyección de crecimiento a una tasa compuesta anual (CAGR) del 13.5% de 2026 a 2034. El segmento de mayor tracción es el de ejercicio y pérdida de peso, pero el de seguimiento de actividad es el de crecimiento más acelerado, impulsado por la IA, dispositivos wearables y servicios de entrenamiento online.

Fuente: Grand View Research — Global Fitness App Market
https://www.grandviewresearch.com/horizon/outlook/fitness-app-market/spain

#### Mercado en España (mercado principal de Athletica)

El mercado de apps de fitness en España generó USD 224.1 millones en 2024 y se proyecta alcanzar USD 761.4 millones para 2033, con una CAGR del 14.4%. El segmento dominante es ejercicio y pérdida de peso con el 61.89% del mercado, mientras que el seguimiento de actividad es el de mayor velocidad de crecimiento.

España cuenta con 4,561 gimnasios y 5.4 millones de usuarios activos. El 16.5% de la población española asiste al gimnasio, con el 40% de los jóvenes entre 14 y 24 años como grupo más activo. Además, el uso de tecnología wearable en España creció un 22% en 2023, y el 35% de los usuarios practican entrenamiento híbrido (combinando gimnasio y hogar).

Fuentes:
- Market Data Forecast — Spain Fitness App Market: https://www.marketdataforecast.com/market-reports/fitness-app-market
- Wifitalents — Spain Fitness Industry Statistics: https://wifitalents.com/spain-fitness-industry-statistics/

#### Mercado en Latinoamérica (mercado secundario)

El mercado de apps de fitness en Latinoamérica fue valorado en USD 0.67 mil millones en 2024 y se espera alcanzar USD 6.13 mil millones para 2033, con una CAGR del 27.88%. Este crecimiento es impulsado por la penetración móvil, cambios de estilo de vida y una creciente cultura del fitness urbano. Según la Encuesta de Consumidores de Fitness de América Latina 2024 (HFA + ABC Fitness, 3.699 encuestados), el 61% de los consumidores latinoamericanos hace ejercicio varias veces por semana y el 78% al menos varias veces al mes.

Fuentes:
- Market Data Forecast — LatAm Fitness App: https://www.marketdataforecast.com/market-reports/latin-america-fitness-app-market
- Health & Fitness Association — LatAm 2024 Survey: https://es.healthandfitness.org/improve-your-club/industry-news/latin-americans-embrace-fitness-facilities-as-key-to-active-lifestyles/

#### Tendencia clave: las apps son parte del entrenamiento cotidiano

Según el ranking ACSM 2026, las apps de fitness ocupan el puesto número 4 entre las tendencias del sector, consolidándose dentro del top 5 como herramientas que los usuarios ya no ven como un complemento opcional, sino como parte real de su rutina diaria.

Fuente: Virtuagym ES — Tendencias ACSM 2026: https://business.virtuagym.com/es/blog/tendencias-fitness/

---

### 2.2. Segmentación del Mercado

El mercado de Athletica se puede segmentar en tres dimensiones clave:

#### Por tipo de usuario / rol

| Segmento | Descripción | Relevancia para Athletica |
|---|---|---|
| Deportistas independientes | Personas que entrenan por cuenta propia en el gimnasio sin entrenador | Núcleo de usuarios; necesitan seguimiento y planificación |
| Deportistas supervisados | Clientes activos de un entrenador personal; siguen rutinas asignadas y son monitoreados | Segmento dependiente del entrenador; la app es su canal de comunicación y seguimiento con él |
| Entrenadores personales | Profesionales que gestionan progreso de múltiples clientes | Segmento B2B/B2C; necesitan herramientas de gestión de grupos |
| Usuarios casuales de fitness | Personas con rutinas informales o intermitentes | Segmento de entrada; atraídos por facilidad y comunidad |

Nota conceptual: el segmento de deportistas supervisados es clave porque su adopción de Athletica no es autónoma — depende de que su entrenador use la plataforma. Esto crea un efecto de arrastre: cada entrenador que adopta Athletica incorpora consigo a todos sus clientes supervisados, multiplicando la base de usuarios de forma orgánica.

#### Por rango etario

Los consumidores de entre 18 y 34 años representan el 67% de los usuarios de apps de fitness a nivel global, lo que convierte a millennials y Gen Z en el segmento demográfico central de Athletica. En México, más del 50% de los usuarios de apps de fitness tienen menos de 35 años (Statista, 2023).

Fuente: Statista — Usuarios fitness apps México por edad: https://es.statista.com/estadisticas/1177511/usuarios-fitness-apps-wearables-mexico-edad/

#### Por comportamiento de uso

Según RunRepeat, el 35% de los usuarios de fitness apps las utilizan diariamente y el 40% varias veces por semana, lo que indica alta frecuencia de uso potencial para una app de seguimiento de entrenamientos.

Fuente: El Nacional — Fitness Apps y hábitos de ejercicio: https://www.elnacional.com/2025/01/las-fitness-apps-han-modificado-la-relacion-de-las-personas-con-el-ejercicio/

#### Por plataforma

Android domina en volumen de descargas (aproximadamente 47%), especialmente en economías emergentes y mercados de precio sensible, mientras que iOS lidera en ingresos (aproximadamente 52%), siendo el formato predominante en mercados premium. Para España y Latinoamérica hispanohablante, una estrategia multiplataforma es indispensable.

Fuente: Market Growth Reports — Fitness App Market: https://www.marketgrowthreports.com/es/market-reports/fitness-app-market-100842

---

### 2.3. Clientes Objetivo

Athletica tiene cuatro perfiles de cliente objetivo bien definidos:

---

**Perfil 1 — El Deportista Independiente (18–34 años)**

Asiste al gimnasio 3–5 veces por semana con objetivos concretos (hipertrofia, resistencia, pérdida de peso). Actualmente registra sus entrenamientos en notas o cuadernos sin estructura analítica. El 55% de los jóvenes españoles de 18 a 24 años sigue a influencers de fitness en redes sociales, lo que indica alta receptividad a plataformas digitales y funciones de comunidad. Su motivación principal es ver progreso cuantificable y compararse con otros. Encaja directamente con la función de rutinas compartidas y estadísticas visuales de Athletica.

Fuente: Wifitalents — Spain Fitness Industry Statistics: https://wifitalents.com/spain-fitness-industry-statistics/

---

**Perfil 2 — El Entrenador Personal**

Gestiona entre 5 y 20 clientes simultáneamente, con dificultad para consolidar el progreso de cada uno. En España los entrenadores personales cobran un promedio de 25 a 50 euros por hora en sesiones freelance, y el entrenamiento remoto ya representa el 8% de sus ingresos totales. La consolidación del sector (Basic-Fit adquirió 47 clubes RSG en España en 2024) está empujando a los entrenadores independientes hacia plataformas digitales o modelos de afiliación. Su necesidad clave es una herramienta centralizada para monitorear métricas de sus clientes en tiempo real. Athletica responde directamente a este dolor con su módulo de gestión de grupos.

Fuentes:
- OBS Business School — Sport & Fitness Industry: https://www.obsbusiness.school/en/faculty-and-research/reports/obs-report-the-sport-and-fitness-industry
- Future Market Insights — Personal Fitness Trainer Market: https://www.futuremarketinsights.com/reports/personal-fitness-trainer-market

---

**Perfil 3 — El Usuario Casual de Fitness**

Entrena de forma irregular o apenas está iniciando, con alta tasa de abandono en los primeros 3 meses. Latinoamérica tiene una población joven familiarizada con apps y redes sociales, especialmente receptiva a funciones de gamificación y comunidad en apps de fitness. Busca una curva de aprendizaje baja y motivación externa. La función de rutinas prearmadas y compartidas de Athletica es su principal gancho de retención. Las apps de fitness funcionan especialmente bien como apoyo entre sesiones, como recordatorios que refuerzan el hábito y herramientas para registrar avances, siendo su uso más común en perfiles jóvenes y urbanos.

Fuente: Marketing para Gimnasios — Tendencias Fitness 2026: https://marketingparagimnasios.com/tendencias-fitness-2026-todo-lo-que-debes-saber/

---

**Perfil 4 — El Deportista Supervisado (17–45 años)**

Está bajo la guía de un entrenador personal; sigue rutinas asignadas y espera retroalimentación estructurada sobre su progreso. A diferencia del deportista independiente, no diseña su propio plan — su rol es ejecutar, registrar y recibir feedback.

Su frustración principal es que la comunicación con su entrenador ocurre por WhatsApp, hojas de Excel o simplemente de memoria, sin trazabilidad ni visualización clara del avance. En España, el entrenamiento remoto ya representa el 8% de los ingresos de los entrenadores personales, lo que implica que una fracción creciente de deportistas supervisados nunca ve a su entrenador en persona — haciendo que una app de seguimiento compartido sea el único canal viable de comunicación estructurada.

El 61% de los consumidores latinoamericanos hace ejercicio varias veces por semana, y dentro de ese grupo, quienes están bajo supervisión profesional representan el segmento con mayor intención de continuidad y menor tasa de abandono, al tener una figura de accountability externa.

Su motivación principal es cumplir con lo que el entrenador asigna, ver que su progreso es visible y reconocido, y sentir que el entrenador tiene control real sobre su evolución. Es el receptor natural del módulo de gestión de grupos de Athletica — recibe rutinas, registra ejecución y comparte métricas con su entrenador desde la misma plataforma, cerrando el ciclo que hoy está roto.

Fuentes:
- Wifitalents — Spain Fitness Industry Statistics: https://wifitalents.com/spain-fitness-industry-statistics/
- Health & Fitness Association — LatAm 2024 Survey: https://es.healthandfitness.org/improve-your-club/industry-news/latin-americans-embrace-fitness-facilities-as-key-to-active-lifestyles/

---

**Relación entre Perfil 2 y Perfil 4**

Los perfiles del entrenador personal y el deportista supervisado son interdependientes dentro de Athletica. El entrenador es el nodo de captación y el deportista supervisado es el usuario retenido por esa red. Adquirir un entrenador equivale potencialmente a adquirir entre 5 y 20 usuarios adicionales de forma simultánea, lo que convierte al entrenador personal en el segmento de mayor apalancamiento estratégico para el crecimiento de la plataforma.

---

**Insight general sobre comportamiento y preferencias**

En España, el 21% de los usuarios de gimnasio ya utilizan apps de fitness en sus smartphones (dato 2023), y el sector observa un consumidor más consciente, diversificado y tecnológicamente integrado. Esto indica que el mercado está en fase de adopción temprana-avanzada, ideal para el ingreso de Athletica con una propuesta diferenciada por comunidad y herramientas para entrenadores.

Fuente: Wifitalents — Spain Fitness Industry Statistics: https://wifitalents.com/spain-fitness-industry-statistics/

---

## Sección 3. Producto o Servicio (Laura)

| **Categoría**                     | **Detalle** |
|----------------------------------|-------------|
| **Descripción del Producto / Servicio** | Athletica es una aplicación móvil, la cual esta orientada al desarrollo de hábitos saludables y el bienestar físico, la principal función es acompañar a los usuarios en sus procesos de mejorar su condición física de una manera personalizada y accesible. El objetivo es integrar en un soo entorno herramientas que normalmente hay que buscarla en diferentes sitios como lo son planes de entrenamiento, seguimiento del progreso, seguimiento de alimentación, etc. <br> El sistema permite a los usuarios registrarse y crear un perfil detallado donde ingresan información relevante como edad, peso, altura, nivel de actividad física, género y objetivos personales (por ejemplo, pérdida de peso, aumento de masa muscular o mantenimiento). A partir de estos datos, Athletica puede ofrecer recomendaciones y planes de entrenamiento adaptados a las características de cada usuario.<br> Entre sus funcionalidades principales se encuentran:<br>•	Gestión de usuarios: registro, inicio de sesión y autenticación segura.<br> •Perfil personalizado: almacenamiento y actualización de datos físicos y objetivos.<br> •Generación de rutinas: creación de planes de entrenamiento ajustados al nivel y metas del usuario.<br> •Seguimiento del progreso: registro de cambios físicos (peso, medidas, rendimiento) a lo largo del tiempo.<br> •Visualización de contenido fitness: acceso a ejercicios, rutinas guiadas e información relevante.<br> •Interacción con el sistema: posibilidad de recibir recomendaciones dinámicas según el avance del usuario.<br> Athletica busca resolver una problemática común: muchas personas desean mejorar su salud física, pero no cuentan con el conocimiento, la guía o el acompañamiento necesario para hacerlo de forma efectiva. Además, los entrenadores personales o programas especializados suelen ser costosos o poco accesibles.<br> En este sentido, la plataforma actúa como un asistente digital que orienta al usuario en cada etapa de su proceso, reduciendo la incertidumbre y facilitando la toma de decisiones relacionadas con el ejercicio físico. De esta manera, Athletica no solo proporciona información, sino que también acompaña activamente al usuario en su evolución.|
| **Propuesta de Valor**            | • La propuesta de valor de Athletica se basa en ofrecer una experiencia fitness integral, personalizada y accesible, que permita a los usuarios alcanzar sus objetivos físicos sin necesidad de recurrir a múltiples herramientas o servicios externos. <br> Uno de los principales beneficios es la centralización de funcionalidades, ya que el usuario puede gestionar todo su proceso de entrenamiento desde un solo lugar: desde la planificación hasta el seguimiento del progreso. Esto elimina la necesidad de utilizar varias aplicaciones <br>• Además, Athletica ofrece:<br> •Accesibilidad: la plataforma puede utilizarse desde cualquier dispositivo con conexión a internet, permitiendo al usuario entrenar en cualquier momento y lugar.<br> •Acompañamiento constante: mediante el seguimiento del progreso y recomendaciones continuas, el usuario se mantiene motivado y enfocado en sus objetivos.<br> •	Ahorro económico: reduce la dependencia de entrenadores personales o programas costosos, ofreciendo una alternativa más asequible.<br> •	Facilidad de uso: su diseño intuitivo permite que personas sin experiencia previa en fitness puedan utilizarla sin dificultad.<br> •	Motivación y disciplina: al visualizar avances y cumplir metas, el usuario desarrolla hábitos más consistentes.
 |

---

## Sección 4. Casos de Pruebas Funcionales (Alejo y Salomé)

| **Categoría**                     | **Detalle** |
|----------------------------------|-------------|
| **Casos de Pruebas (CP)**         | • Las historias de usuario (HU) del Sprint 1 tienen criterios de aceptación y CP funcional asociados.<br>• Los CP se insertan asociados a las historias de usuario.<br>• Ejemplo: “Dada la situación xxxxx, cuándo ocurre xxxxx debe pasar xxxxx”. |
| **Ejecución de Pruebas y Errores** | • Evidencia de ejecución de pruebas.<br>• Reporte de errores como bugs.<br>• Documentación de ejecución. |
| **Conexión HU - CP - Errores**    | • Relación lógica entre HU, CP y errores.<br>• Los CP deben estar ligados a requisitos.<br>• No probar sin objetivo claro. |


Este documento presenta el diseño y ejecución de pruebas correspondientes a las historias de usuario (HU) desarrolladas en el Sprint 1 del proyecto. Su objetivo es validar que las funcionalidades implementadas cumplen con los criterios de aceptación definidos, garantizando el correcto funcionamiento del sistema.

Para cada historia de usuario se han definido criterios de aceptación que permiten establecer las condiciones que debe cumplir el sistema. A partir de estos criterios, se diseñan los casos de prueba (CP), los cuales describen escenarios específicos de validación. Las historias de usuario, junto con sus respectivos casos de prueba, se encuentran registradas en el backlog del proyecto.

Adicionalmente, se incluye la ejecución de los casos de prueba, donde se registran los resultados obtenidos, el estado de cada prueba y la posible identificación de errores (bugs). Esto permite mantener una trazabilidad clara entre las historias de usuario, los casos de prueba y los resultados obtenidos.

[🔗 Backlog del Proyecto](https://github.com/users/dsalazar444/projects/3)

A continuación, se presenta una captura de ejemplo del backlog, donde se evidencia la relación entre las historias de usuario y los casos de prueba:

<img alt="image" src="https://github.com/user-attachments/assets/84fd8a33-71fc-4ad2-8a43-b5146ac385a3" />
<img alt="image" src="https://github.com/user-attachments/assets/cdfd9617-56d9-4e77-9072-99556e19026b" />
<img alt="image" src="https://github.com/user-attachments/assets/99e36959-6f20-42e4-8170-283976f7db2f" />
<img width="884" height="658" alt="image" src="https://github.com/user-attachments/assets/4e63aaf3-9d50-490a-94ea-ea146d60f284" />


---

</details>
