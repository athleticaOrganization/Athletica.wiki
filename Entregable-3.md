# 🌟 Entregable 3


# 1. Segunda Versión del Caso de Negocio
[cite_start]Actualizar la Wiki según el "Esquema del Caso de Negocio" enfocándose en las siguientes secciones[cite: 27, 28]:

# 2. Finanzas
## 2.1. Presupuesto Pre-Operación
[cite_start]Costo de desarrollar el producto antes de salir al mercado[cite: 34].

| RUBROS | UNIDAD | COSTO UNITARIO | CANTIDAD | SUBTOTAL |
| :--- | :--- | :--- | :--- | :--- |
| PERSONAL | | | | |
| EQUIPOS | | | | |
| LICENCIAS / ACTIVOS DIGITALES | | | | |
| TRANSPORTE | | | | |
| REGISTRO DE PROPIEDAD INTELECTUAL | | | | |
| PUBLICIDAD | | | | |
| **TOTAL** | | | | |
[cite_start]*Fuente: [cite: 33]*

## 2.2. Presupuesto de Operación
[cite_start]Costos de distribución, venta y uso una vez lanzado el producto[cite: 37].

* [cite_start]**Costos Fijos:** Independientes del volumen de clientes (valor mensual)[cite: 39, 40].
* [cite_start]**Costos Variables:** Asociados a la cantidad de productos o clientes[cite: 43, 44].

# 3. Riesgos
## 3.1. Inventario de Riesgos

Identifique los posibles riesgos asociados al desarrollo y operación del proyecto,

Se realizó un análisis de riesgos basado en la identificación de amenazas técnicas, operativas, legales y de negocio que podrían afectar el desarrollo y operación del sistema. Cada riesgo fue evaluado en términos de probabilidad e impacto para determinar su nivel de criticidad

| Categoría   | ID  | Riesgo                          | Descripción                                                                 | Impacto Potencial                                      |
|------------|-----|---------------------------------|-----------------------------------------------------------------------------|--------------------------------------------------------|
| Seguridad  | R1  | Brecha de Ciberseguridad        | Acceso no autorizado a datos biométricos y personales.                      | Crisis legal y reputacional severa.                     |
| Técnico    | R2  | Falla de Infraestructura        | Caída del hosting o base de datos.                                          | App inoperativa; pérdida de sesiones activas.           |
| Legal      | R3  | Incumplimiento Normativo        | No cumplir con Ley de Protección de Datos (GDPR/Habeas Data).               | Multas legales y cierre de la plataforma.               |
| Operativo  | R4  | Recomendaciones de IA Erróneas  | IA sugiere cargas peligrosas para el usuario.                               | Lesiones físicas; demandas por negligencia.             |
| Negocio    | R5  | Baja Adopción de Entrenadores   | Los entrenadores prefieren seguir con Excel/WhatsApp.                       | Crecimiento estancado; falla del modelo de red.         |
| Financiero | R6  | Costos Excedidos de APIs        | El uso de OpenAI/Firebase supera el presupuesto del MVP.                    | Insostenibilidad económica del proyecto.                |
| Usabilidad | R7  | Abandono en Onboarding          | El registro es muy largo y el usuario se rinde.                             | Baja tasa de conversión de descargas a usuarios activos.|
| Humano     | R8  | Rotación del Equipo             | Salida de un desarrollador clave del proyecto.                              | Retrasos críticos en entregas de Sprints.               |
| Técnico    | R9  | Fragmentación de Android        | Fallos visuales en dispositivos de gama baja o pantallas pequeñas.          | Mala percepción de calidad en gran parte del mercado.   |
| Datos      | R10 | Inconsistencia de Sincronización| Datos no guardados por pérdida de internet en el gimnasio.                  | Pérdida de confianza del usuario en su progreso.        |
| Competencia| R11 | Reacción de Competidores        | Apps líderes lanzan funciones similares gratis.                             | Reducción de la propuesta de valor diferenciada.        |
| Técnico    | R12 | Obsolescencia de Librerías      | Dependencias de Flutter/Dart dejan de recibir soporte.                      | Vulnerabilidades de seguridad y fallos futuros.         |
| Datos      | R13 | Pérdida de Integridad BD        | Corrupción de registros por fallos de lógica.                               | Reportes de progreso incorrectos o vacíos.              |
| Operativo  | R14 | Falsas Métricas de Progreso     | El usuario ingresa datos falsos que afectan estadísticas.                   | Desmotivación por falta de resultados reales.           |

#### 3.2. Matriz de Probabilidad e Impacto

Ubíquelos en la matriz de probabilidad e impacto.


<img alt="image" src="https://github.com/user-attachments/assets/af2bd65b-f0fc-4b2f-a07b-5cd7586698ba" />

Para la evaluación objetiva de los riesgos, se definieron escalas numéricas en ambos ejes de la matriz:

| Tipo        | 1            | 2              | 3        | 4             | 5            |
|------------|--------------|----------------|----------|---------------|--------------|
| Probabilidad | Raro         | Poco probable  | Posible  | Muy probable  | Seguro       |
| Impacto      | Despreciable | Marginal       | Moderado | Crítico       | Catastrófico |

Entonces el riesgo es R=P*I

### Clasificación del Riesgo

El resultado numérico obtenido se traduce en niveles cualitativos según los siguientes rangos:

| Rango (R) | Nivel de Riesgo |
|----------|----------------|
| 1 – 4    | Mínimo         |
| 5 – 8    | Bajo           |
| 9 – 12   | Moderado       |
| 13 – 16  | Alto           |
| 17 – 25  | Extremo        |



## 3.3. Matriz RACI
| Actividad de gestión de riesgos | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder |
| :--- | :---: | :---: | :---: | :---: |
| 1. Identificar riesgos | A | R | C | I |
[cite_start]*Fuente: [cite: 57]*

## 3.4. Estrategias de Mitigación
[cite_start]Plantear al menos una estrategia de mitigación o contención por cada riesgo identificado[cite: 58, 59].

---

## 4. Protocolo de Pruebas de Usabilidad
[cite_start]**Nota:** En este Sprint solo se planean; la ejecución será en el Sprint 3[cite: 63].

* [cite_start]**Tareas:** Deben ser comprensibles y representar objetivos reales del usuario[cite: 64].
* [cite_start]**Hipótesis y Preguntas:** Alineadas con las tareas y con criterios de evaluación medibles (tiempo, éxito, errores, satisfacción)[cite: 64].

---

## 5. Pruebas Automáticas de Software
[cite_start]Estrategia para garantizar calidad y funcionamiento[cite: 66].

| Funcionalidad | Tipo de Prueba | Justificación |
| :--- | :--- | :--- |
| (Ej: Algoritmo, Historia de Usuario) | (Ej: Unitarias, E2E, Integración) | ¿Por qué este tipo para esta función? |
[cite_start]*Fuente: [cite: 68]*

**Requisitos Técnicos:**
* [cite_start]**Cobertura:** Cada funcionalidad debe tener al menos 2 pruebas (Happy Path y Flujo Alternativo)[cite: 71, 72].
* [cite_start]**Análisis Estático:** Corregir hallazgos del Sprint 1[cite: 74].
* [cite_start]**CI/CD:** Ejecución automática en cada Pull Request; evitar merge si fallan[cite: 75].

---

## 6. Desarrollo de Código (MVP V2)
* [cite_start]**Entregable:** Repositorio con el desarrollo funcional mínimo planeado para este ciclo[cite: 79].
* [cite_start]**Criterios:** Cumplimiento de historias de usuario y uso adecuado de Git[cite: 80].

---

## 7. Ceremonias y Evidencias
[cite_start]Es obligatorio mantener un repositorio con evidencias de las ceremonias del equipo (actas, fotos, grabaciones), ya que tienen peso en la rúbrica[cite: 4, 5, 19].