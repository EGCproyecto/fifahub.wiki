<!-- Diario del equipo - fifa-hub -->
<div class="diario-equipo">

  <style>
    .diario-equipo {
      max-width: 980px;
      margin: 2rem auto;
      padding: 2rem 2.5rem;
      border-radius: 12px;
      border: 1px solid rgba(140, 149, 159, 0.4);
      background: #0d1117;
      color: #c9d1d9;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      line-height: 1.6;
      box-shadow: 0 12px 30px rgba(0,0,0,0.35);
    }

    .diario-equipo h1,
    .diario-equipo h2,
    .diario-equipo h3 {
      color: #ffffff;
      margin-top: 1.8rem;
      margin-bottom: 0.75rem;
      font-weight: 600;
    }

    .diario-equipo h1 {
      font-size: 1.9rem;
      border-bottom: 1px solid rgba(139, 148, 158, 0.6);
      padding-bottom: 0.5rem;
    }

    .diario-equipo h2 {
      font-size: 1.4rem;
      border-bottom: 1px solid rgba(139, 148, 158, 0.4);
      padding-bottom: 0.35rem;
    }

    .diario-equipo h3 {
      font-size: 1.15rem;
    }

    .diario-equipo p {
      margin: 0.4rem 0 0.6rem 0;
    }

    .diario-equipo strong {
      color: #ffffff;
    }

    .diario-equipo .meta {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 0.4rem 1.5rem;
      margin-bottom: 0.8rem;
    }

    .diario-equipo .meta-item {
      font-size: 0.95rem;
    }

    .diario-equipo .meta-item span.label {
      display: inline-block;
      min-width: 120px;
      font-weight: 600;
      color: #e6edf3;
    }

    .diario-equipo .panel {
      border-radius: 10px;
      border: 1px solid rgba(139, 148, 158, 0.4);
      padding: 1rem 1.2rem;
      background: rgba(22, 27, 34, 0.9);
      margin: 1rem 0 1.5rem 0;
    }

    .diario-equipo .panel-info {
      border-left: 4px solid #58a6ff;
    }

    .diario-equipo .panel small {
      font-size: 0.9rem;
      color: #8b949e;
    }

    .diario-equipo ul {
      margin: 0.4rem 0 0.6rem 1.3rem;
      padding-left: 0.4rem;
    }

    .diario-equipo table {
      width: 100%;
      border-collapse: collapse;
      margin: 0.4rem 0 0.8rem 0;
      font-size: 0.95rem;
    }

    .diario-equipo th,
    .diario-equipo td {
      border: 1px solid rgba(139, 148, 158, 0.5);
      padding: 0.45rem 0.55rem;
      text-align: left;
    }

    .diario-equipo th {
      background: #161b22;
      font-weight: 600;
    }

    .diario-equipo tr:nth-child(even) td {
      background: rgba(22, 27, 34, 0.65);
    }

    .diario-equipo code {
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      font-size: 0.9rem;
      background: #161b22;
      padding: 0.08rem 0.35rem;
      border-radius: 4px;
    }

    .diario-equipo .acta {
      margin-top: 1.5rem;
      padding: 1.1rem 1.2rem;
      border-radius: 10px;
      border: 1px solid rgba(139, 148, 158, 0.4);
      background: rgba(13, 17, 23, 0.95);
    }

    .diario-equipo .acta-header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      row-gap: 0.3rem;
      margin-bottom: 0.6rem;
      font-size: 0.95rem;
    }

    .diario-equipo .acta-header .tag {
      display: inline-block;
      padding: 0.1rem 0.55rem;
      border-radius: 999px;
      background: rgba(56, 139, 253, 0.15);
      color: #58a6ff;
      font-size: 0.78rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .diario-equipo .acta dt {
      font-weight: 600;
      color: #e6edf3;
      margin-top: 0.4rem;
    }

    .diario-equipo .acta dd {
      margin-left: 0;
      margin-bottom: 0.35rem;
    }

    .diario-equipo .acuerdos-list {
      margin-top: 0.4rem;
    }

    .diario-equipo .acuerdos-list li code {
      margin-right: 0.3rem;
    }

    @media (max-width: 600px) {
      .diario-equipo {
        padding: 1.4rem 1.1rem;
      }
    }
  </style>

  <h1>Diario del equipo – fifa-hub</h1>

  <div class="panel panel-info">
    <p>
      Esta plantilla está pensada para documentar únicamente las decisiones
      importantes del equipo, no todas las acciones rutinarias.
    </p>
    <small>
      Incluya solo las decisiones relevantes para el desarrollo del proyecto en equipo
      (reparto de tareas, cambios de diseño, acuerdos sobre tecnología, integraciones, etc.).
    </small>
  </div>

  <h2>Información general del proyecto</h2>

  <div class="meta">
    <div class="meta-item">
      <span class="label">Nombre del proyecto:</span>
      <span>fifa-hub</span>
    </div>
    <div class="meta-item">
      <span class="label">Grupo:</span>
      <span>Grupo X (1, 2 o 3 – mañana/tarde)</span>
    </div>
    <div class="meta-item">
      <span class="label">Curso escolar:</span>
      <span>2024/2025</span>
    </div>
    <div class="meta-item">
      <span class="label">Asignatura:</span>
      <span>Evolución y gestión de la configuración</span>
    </div>
  </div>

  <div class="panel">
    <strong>Miembros del grupo</strong>
    <p>(en orden alfabético según apellido)</p>
    <ul>
      <li>Apellidos, Nombre – <a href="https://github.com/usuarioGitHub1">usuarioGitHub1</a></li>
      <li>Apellidos, Nombre – <a href="https://github.com/usuarioGitHub2">usuarioGitHub2</a></li>
      <li>Apellidos, Nombre – <a href="https://github.com/usuarioGitHub3">usuarioGitHub3</a></li>
      <li>Apellidos, Nombre – <a href="https://github.com/usuarioGitHub4">usuarioGitHub4</a></li>
    </ul>
  </div>

  <h2>Resumen de reuniones del equipo</h2>

  <table>
    <tbody>
      <tr>
        <th scope="row">Total de reuniones (TR)</th>
        <td><!-- Ej: 10 --></td>
      </tr>
      <tr>
        <th scope="row">Total de reuniones presenciales (TRP)</th>
        <td><!-- Ej: 4 --></td>
      </tr>
      <tr>
        <th scope="row">Total de reuniones virtuales (TRV)</th>
        <td><!-- Ej: 6 --></td>
      </tr>
      <tr>
        <th scope="row">Tiempo total en reuniones presenciales (TTRP)</th>
        <td><!-- Ej: 8 h 30 min --></td>
      </tr>
      <tr>
        <th scope="row">Tiempo total en reuniones virtuales (TTRV)</th>
        <td><!-- Ej: 6 h 10 min --></td>
      </tr>
    </tbody>
  </table>

  <p>
    Puede expresarse el tiempo en horas totales, o con formato
    <code>hh:mm</code>, según se prefiera, pero sea consistente en todo el documento.
  </p>

  <h2>Actas de acuerdos de reuniones</h2>

  <p>
    Formato recomendado para el identificador de acta:
    <code>AÑO-NN</code> (por ejemplo <code>2024-01</code>, <code>2024-02</code>, …).
    La primera reunión debe recoger, entre otros, los acuerdos del
    <strong>acta fundacional</strong>, tal y como se indica en el enunciado del proyecto.
  </p>

  <!-- ====== EJEMPLO ACTA 1 ====== -->
  <div class="acta">

    <div class="acta-header">
      <div>
        <strong>ACTA 2024-01</strong>
      </div>
      <div class="tag">Acta fundacional</div>
    </div>

    <dl>
      <dt>Fecha</dt>
      <dd><!-- dd/mm/aaaa --> dd/mm/2024</dd>

      <dt>Duración</dt>
      <dd><!-- Ej: 1 h 30 min --> 1 h 30 min</dd>

      <dt>Tipo de reunión</dt>
      <dd>Presencial / Virtual</dd>

      <dt>Asistentes</dt>
      <dd>A, B, C, D</dd>
    </dl>

    <h3>Acuerdos tomados</h3>
    <ul class="acuerdos-list">
      <li>
        <code>Acuerdo 2024-01-01</code>
        Definición de los roles de cada miembro del grupo (responsable de
        integración, responsable de pruebas, responsable de documentación, etc.).
      </li>
      <li>
        <code>Acuerdo 2024-01-02</code>
        Elección del nombre definitivo del proyecto <strong>fifa-hub</strong>
        y confirmación de que se sigue la política de nombres indicada en la asignatura.
      </li>
      <li>
        <code>Acuerdo 2024-01-03</code>
        Decisión sobre el repositorio base que se usará dentro de UVLHub y
        confirmación del flujo de trabajo con ramas (por ejemplo,
        <code>main</code> + <code>develop</code> + ramas de funcionalidad).
      </li>
      <!-- Añadir más acuerdos si es necesario -->
    </ul>

  </div>

  <!-- ====== EJEMPLO ACTA 2 ====== -->
  <div class="acta">

    <div class="acta-header">
      <div>
        <strong>ACTA 2024-02</strong>
      </div>
      <div class="tag">Seguimiento</div>
    </div>

    <dl>
      <dt>Fecha</dt>
      <dd>dd/mm/2024</dd>

      <dt>Duración</dt>
      <dd>1 h 00 min</dd>

      <dt>Tipo de reunión</dt>
      <dd>Presencial / Virtual</dd>

      <dt>Asistentes</dt>
      <dd>A, B, C, D</dd>
    </dl>

    <h3>Acuerdos tomados</h3>
    <ul class="acuerdos-list">
      <li>
        <code>Acuerdo 2024-02-01</code>
        Revisión del reparto de tareas y actualización de los Work Items
        en el repositorio (issues/milestones) según el progreso real.
      </li>
      <li>
        <code>Acuerdo 2024-02-02</code>
        Aprobación de la integración con el equipo
        <a href="https://github.com/nombredeusuariodegithub">Nombre-del-equipo</a>,
        definiendo puntos concretos de integración y responsabilidades.
      </li>
      <li>
        <code>Acuerdo 2024-02-03</code>
        Fijar la política de pruebas: mínimos de test por funcionalidad,
        uso de herramientas de CI, etc.
      </li>
    </ul>

  </div>

  <!-- ====== PLANTILLA PARA NUEVAS ACTAS ====== -->
  <div class="acta">

    <div class="acta-header">
      <div>
        <strong>ACTA 2024-XX</strong>
      </div>
      <div class="tag">Reunión</div>
    </div>

    <dl>
      <dt>Fecha</dt>
      <dd><!-- dd/mm/aaaa --></dd>

      <dt>Duración</dt>
      <dd><!-- Ej: 0 h 45 min --></dd>

      <dt>Tipo de reunión</dt>
      <dd><!-- Presencial / Virtual --></dd>

      <dt>Asistentes</dt>
      <dd><!-- Lista de asistentes --></dd>
    </dl>

    <h3>Acuerdos tomados</h3>
    <ul class="acuerdos-list">
      <li>
        <code>Acuerdo 2024-XX-01</code>
        <!-- Redacción del acuerdo -->
      </li>
      <li>
        <code>Acuerdo 2024-XX-02</code>
        <!-- Redacción del acuerdo -->
      </li>
      <!-- Añadir más acuerdos según se necesite -->
    </ul>

  </div>

</div>
