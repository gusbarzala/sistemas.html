<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Alba Aurora· Turnos Online</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --rose:       #D4688A;
      --rose-deep:  #B84F70;
      --rose-soft:  #F2C4D0;
      --cream:      #FDF7F4;
      --blush:      #FAE8ED;
      --ink:        #2A1A22;
      --muted:      #8C6A76;
      --surface:    #FFFFFF;
      --border:     #EDD5DC;
      --green:      #4CAF7D;
      --red:        #D45F5F;
      --shadow:     0 2px 16px rgba(180,80,110,.10);
    }

    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--cream);
      color: var(--ink);
      min-height: 100vh;
    }

    /* ── HEADER ── */
    header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 0 2rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 64px;
      position: sticky;
      top: 0;
      z-index: 100;
      box-shadow: var(--shadow);
    }
    .logo {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.5rem;
      font-weight: 600;
      color: var(--rose-deep);
      letter-spacing: .04em;
    }
    .logo span { font-style: italic; font-weight: 400; color: var(--muted); }
    nav { display: flex; gap: .5rem; }
    .nav-btn {
      padding: .45rem 1.1rem;
      border-radius: 20px;
      border: none;
      font-family: 'DM Sans', sans-serif;
      font-size: .85rem;
      font-weight: 500;
      cursor: pointer;
      transition: all .2s;
      background: transparent;
      color: var(--muted);
    }
    .nav-btn.active, .nav-btn:hover {
      background: var(--blush);
      color: var(--rose-deep);
    }
    .nav-btn.active { font-weight: 600; }

    /* ── MAIN ── */
    main { max-width: 780px; margin: 0 auto; padding: 2.5rem 1.5rem 4rem; }

    /* ── HERO ── */
    .hero {
      text-align: center;
      padding: 3rem 1rem 2rem;
      margin-bottom: 2rem;
    }
    .hero h1 {
      font-family: 'Cormorant Garamond', serif;
      font-size: clamp(2.2rem, 6vw, 3.4rem);
      font-weight: 600;
      line-height: 1.15;
      color: var(--ink);
      margin-bottom: .6rem;
    }
    .hero h1 em { color: var(--rose); font-style: italic; }
    .hero p {
      color: var(--muted);
      font-size: .95rem;
      max-width: 420px;
      margin: 0 auto;
      line-height: 1.6;
    }

    /* ── CARDS / SECTIONS ── */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.8rem;
      margin-bottom: 1.2rem;
      box-shadow: var(--shadow);
    }
    .card h2 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.3rem;
      font-weight: 600;
      color: var(--rose-deep);
      margin-bottom: 1.2rem;
      display: flex;
      align-items: center;
      gap: .5rem;
    }
    .card h2 .icon { font-size: 1.1rem; }

    /* ── FORM ELEMENTS ── */
    label {
      display: block;
      font-size: .8rem;
      font-weight: 500;
      color: var(--muted);
      text-transform: uppercase;
      letter-spacing: .06em;
      margin-bottom: .35rem;
      margin-top: 1rem;
    }
    label:first-of-type { margin-top: 0; }

    input, select {
      width: 100%;
      padding: .65rem .9rem;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      font-family: 'DM Sans', sans-serif;
      font-size: .92rem;
      color: var(--ink);
      background: var(--cream);
      transition: border-color .2s;
      outline: none;
    }
    input:focus, select:focus { border-color: var(--rose); background: var(--surface); }

    /* ── SERVICIOS GRID ── */
    .servicios-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: .8rem;
      margin-top: .2rem;
    }
    .servicio-card {
      border: 2px solid var(--border);
      border-radius: 12px;
      padding: 1.1rem;
      cursor: pointer;
      transition: all .2s;
      background: var(--cream);
      text-align: center;
    }
    .servicio-card:hover { border-color: var(--rose-soft); background: var(--blush); }
    .servicio-card.selected { border-color: var(--rose); background: var(--blush); }
    .servicio-card .svc-icon { font-size: 1.8rem; margin-bottom: .4rem; }
    .servicio-card .svc-name { font-weight: 600; font-size: .9rem; color: var(--ink); }
    .servicio-card .svc-price { font-size: .8rem; color: var(--muted); margin-top: .2rem; }
    .servicio-card .svc-seña { font-size: .75rem; color: var(--rose); font-weight: 500; margin-top: .15rem; }

    /* ── HORARIOS ── */
    .horarios-grid {
      display: flex;
      flex-wrap: wrap;
      gap: .6rem;
      margin-top: .2rem;
    }
    .horario-btn {
      padding: .5rem 1.2rem;
      border-radius: 20px;
      border: 1.5px solid var(--border);
      background: var(--cream);
      font-family: 'DM Sans', sans-serif;
      font-size: .88rem;
      font-weight: 500;
      cursor: pointer;
      transition: all .2s;
      color: var(--ink);
    }
    .horario-btn:hover:not(:disabled) { border-color: var(--rose); background: var(--blush); }
    .horario-btn.selected { background: var(--rose); border-color: var(--rose); color: white; }
    .horario-btn:disabled { opacity: .4; cursor: not-allowed; }

    /* ── DIAS ── */
    .dias-grid {
      display: flex;
      flex-wrap: wrap;
      gap: .5rem;
      margin-top: .2rem;
    }
    .dia-btn {
      padding: .4rem .9rem;
      border-radius: 20px;
      border: 1.5px solid var(--border);
      background: var(--cream);
      font-family: 'DM Sans', sans-serif;
      font-size: .83rem;
      font-weight: 500;
      cursor: pointer;
      transition: all .2s;
      color: var(--ink);
    }
    .dia-btn:hover { border-color: var(--rose); background: var(--blush); }
    .dia-btn.selected { background: var(--rose); border-color: var(--rose); color: white; }

    /* ── BOTÓN PRINCIPAL ── */
    .btn-primary {
      width: 100%;
      padding: .85rem;
      border-radius: 12px;
      border: none;
      background: var(--rose);
      color: white;
      font-family: 'DM Sans', sans-serif;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      margin-top: 1.5rem;
      transition: background .2s, transform .1s;
      letter-spacing: .02em;
    }
    .btn-primary:hover { background: var(--rose-deep); }
    .btn-primary:active { transform: scale(.98); }
    .btn-primary:disabled { opacity: .5; cursor: not-allowed; }

    /* ── TOAST ── */
    #toast {
      position: fixed;
      bottom: 2rem;
      left: 50%;
      transform: translateX(-50%) translateY(120%);
      background: var(--ink);
      color: white;
      padding: .8rem 1.5rem;
      border-radius: 12px;
      font-size: .88rem;
      font-weight: 500;
      z-index: 999;
      transition: transform .35s cubic-bezier(.34,1.56,.64,1);
      white-space: nowrap;
    }
    #toast.show { transform: translateX(-50%) translateY(0); }
    #toast.success { background: var(--green); }
    #toast.error { background: var(--red); }

    /* ── TURNOS LIST (ADMIN) ── */
    .turno-item {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.1rem 1.3rem;
      margin-bottom: .8rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1rem;
      background: var(--cream);
      flex-wrap: wrap;
    }
    .turno-info { flex: 1; min-width: 180px; }
    .turno-info strong { font-size: .95rem; color: var(--ink); }
    .turno-info p { font-size: .8rem; color: var(--muted); margin-top: .2rem; }
    .turno-estado {
      font-size: .72rem;
      font-weight: 600;
      padding: .25rem .7rem;
      border-radius: 20px;
      text-transform: uppercase;
      letter-spacing: .06em;
    }
    .estado-pendiente { background: #FFF3CD; color: #856404; }
    .estado-confirmado { background: #D1F5E0; color: #1A6B3C; }
    .estado-cancelado { background: #FFE0E0; color: #8B2020; }

    .turno-actions { display: flex; gap: .5rem; flex-wrap: wrap; }
    .btn-sm {
      padding: .35rem .85rem;
      border-radius: 8px;
      border: none;
      font-family: 'DM Sans', sans-serif;
      font-size: .78rem;
      font-weight: 600;
      cursor: pointer;
      transition: all .15s;
    }
    .btn-confirmar { background: var(--green); color: white; }
    .btn-cancelar  { background: var(--red);   color: white; }
    .btn-devolver  { background: var(--rose-soft); color: var(--rose-deep); }
    .btn-sm:hover  { opacity: .85; }

    /* ── FILTROS ADMIN ── */
    .filtros {
      display: flex;
      gap: .5rem;
      flex-wrap: wrap;
      margin-bottom: 1.2rem;
    }
    .filtro-btn {
      padding: .38rem .9rem;
      border-radius: 20px;
      border: 1.5px solid var(--border);
      background: var(--cream);
      font-size: .8rem;
      font-weight: 500;
      cursor: pointer;
      transition: all .2s;
      font-family: 'DM Sans', sans-serif;
      color: var(--muted);
    }
    .filtro-btn.active { background: var(--rose); border-color: var(--rose); color: white; }

    /* ── STATS ── */
    .stats {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(130px, 1fr));
      gap: .8rem;
      margin-bottom: 1.5rem;
    }
    .stat-box {
      background: var(--blush);
      border-radius: 12px;
      padding: 1rem;
      text-align: center;
    }
    .stat-num {
      font-family: 'Cormorant Garamond', serif;
      font-size: 2rem;
      font-weight: 600;
      color: var(--rose-deep);
      line-height: 1;
    }
    .stat-label { font-size: .75rem; color: var(--muted); margin-top: .3rem; }

    /* ── WHATSAPP BTN ── */
    .wa-btn {
      display: inline-flex;
      align-items: center;
      gap: .5rem;
      background: #25D366;
      color: white;
      border: none;
      padding: .7rem 1.4rem;
      border-radius: 12px;
      font-family: 'DM Sans', sans-serif;
      font-size: .9rem;
      font-weight: 600;
      cursor: pointer;
      margin-top: 1rem;
      text-decoration: none;
      transition: opacity .2s;
    }
    .wa-btn:hover { opacity: .88; }

    /* ── EMPTY STATE ── */
    .empty {
      text-align: center;
      padding: 2.5rem;
      color: var(--muted);
    }
    .empty .empty-icon { font-size: 2.5rem; margin-bottom: .8rem; }
    .empty p { font-size: .9rem; }

    /* ── VIEWS ── */
    .view { display: none; }
    .view.active { display: block; }

    /* ── SEÑA INFO ── */
    .seña-info {
      background: var(--blush);
      border: 1px solid var(--rose-soft);
      border-radius: 10px;
      padding: .9rem 1.1rem;
      margin-top: 1rem;
      font-size: .88rem;
      color: var(--rose-deep);
    }
    .seña-info strong { font-weight: 600; }

    /* ── ADMINISTRADOR LOGIN ── */
    .login-overlay {
      background: var(--blush);
      border-radius: 12px;
      padding: 1.5rem;
      text-align: center;
      margin-bottom: 1.5rem;
    }
    .login-overlay p { font-size: .9rem; color: var(--muted); margin-bottom: 1rem; }
    .login-row { display: flex; gap: .7rem; max-width: 320px; margin: 0 auto; }
    .login-row input { flex: 1; }
    .btn-login {
      padding: .65rem 1.1rem;
      border-radius: 10px;
      border: none;
      background: var(--rose);
      color: white;
      font-family: 'DM Sans', sans-serif;
      font-weight: 600;
      font-size: .88rem;
      cursor: pointer;
      white-space: nowrap;
    }

    /* ── MODAL CONFIRMACIÓN ── */
    .modal-overlay {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(42,26,34,.45);
      z-index: 200;
      align-items: center;
      justify-content: center;
      padding: 1.5rem;
    }
    .modal-overlay.show { display: flex; }
    .modal {
      background: var(--surface);
      border-radius: 16px;
      padding: 2rem;
      max-width: 360px;
      width: 100%;
      box-shadow: 0 8px 40px rgba(42,26,34,.2);
      text-align: center;
    }
    .modal-icon { font-size: 2.2rem; margin-bottom: .8rem; }
    .modal h3 {
      font-family: 'Cormorant Garamond', serif;
      font-size: 1.3rem;
      color: var(--ink);
      margin-bottom: .5rem;
    }
    .modal p { font-size: .88rem; color: var(--muted); line-height: 1.6; margin-bottom: 1.4rem; }
    .modal-btns { display: flex; gap: .7rem; }
    .modal-btns button { flex: 1; padding: .75rem; border-radius: 10px; border: none; font-family: 'DM Sans', sans-serif; font-size: .9rem; font-weight: 600; cursor: pointer; transition: opacity .2s; }
    .modal-btns button:hover { opacity: .85; }
    .btn-modal-cancelar { background: var(--red); color: white; }
    .btn-modal-volver   { background: var(--blush); color: var(--rose-deep); }

    @media (max-width: 500px) {
      header { padding: 0 1rem; }
      main { padding: 1.5rem 1rem 3rem; }
      .card { padding: 1.3rem; }
      .hero { padding: 2rem .5rem 1.5rem; }
    }
  </style>
</head>
<body>

<header>
  <div class="logo">Alba <span>Aurora</span></div>
  <nav>
    <button class="nav-btn active" onclick="showView('cliente')">Reservar turno</button>
    <button class="nav-btn" onclick="showView('admin')">Administración</button>
  </nav>
</header>

<div id="toast"></div>

<!-- MODAL CANCELAR -->
<div class="modal-overlay" id="modal-cancelar">
  <div class="modal">
    <div class="modal-icon">⚠️</div>
    <h3>¿Cancelar el turno?</h3>
    <p id="modal-texto">Esta acción no se puede deshacer. Si el cliente pagó una seña, podés registrar la devolución después.</p>
    <div class="modal-btns">
      <button class="btn-modal-volver" onclick="cerrarModal()">Volver</button>
      <button class="btn-modal-cancelar" onclick="confirmarCancelacion()">Sí, cancelar</button>
    </div>
  </div>
</div>

<main>

  <!-- ════════════ VISTA CLIENTE ════════════ -->
  <div id="view-cliente" class="view active">

    <div class="hero">
      <h1>Reservá tu turno<br><em>online</em></h1>
      <p>Uñas · Pestañas · Cursos — elegí el servicio, el día y el horario que más te convenga.</p>
    </div>

    <div class="card">
      <h2><span class="icon">✦</span> Tus datos</h2>
      <label>Nombre completo</label>
      <input type="text" id="cliente-nombre" placeholder="Ej: Laura García" />
      <label>Teléfono (WhatsApp)</label>
      <input type="tel" id="cliente-tel" placeholder="Ej: 11 2345 6789" />
    </div>

    <div class="card">
      <h2><span class="icon">✦</span> Elegí el servicio</h2>
      <div class="servicios-grid" id="servicios-grid"></div>
    </div>

    <div class="card">
      <h2><span class="icon">✦</span> Elegí el día</h2>
      <div class="dias-grid" id="dias-grid"></div>
    </div>

    <div class="card">
      <h2><span class="icon">✦</span> Elegí el horario</h2>
      <div class="horarios-grid" id="horarios-grid"></div>
    </div>

    <div class="card">
      <h2><span class="icon">✦</span> Seña</h2>
      <p style="font-size:.88rem;color:var(--muted);line-height:1.6;">
        Para confirmar el turno se requiere una seña. Una vez que reservés, el equipo te va a contactar por WhatsApp para coordinar el pago.
      </p>
      <div id="seña-detalle" class="seña-info" style="display:none"></div>
    </div>

    <button class="btn-primary" id="btn-reservar" onclick="reservarTurno()">Confirmar reserva</button>

  </div><!-- /view-cliente -->


  <!-- ════════════ VISTA ADMIN ════════════ -->
  <div id="view-admin" class="view">

    <div id="admin-login" class="card">
      <h2><span class="icon">🔑</span> Acceso administrador</h2>
      <div class="login-overlay">
        <p>Ingresá la contraseña para gestionar los turnos</p>
        <div class="login-row">
          <input type="password" id="admin-pass" placeholder="Contraseña" onkeydown="if(event.key==='Enter')loginAdmin()" />
          <button class="btn-login" onclick="loginAdmin()">Entrar</button>
        </div>
      </div>
    </div>

    <div id="admin-panel" style="display:none">

      <div class="card">
        <h2><span class="icon">📊</span> Resumen</h2>
        <div class="stats" id="stats-box"></div>
        <a id="wa-link" href="#" target="_blank" class="wa-btn">
          <span>📲</span> Abrir WhatsApp
        </a>
      </div>

      <div class="card">
        <h2><span class="icon">📋</span> Turnos</h2>
        <div class="filtros">
          <button class="filtro-btn active" onclick="filtrarTurnos('todos', this)">Todos</button>
          <button class="filtro-btn" onclick="filtrarTurnos('pendiente', this)">Pendientes</button>
          <button class="filtro-btn" onclick="filtrarTurnos('confirmado', this)">Confirmados</button>
          <button class="filtro-btn" onclick="filtrarTurnos('cancelado', this)">Cancelados</button>
        </div>
        <div id="lista-turnos"></div>
      </div>

    </div>
  </div><!-- /view-admin -->

</main>

<script>
// ══════════════════════════════════════════
//  CLASES (OOP en JavaScript)
// ══════════════════════════════════════════

class Servicio {
  constructor(id, nombre, precio, seña, duracion, icono) {
    this.id       = id;
    this.nombre   = nombre;
    this.precio   = precio;
    this.seña     = seña;
    this.duracion = duracion; // minutos
    this.icono    = icono;
  }
  descripcion() {
    return `${this.nombre} — $${this.precio} (seña: $${this.seña})`;
  }
}

class Cliente {
  constructor(nombre, telefono) {
    this.nombre   = nombre;
    this.telefono = telefono;
  }
  esValido() {
    return this.nombre.trim().length >= 2 && this.telefono.trim().length >= 7;
  }
}

class Profesional {
  constructor(id, nombre, especialidades) {
    this.id            = id;
    this.nombre        = nombre;
    this.especialidades = especialidades; // array de ids de servicio
    this.horarios      = ['10:00', '11:30', '13:30', '15:00'];
    this.diasTrabajo   = ['Lunes','Martes','Miércoles','Jueves','Viernes','Sábado'];
  }
}

class Turno {
  constructor(cliente, servicio, dia, hora, profesional) {
    this.id          = 'T' + Date.now();
    this.cliente     = cliente;
    this.servicio    = servicio;
    this.dia         = dia;
    this.hora        = hora;
    this.profesional = profesional;
    this.estado      = 'pendiente'; // pendiente | confirmado | cancelado
    this.señaPagada  = false;
    this.fechaCreado = new Date().toLocaleString('es-AR');
  }
  confirmar() { this.estado = 'confirmado'; }
  cancelar()  { this.estado = 'cancelado'; }
  devolverSeña() {
    if (this.estado === 'cancelado') this.señaPagada = false;
  }
  resumen() {
    return `${this.cliente.nombre} · ${this.servicio.nombre} · ${this.dia} ${this.hora}`;
  }
}

// ══════════════════════════════════════════
//  DATOS INICIALES
// ══════════════════════════════════════════

const SERVICIOS = [
  new Servicio('unas',    'Uñas',                    8000,  2000, 60,  '💅'),
  new Servicio('pests',   'Pestañas',               10000,  2500, 90,  '👁️'),
  new Servicio('curso',   'Curso de manicura',       25000, 5000, 180, '🎓'),
];

const PROFESIONALES = [
  new Profesional(1, 'Valeria', ['unas', 'curso']),
  new Profesional(2, 'Sofía',   ['pests']),
];

const DIAS = ['Lunes','Martes','Miércoles','Jueves','Viernes','Sábado'];
const HORARIOS = ['10:00','11:30','13:30','15:00'];

// Estado de la app
const estado = {
  turnos: [],
  servicioSeleccionado: null,
  diaSeleccionado: null,
  horaSeleccionada: null,
  adminLogueado: false,
  filtroActivo: 'todos',
};

const ADMIN_PASS = '1234';
const WA_NUMBER  = '5491112345678'; // número real va acá

// ══════════════════════════════════════════
//  RENDER INICIAL
// ══════════════════════════════════════════

function init() {
  renderServicios();
  renderDias();
  renderHorarios();
}

function renderServicios() {
  const grid = document.getElementById('servicios-grid');
  grid.innerHTML = SERVICIOS.map(s => `
    <div class="servicio-card" id="svc-${s.id}" onclick="seleccionarServicio('${s.id}')">
      <div class="svc-icon">${s.icono}</div>
      <div class="svc-name">${s.nombre}</div>
      <div class="svc-price">$${s.precio.toLocaleString('es-AR')}</div>
      <div class="svc-seña">Seña: $${s.seña.toLocaleString('es-AR')}</div>
    </div>
  `).join('');
}

function renderDias() {
  const grid = document.getElementById('dias-grid');
  grid.innerHTML = DIAS.map(d => `
    <button class="dia-btn" id="dia-${d}" onclick="seleccionarDia('${d}')">${d}</button>
  `).join('');
}

function renderHorarios() {
  const grid = document.getElementById('horarios-grid');
  grid.innerHTML = HORARIOS.map(h => {
    const ocupado = estaOcupado(h);
    return `
      <button class="horario-btn" id="hora-${h.replace(':','-')}"
        onclick="seleccionarHora('${h}')"
        ${ocupado ? 'disabled' : ''}>
        ${h}${ocupado ? ' ✗' : ''}
      </button>`;
  }).join('');
}

function estaOcupado(hora) {
  if (!estado.diaSeleccionado || !estado.servicioSeleccionado) return false;
  return estado.turnos.some(t =>
    t.dia === estado.diaSeleccionado &&
    t.hora === hora &&
    t.estado !== 'cancelado' &&
    t.servicio.id === estado.servicioSeleccionado
  );
}

// ══════════════════════════════════════════
//  SELECCIÓN
// ══════════════════════════════════════════

function seleccionarServicio(id) {
  estado.servicioSeleccionado = id;
  document.querySelectorAll('.servicio-card').forEach(el => el.classList.remove('selected'));
  document.getElementById('svc-' + id).classList.add('selected');
  const svc = SERVICIOS.find(s => s.id === id);
  const det = document.getElementById('seña-detalle');
  det.style.display = 'block';
  det.innerHTML = `<strong>Seña para ${svc.nombre}:</strong> $${svc.seña.toLocaleString('es-AR')} · Duración aprox. ${svc.duracion} min.`;
  renderHorarios();
}

function seleccionarDia(dia) {
  estado.diaSeleccionado = dia;
  document.querySelectorAll('.dia-btn').forEach(el => el.classList.remove('selected'));
  document.getElementById('dia-' + dia).classList.add('selected');
  renderHorarios();
}

function seleccionarHora(hora) {
  estado.horaSeleccionada = hora;
  document.querySelectorAll('.horario-btn').forEach(el => el.classList.remove('selected'));
  document.getElementById('hora-' + hora.replace(':','-')).classList.add('selected');
}

// ══════════════════════════════════════════
//  RESERVAR TURNO
// ══════════════════════════════════════════

function reservarTurno() {
  const nombre = document.getElementById('cliente-nombre').value.trim();
  const tel    = document.getElementById('cliente-tel').value.trim();

  if (!nombre || !tel) { toast('Completá tu nombre y teléfono 📝', 'error'); return; }
  if (!estado.servicioSeleccionado) { toast('Elegí un servicio ✦', 'error'); return; }
  if (!estado.diaSeleccionado)      { toast('Elegí un día 📅', 'error'); return; }
  if (!estado.horaSeleccionada)     { toast('Elegí un horario 🕐', 'error'); return; }

  const cliente  = new Cliente(nombre, tel);
  if (!cliente.esValido()) { toast('Datos inválidos', 'error'); return; }

  const servicio = SERVICIOS.find(s => s.id === estado.servicioSeleccionado);
  const prof     = PROFESIONALES.find(p => p.especialidades.includes(servicio.id)) || PROFESIONALES[0];
  const turno    = new Turno(cliente, servicio, estado.diaSeleccionado, estado.horaSeleccionada, prof);

  estado.turnos.push(turno);

  // Limpiar selección
  estado.servicioSeleccionado = null;
  estado.diaSeleccionado      = null;
  estado.horaSeleccionada     = null;
  document.getElementById('cliente-nombre').value = '';
  document.getElementById('cliente-tel').value    = '';
  document.querySelectorAll('.servicio-card, .dia-btn, .horario-btn').forEach(el => el.classList.remove('selected'));
  document.getElementById('seña-detalle').style.display = 'none';
  renderHorarios();

  toast(`¡Turno reservado! Te contactamos por WhatsApp 💬`, 'success');
}

// ══════════════════════════════════════════
//  ADMIN
// ══════════════════════════════════════════

function loginAdmin() {
  const pass = document.getElementById('admin-pass').value;
  if (pass === ADMIN_PASS) {
    estado.adminLogueado = true;
    document.getElementById('admin-login').style.display = 'none';
    document.getElementById('admin-panel').style.display = 'block';
    document.getElementById('wa-link').href = `https://wa.me/${WA_NUMBER}`;
    renderAdmin();
  } else {
    toast('Contraseña incorrecta 🔒', 'error');
  }
}

function renderAdmin() {
  renderStats();
  renderListaTurnos();
}

function renderStats() {
  const total      = estado.turnos.length;
  const pendientes = estado.turnos.filter(t => t.estado === 'pendiente').length;
  const confirmados= estado.turnos.filter(t => t.estado === 'confirmado').length;
  const cancelados = estado.turnos.filter(t => t.estado === 'cancelado').length;

  document.getElementById('stats-box').innerHTML = `
    <div class="stat-box"><div class="stat-num">${total}</div><div class="stat-label">Total turnos</div></div>
    <div class="stat-box"><div class="stat-num">${pendientes}</div><div class="stat-label">Pendientes</div></div>
    <div class="stat-box"><div class="stat-num">${confirmados}</div><div class="stat-label">Confirmados</div></div>
    <div class="stat-box"><div class="stat-num">${cancelados}</div><div class="stat-label">Cancelados</div></div>
  `;
}

function renderListaTurnos() {
  const lista = document.getElementById('lista-turnos');
  let turnos  = estado.turnos;

  if (estado.filtroActivo !== 'todos') {
    turnos = turnos.filter(t => t.estado === estado.filtroActivo);
  }

  if (turnos.length === 0) {
    lista.innerHTML = `<div class="empty"><div class="empty-icon">📭</div><p>No hay turnos${estado.filtroActivo !== 'todos' ? ' en esta categoría' : ''}</p></div>`;
    return;
  }

  lista.innerHTML = turnos.map(t => `
    <div class="turno-item" id="turno-${t.id}">
      <div class="turno-info">
        <strong>${t.cliente.nombre}</strong>
        <p>${t.servicio.nombre} · ${t.dia} ${t.hora} · Prof. ${t.profesional.nombre}</p>
        <p style="margin-top:.15rem">📱 ${t.cliente.telefono} · Seña: $${t.servicio.seña.toLocaleString('es-AR')}</p>
        <p style="color:var(--muted);font-size:.74rem;margin-top:.2rem">${t.fechaCreado}</p>
      </div>
      <div style="display:flex;flex-direction:column;align-items:flex-end;gap:.5rem">
        <span class="turno-estado estado-${t.estado}">${t.estado}</span>
        <div class="turno-actions">
          ${t.estado === 'pendiente' ? `
            <button class="btn-sm btn-confirmar" onclick="accionTurno('${t.id}','confirmar')">✓ Confirmar</button>
            <button class="btn-sm btn-cancelar"  onclick="accionTurno('${t.id}','cancelar')">✗ Cancelar</button>
          ` : ''}
          ${t.estado === 'confirmado' ? `
            <button class="btn-sm btn-cancelar"  onclick="accionTurno('${t.id}','cancelar')">✗ Cancelar</button>
          ` : ''}
          ${t.estado === 'cancelado' ? `
            <button class="btn-sm btn-devolver"  onclick="accionTurno('${t.id}','devolver')">↩ Dev. seña</button>
          ` : ''}
          <a href="https://wa.me/${WA_NUMBER}?text=${encodeURIComponent('Hola '+t.cliente.nombre+'! Tu turno de '+t.servicio.nombre+' el '+t.dia+' a las '+t.hora+' está '+t.estado+'.')}"
             target="_blank" class="btn-sm" style="background:var(--rose-soft);color:var(--rose-deep);text-decoration:none">
            📲 WA
          </a>
        </div>
      </div>
    </div>
  `).join('');
}

// ══════════════════════════════════════════
//  MODAL CANCELAR
// ══════════════════════════════════════════

let turnoACancelar = null;

function accionTurno(id, accion) {
  const turno = estado.turnos.find(t => t.id === id);
  if (!turno) return;

  if (accion === 'cancelar') {
    turnoACancelar = id;
    document.getElementById('modal-texto').textContent =
      `Vas a cancelar el turno de ${turno.cliente.nombre} — ${turno.servicio.nombre} el ${turno.dia} a las ${turno.hora}.`;
    document.getElementById('modal-cancelar').classList.add('show');
    return;
  }

  if (accion === 'confirmar') { turno.confirmar(); toast(`Turno confirmado ✓`, 'success'); }
  if (accion === 'devolver')  { turno.devolverSeña(); toast(`Devolución registrada ↩`, 'success'); }
  renderAdmin();
}

function confirmarCancelacion() {
  const turno = estado.turnos.find(t => t.id === turnoACancelar);
  if (turno) { turno.cancelar(); toast('Turno cancelado', 'error'); }
  cerrarModal();
  renderAdmin();
}

function cerrarModal() {
  document.getElementById('modal-cancelar').classList.remove('show');
  turnoACancelar = null;
}

function filtrarTurnos(filtro, btn) {
  estado.filtroActivo = filtro;
  document.querySelectorAll('.filtro-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderListaTurnos();
}

// ══════════════════════════════════════════
//  NAVEGACIÓN
// ══════════════════════════════════════════

function showView(view) {
  document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
  document.getElementById('view-' + view).classList.add('active');
  event.target.classList.add('active');
  if (view === 'admin' && estado.adminLogueado) renderAdmin();
}

// ══════════════════════════════════════════
//  TOAST
// ══════════════════════════════════════════

function toast(msg, tipo = '') {
  const el = document.getElementById('toast');
  el.textContent = msg;
  el.className = 'show ' + tipo;
  setTimeout(() => el.className = '', 3000);
}

// ══════════════════════════════════════════
init();
</script>
</body>
</html>

