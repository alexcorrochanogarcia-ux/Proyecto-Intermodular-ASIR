# 1. Introducción

## 1.1. Título del reto

**Digitalización, centralización de servicios y publicación web de catálogo para PYME industrial en el entorno de Crevillent**

---

## 1.2. Análisis y elección de propuesta

### Propuestas analizadas

1. **Propuesta A — Plataforma web de catálogo y gestión para empresa fabricante/comercializadora de componentes y textiles/productos industriales en Crevillent:** Enfocada en resolver la falta de presencia digital estructurada, el mantenimiento manual de información dispersa y la necesidad de una infraestructura de red y servicios fiable.
2. **Propuesta B — Portal de reservas y gestión interna para centro de servicios local:** Enfocada en agenda de citas, facturación básica y gestión de clientes con menor complejidad en infraestructura de red segmentada y alta disponibilidad.

### Ventajas y desventajas comparadas

| Criterio | Propuesta A (Catálogo y servicios para PYME industrial) | Propuesta B (Portal de gestión y reservas local) |
| :--- | :--- | :--- |
| **Alineación con módulos ASIR** | Muy alta: permite integrar bases de datos de catálogo/usuarios, servicios web, segmentación/servicios de red, administración de sistemas y seguridad/alta disponibilidad. | Media: cubre bien aplicaciones web y base de datos, pero ofrece menor profundidad natural en servicios de red avanzados y escenarios de alta disponibilidad. |
| **Complejidad técnica** | Media-alta, ideal para demostrar competencias de 2.º de ASIR sin perder viabilidad en el plazo del proyecto. | Media, más centrada en lógica de aplicación que en infraestructura de sistemas y red. |
| **Impacto de negocio** | Alto: mejora la visibilidad externa, estandariza información y reduce errores operativos internos. | Medio: optimiza procesos internos cotidianos, con menor proyección externa. |

### Justificación de la elección

Se selecciona la **Propuesta A** porque permite abordar de forma equilibrada y realista todos los módulos de **2.º de ASIR** (**ASGBD**, **ASO**, **IAW**, **Servicios de Red e Internet** y **Seguridad y Alta Disponibilidad**), partiendo de una necesidad clara de digitalización y estructuración de datos y servicios.

---

## 1.3. RA1.1 — Caracterización del reto

### Contexto de la organización

Organización de tamaño PYME vinculada al tejido productivo local de **Crevillent** (Alicante), dedicada a la gestión, distribución y presentación de productos y servicios con operativa diaria repartida entre puestos administrativos, gestión de catálogo y acceso externo de clientes y colaboradores.

### Problemática o necesidad (diferenciada de la solución)

- **Problemática / necesidad:** La información de productos, servicios y gestiones internas se encuentra fragmentada o desactualizada, dificultando el acceso rápido y fiable tanto para el personal interno como para clientes externos. Además, la ausencia de procedimientos centralizados de respaldo, control de accesos y continuidad del servicio expone la operativa a interrupciones y pérdidas de información.
- **Diferencia frente a la solución:** Definir *qué problema existe* (dispersión de información, baja visibilidad digital y riesgo ante fallos o accesos no autorizados) es distinto de elegir *qué herramientas concretas* se implantarán (como un motor de base de datos específico, un sistema operativo concreto o un servidor web determinado), decisiones que se abordan en el alcance y diseño técnico.

### Objetivos del proyecto

#### Objetivo general

Diseñar, implantar y documentar una solución integral de publicación web, gestión de datos y administración de sistemas y red que dé respuesta a las necesidades de digitalización, seguridad y continuidad de la organización.

#### Objetivos específicos

- **OE1:** Estructurar y centralizar la información de catálogo y gestión mediante un modelo de datos relacional administrado con garantías de integridad y respaldo.
- **OE2:** Desplegar y configurar los servicios del sistema operativo y de red necesarios para una comunicación segura y segmentada.
- **OE3:** Publicar una aplicación web accesible, clara y adaptable a distintos dispositivos para mostrar la oferta y gestionar la información autorizada.
- **OE4:** Aplicar medidas de seguridad, control de acceso y mecanismos de alta disponibilidad o recuperación ante fallos.

### Interesados y mapa de interesados

| Interesado | Relación con el proyecto | Necesidad principal |
| :--- | :--- | :--- |
| **Dirección de la empresa** | Promotor y responsable de la toma de decisiones | Mejorar la visibilidad, reducir costes operativos y garantizar la continuidad del negocio |
| **Personal de administración y gestión** | Usuario interno habitual del sistema | Gestionar información de forma ágil, fiable y sin duplicidades |
| **Clientes y visitantes externos** | Usuario final de la información pública | Consultar catálogo y datos actualizados de forma rápida desde cualquier dispositivo |
| **Equipo de administración de sistemas (ASIR)** | Responsable de despliegue, mantenimiento y seguridad | Contar con sistemas estables, documentados, respaldados y protegidos |
| **Equipo docente / tribunal evaluador** | Evaluador del Proyecto Intermodular | Verificar el cumplimiento de los resultados de aprendizaje y competencias del ciclo |

---

## 1.4. RA1.2 — Análisis del contexto

- **Contexto empresarial:** PYME de estructura compacta con modelo de negocio orientado a la oferta de productos/servicios especializados y atención directa, donde la fiabilidad operativa y la confianza del cliente son claves.
- **Contexto tecnológico:** Entorno con convivencia de equipos de trabajo y servicios de red básicos, con margen de mejora en estandarización, automatización de copias de seguridad, segmentación de red y documentación técnica formal.
- **Contexto del mercado:** Sector competitivo en el que la presencia digital clara, la rapidez de consulta y la disponibilidad continua de la información marcan diferencia frente a competidores que operan de forma manual o poco visible en internet.
- **Contexto social y geográfico (Crevillent):** Crevillent cuenta con una fuerte tradición industrial, comercial y asociativa en el sur de la provincia de Alicante, con estrecha relación entre el tejido económico local, las vías de comunicación comarcales y la necesidad de proyectar su actividad más allá del ámbito local sin perder cercanía.

### Análisis DAFO

| Fortalezas (Internas - Positivas) | Debilidades (Internas - Negativas) |
| :--- | :--- |
| - Conocimiento directo del negocio y trato cercano con clientes.<br>- Estructura ágil para adoptar mejoras operativas. | - Procesos parcialmente manuales o dispersos.<br>- Limitación de recursos técnicos y de personal TI dedicado. |
| **Oportunidades (Externas - Positivas)** | **Amenazas (Externas - Negativas)** |
| - Mayor visibilidad online y captación de clientes mediante web.<br>- Adopción de buenas prácticas de seguridad y automatización. | - Incremento de amenazas de ciberseguridad y pérdida de datos.<br>- Competencia con mayor madurez digital. |

---

## 1.5. RA1.3 — Alcance del proyecto

### Alcance funcional

- **Incluido:** Definición del reto, análisis de contexto y requisitos; diseño de base de datos para catálogo/gestión; despliegue de servicios web y de red; panel o flujo de gestión de contenidos; políticas básicas de seguridad y copias de seguridad; documentación en Markdown publicada como web.
- **Excluido:** Pasarela de pago real con liquidación financiera en producción, integraciones contables externas complejas o soporte 24/7 presencial fuera del alcance académico del proyecto.

### Alcance técnico

- Documentación técnica redactada en **Markdown**, gestionada en **GitHub** y generada como sitio web estático con **MkDocs**, **GitHub Actions** y **GitHub Pages**.
- Entorno técnico de prácticas y pruebas orientado a servicios web, bases de datos, administración de sistemas operativos, servicios de red y seguridad/alta disponibilidad.

### Alcance temporal

- **Fase 1 (Semana 1–2):** Caracterización del reto, contexto, alcance y requisitos (RA1) y puesta en marcha del repositorio y portal documental.
- **Fase 2 (Semana 3–5):** Diseño del modelo de datos, preparación del sistema operativo y configuración de servicios de red.
- **Fase 3 (Semana 6–8):** Implantación de la aplicación web, seguridad, copias de seguridad y pruebas de alta disponibilidad.
- **Fase 4 (Semana 9–10):** Verificación integral, documentación final y preparación de la defensa del proyecto.

### Alcance de recursos

- **Recursos humanos:** Alumno/a o equipo de 2.º de ASIR bajo supervisión docente.
- **Recursos económicos:** Presupuesto estimado de **0 €** en licencias de software libre/open source y planes gratuitos educativos o de capa gratuita para documentación/pruebas.

### Elección y justificación de plataforma de virtualización

Se selecciona **Docker** (complementado, si se requiere en pruebas de red específicas, con entornos virtualizados) frente a **GNS3** o **AWS** por los siguientes motivos:

- **Frente a GNS3:** GNS3 destaca en simulación profunda de topologías de red y routers/switches, pero resulta menos ágil para desplegar y aislar rápidamente servicios aplicacionales y bases de datos en contenedores reproducibles.
- **Frente a AWS:** AWS ofrece escalabilidad cloud real, pero conlleva dependencia de cuenta/créditos en la nube y mayor riesgo de costes inesperados si no se controlan recursos activos.
- **Ventaja de Docker:** Permite desplegar servicios de forma ligera, reproducible y rápida, ideal para probar arquitecturas de aplicación, base de datos y servicios en un entorno controlado.

---

## 1.6. RA1.4 — Requisitos y trazabilidad

### Requisitos funcionales (RF)

| Código | Requisito funcional | Descripción | Prioridad |
| :--- | :--- | :--- | :--- |
| **RF-001** | Gestión de catálogo | Permitir crear, consultar, modificar y eliminar elementos del catálogo o registros principales. | Alta |
| **RF-002** | Búsqueda y filtrado | Permitir localizar elementos del catálogo mediante criterios de búsqueda o categorías. | Alta |
| **RF-003** | Acceso y administración | Restringir las operaciones de modificación a usuarios autenticados con permisos adecuados. | Alta |
| **RF-004** | Documentación web navegable | Publicar la documentación estructurada con menú de navegación claro y legible. | Media |

### Requisitos no funcionales (RNF)

| Código | Requisito no funcional | Descripción | Criterio de aceptación |
| :--- | :--- | :--- | :--- |
| **RNF-001** | Rendimiento | Respuesta ágil de las páginas y consultas habituales del sistema. | Carga de páginas principales en menos de 2 segundos en condiciones normales. |
| **RNF-002** | Usabilidad y adaptabilidad | Interfaz legible y adaptable a pantallas de escritorio y dispositivos móviles. | Visualización correcta sin desbordamientos horizontales en móvil y escritorio. |
| **RNF-003** | Respaldo y recuperación | Disponibilidad de copias de seguridad periódicas para restaurar datos ante incidentes. | Copia de seguridad automatizada y prueba de restauración documentada. |

### Requisitos de negocio (RN)

| Código | Requisito de negocio | Descripción |
| :--- | :--- | :--- |
| **RN-001** | Visibilidad y presencia digital | Mejorar la presentación externa de la actividad y oferta de la organización. |
| **RN-002** | Cumplimiento normativo | Respetar la privacidad y protección de datos conforme al RGPD y la LOPDGDD. |
| **RN-003** | Sostenibilidad y bajo coste | Priorizar soluciones abiertas y mantenibles sin costes recurrentes desproporcionados. |

### Requisitos por módulos de 2.º de ASIR

- **ASGBD (Administración de Sistemas Gestores de Bases de Datos):** Diseño del modelo entidad-relación y relacional normalizado, creación de tablas, índices y restricciones de integridad, gestión de usuarios/privilegios y automatización de copias de seguridad y restauración.
- **ASO (Administración de Sistemas Operativos):** Administración de usuarios y grupos, gestión de permisos del sistema de archivos, configuración de servicios y demonios, monitorización de recursos y automatización de tareas programadas.
- **IAW (Implantación de Aplicaciones Web):** Instalación y configuración del servidor web, despliegue de la aplicación/portal, conexión segura con la base de datos y publicación de contenidos claros y estructurados.
- **Servicios de Red e Internet:** Configuración de direccionamiento IP, resolución de nombres (DNS), servicios de red necesarios y transporte seguro (HTTPS/TLS) para el acceso a los servicios.
- **Seguridad y Alta Disponibilidad:** Aplicación del principio de mínimo privilegio, segmentación y control de tráfico mediante cortafuegos, políticas de respaldos y mecanismos para minimizar el tiempo de inactividad ante fallos.

### Matriz de trazabilidad de requisitos

| ID Requisito | Descripción | Tipo | ASGBD | ASO | IAW | Serv. Red | Seguridad | Estado |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **RF-001** | Gestión de catálogo | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-002** | Búsqueda y filtrado | Funcional | ✓ | - | ✓ | - | - | Planificado |
| **RF-003** | Acceso y administración | Funcional | ✓ | ✓ | ✓ | - | ✓ | Planificado |
| **RF-004** | Documentación web navegable | Funcional | - | - | ✓ | ✓ | - | Planificado |
| **RNF-001** | Tiempo de carga menor a 2 segundos | No funcional | - | ✓ | ✓ | ✓ | - | Planificado |
| **RNF-002** | Diseño adaptable (responsive) | No funcional | - | - | ✓ | - | - | Planificado |
| **RNF-003** | Copia de seguridad periódica automática | No funcional | ✓ | ✓ | - | - | ✓ | Planificado |
| **RN-001** | Mejorar visibilidad online del sector | Negocio | - | - | ✓ | ✓ | - | Planificado |
| **RN-002** | Cumplimiento RGPD / LOPDGDD | Negocio | ✓ | ✓ | - | - | ✓ | Planificado |
| **RN-003** | Soluciones de bajo coste y mantenibles | Negocio | ✓ | ✓ | ✓ | ✓ | ✓ | Planificado |
