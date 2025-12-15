# Documento del Proyecto — <NOMBRE-PROYECTO>

## Portada

**Proyecto:** `<FIFAHUB>`  
**Curso académico:** `<2025-2026>`  
**Grupo:** `<2> <tarde>`  
**Repositorio:** `<https://github.com/EGCproyecto/fifahub>`  
**Wiki:** `https://github.com/EGCproyecto/fifahub/wiki/`  
**Fecha de última edición:** `<15-12-2025>`

### Equipo
- **<Blanes Bonachera, Urbano>**  — <urbblabon@alum.us.es>
- **<Reyes Zájara, Daniel>**  — <danreyzaj@alum.us.es>
- **<Moraga, Germán>**  — <germorfon@alum.us.es>
- **<García Eslava, Sergio>**  — <sergaresl@alum.us.es>
- **<Lozano, Javier>**  — <email si aplica>
- **<Frutos, Iván>**  — <ivafrurai@alum.us.es>



---

# 1. Indicadores del proyecto

Issues: https://github.com/EGCproyecto/fifahub/issues
Actions: https://github.com/EGCproyecto/fifahub/actions
Código: https://github.com/EGCproyecto/fifahub

## 1.1 Tabla de indicadores (equipo y total)

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad |
|---|---:|---:|---:|---:|---:|---|:---:|
| Blanes Bonachera, Urbano | Muchas | 46+5 | 14572 | <-> | 12 | WI-92/ WI-Datasets | M/H |
| Reyes Zájara, Daniel | Muchas | 32 | 2867 | 41 | 16 | WI-89/WI-fakenodo | H/M |
| García Eslava, Sergio | Muchas | 69 | 15465 | <ZZ> | 21 | <WI principal (enlace)> | <H/M/L> |
| Frutos Raigon, Iván | Muchas | 20 | 742 | 17 | 12 | WI-98/Recommendation Service WI 69 — Perfil de usuario| H/L |
| <Apellidos, Javier> | <HH> | <XX> |  712  | <ZZ> | <II> | <WI principal (enlace)> | <H/M/L> |
| <Moraga Fontán, Germán> | Muchas | 52 |  724  | <ZZ> | <II> | WI-98/WI-fakenodo | H/H |
| **TOTAL** | **<tHH>** | **<tXX>** |   **35082**  | **<tZZ>** | **<tII>** | **—** | **H(<X>)/M(<Y>)/L(<Z>)** |


## 1.2 Evidencias de los indicadores

- [Métricas de Contribución del Equipo](Métricas-de-Contribución-del-Equipo)





## 3. Resumen ejecutivo

### 3.1 Objetivo

El proyecto **FIFAHUB** tiene como objetivo aplicar de forma práctica los conceptos fundamentales de **Evolución y Gestión de la Configuración (EGC)** sobre un sistema software real, tomando como base el repositorio original **UVLHub** y adaptándolo al contexto de datos del videojuego **FIFA**.  

El propósito principal es aprender y demostrar, a través de evidencia real de trabajo (issues, commits, métricas y despliegues), la correcta gestión del desarrollo incremental: planificación de tareas, resolución de errores, mejoras funcionales e integración de cambios continuos.  

El proyecto está dirigido a:
- Los miembros del equipo, como parte de su formación en **Ingeniería del Software**.
- El profesorado evaluador, para mostrar una aplicación rigurosa de procesos de control de versiones, trabajo colaborativo y documentación organizada en **GitHub**.

FIFAHUB resuelve el problema de gestionar la evolución de un sistema basado en datos de FIFA, garantizando que los cambios se realizan de forma controlada y trazable, con atención a la calidad del código y la coherencia del histórico de desarrollo.

---

### 3.2 Alcance y entregables

El alcance del proyecto abarca desde la configuración inicial del entorno de desarrollo hasta la entrega de un sistema funcional corregido y mejorado en relación con aspectos clave detectados durante el trabajo colaborativo. Se ha trabajado sobre el repositorio **EGCproyecto/fifahub**, que actúa como un *fork* del proyecto original, con un historial de trabajo genuino del equipo aportado mediante *issues* y resoluciones.

Los entregables principales del proyecto son:

- **Repositorio Git con historial propio de trabajo**  
  Todos los cambios se han realizado mediante *commits* gestionados por el equipo, reflejando la evolución del proyecto conforme a las tareas definidas.

- **Gestión formal de issues cerradas**  
  Organización de bugs, tareas y mejoras con tipificación de dificultad y prioridad para apoyar decisiones de planificación.

- **Correcciones funcionales y mejoras técnicas aplicadas**  
  Resolución de errores críticos como fallos en el *display* de datasets, problemas en renderización y ajustes de *workflows*.

- **Configuración de entorno reproducible**  
  Adición de variables de configuración para correo electrónico en ejemplos de entorno y renombrado de *workflows* para mantener consistencia en CI.

- **Documentación de procesos**  
  Este documento y evidencias enlazadas en la *wiki* o en carpetas de documentación dentro del repositorio.

- **Validación de despliegue y entornos**  
  Verificación de Docker y Vagrant para asegurar que el sistema se puede levantar de forma reproducible, identificando y corrigiendo incompatibilidades durante el proceso.

El proyecto no solo cubre cambios de código, sino también la gestión de configuraciones, planificación y cierre de *issues* conforme a las buenas prácticas del desarrollo colaborativo moderno.

---

### 3.3 Resultados y métricas clave

El trabajo realizado se apoya en un conjunto de indicadores que permiten evaluar la contribución y la eficiencia del equipo, reflejados en la tabla de indicadores del apartado correspondiente. Estos indicadores se interpretan cualitativamente como evidencias del dominio de procesos de EGC:

- **Commits y contribuciones trazables**  
  Todos los cambios vienen acompañados de *issues* que justifican el trabajo realizado, facilitando el análisis histórico de cada aporte.

- **Resolución de bugs y mejoras**  
  Cierre de múltiples *issues* de tipo bug relacionados con la visualización y carga de datos, lo que demuestra atención a la calidad funcional del proyecto.

- **Tareas organizadas por prioridad y dificultad**  
  La tipificación (*low*, *medium*, *high*) de *issues* y tareas completadas muestra un entendimiento claro del esfuerzo requerido y una planificación adecuada.

- **Configuración y consistencia de workflows**  
  Acciones como el renombrado de archivos de *workflows* o la verificación de entornos reflejan un enfoque en la estabilidad del *pipeline* de construcción y despliegue.

Estos resultados no solo reflejan trabajo realizado, sino también la aplicación de metodologías que permiten evaluar objetivamente el progreso del proyecto, tal como se exige en la asignatura.

---

### 3.4 Riesgos y decisiones clave

Durante el desarrollo de **FIFAHUB** se identificaron y mitigaron una serie de riesgos tanto técnicos como organizativos:

- **Riesgo 1: Complejidad en configuración de entornos**  
  La combinación de Docker, Vagrant y dependencias varias presentaba riesgo de inconsistencias de despliegue.  
  **Decisión:** crear y verificar *workflows* reproducibles para Docker/Vagrant, estableciendo un entorno fiable para todo el equipo.

- **Riesgo 2: Errores funcionales en módulos esenciales**  
  Bugs como la falta de visualización de datasets o errores de renderizado suponían un riesgo para la funcionalidad básica de FIFAHUB.  
  **Decisión:** priorizar la resolución de estas *issues* para garantizar una base funcional estable antes de abordar mejoras de menor impacto.

- **Riesgo 3: Gestión de configuración inconsistente**  
  La ausencia de una política clara podía provocar pérdida de trazabilidad.  
  **Decisión:** organizar *issues* con etiquetas de prioridad y dificultad y vincular cada cambio a un *work item* específico.

Además, se tomaron decisiones organizativas clave como:
- La estructuración de **tareas planificadas (*planned tasks*)**.
- La identificación explícita de **tareas no planificadas (*unplanned tasks*)** surgidas durante la ejecución.

Esta práctica facilitó la adaptación a cambios imprevistos sin comprometer la coherencia del repositorio ni la planificación general.

En conjunto, estas decisiones permitieron no solo cumplir con los objetivos técnicos, sino también demostrar de forma clara y verificable que el proceso de desarrollo siguió prácticas aceptadas de **ingeniería del software**.


# 4. Descripción del sistema 

## 4.1 Visión funcional

### Usuarios y roles

FIFAHUB es una plataforma web colaborativa orientada a la **gestión, publicación y exploración de datasets**, desarrollada como una evolución funcional del proyecto base UVLHub y adaptada al dominio de datos del videojuego FIFA. El sistema está diseñado para soportar distintos tipos de usuarios, cada uno con responsabilidades y permisos claramente diferenciados:

- **Usuario no autenticado**: puede acceder a información pública limitada, pero no puede interactuar con funcionalidades que impliquen modificación de datos ni acceder a secciones avanzadas.
- **Usuario autenticado**: constituye el perfil principal del sistema. Puede explorar el catálogo completo de datasets, realizar búsquedas, acceder al detalle de datasets publicados por otros usuarios y navegar por páginas de autor y comunidad.
- **Propietario de datasets**: usuario autenticado que, además, puede crear, editar y eliminar sus propios datasets, así como asociarlos a autores y comunidades.
- **Usuario con seguridad reforzada**: el sistema soporta mecanismos avanzados de autenticación, incluyendo **Two Factor Authentication (2FA)**, proporcionando un nivel adicional de protección de la cuenta.

La correcta definición de estos roles ha sido clave para garantizar un equilibrio entre **colaboración**, **seguridad** y **control de acceso**, uno de los objetivos centrales del proyecto.

---

### Casos de uso principales

A partir del análisis del repositorio y del conjunto completo de Work Items e issues cerradas, se identifican los siguientes casos de uso fundamentales:

1. **Creación y gestión de datasets**  
   Los usuarios propietarios pueden crear datasets, definir sus metadatos, asociarlos a autores y comunidades y gestionar su ciclo de vida completo. Este flujo se ha ampliado para soportar distintos tipos de datasets, incluyendo **datasets tabulares (CSV)**, como parte de la evolución hacia un *DatatypeHub*.

2. **Exploración y búsqueda avanzada**  
   La sección *Explore* permite a los usuarios descubrir datasets mediante listados y búsquedas. Se han corregido y ampliado estas funcionalidades para garantizar que todos los datasets relevantes aparezcan correctamente, independientemente de su tipo, y que puedan ser localizados de forma eficiente.

3. **Visualización de datasets y navegación contextual**  
   Los usuarios autenticados pueden acceder al detalle de datasets publicados por otros usuarios, navegar hacia perfiles de autor o comunidad y descubrir contenido relacionado.

4. **Descubrimiento basado en popularidad y tendencias**  
   El sistema incluye funcionalidades avanzadas como **Trending Datasets**, basadas en métricas de uso, que permiten destacar datasets relevantes y mejorar la experiencia de descubrimiento.

5. **Recomendaciones automáticas de contenido**  
   FIFAHUB incorpora un sistema de **recomendación automática de datasets**, que sugiere contenido relacionado al usuario en función de criterios definidos por el sistema.

6. **Interacción social**  
   Los usuarios pueden **seguir a otros usuarios y comunidades**, recibiendo actualizaciones y notificaciones cuando se producen cambios relevantes.

7. **Gestión del perfil de usuario**  
   Cada usuario dispone de un perfil propio desde el que puede consultar información personal y los datasets asociados a su cuenta.

8. **Seguridad y control de acceso**  
   El sistema refuerza la seguridad mediante autenticación de dos factores, pruebas de seguridad y endurecimiento de flujos sensibles.

---

### Flujos relevantes

Un flujo representativo del sistema es el siguiente:

1. Un usuario se registra y accede al sistema (con o sin 2FA).
2. El usuario crea un nuevo dataset, selecciona su tipo (por ejemplo, tabular), añade metadatos y lo publica.
3. El dataset pasa a estar disponible en:
   - Explore  
   - Resultados de búsqueda  
   - Secciones agregadas (*Latest*, *Trending*)
4. Otros usuarios pueden:
   - Visualizar el dataset  
   - Recibirlo como recomendación  
   - Seguir al autor o comunidad asociada
5. El sistema registra métricas de uso como descargas, que influyen en estadísticas y tendencias.

Este flujo refleja una experiencia completa que integra creación, exploración, recomendación y análisis del uso del sistema.

---

## 4.2 Arquitectura (visión técnica)

### Componentes principales

FIFAHUB se basa en una **arquitectura web monolítica**, organizada en componentes claramente definidos:

- **Backend**  
  Implementado en **Python**, contiene la lógica de negocio, la gestión de usuarios y permisos, los controladores, servicios y endpoints API. Incluye módulos específicos para recomendaciones, métricas, seguidores y seguridad.

- **Frontend**  
  Basado en plantillas HTML y recursos estáticos (CSS y JavaScript), integrados con el backend. Incluye vistas para exploración, detalle de dataset, perfiles de usuario, trending, recomendaciones y estadísticas.

- **Base de datos**  
  Utiliza **MariaDB** como sistema de persistencia, almacenando usuarios, datasets, relaciones sociales, métricas de descargas y datos auxiliares.

- **Sistema de migraciones**  
  Gestionado mediante **Alembic**, permite evolucionar el esquema de base de datos de forma controlada, garantizando consistencia entre entornos.

- **Infraestructura de despliegue**  
  - **Docker y Docker Compose** para ejecución reproducible del sistema.  
  - **Vagrant** como alternativa de entorno de desarrollo.  
  - Variables de entorno centralizadas para la configuración.

- **Herramientas auxiliares**  
  Incluyen módulos como **fakenodo**, scripts de seed y utilidades para pruebas y simulación de servicios externos.

---

### Integraciones externas

El sistema mantiene compatibilidad conceptual con el ecosistema UVLHub, incluyendo mecanismos para integrarse con servicios de publicación externos. En el contexto del proyecto, se desarrolló **fakenodo**, un servicio ficticio que simula Zenodo, permitiendo pruebas y validaciones sin depender de servicios reales.

---

### Comunicación entre componentes

- El **frontend** se comunica con el **backend** mediante peticiones HTTP.
- El **backend** accede a la **base de datos** mediante conexiones SQL.
- Las **migraciones** se ejecutan como parte del ciclo de despliegue.
- Los servicios comparten configuración a través de variables de entorno.

Este modelo garantiza una comunicación clara y una separación efectiva de responsabilidades.

---

## 4.3 Modelo de datos

### Entidades principales

- **User**: usuario del sistema, con perfil, credenciales y configuración de seguridad (incluyendo 2FA).
- **Dataset**: entidad central que representa un conjunto de datos (incluidos datasets tabulares).
- **Author**: entidad de autoría asociada a datasets.
- **Community**: agrupación temática o social de datasets.
- **Follow**: relación que permite seguir usuarios y comunidades.
- **DownloadCounter**: entidad que registra el número de descargas por dataset.
- **Recommendation**: entidades auxiliares que soportan el sistema de recomendación automática.

---

### Relaciones

- Un usuario puede ser propietario de múltiples datasets.
- Un dataset puede estar asociado a uno o varios autores.
- Un dataset puede pertenecer a una o varias comunidades.
- Los usuarios pueden seguir a otros usuarios y comunidades.
- Cada dataset puede tener múltiples registros de métricas (descargas, recomendaciones).

La evolución de este modelo se ha gestionado mediante migraciones controladas.

---

## 4.4 Cambios desarrollados explícitamente para el proyecto

Los cambios realizados durante el proyecto se estructuran en los siguientes **Work Items principales**, cada uno con resultados observables en el sistema:

### WI 105 — Download Counter
Implementación de contadores de descargas por dataset, utilizados como base para métricas y funcionalidades posteriores como trending.  
**Resultado observable:** visualización y registro de descargas por dataset.

### WI 100 — Trending Datasets
Desarrollo completo del sistema de datasets en tendencia, incluyendo lógica, API, optimización de base de datos, integración en UI y tests.  
**Resultado observable:** sección de *Trending Datasets* visible para los usuarios.

### WI 89 — Seguridad y 2FA
Endurecimiento de la seguridad del sistema mediante autenticación en dos factores, pruebas de seguridad y documentación asociada.  
**Resultado observable:** cuentas con 2FA y flujos de autenticación reforzados.

### WI 69 — Perfil de usuario
Implementación de perfiles de usuario y endpoints asociados para listar datasets por usuario.  
**Resultado observable:** páginas de perfil con información y datasets del usuario.

### WI 98 — Recomendaciones automáticas de datasets
Sistema completo de recomendación: servicio dedicado, algoritmo de scoring, integración en controladores, UI, tests y documentación.  
**Resultado observable:** bloques de “datasets relacionados” y recomendaciones automáticas.

### WI 92 — Following users and communities
Funcionalidad social para seguir usuarios y comunidades, incluyendo modelos, backend, frontend y notificaciones por email.  
**Resultado observable:** botones de follow/unfollow y actualización de contenido seguido.

### WI-fakenodo — Simulación de Zenodo
Creación de un servicio ficticio para simular un repositorio externo, con documentación y pruebas de carga.  
**Resultado observable:** integración funcional sin dependencia de servicios reales.

### WI-newdataset — DatatypeHub (Tabular / CSV)
Evolución del sistema hacia un *DatatypeHub* con soporte para datasets tabulares, orientado al dominio FIFA.  
**Resultado observable:** soporte completo para datasets CSV y su correcta visualización y exploración.


# 5. Visión global del proceso de desarrollo 

## 5.1 Proceso seguido

### Metodología

El desarrollo del proyecto FIFAHUB se ha llevado a cabo siguiendo una **metodología híbrida**, combinando principios de **Scrum** y **Kanban**, adaptados al contexto académico y a la naturaleza evolutiva del sistema base (UVLHub).

Por un lado, se han utilizado **Work Items (WIs)** como unidades de trabajo de alto nivel, equivalentes a *épicas* o *features completas* en Scrum. Cada WI representa una funcionalidad o bloque de evolución significativo del sistema (por ejemplo, recomendaciones automáticas, trending datasets, seguridad 2FA o interacción social).

Por otro lado, la ejecución diaria del trabajo se ha gestionado de forma **iterativa y continua**, más cercana a Kanban, mediante la apertura, desarrollo y cierre de issues individuales asociadas a cada WI. Este enfoque ha permitido absorber tanto tareas planificadas como **tareas no planificadas** surgidas durante el desarrollo (bug fixing, ajustes de despliegue, refactorizaciones necesarias).

---

### Planificación

La planificación del proyecto se estructuró en torno a los siguientes elementos:

- **Definición de Work Items principales**, que marcaron los grandes objetivos funcionales del proyecto:
  - WI 105 — Download Counter  
  - WI 100 — Trending Datasets  
  - WI 89 — Seguridad y 2FA  
  - WI 69 — Perfil de usuario  
  - WI 98 — Recomendaciones automáticas  
  - WI 92 — Following users and communities  
  - WI-fakenodo  
  - WI-newdataset  

- **Descomposición de cada WI en sub-issues**, que permitieron:
  - Dividir el trabajo en tareas abordables.
  - Asignar responsabilidades.
  - Estimar dificultad (alta, media, baja).
  - Mantener trazabilidad clara entre objetivo y código.

- **Uso implícito de milestones conceptuales**, aunque no siempre formales en GitHub, asociados a la finalización de WIs completos y a la estabilización del sistema para entregas parciales.

Este modelo permitió una planificación flexible, pero suficientemente estructurada para evaluar esfuerzo, complejidad y progreso.

---

### Gestión del trabajo

La gestión del trabajo se realizó exclusivamente a través de **GitHub**, utilizando sus mecanismos básicos:

- **Issues como eje central del desarrollo**  
  Cada cambio, corrección o mejora se registró como una issue. Estas issues documentan:
  - El problema o necesidad detectada.
  - El contexto técnico.
  - La solución aplicada.

- **Trabajo directo sobre la rama principal**  
  Siguiendo las normas del proyecto, los cambios se integraron mediante **merge directo a la rama principal**, sin utilizar Pull Requests. Esto implicó:
  - Mayor responsabilidad en la verificación previa de los cambios.
  - Necesidad de validar localmente el correcto funcionamiento antes de cada integración.
  - Un control cuidadoso de commits para evitar introducir inestabilidades.

- **Commits trazables y justificados**  
  Los commits se realizaron con mensajes descriptivos y, en la mayoría de los casos, vinculados explícitamente a una issue concreta, manteniendo una relación clara entre trabajo planificado y código integrado.

- **Gestión de tareas no planificadas**  
  Durante el desarrollo surgieron tareas no previstas inicialmente (bugs, ajustes de despliegue, mejoras de usabilidad). Estas se registraron igualmente como issues, garantizando que todo el trabajo quedara documentado y evaluable.

---

### Control de calidad

El control de calidad se abordó desde varias perspectivas:

- **Tests**
  - Se implementaron **tests unitarios** para componentes clave (por ejemplo, lógica de recomendaciones).
  - Se añadieron **tests de integración y UI**, incluyendo pruebas con Selenium para flujos completos.
  - Se realizaron pruebas manuales para validar funcionalidades visibles al usuario final.

- **Integración continua (CI)**
  - Se utilizaron **GitHub Actions** para automatizar verificaciones básicas.
  - Se normalizó el naming y la estructura de los workflows para mejorar su mantenimiento.
  - La CI actúa como barrera mínima antes de integrar cambios.

- **Verificación de despliegue**
  - Se validó el correcto funcionamiento del sistema en entornos Docker y Vagrant.
  - Se corrigieron errores críticos relacionados con migraciones y dependencias, garantizando que el sistema pueda levantarse de forma reproducible.

Este enfoque asegura que la calidad no depende únicamente de pruebas finales, sino que está integrada a lo largo del proceso de desarrollo.

---

## 5.2 Herramientas utilizadas

### Control de versiones
- **Git** como sistema de control de versiones distribuido.
- **GitHub** como plataforma central para repositorio, issues, PRs y CI.

### CI/CD
- **GitHub Actions** para:
  - Ejecución de pipelines de verificación.
  - Automatización de tareas repetitivas.
  - Validación previa a la integración de cambios.

### Gestión de issues
- **GitHub Issues** como herramienta principal de planificación y seguimiento.
- Uso de issues jerárquicas (WI → sub-issues).
- Clasificación por tipo y dificultad.

### Documentación
- **GitHub Wiki** y **Markdown** para:
  - Documento del proyecto.
  - Documentación técnica.
  - Evidencias de métricas y decisiones.

### Otras herramientas
- **Docker / Docker Compose** para entornos reproducibles.
- **Vagrant** como alternativa de desarrollo.
- **MariaDB** como sistema de base de datos.
- **Alembic** para migraciones.
- **Selenium** para pruebas de interfaz.
- **Fakenodo** como simulador de servicios externos.

---

## 5.3 Ejemplo de cambio propuesto y ciclo end-to-end

A continuación se describe un ejemplo representativo del ciclo completo de desarrollo de un cambio, alineado con el proceso seguido en FIFAHUB.

### Identificación de la necesidad (issue)

Se detecta la necesidad de mejorar la visibilidad de datasets relevantes para los usuarios. Se abre una issue describiendo el problema y el objetivo, por ejemplo: *“Mostrar datasets en tendencia basados en métricas de uso”*.

### Refinamiento y criterios de aceptación

La issue se refina definiendo criterios claros:
- El sistema debe calcular qué datasets son trending.
- Debe existir un endpoint que devuelva esos datasets.
- La información debe mostrarse en la interfaz.
- El cambio debe estar cubierto por tests.

### Diseño técnico (breve)

Se define un diseño de alto nivel:
- Uso de métricas existentes (descargas).
- Algoritmo de cálculo de trending.
- Endpoint REST.
- Componente UI para visualización.

### Implementación en rama

Se crea una rama específica:
```bash
git checkout trunk
git pull origin trunk
git checkout -b feat/trending-datasets


# 6. Entorno de desarrollo (≈ 800 palabras)

## 6.1 Requisitos

El proyecto **FIFAHUB** se ha desarrollado utilizando un entorno de trabajo homogéneo y reproducible, con el objetivo de minimizar problemas de configuración entre los miembros del equipo y garantizar la consistencia entre los distintos entornos de desarrollo.

Los requisitos mínimos para trabajar con el proyecto son los siguientes:

- **Sistema Operativo**:
  - Linux (recomendado: Ubuntu 22.04 LTS)
  - El proyecto puede ejecutarse también en otros sistemas operativos siempre que se disponga de Docker y Docker Compose.

- **Lenguaje y runtime**:
  - Python **3.12**

- **Base de datos**:
  - **MariaDB**, utilizada como sistema de persistencia principal.

- **Herramientas de virtualización y contenedores**:
  - **Docker**
  - **Docker Compose**

- **Control de versiones**:
  - **Git**, con repositorio alojado en GitHub.

- **Entorno de desarrollo**:
  - **Visual Studio Code (VSCode)**, recomendado como IDE común para todo el equipo.

- **Otras herramientas relevantes**:
  - `pytest` y `pytest-cov` para pruebas automáticas
  - `rosemary` para ejecución de suites de test
  - `flake8` y `ESLint` para análisis estático
  - `pip-audit` para análisis de dependencias
  - `gitleaks` para detección de secretos

Este conjunto de herramientas permite trabajar de forma consistente tanto en desarrollo local como en los entornos de integración continua y despliegue.

---

## 6.2 Instalación y puesta en marcha
A continuación se describen los pasos necesarios para levantar el sistema completo de forma local, garantizando una ejecución reproducible del proyecto.

1. Clonar repo:
   - `git clone https://github.com/EGCproyecto/fifahub`
   - `cd fifahub`
2. Configuración de entorno:
   - `<variables de entorno, ficheros .env, etc.>`
3. Arranque de dependencias:
   - `docker compose up -d`
4. Arranque del sistema:
   - `source venv/bin/activate`
   - `flask run --host=0.0.0.0 --reload --debug`
5. Ejecución de tests:
   - `rosemary test`
6. Verificación:
   - `Acceso a la aplicación desde el navegador en http://localhost:5000. Se puede comprobar la página principal de Fifahub`

## 6.3 Variantes por miembro
Todos los miembros usaron el mismo entorno de desarrollo.

---

# 7. Ejercicio de propuesta de cambio (guía operativa)

## 7.1 Cambio propuesto
**Título:** <cambio concreto>  
**Objetivo:** <qué se quiere conseguir>  
**Criterios de aceptación:**  
- [ ] <CA1>
- [ ] <CA2>
- [ ] <CA3>

## 7.2 Pasos detallados (incluyendo comandos y herramientas)

1. Crear issue:
   - Crear issue: `<enlace o plantilla>`
2. Crear rama desde trunk/main:
   - `git checkout main`
   - `git pull`
   - `git checkout -b feat/<id-cambio>-<slug>`
3. Implementación:
   - Archivos a tocar: `<lista>`
4. Tests locales:
   - `<comando>`
5. Formato/lint (si aplica):
   - `<comando>`
6. Commit (conventional commits si aplica):
   - `git commit -m "feat(<scope>): <mensaje>"`
7. Push y PR:
   - `git push -u origin feat/<...>`
   - Crear PR: `<enlace>`
8. Revisión y resolución de comentarios:
   - `<pasos>`
9. Merge y verificación post-merge:
   - `<pasos>`
10. Cierre de issue y documentación:
   - `<pasos>`

---

# 8. Conclusiones y trabajo futuro

## 8.1 Conclusiones
- <Conclusión 1>
- <Conclusión 2>
- <Conclusión 3>

## 8.2 Trabajo futuro (curso siguiente)
> Mejoras no implementadas pero relevantes.

1. <Mejora 1> — Impacto: <alto/medio/bajo> — Esfuerzo: <alto/medio/bajo>
2. <Mejora 2> — Impacto: <alto/medio/bajo> — Esfuerzo: <alto/medio/bajo>
3. <Mejora 3> — Impacto: <alto/medio/bajo> — Esfuerzo: <alto/medio/bajo>
