# Documento del Proyecto — <NOMBRE-PROYECTO>

## Portada

**Proyecto:** `<POLÍTICA-DE-NOMBRES>` (p. ej., `EGC-UVLHub-fifa-hub`)  
**Curso académico:** `<AAAA-AAAA>`  
**Grupo:** `<1|2|3> <mañana|tarde>`  
**Repositorio:** `<enlace-al-repo>`  
**Wiki:** `<enlace-a-la-wiki>`  
**Fecha de última edición:** `<YYYY-MM-DD>`

### Equipo
- **<Apellidos, Nombre>** — <rol si aplica> — <email si aplica>
- **<Apellidos, Nombre>** — <rol si aplica> — <email si aplica>
- **<Apellidos, Nombre>** — <rol si aplica> — <email si aplica>

---

# 1. Indicadores del proyecto

> Este apartado debe incluir **enlaces a evidencias** (issues/PRs/commits, capturas, gráficos, ficheros) para poder analizar rápidamente los indicadores.

## 1.1 Tabla de indicadores (equipo y total)

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Work Item | Dificultad |
|---|---:|---:|---:|---:|---:|---|:---:|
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

# 2. Integración con otros equipos

Indicar equipos con los que se ha integrado, motivo y **dónde** ocurrió la integración (PR, issue, reunión, endpoint, contrato, dataset, etc.).

- **<Nombre-del-equipo>**: <breve descripción> — Evidencia: <enlace>
- **<Nombre-del-equipo>**: <breve descripción> — Evidencia: <enlace>
- **<Nombre-del-equipo>**: <breve descripción> — Evidencia: <enlace>

---

# 3. Resumen ejecutivo (≈ 800 palabras)

## 3.1 Objetivo
<Explica el objetivo del proyecto en 5–8 líneas: qué problema resuelve y para quién.>

## 3.2 Alcance y entregables
<Qué se ha entregado: funcionalidades, documentación, tests, CI/CD, despliegue, etc.>

## 3.3 Resultados y métricas clave
<Resume los indicadores más relevantes (tabla del apartado 1) y qué significan.>

## 3.4 Riesgos y decisiones clave
<Qué decisiones técnicas/organizativas fueron determinantes y por qué.>

---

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
