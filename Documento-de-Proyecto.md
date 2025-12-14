# Documento del Proyecto — <NOMBRE-PROYECTO>

## Portada

**Proyecto:** `<FIFAHUB>`  
**Curso académico:** `<2025-2026>`  
**Grupo:** `<2> <tarde>`  
**Repositorio:** `<https://github.com/EGCproyecto/fifahub>`  
**Wiki:** `https://github.com/EGCproyecto/fifahub/wiki/`  
**Fecha de última edición:** `<15-12-2025>`

### Equipo
- **<Blanes Boncahera, Urbano>**  — <urbblabon@alum.us.es>
- **<Reyes Zájara, Daniel>**  — <email si aplica>
- **<Moraga, Germán>**  — <email si aplica>
- **<García, Sergio>**  — <email si aplica>
- **<Lozano, Javier>**  — <email si aplica>
- **<Apellido, Iván>**  — <email si aplica>



---

# 1. Indicadores del proyecto

Issues: https://github.com/EGCproyecto/fifahub/issues
Actions: https://github.com/EGCproyecto/fifahub/actions
Código: https://github.com/EGCproyecto/fifahub

## 1.1 Tabla de indicadores (equipo y total)

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad |
|---|---:|---:|---:|---:|---:|---|:---:|
| <Blanes Bonachera, Urbano> | <Muchas> | <46+5> | <-> | <-> | <12> | <WI-92)> | </M/> |
| <Apellidos, Nombre> | <HH> | <XX> | <YY> | <ZZ> | <II> | <WI principal (enlace)> | <H/M/L> |
| <Apellidos, Nombre> | <HH> | <XX> | <YY> | <ZZ> | <II> | <WI principal (enlace)> | <H/M/L> |
| <Apellidos, Nombre> | <HH> | <XX> | <YY> | <ZZ> | <II> | <WI principal (enlace)> | <H/M/L> |
| <Apellidos, Nombre> | <HH> | <XX> | <YY> | <ZZ> | <II> | <WI principal (enlace)> | <H/M/L> |
| <Apellidos, Nombre> | <HH> | <XX> | <YY> | <ZZ> | <II> | <WI principal (enlace)> | <H/M/L> |
| **TOTAL** | **<tHH>** | **<tXX>** | **<tYY>** | **<tZZ>** | **<tII>** | **—** | **H(<X>)/M(<Y>)/L(<Z>)** |

### Criterios de conteo (obligatorio)
- **Horas:** número de horas empleadas en el proyecto por cada miembro.
- **Commits:** contar **solo commits realizados por miembros del equipo** (excluir historial previo del repositorio si existía).
- **LoC (líneas de código):** contar **solo líneas producidas por el equipo**, excluyendo:
  - código existente previamente,
  - dependencias o código de terceros,
  - código generado automáticamente (si aplica, justificar).
- **Test:** contar **tests nuevos** implementados por el equipo.
- **Issues:** contar **issues gestionadas dentro del proyecto** por el equipo.
- **Work Item:** Work Item principal liderado por el miembro.
- **Dificultad:** **H/M/L** por miembro; en el total indicar cuántos WI de cada tipo.

## 1.2 Evidencias de los indicadores

Incluye enlaces directos a evidencias:

- **Horas (fuente):** <enlace a hoja/registro o documento interno si procede>
- **Commits (fuente):** <enlace a “Insights → Contributors” o búsqueda de commits>
- **LoC (fuente):** <enlace a reporte cloc / diff / script>
- **Test (fuente):** <enlace a carpeta de tests / salida CI / reporte>
- **Issues (fuente):** <enlace a lista filtrada de issues del repo>
- **Work Items (fuente):** <enlaces a issues/epics/WI>

> Sugerencia: guarda capturas o exports en `docs/evidencias/` y enlázalos aquí.
> - `docs/evidencias/commits_contributors.png`
> - `docs/evidencias/cloc_report.txt`
> - `docs/evidencias/tests_report.png`

### (Opcional) Comandos reproducibles usados para medir
> Incluye lo que *de verdad* hayáis ejecutado.

- Commits por autor:
  - `git shortlog -s -n`
- Listado de commits (filtrar por rango/fecha si aplica):
  - `git log --oneline --decorate`
- LoC (si usáis cloc):
  - `cloc . --exclude-dir=node_modules,dist,build,.venv --by-file`
- Tests (según stack):
  - `pytest -q` / `mvn test` / `npm test` / etc.

---



**3. Resumen ejecutivo**

3.1 Objetivo

El proyecto FIFAHUB tiene como objetivo aplicar de forma práctica los conceptos fundamentales de Evolución y Gestión de la Configuración (EGC) sobre un sistema software real, tomando como base el repositorio original UVLHub y adaptándolo al contexto de datos del videojuego FIFA. El propósito principal es aprender y demostrar, a través de evidencia real de trabajo (issues, commits, métricas y despliegues), la correcta gestión del desarrollo incremental: planificación de tareas, resolución de errores, mejoras funcionales e integración de cambios continuos. El proyecto está dirigido a los miembros del equipo, como parte de su formación en Ingeniería del Software, y al profesorado evaluador, para mostrar una aplicación rigurosa de procesos de control de versiones, trabajo colaborativo y documentación organizada en GitHub.

FIFAHUB resuelve el problema de gestionar la evolución de un sistema basado en datos de FIFA, garantizando que los cambios se realizan de forma controlada y trazable, con atención a la calidad del código y la coherencia del histórico de desarrollo.

3.2 Alcance y entregables

El alcance del proyecto abarca desde la configuración inicial del entorno de desarrollo hasta la entrega de un sistema funcional corregido y mejorado en relación con aspectos clave detectados durante el trabajo colaborativo. Se ha trabajado sobre el repositorio EGCproyecto/fifahub, que actúa como un fork del proyecto original, con un historial de trabajo genuino del equipo aportado mediante issues y resoluciones. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Los entregables principales del proyecto son:

Repositorio Git con historial propio de trabajo: todos los cambios se han realizado mediante commits gestionados por el equipo, reflejando la evolución del proyecto conforme a las tareas definidas.

Gestión formal de issues cerradas: organización de bugs, tareas y mejoras con tipificación de dificultad y prioridad para apoyar decisiones de planificación. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Correcciones funcionales y mejoras técnicas aplicadas: resolución de errores críticos como fallos en display de datasets, problemas en renderización y ajustes de workflows. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Configuración de entorno reproducible: se añadieron variables de configuración para correo electrónico en ejemplos de entorno y se renombraron workflows para consistencia en CI. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Documentación de procesos: este documento y evidencias enlazadas en la wiki o en carpetas de documentación dentro del repositorio.

Validación de despliegue y entornos: verificación de Docker y Vagrant para asegurar que el sistema se puede levantar de forma reproducible, identificando y corrigiendo incompatibilidades durante el proceso. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

El proyecto no solo cubre cambios de código, sino también la gestión de configuraciones, planificación y cierre de issues conforme a las buenas prácticas del desarrollo colaborativo moderno.

3.3 Resultados y métricas clave

El trabajo realizado se apoya en un conjunto de indicadores que permiten evaluar la contribución y la eficiencia del equipo, reflejados en la tabla de indicadores del apartado correspondiente. Estos indicadores se interpretan cualitativamente como evidencias del dominio de procesos de EGC:

Commits y contribuciones trazables: todos los cambios vienen acompañados de issues que justifican el trabajo realizado, facilitando el análisis histórico de cada aporte. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Resolución de bugs y mejoras: se han cerrado múltiples issues de bug relacionados con la visualización y carga de datos, lo cual demuestra atención a la calidad funcional del proyecto. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Tareas organizadas por prioridad y dificultad: la tipificación (low, medium, high) de issues y tareas completadas muestra un entendimiento claro del esfuerzo requerido y la planificación adecuada de los mismos. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Configuración y consistencia de workflows: tareas como renombrar archivos de workflows o verificar entornos indican un enfoque en la estabilidad del pipeline de construcción y despliegue. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Estos resultados no sólo reflejan trabajo realizado, sino también la aplicación de metodologías que permiten evaluar objetivamente el progreso del proyecto, tal como se exige en la asignatura.

3.4 Riesgos y decisiones clave

Durante el desarrollo de FIFAHUB se identificaron y mitigaron una serie de riesgos tanto técnicos como organizativos:

Riesgo 1: Complejidad en configuración de entornos
La combinación de Docker, Vagrant y dependencias varias presentaba riesgo de inconsistencias de despliegue. La decisión de crear y verificar workflows reproducibles para Docker/Vagrant mitigó este riesgo y estableció un entorno fiable para todo el equipo. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Riesgo 2: Errores funcionales en módulos esenciales
La presencia de bugs como la falta de visualización de datasets o errores de renderizado representaban un riesgo para la funcionalidad básica de FIFAHUB. El equipo priorizó la resolución de estas issues para garantizar una base funcional estable antes de abordar mejoras de menor impacto. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Riesgo 3: Gestión de configuración inconsistente
Sin una política clara de gestión de configuración, se podría haber perdido trazabilidad. Se decidió organizar issues con etiquetas de prioridad y dificultad y vincular cada cambio a un work item específico, reforzando la visibilidad de la evolución del sistema. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

Decisiones organizativas clave incluyeron la estructuración de tareas anticipadas (planned tasks) y la identificación explícita de tareas no planificadas (unplanned tasks) que surgieron durante la ejecución. Esta práctica facilitó la adaptación a cambios imprevistos sin comprometer la coherencia del repositorio ni la planificación general. 
[GitHub](https://github.com/EGCproyecto/fifahub/issues?q=is%3Aissue+state%3Aclosed)

En conjunto, estas decisiones permitieron no sólo cumplir con los objetivos técnicos, sino también mostrar de forma clara y verificable que el proceso de desarrollo siguió prácticas aceptadas de ingeniería de softwa

# 4. Descripción del sistema (≈ 1.500 palabras)

## 4.1 Visión funcional
- Usuarios y roles: <...>
- Casos de uso principales: <...>
- Flujos relevantes: <...>

## 4.2 Arquitectura (visión técnica)
- Componentes principales: <backend/frontend/db/servicios>
- Integraciones externas (si aplica): <...>
- Comunicación entre componentes: <...>

## 4.3 Modelo de datos (si aplica)
- Entidades principales: <...>
- Relaciones: <...>

## 4.4 Cambios desarrollados explícitamente para el proyecto
> Enumeración explícita y verificable.

1. **<Cambio 1>** — Evidencia: <PR/issue/commit>
2. **<Cambio 2>** — Evidencia: <PR/issue/commit>
3. **<Cambio 3>** — Evidencia: <PR/issue/commit>

---

# 5. Visión global del proceso de desarrollo (≈ 1.500 palabras)

## 5.1 Proceso seguido
- Metodología: <Scrum/Kanban/híbrido, si aplica>
- Planificación: <cómo se definieron WIs, milestones>
- Gestión del trabajo: <issues, PRs, code review>
- Control de calidad: <tests, linters, CI>

## 5.2 Herramientas utilizadas
- Control de versiones: <Git + GitHub/GitLab>
- CI/CD: <...>
- Gestión de issues: <...>
- Documentación: <Wiki/Markdown>
- Otras: <...>

## 5.3 Ejemplo de cambio propuesto y ciclo end-to-end (alto nivel)
> Explica un cambio hipotético (o real) y cómo recorrerías todo el ciclo.

1. Identificación de necesidad (issue)  
2. Refinamiento y criterios de aceptación  
3. Diseño técnico (breve)  
4. Implementación en rama  
5. Tests y verificación local  
6. PR + revisión  
7. Integración y validación en CI  
8. Despliegue/entrega  
9. Observación y cierre  

---

# 6. Entorno de desarrollo (≈ 800 palabras)

## 6.1 Requisitos
- SO: <...>
- Runtime: <Python/Node/Java/...> versión <...>
- DB: <...> versión <...>
- Herramientas: <docker/docker-compose/...>

## 6.2 Instalación y puesta en marcha (paso a paso)
> Debe permitir levantar el sistema completo.

1. Clonar repo:
   - `git clone <repo>`
2. Configuración de entorno:
   - `<variables de entorno, ficheros .env, etc.>`
3. Arranque de dependencias:
   - `<docker compose up -d>`
4. Arranque del sistema:
   - `<comando>`
5. Ejecución de tests:
   - `<comando>`
6. Verificación:
   - `<URL / endpoint / pantalla esperada>`

## 6.3 Variantes por miembro (si aplican)
- <Miembro> usó <entorno> por <motivo>.
- <Miembro> usó <entorno> por <motivo>.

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
