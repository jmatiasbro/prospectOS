import { useState, useEffect, useCallback } from "react";
// ─── STORAGE HELPERS ─────────────────────────────────────────────────────────
const KEYS = {
  leadsAgencia: "pos_leads_agencia",
  leadsConsultora: "pos_leads_consultora",
  mensajes: "pos_mensajes",
  plantillas: "pos_plantillas",
  tareas: "pos_tareas",
  clips: "pos_clips",
};
const load = (key, fallback = []) => {
  try {
    const v = localStorage.getItem(key);
    return v ? JSON.parse(v) : fallback;
  } catch {
    return fallback;
  }
};
const save = (key, val) => localStorage.setItem(key, JSON.stringify(val));
// ─── SEED DATA ────────────────────────────────────────────────────────────────
const SEED_TAREAS = [
  { id: "t1", bloque: "06:00–07:00", desc: "Scraping consultora", proyecto: "consultora", completada: false, orden: 1 },
  { id: "t2", bloque: "06:00–07:00", desc: "Preparar leads del día", proyecto: "consultora", completada: false, orden: 2 },
  { id: "t3", bloque: "06:00–07:00", desc: "Revisar seguimientos importantes", proyecto: "ambos", completada: false, orden: 3 },
  { id: "t4", bloque: "08:00–17:00", desc: "Enviar mensajes agencia (objetivo: 100)", proyecto: "agencia", completada: false, orden: 4 },
  { id: "t5", bloque: "08:00–17:00", desc: "Responder interesados agencia", proyecto: "agencia", completada: false, orden: 5 },
  { id: "t6", bloque: "08:00–17:00", desc: "Registrar avances del día", proyecto: "agencia", completada: false, orden: 6 },
  { id: "t7", bloque: "18:00–20:00", desc: " Gimnasio / descanso", proyecto: "personal", completada: false, orden: 7 },
  { id: "t8", bloque: "21:00–00:00", desc: "Seguimientos consultora", proyecto: "consultora", completada: false, orden: 8 },
  { id: "t9", bloque: "21:00–00:00", desc: "Enviar mensajes consultora (objetivo: 50)", proyecto: "consultora", completada: false, orden: 9 },
  { id: "t10", bloque: "21:00–00:00", desc: "Scraping y carga de leads", proyecto: "consultora", completada: false, orden: 10 },
  { id: "t11", bloque: "21:00–00:00", desc: "Producción de clips virales", proyecto: "clips", completada: false, orden: 11 },
];
const SEED_PLANTILLAS = [
  {
    id: "p1", nombre: "Apertura directa nicho fitness", proyecto: "agencia", nicho: "Fitness",
    texto: "Hola [nombre], vi tu contenido sobre [tema] y me pareció muy bueno. Trabajamos con marcas del sector y me gustaría contarte algo breve.",
    apertura: "Hola [nombre], vi tu contenido", cierre: "¿Tenés 5 minutos esta semana?", emoji: "
    fecha_ultimo_uso: null, veces_usada: 0,
  },
  {
    id: "p2", nombre: "Apertura carpintería problema", proyecto: "consultora", nicho: "Carpintería",
    texto: "Hola [nombre]! Vi el trabajo de [negocio] y me parece increíble la calidad. ¿Están llegando suficientes clientes por Instagram?",
    apertura: "Hola [nombre]! Vi el trabajo de", cierre: "Te cuento en 2 minutos cómo lo resolvimos con otras carpinterías.", emoji: "
    fecha_ultimo_uso: null, veces_usada: 0,
  },
];
// ─── CONSTANTS ─────────────────────────────────────────────────────────────
const ESTADOS_AGENCIA = ["Nuevo","Contactado","Respondió","Interesado","No interesado","Seguimiento pendiente","Cerrado","Perdido","Bloqueado"];
const ESTADOS_CONSULTORA = ["Nuevo","Para contactar","Contactado","Respondió","Calificado","Agendó llamada","Propuesta enviada","Cerrado","Perdido","No sirve"];
const ESTADOS_CLIP = ["idea","editado","subido","funcionando","descartado"];
const PLATAFORMAS = ["TikTok","YouTube Shorts","Instagram Reels"];
const CALIDAD_LEAD = ["alta","media","baja"];
const FUENTES = ["Instagram","Google Maps","Referido","Facebook","Otro"];
// ─── COLOR HELPERS ───────────────────────────────────────────────────────────
const estadoColorA = (e) => {
  const map = { "Interesado":"bg-emerald-500/20 text-emerald-300 border-emerald-500/30", "Respondió":"bg-sky-500/20 text-sky-300 border-sky-500/30", "Cerrado":"bg-indigo-500/20 text-indigo-300 border-indigo-500/30", "Perdido":"bg-red-500/20 text-red-400 border-red-500/30", "Bloqueado":"bg-orange-500/20 text-orange-300 border-orange-500/30", "Nuevo":"bg-slate-500/20 text-slate-300 border-slate-500/30" };
  return map[e] || "bg-slate-500/20 text-slate-300 border-slate-500/30";
};
const estadoColorC = (e) => {
  const map = { "Calificado":"bg-emerald-500/20 text-emerald-300 border-emerald-500/30", "Agendó llamada":"bg-yellow-500/20 text-yellow-300 border-yellow-500/30", "Propuesta enviada":"bg-purple-500/20 text-purple-300 border-purple-500/30", "Cerrado":"bg-emerald-600/20 text-emerald-200 border-emerald-600/30", "Perdido":"bg-red-500/20 text-red-400 border-red-500/30", "Nuevo":"bg-slate-500/20 text-slate-300 border-slate-500/30" };
  return map[e] || "bg-slate-500/20 text-slate-300 border-slate-500/30";
};
const uid = () => Math.random().toString(36).slice(2, 10);
const hoy = () => new Date().toISOString().slice(0, 10);
const ahora = () => new Date().toISOString();
// ─── ICONS (inline SVG) ───────────────────────────────────────────────────────
const Icon = ({ name, size = 18, cls = "" }) => {
  const icons = {
    dashboard: <path strokeLinecap="round" strokeLinejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />,
    users: <path strokeLinecap="round" strokeLinejoin="round" d="M12 4.354a4 4 0 110 5.292M15 21H3v-1a6 6 0 0112 0v1zm0 0h6v-1a6 6 0 00-9-5.197M13 7a4 4 0 11-8 0 4 4 0 018 0z" />,
    building: <path strokeLinecap="round" strokeLinejoin="round" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4" />,
    shield: <path strokeLinecap="round" strokeLinejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />,
    template: <path strokeLinecap="round" strokeLinejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z" />,
    clock: <path strokeLinecap="round" strokeLinejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />,
    play: <path strokeLinecap="round" strokeLinejoin="round" d="M14.752 11.168l-3.197-2.132A1 1 0 0010 9.87v4.263a1 1 0 001.555.832l3.197-2.132a1 1 0 000-1.664z" />,
    chart: <path strokeLinecap="round" strokeLinejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />,
    plus: <path strokeLinecap="round" strokeLinejoin="round" d="M12 4v16m8-8H4" />,
    x: <path strokeLinecap="round" strokeLinejoin="round" d="M6 18L18 6M6 6l12 12" />,
    check: <path strokeLinecap="round" strokeLinejoin="round" d="M5 13l4 4L19 7" />,
    send: <path strokeLinecap="round" strokeLinejoin="round" d="M12 19l9 2-9-18-9 18 9-2zm0 0v-8" />,
    bell: <path strokeLinecap="round" strokeLinejoin="round" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9" />,
    trash: <path strokeLinecap="round" strokeLinejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />,
    edit: <path strokeLinecap="round" strokeLinejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />,
    search: <path strokeLinecap="round" strokeLinejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />,
    download: <path strokeLinecap="round" strokeLinejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />,
    upload: <path strokeLinecap="round" strokeLinejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12" />,
    menu: <path strokeLinecap="round" strokeLinejoin="round" d="M4 6h16M4 12h16M4 18h16" />,
  };
  return (
    <svg xmlns="http://www.w3.org/2000/svg" width={size} height={size} fill="none" viewBox="0 0 24 24" stroke="currentColor" strokeWidth={1.8} className={cls}>
      {icons[name]}
    </svg>
  );
};
// ─── MODAL ───────────────────────────────────────────────────────────────────
const Modal = ({ open, onClose, title, children, wide = false }) => {
  if (!open) return null;
  return (
    <div className="fixed inset-0 z-50 flex items-end sm:items-center justify-center p-0 sm:p-4" onClick={onClose}>
      <div className="absolute inset-0 bg-black/70 backdrop-blur-sm" />
      <div
        className={`relative bg-[#0f1117] border border-white/10 rounded-t-2xl sm:rounded-2xl w-full ${wide ? "sm:max-w-3xl" : "sm:max-w-lg"} max-h-[90vh] overflow-y-auto shadow-2xl`}
        onClick={e => e.stopPropagation()}
      >
        <div className="flex items-center justify-between p-5 border-b border-white/10 sticky top-0 bg-[#0f1117] z-10">
          <h3 className="text-white font-semibold text-lg">{title}</h3>
          <button onClick={onClose} className="text-slate-400 hover:text-white transition-colors p-1">
            <Icon name="x" size={20} />
          </button>
        </div>
        <div className="p-5">{children}</div>
      </div>
    </div>
  );
};
// ─── FIELD ───────────────────────────────────────────────────────────────────
const Field = ({ label, children }) => (
  <div className="flex flex-col gap-1">
    <label className="text-xs font-medium text-slate-400 uppercase tracking-wider">{label}</label>
    {children}
  </div>
);
const inputCls = "bg-white/5 border border-white/10 rounded-lg px-3 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-indigo-500 focus:ring-1 focus:ring-indigo-500/30 transition-all w-full";
const selectCls = `${inputCls} cursor-pointer`;
const textareaCls = `${inputCls} resize-none`;
// ─── BADGE ───────────────────────────────────────────────────────────────────
const Badge = ({ text, cls = "" }) => (
  <span className={`inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium border ${cls}`}>{text}</span>
);
// ─── BTN ─────────────────────────────────────────────────────────────────────
const Btn = ({ children, onClick, variant = "primary", size = "md", cls = "", disabled = false }) => {
  const variants = {
    primary: "bg-indigo-600 hover:bg-indigo-500 text-white border-transparent",
    green: "bg-emerald-600 hover:bg-emerald-500 text-white border-transparent",
    ghost: "bg-white/5 hover:bg-white/10 text-slate-300 border-white/10",
    danger: "bg-red-600/20 hover:bg-red-600/40 text-red-400 border-red-500/30",
  };
  const sizes = { sm: "px-3 py-1.5 text-xs", md: "px-4 py-2 text-sm", lg: "px-5 py-3 text-base" };
  return (
    <button
      onClick={onClick}
      disabled={disabled}
      className={`inline-flex items-center gap-2 font-medium rounded-lg border transition-all ${variants[variant]} ${sizes[size]} ${disabled ? "opacity-40 cursor-not-allowed" : "cursor-pointer"} ${cls}`}
    >
      {children}
    </button>
  );
};
// ─── STAT CARD ───────────────────────────────────────────────────────────────
const StatCard = ({ label, value, max, color = "indigo", sub }) => {
  const colors = {
    indigo: { bar: "bg-indigo-500", ring: "text-indigo-400", bg: "border-indigo-500/20" },
    emerald: { bar: "bg-emerald-500", ring: "text-emerald-400", bg: "border-emerald-500/20" },
    purple: { bar: "bg-purple-500", ring: "text-purple-400", bg: "border-purple-500/20" },
    amber: { bar: "bg-amber-500", ring: "text-amber-400", bg: "border-amber-500/20" },
  };
  const c = colors[color];
  const pct = max ? Math.min(100, Math.round((value / max) * 100)) : null;
  return (
    <div className={`bg-white/3 border ${c.bg} rounded-xl p-4 flex flex-col gap-2`}>
      <span className="text-xs text-slate-400 font-medium uppercase tracking-wide">{label}</span>
      <div className="flex items-end gap-1">
        <span className={`text-3xl font-bold ${c.ring}`}>{value}</span>
        {max && <span className="text-slate-500 text-sm mb-1">/ {max}</span>}
      </div>
      {pct !== null && (
        <div className="h-1.5 bg-white/5 rounded-full overflow-hidden">
          <div className={`h-full ${c.bar} rounded-full transition-all duration-700`} style={{ width: `${pct}%` }} />
        </div>
      )}
      {sub && <span className="text-xs text-slate-500">{sub}</span>}
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// DASHBOARD
// ═══════════════════════════════════════════════════════════════════════════════
const Dashboard = ({ leadsA, leadsC, mensajes, tareas, clips, onNav }) => {
  const todayStr = hoy();
  const msgA = mensajes.filter(m => m.proyecto === "agencia" && m.timestamp.startsWith(todayStr));
  const msgC = mensajes.filter(m => m.proyecto === "consultora" && m.timestamp.startsWith(todayStr));
  const seguPendientes = [...leadsA, ...leadsC].filter(l => l.proximo_seguimiento === todayStr || l.proximo_seguimiento < todayStr).length;
  const leadsCalientes = leadsA.filter(l => ["Interesado","Respondió"].includes(l.estado)).length + leadsC.filter(l => ["Calificado","Agendó llamada","Respondió"].includes(l.estado)).length;
  const clipsHoy = clips.filter(c => c.fecha_subida === todayStr).length;
  const tareasHoy = tareas.filter(t => !t.completada).length;
  const now = new Date();
  const hour = now.getHours();
  let bloque = "", bloqueColor = "text-indigo-400";
  if (hour >= 6 && hour < 7) { bloque = " Bloque temprano: Scraping y preparación"; bloqueColor = "text-amber-400"; }
  else if (hour >= 8 && hour < 17) { bloque = " Horario agencia: Foco en 100 mensajes"; bloqueColor = "text-indigo-400"; }
  else if (hour >= 18 && hour < 20) { bloque = " Gimnasio: Descansá, te lo merecés"; bloqueColor = "text-emerald-400"; }
  else if (hour >= 21 || hour < 1) { bloque = " Bloque nocturno: Consultora y clips"; bloqueColor = "text-purple-400"; }
  else { bloque = " Fuera de horario de trabajo"; bloqueColor = "text-slate-400"; }
  return (
    <div className="space-y-6">
      {/* Header */}
      <div className="flex flex-col gap-1">
        <h1 className="text-2xl font-bold text-white">Dashboard</h1>
        <p className={`text-sm font-medium ${bloqueColor}`}>{bloque}</p>
        <p className="text-xs text-slate-500">{new Date().toLocaleDateString("es-AR", { weekday:"long", day:"numeric", month:"long" })}</p>
      </div>
      {/* Main stats */}
      <div className="grid grid-cols-2 gap-3">
        <StatCard label="Agencia hoy" value={msgA.length} max={100} color="indigo" />
        <StatCard label="Consultora hoy" value={msgC.length} max={50} color="emerald" />
        <StatCard label="Seguimientos pendientes" value={seguPendientes} color="amber" sub="Para hoy o vencidos" />
        <StatCard label="Leads calientes" value={leadsCalientes} color="purple" sub="Respondieron / calificados" />
      </div>
      <div className="grid grid-cols-3 gap-3">
        <div className="bg-white/3 border border-white/10 rounded-xl p-3 text-center">
          <div className="text-2xl font-bold text-white">{leadsA.length}</div>
          <div className="text-xs text-slate-400 mt-1">Leads agencia</div>
        </div>
        <div className="bg-white/3 border border-white/10 rounded-xl p-3 text-center">
          <div className="text-2xl font-bold text-white">{leadsC.length}</div>
          <div className="text-xs text-slate-400 mt-1">Leads consultora</div>
        </div>
        <div className="bg-white/3 border border-white/10 rounded-xl p-3 text-center">
          <div className="text-2xl font-bold text-purple-400">{clipsHoy}</div>
          <div className="text-xs text-slate-400 mt-1">Clips hoy</div>
        </div>
      </div>
      {/* Quick actions */}
      <div>
        <h2 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Acciones rápidas</h2>
        <div className="grid grid-cols-2 gap-2">
          <button onClick={() => onNav("agencia")} className="bg-indigo-600/20 border border-indigo-500/30 hover:bg-indigo-600/30 rounded-xl p-4 text-left transition-all">
            <div className="text-indigo-400 font-semibold text-sm">+ Lead agencia</div>
            <div className="text-xs text-slate-500 mt-0.5">Registrar prospecto</div>
          </button>
          <button onClick={() => onNav("consultora")} className="bg-emerald-600/20 border border-emerald-500/30 hover:bg-emerald-600/30 rounded-xl p-4 text-left transition-all">
            <div className="text-emerald-400 font-semibold text-sm">+ Lead consultora</div>
            <div className="text-xs text-slate-500 mt-0.5">Registrar carpintería</div>
          </button>
          <button onClick={() => onNav("ritmo")} className="bg-orange-600/20 border border-orange-500/30 hover:bg-orange-600/30 rounded-xl p-4 text-left transition-all">
            <div className="text-orange-400 font-semibold text-sm"> Ritmo seguro</div>
            <div className="text-xs text-slate-500 mt-0.5">Registrar mensaje</div>
          </button>
          <button onClick={() => onNav("seguimientos")} className="bg-amber-600/20 border border-amber-500/30 hover:bg-amber-600/30 rounded-xl p-4 text-left transition-all">
            <div className="text-amber-400 font-semibold text-sm"> Seguimientos</div>
            <div className="text-xs text-slate-500 mt-0.5">{seguPendientes} pendientes</div>
          </button>
        </div>
      </div>
      {/* Tareas pendientes */}
      <div>
        <h2 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-3">Pendiente hoy ({tareasHoy})</h2>
        <div className="space-y-2">
          {tareas.filter(t => !t.completada).slice(0, 5).map(t => (
            <div key={t.id} className="flex items-center gap-3 bg-white/3 border border-white/5 rounded-lg px-3 py-2">
              <div className={`w-2 h-2 rounded-full flex-shrink-0 ${t.proyecto === "agencia" ? "bg-indigo-500" : t.proyecto === "consultora" ? "bg-emerald-500" : t.proyecto === "clips" ? "bg-purple-500" : "bg-slate-500"}`} />
              <span className="text-sm text-slate-300 flex-1">{t.desc}</span>
              <span className="text-xs text-slate-500">{t.bloque.split("–")[0]}</span>
            </div>
          ))}
          {tareasHoy > 5 && <p className="text-xs text-slate-500 text-center">+{tareasHoy - 5} más en rutina diaria</p>}
        </div>
      </div>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// RUTINA DIARIA
// ═══════════════════════════════════════════════════════════════════════════════
const RutinaDiaria = ({ tareas, setTareas }) => {
  const [modalOpen, setModalOpen] = useState(false);
  const [form, setForm] = useState({ bloque: "08:00–17:00", desc: "", proyecto: "agencia" });
  const bloques = ["06:00–07:00","08:00–17:00","18:00–20:00","21:00–00:00"];
  const proyColores = { agencia: "bg-indigo-500", consultora: "bg-emerald-500", clips: "bg-purple-500", personal: "bg-slate-500", ambos: "bg-amber-500" };
  const toggle = (id) => {
    const updated = tareas.map(t => t.id === id ? { ...t, completada: !t.completada } : t);
    setTareas(updated);
    save(KEYS.tareas, updated);
  };
  const addTarea = () => {
    if (!form.desc.trim()) return;
    const updated = [...tareas, { id: uid(), ...form, completada: false, orden: tareas.length + 1 }];
    setTareas(updated); save(KEYS.tareas, updated); setModalOpen(false);
    setForm({ bloque: "08:00–17:00", desc: "", proyecto: "agencia" });
  };
  const deleteTarea = (id) => {
    const updated = tareas.filter(t => t.id !== id);
    setTareas(updated); save(KEYS.tareas, updated);
  };
  const resetDay = () => {
    const updated = tareas.map(t => ({ ...t, completada: false }));
    setTareas(updated); save(KEYS.tareas, updated);
  };
  const completadas = tareas.filter(t => t.completada).length;
  const pct = tareas.length ? Math.round((completadas / tareas.length) * 100) : 0;
  return (
    <div className="space-y-5">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-white">Rutina diaria</h1>
          <p className="text-sm text-slate-400">{completadas}/{tareas.length} tareas — {pct}%</p>
        </div>
        <div className="flex gap-2">
          <Btn variant="ghost" size="sm" onClick={resetDay}>Resetear</Btn>
          <Btn size="sm" onClick={() => setModalOpen(true)}><Icon name="plus" size={14} />Nueva</Btn>
        </div>
      </div>
      {/* Progress */}
      <div className="h-2 bg-white/5 rounded-full overflow-hidden">
        <div className="h-full bg-gradient-to-r from-indigo-500 to-emerald-500 rounded-full transition-all duration-700" style={{ width: `${pct}%` }} />
      </div>
      {/* Bloques */}
      {bloques.map(bloque => {
        const items = tareas.filter(t => t.bloque === bloque);
        const bloqueLabel = { "06:00–07:00": " Bloque temprano", "08:00–17:00": " Agencia", "18:00–20:00": "
        return (
          <div key={bloque} className="bg-white/3 border border-white/10 rounded-xl overflow-hidden">
            <div className="px-4 py-3 border-b border-white/5 flex items-center justify-between">
              <span className="text-sm font-semibold text-white">{bloqueLabel[bloque]}</span>
              <span className="text-xs text-slate-500 font-mono">{bloque}</span>
            </div>
            <div className="divide-y divide-white/5">
              {items.length === 0 && <p className="px-4 py-3 text-xs text-slate-600 italic">Sin tareas</p>}
              {items.map(t => (
                <div key={t.id} className={`flex items-center gap-3 px-4 py-3 transition-all ${t.completada ? "opacity-40" : ""}`}>
                  <button onClick={() => toggle(t.id)} className={`w-5 h-5 rounded-md border flex-shrink-0 flex items-center justify-center transition-all ${t.completada ? "bg-emerald-500 border-emerald-500" : "border-white/20 hover:border-white/40"}`}>
                    {t.completada && <Icon name="check" size={12} cls="text-white" />}
                  </button>
                  <div className={`w-1.5 h-1.5 rounded-full flex-shrink-0 ${proyColores[t.proyecto] || "bg-slate-500"}`} />
                  <span className={`text-sm flex-1 ${t.completada ? "line-through text-slate-500" : "text-slate-200"}`}>{t.desc}</span>
                  <button onClick={() => deleteTarea(t.id)} className="text-slate-600 hover:text-red-400 transition-colors"><Icon name="trash" size={14} /></button>
                </div>
              ))}
            </div>
          </div>
        );
      })}
      <Modal open={modalOpen} onClose={() => setModalOpen(false)} title="Nueva tarea">
        <div className="space-y-4">
          <Field label="Descripción">
            <input className={inputCls} value={form.desc} onChange={e => setForm({ ...form, desc: e.target.value })} placeholder="Ej: Revisar seguimientos" />
          </Field>
          <Field label="Bloque horario">
            <select className={selectCls} value={form.bloque} onChange={e => setForm({ ...form, bloque: e.target.value })}>
              {bloques.map(b => <option key={b} value={b}>{b}</option>)}
            </select>
          </Field>
          <Field label="Proyecto">
            <select className={selectCls} value={form.proyecto} onChange={e => setForm({ ...form, proyecto: e.target.value })}>
              {["agencia","consultora","clips","personal","ambos"].map(p => <option key={p} value={p}>{p}</option>)}
            </select>
          </Field>
          <Btn cls="w-full justify-center" onClick={addTarea}>Agregar tarea</Btn>
        </div>
      </Modal>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// LEAD FORM (shared)
// ═══════════════════════════════════════════════════════════════════════════════
const LeadFormAgencia = ({ initial = {}, onSave, onCancel }) => {
  const [f, setF] = useState({
    nombre: "", usuario_ig: "", nicho: "", pais_ciudad: "", link_perfil: "",
    fecha_contacto: hoy(), estado: "Nuevo", ultimo_mensaje: "", proximo_seguimiento: "",
    nivel_interes: "medio", notas: "", valor_potencial: "", resultado_final: "",
    ...initial,
  });
  const set = k => e => setF(p => ({ ...p, [k]: e.target.value }));
  return (
    <div className="space-y-4">
      <div className="grid grid-cols-2 gap-3">
        <Field label="Nombre"><input className={inputCls} value={f.nombre} onChange={set("nombre")} placeholder="Juan García" /></Field>
        <Field label="Usuario IG"><input className={inputCls} value={f.usuario_ig} onChange={set("usuario_ig")} placeholder="@usuario" /></Field>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Nicho"><input className={inputCls} value={f.nicho} onChange={set("nicho")} placeholder="Fitness, Moda..." /></Field>
        <Field label="País / Ciudad"><input className={inputCls} value={f.pais_ciudad} onChange={set("pais_ciudad")} placeholder="Argentina, CABA" /></Field>
      </div>
      <Field label="Link perfil"><input className={inputCls} value={f.link_perfil} onChange={set("link_perfil")} placeholder="https://instagram.com/..." /></Field>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Estado">
          <select className={selectCls} value={f.estado} onChange={set("estado")}>
            {ESTADOS_AGENCIA.map(e => <option key={e} value={e}>{e}</option>)}
          </select>
        </Field>
        <Field label="Nivel de interés">
          <select className={selectCls} value={f.nivel_interes} onChange={set("nivel_interes")}>
            {["alto","medio","bajo"].map(e => <option key={e} value={e}>{e}</option>)}
          </select>
        </Field>
      </div>
      <Field label="Próximo seguimiento"><input type="date" className={inputCls} value={f.proximo_seguimiento} onChange={set("proximo_seguimiento")} /></Field>
      <Field label="Último mensaje enviado"><textarea className={textareaCls} rows={2} value={f.ultimo_mensaje} onChange={set("ultimo_mensaje")} placeholder="Resumen del último mensaje..." /></Field>
      <Field label="Valor potencial estimado"><input className={inputCls} value={f.valor_potencial} onChange={set("valor_potencial")} placeholder="$500 USD" /></Field>
      <Field label="Notas"><textarea className={textareaCls} rows={2} value={f.notas} onChange={set("notas")} placeholder="Observaciones..." /></Field>
      <div className="flex gap-2 pt-2">
        <Btn variant="ghost" cls="flex-1 justify-center" onClick={onCancel}>Cancelar</Btn>
        <Btn cls="flex-1 justify-center" onClick={() => onSave(f)}>Guardar lead</Btn>
      </div>
    </div>
  );
};
const LeadFormConsultora = ({ initial = {}, onSave, onCancel }) => {
  const [f, setF] = useState({
    nombre_negocio: "", instagram: "", whatsapp: "", ciudad_provincia: "",
    tipo_negocio: "Carpintería", link_perfil: "", fuente: "Instagram",
    calidad_lead: "media", problema_detectado: "", fecha_contacto: hoy(),
    estado: "Nuevo", proximo_seguimiento: "", notas: "", posible_oferta: "",
    ticket_estimado: "", resultado_final: "",
    ...initial,
  });
  const set = k => e => setF(p => ({ ...p, [k]: e.target.value }));
  return (
    <div className="space-y-4">
      <div className="grid grid-cols-2 gap-3">
        <Field label="Nombre del negocio"><input className={inputCls} value={f.nombre_negocio} onChange={set("nombre_negocio")} placeholder="Muebles García" /></Field>
        <Field label="Instagram"><input className={inputCls} value={f.instagram} onChange={set("instagram")} placeholder="@mueblesgarcia" /></Field>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Field label="WhatsApp"><input className={inputCls} value={f.whatsapp} onChange={set("whatsapp")} placeholder="+54911..." /></Field>
        <Field label="Ciudad / Provincia"><input className={inputCls} value={f.ciudad_provincia} onChange={set("ciudad_provincia")} placeholder="Córdoba" /></Field>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Tipo de negocio">
          <select className={selectCls} value={f.tipo_negocio} onChange={set("tipo_negocio")}>
            {["Carpintería","Mueblería","Fábrica de muebles","Carpintería integral","Muebles a medida","Otro"].map(t => <option key={t} value={t}>{t}</option>)}
          </select>
        </Field>
        <Field label="Fuente">
          <select className={selectCls} value={f.fuente} onChange={set("fuente")}>
            {FUENTES.map(f => <option key={f} value={f}>{f}</option>)}
          </select>
        </Field>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <Field label="Calidad del lead">
          <select className={selectCls} value={f.calidad_lead} onChange={set("calidad_lead")}>
            {CALIDAD_LEAD.map(c => <option key={c} value={c}>{c}</option>)}
          </select>
        </Field>
        <Field label="Estado">
          <select className={selectCls} value={f.estado} onChange={set("estado")}>
            {ESTADOS_CONSULTORA.map(e => <option key={e} value={e}>{e}</option>)}
          </select>
        </Field>
      </div>
      <Field label="Link perfil"><input className={inputCls} value={f.link_perfil} onChange={set("link_perfil")} placeholder="https://instagram.com/..." /></Field>
      <Field label="Problema detectado"><input className={inputCls} value={f.problema_detectado} onChange={set("problema_detectado")} placeholder="No llegan clientes por Instagram..." /></Field>
      <Field label="Próximo seguimiento"><input type="date" className={inputCls} value={f.proximo_seguimiento} onChange={set("proximo_seguimiento")} /></Field>
      <Field label="Posible oferta"><input className={inputCls} value={f.posible_oferta} onChange={set("posible_oferta")} placeholder="Meta Ads + sistema comercial" /></Field>
      <Field label="Ticket estimado"><input className={inputCls} value={f.ticket_estimado} onChange={set("ticket_estimado")} placeholder="$300 USD/mes" /></Field>
      <Field label="Notas"><textarea className={textareaCls} rows={2} value={f.notas} onChange={set("notas")} placeholder="Observaciones..." /></Field>
      <div className="flex gap-2 pt-2">
        <Btn variant="ghost" cls="flex-1 justify-center" onClick={onCancel}>Cancelar</Btn>
        <Btn variant="green" cls="flex-1 justify-center" onClick={() => onSave(f)}>Guardar lead</Btn>
      </div>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// LEADS AGENCIA
// ═══════════════════════════════════════════════════════════════════════════════
const LeadsAgencia = ({ leads, setLeads }) => {
  const [modal, setModal] = useState(false);
  const [editId, setEditId] = useState(null);
  const [search, setSearch] = useState("");
  const [filtroEstado, setFiltroEstado] = useState("Todos");
  const [detalle, setDetalle] = useState(null);
  const filtered = leads.filter(l => {
    const q = search.toLowerCase();
    const matchSearch = !q || l.nombre?.toLowerCase().includes(q) || l.usuario_ig?.toLowerCase().includes(q) || l.nicho?.toLowerCase().includes(q);
    const matchEstado = filtroEstado === "Todos" || l.estado === filtroEstado;
    return matchSearch && matchEstado;
  });
  const saveLead = (f) => {
    let updated;
    if (editId) {
      updated = leads.map(l => l.id === editId ? { ...l, ...f, updated_at: ahora() } : l);
    } else {
      updated = [{ id: uid(), ...f, created_at: ahora(), updated_at: ahora() }, ...leads];
    }
    setLeads(updated); save(KEYS.leadsAgencia, updated);
    setModal(false); setEditId(null);
  };
  const deleteLead = (id) => {
    const updated = leads.filter(l => l.id !== id);
    setLeads(updated); save(KEYS.leadsAgencia, updated);
    setDetalle(null);
  };
  const exportCSV = () => {
    const headers = ["nombre","usuario_ig","nicho","pais_ciudad","estado","nivel_interes","fecha_contacto","proximo_seguimiento","valor_potencial","notas"];
    const rows = leads.map(l => headers.map(h => `"${(l[h] || "").replace(/"/g, '""')}"`).join(","));
    const csv = [headers.join(","), ...rows].join("\n");
    const a = document.createElement("a"); a.href = "data:text/csv;charset=utf-8," + encodeURIComponent(csv); a.download = "leads_agencia.csv"; a.click();
  };
  const editLead = leads.find(l => l.id === editId);
  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-white">Agencia</h1>
          <p className="text-sm text-slate-400">{leads.length} leads totales</p>
        </div>
        <div className="flex gap-2">
          <Btn variant="ghost" size="sm" onClick={exportCSV}><Icon name="download" size={14} /></Btn>
          <Btn size="sm" onClick={() => { setEditId(null); setModal(true); }}><Icon name="plus" size={14} />Nuevo</Btn>
        </div>
      </div>
      {/* Filters */}
      <div className="flex gap-2">
        <div className="relative flex-1">
          <Icon name="search" size={15} cls="absolute left-3 top-1/2 -translate-y-1/2 text-slate-500" />
          <input className={`${inputCls} pl-9`} placeholder="Buscar..." value={search} onChange={e => setSearch(e.target.value)} />
        </div>
        <select className={`${selectCls} w-40`} value={filtroEstado} onChange={e => setFiltroEstado(e.target.value)}>
          <option value="Todos">Todos</option>
          {ESTADOS_AGENCIA.map(e => <option key={e} value={e}>{e}</option>)}
        </select>
      </div>
      {/* Table */}
      <div className="space-y-2">
        {filtered.length === 0 && <p className="text-center text-slate-500 py-10 text-sm">Sin leads. ¡Agregá el primero!</p>}
        {filtered.map(l => (
          <div key={l.id} className="bg-white/3 border border-white/10 rounded-xl p-4 cursor-pointer hover:border-indigo-500/30 transition-all" onClick={() => setDetalle(l)}>
            <div className="flex items-start justify-between gap-2">
              <div className="flex-1 min-w-0">
                <div className="flex items-center gap-2 flex-wrap">
                  <span className="font-semibold text-white text-sm">{l.nombre || "Sin nombre"}</span>
                  <span className="text-slate-500 text-xs">{l.usuario_ig}</span>
                  {l.nivel_interes === "alto" && <span className="text-xs text-amber-400">
                </div>
 Hot</span>}
                <div className="flex items-center gap-2 mt-1 flex-wrap">
                  <Badge text={l.estado} cls={estadoColorA(l.estado)} />
                  {l.nicho && <span className="text-xs text-slate-500">{l.nicho}</span>}
                  {l.pais_ciudad && <span className="text-xs text-slate-600">{l.pais_ciudad}</span>}
                </div>
              </div>
              {l.proximo_seguimiento && (
                <div className="text-right flex-shrink-0">
                  <div className={`text-xs font-medium ${l.proximo_seguimiento <= hoy() ? "text-red-400" : "text-slate-400"}`}>{l.proximo_seguimiento <= hoy() ? "
                </div>
              )}
            </div>
          </div>
        ))}
      </div>
      {/* Modal nuevo/editar */}
      <Modal open={modal} onClose={() => { setModal(false); setEditId(null); }} title={editId ? "Editar lead" : "Nuevo lead — Agencia"} wide>
        <LeadFormAgencia initial={editLead} onSave={saveLead} onCancel={() => { setModal(false); setEditId(null); }} />
      </Modal>
      {/* Detalle */}
      <Modal open={!!detalle} onClose={() => setDetalle(null)} title="Detalle del lead" wide>
        {detalle && (
          <div className="space-y-4">
            <div className="grid grid-cols-2 gap-3 text-sm">
              {[["Nombre", detalle.nombre],["Instagram", detalle.usuario_ig],["Nicho", detalle.nicho],["Ciudad", detalle.pais_ciudad],["Estado", detalle.estado],["Interés", detalle.nivel_interes],["Contacto", detalle.fecha_contacto],["Seguimiento", detalle.proximo_seguimiento],["Valor potencial", detalle.valor_potencial]].map(([k, v]) => v ? (
                <div key={k} className="bg-white/3 rounded-lg p-3">
                  <div className="text-xs text-slate-500 mb-1">{k}</div>
                  <div className="text-white font-medium">{v}</div>
                </div>
              ) : null)}
            </div>
            {detalle.ultimo_mensaje && <div className="bg-white/3 rounded-lg p-3"><div className="text-xs text-slate-500 mb-1">Último mensaje</div><div className="text-sm text-slate-300">{detalle.ultimo_mensaje}</div></div>}
            {detalle.notas && <div className="bg-white/3 rounded-lg p-3"><div className="text-xs text-slate-500 mb-1">Notas</div><div className="text-sm text-slate-300">{detalle.notas}</div></div>}
            {detalle.link_perfil && <a href={detalle.link_perfil} target="_blank" rel="noreferrer" className="text-indigo-400 text-sm hover:underline">
            <div className="flex gap-2 pt-2">
              <Btn variant="ghost" cls="flex-1 justify-center" onClick={() => { setEditId(detalle.id); setDetalle(null); setModal(true); }}><Icon name="edit" size={14} />Editar</Btn>
              <Btn variant="danger" cls="flex-1 justify-center" onClick={() => deleteLead(detalle.id)}><Icon name="trash" size={14} />Eliminar</Btn>
            </div>
          </div>
        )}
      </Modal>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// LEADS CONSULTORA
// ═══════════════════════════════════════════════════════════════════════════════
const LeadsConsultora = ({ leads, setLeads }) => {
  const [modal, setModal] = useState(false);
  const [editId, setEditId] = useState(null);
  const [search, setSearch] = useState("");
  const [filtroEstado, setFiltroEstado] = useState("Todos");
  const [filtroCalidad, setFiltroCalidad] = useState("Todos");
  const [detalle, setDetalle] = useState(null);
  const filtered = leads.filter(l => {
    const q = search.toLowerCase();
    const matchSearch = !q || l.nombre_negocio?.toLowerCase().includes(q) || l.instagram?.toLowerCase().includes(q) || l.ciudad_provincia?.toLowerCase().includes(q);
    const matchEstado = filtroEstado === "Todos" || l.estado === filtroEstado;
    const matchCalidad = filtroCalidad === "Todos" || l.calidad_lead === filtroCalidad;
    return matchSearch && matchEstado && matchCalidad;
  });
  const saveLead = (f) => {
    let updated;
    if (editId) {
      updated = leads.map(l => l.id === editId ? { ...l, ...f, updated_at: ahora() } : l);
    } else {
      updated = [{ id: uid(), ...f, created_at: ahora(), updated_at: ahora() }, ...leads];
    }
    setLeads(updated); save(KEYS.leadsConsultora, updated);
    setModal(false); setEditId(null);
  };
  const deleteLead = (id) => {
    const updated = leads.filter(l => l.id !== id);
    setLeads(updated); save(KEYS.leadsConsultora, updated);
    setDetalle(null);
  };
  const exportCSV = () => {
    const headers = ["nombre_negocio","instagram","whatsapp","ciudad_provincia","tipo_negocio","fuente","calidad_lead","estado","fecha_contacto","proximo_seguimiento","ticket_estimado","notas"];
    const rows = leads.map(l => headers.map(h => `"${(l[h] || "").replace(/"/g, '""')}"`).join(","));
    const csv = [headers.join(","), ...rows].join("\n");
    const a = document.createElement("a"); a.href = "data:text/csv;charset=utf-8," + encodeURIComponent(csv); a.download = "leads_consultora.csv"; a.click();
  };
  const calBadge = { alta: "bg-emerald-500/20 text-emerald-300 border-emerald-500/30", media: "bg-amber-500/20 text-amber-300 border-amber-500/30", baja: "bg-red-500/20 text-red-400 border-red-500/30" };
  const editLead = leads.find(l => l.id === editId);
  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-white">Consultora</h1>
          <p className="text-sm text-slate-400">{leads.length} leads · carpinterías y mueblerías</p>
        </div>
        <div className="flex gap-2">
          <Btn variant="ghost" size="sm" onClick={exportCSV}><Icon name="download" size={14} /></Btn>
          <Btn variant="green" size="sm" onClick={() => { setEditId(null); setModal(true); }}><Icon name="plus" size={14} />Nuevo</Btn>
        </div>
      </div>
      <div className="flex gap-2 flex-wrap">
        <div className="relative flex-1 min-w-0">
          <Icon name="search" size={15} cls="absolute left-3 top-1/2 -translate-y-1/2 text-slate-500" />
          <input className={`${inputCls} pl-9`} placeholder="Buscar negocio..." value={search} onChange={e => setSearch(e.target.value)} />
        </div>
        <select className={`${selectCls} w-36`} value={filtroEstado} onChange={e => setFiltroEstado(e.target.value)}>
          <option value="Todos">Estado</option>
          {ESTADOS_CONSULTORA.map(e => <option key={e} value={e}>{e}</option>)}
        </select>
        <select className={`${selectCls} w-32`} value={filtroCalidad} onChange={e => setFiltroCalidad(e.target.value)}>
          <option value="Todos">Calidad</option>
          {CALIDAD_LEAD.map(c => <option key={c} value={c}>{c}</option>)}
        </select>
      </div>
      <div className="space-y-2">
        {filtered.length === 0 && <p className="text-center text-slate-500 py-10 text-sm">Sin leads. ¡Empezá a prospectar!</p>}
        {filtered.map(l => (
          <div key={l.id} className="bg-white/3 border border-white/10 rounded-xl p-4 cursor-pointer hover:border-emerald-500/30 transition-all" onClick={() => setDetalle(l)}>
            <div className="flex items-start justify-between gap-2">
              <div className="flex-1 min-w-0">
                <div className="flex items-center gap-2 flex-wrap">
                  <span className="font-semibold text-white text-sm">{l.nombre_negocio || "Sin nombre"}</span>
                  <span className="text-slate-500 text-xs">{l.instagram}</span>
                </div>
                <div className="flex items-center gap-2 mt-1 flex-wrap">
                  <Badge text={l.estado} cls={estadoColorC(l.estado)} />
                  <Badge text={l.calidad_lead} cls={calBadge[l.calidad_lead]} />
                  {l.tipo_negocio && <span className="text-xs text-slate-500">{l.tipo_negocio}</span>}
                  {l.ciudad_provincia && <span className="text-xs text-slate-600">{l.ciudad_provincia}</span>}
                </div>
              </div>
              <div className="flex-shrink-0 text-right">
                {l.ticket_estimado && <div className="text-xs text-emerald-400 font-medium">{l.ticket_estimado}</div>}
                {l.proximo_seguimiento && <div className={`text-xs mt-1 ${l.proximo_seguimiento <= hoy() ? "text-red-400" : "text-slate-500"}`}>{l.proximo_seguimiento <= hoy() ? "
              </div>
            </div>
          </div>
        ))}
      </div>
      <Modal open={modal} onClose={() => { setModal(false); setEditId(null); }} title={editId ? "Editar lead" : "Nuevo lead — Consultora"} wide>
        <LeadFormConsultora initial={editLead} onSave={saveLead} onCancel={() => { setModal(false); setEditId(null); }} />
      </Modal>
      <Modal open={!!detalle} onClose={() => setDetalle(null)} title="Detalle del lead" wide>
        {detalle && (
          <div className="space-y-4">
            <div className="grid grid-cols-2 gap-3 text-sm">
              {[["Negocio", detalle.nombre_negocio],["Instagram", detalle.instagram],["WhatsApp", detalle.whatsapp],["Ciudad", detalle.ciudad_provincia],["Tipo", detalle.tipo_negocio],["Fuente", detalle.fuente],["Estado", detalle.estado],["Calidad", detalle.calidad_lead],["Seguimiento", detalle.proximo_seguimiento],["Oferta", detalle.posible_oferta],["Ticket", detalle.ticket_estimado]].map(([k, v]) => v ? (
                <div key={k} className="bg-white/3 rounded-lg p-3">
                  <div className="text-xs text-slate-500 mb-1">{k}</div>
                  <div className="text-white font-medium">{v}</div>
                </div>
              ) : null)}
            </div>
            {detalle.problema_detectado && <div className="bg-white/3 rounded-lg p-3"><div className="text-xs text-slate-500 mb-1">Problema detectado</div><div className="text-sm text-slate-300">{detalle.problema_detectado}</div></div>}
            {detalle.notas && <div className="bg-white/3 rounded-lg p-3"><div className="text-xs text-slate-500 mb-1">Notas</div><div className="text-sm text-slate-300">{detalle.notas}</div></div>}
            {detalle.link_perfil && <a href={detalle.link_perfil} target="_blank" rel="noreferrer" className="text-emerald-400 text-sm hover:underline">
            <div className="flex gap-2 pt-2">
              <Btn variant="ghost" cls="flex-1 justify-center" onClick={() => { setEditId(detalle.id); setDetalle(null); setModal(true); }}><Icon name="edit" size={14} />Editar</Btn>
              <Btn variant="danger" cls="flex-1 justify-center" onClick={() => deleteLead(detalle.id)}><Icon name="trash" size={14} />Eliminar</Btn>
            </div>
          </div>
        )}
      </Modal>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// RITMO SEGURO
// ═══════════════════════════════════════════════════════════════════════════════
const RitmoSeguro = ({ mensajes, setMensajes, plantillas }) => {
  const [proyecto, setProyecto] = useState("agencia");
  const [plantillaId, setPlantillaId] = useState("");
  const [emoji, setEmoji] = useState("");
  const [cierre, setCierre] = useState("");
  const [notas, setNotas] = useState("");
  const [alertas, setAlertas] = useState([]);
  const [enviado, setEnviado] = useState(false);
  const todayStr = hoy();
  const msgHoy = mensajes.filter(m => m.timestamp.startsWith(todayStr) && m.proyecto === proyecto);
  const objetivo = proyecto === "agencia" ? 100 : 50;
  const lastMsg = mensajes.filter(m => m.proyecto === proyecto).sort((a, b) => b.timestamp.localeCompare(a.timestamp))[0];
  const segDesdeUltimo = lastMsg ? Math.round((Date.now() - new Date(lastMsg.timestamp).getTime()) / 1000) : null;
  const minDesdeUltimo = segDesdeUltimo !== null ? Math.round(segDesdeUltimo / 60) : null;
  const msgUltimaHora = mensajes.filter(m => {
    const diff = (Date.now() - new Date(m.timestamp).getTime()) / 1000 / 60;
    return diff <= 60 && m.proyecto === proyecto;
  }).length;
  const evalAlertas = useCallback(() => {
    const warns = [];
    if (segDesdeUltimo !== null && segDesdeUltimo < 180) {
      warns.push({ tipo: "peligro", msg: ` Esperá al menos 3 minutos. Pasaron ${segDesdeUltimo}s desde el último.` });
    } else if (segDesdeUltimo !== null && segDesdeUltimo < 300) {
      warns.push({ tipo: "advertencia", msg: ` Ya podés enviar, pero idealmente esperá ${300 - segDesdeUltimo}s más para ritmo óptimo.` });
    }
    if (msgUltimaHora >= 20) {
      warns.push({ tipo: "peligro", msg: ` ¡Bajá el ritmo! Enviaste ${msgUltimaHora} mensajes en la última hora.` });
    }
    if (emoji) {
      const emojiRepetidos = mensajes.filter(m => m.emoji_usado === emoji && m.proyecto === proyecto).slice(-10).length;
      if (emojiRepetidos >= 5) warns.push({ tipo: "advertencia", msg: ` Usaste ${emoji} muchas veces seguidas. Cambiá el emoji.` });
    }
    if (cierre) {
      const cierreRepetidos = mensajes.filter(m => m.cierre_usado === cierre && m.proyecto === proyecto).slice(-10).length;
      if (cierreRepetidos >= 4) warns.push({ tipo: "advertencia", msg: ` Estás repitiendo demasiado el mismo cierre.` });
    }
    if (plantillaId) {
      const plt = plantillas.find(p => p.id === plantillaId);
      if (plt && plt.veces_usada >= 10) warns.push({ tipo: "info", msg: ` La plantilla "${plt.nombre}" fue usada ${plt.veces_usada} veces. Considerá rotar.` });
    }
    if (warns.length === 0 && segDesdeUltimo !== null) {
      warns.push({ tipo: "ok", msg: " Buen ritmo, seguí así." });
    }
    return warns;
  }, [segDesdeUltimo, msgUltimaHora, emoji, cierre, plantillaId, mensajes, proyecto, plantillas]);
  const registrar = () => {
    const warns = evalAlertas();
    const hayPeligro = warns.some(w => w.tipo === "peligro");
    setAlertas(warns);
    if (hayPeligro) return;
    const nuevo = {
      id: uid(), proyecto, plantilla_id: plantillaId,
      timestamp: ahora(),
      tiempo_desde_anterior: segDesdeUltimo,
      emoji_usado: emoji, cierre_usado: cierre, notas,
    };
    const updated = [nuevo, ...mensajes];
    setMensajes(updated); save(KEYS.mensajes, updated);
    // Actualizar veces usada de plantilla
    setEnviado(true);
    setEmoji(""); setCierre(""); setNotas("");
    setTimeout(() => setEnviado(false), 2000);
  };
  const alertColor = { peligro: "bg-red-500/20 border-red-500/30 text-red-300", advertencia: "bg-amber-500/20 border-amber-500/30 text-amber-300", info: "bg-sky-500/20 border-sky-500/30 text-sky-300", ok: "bg-emerald-500/20 border-emerald-500/30 text-emerald-300" };
  return (
    <div className="space-y-5">
      <div>
        <h1 className="text-2xl font-bold text-white">Ritmo seguro</h1>
        <p className="text-sm text-slate-400">Control anti-bloqueo de Instagram</p>
      </div>
      {/* Selector proyecto */}
      <div className="grid grid-cols-2 gap-2">
        <button onClick={() => setProyecto("agencia")} className={`py-3 rounded-xl border text-sm font-semibold transition-all ${proyecto === "agencia" ? "bg-indigo-600/30 border-indigo-500/50 text-indigo-300" : "bg-white/3 border-white/10 text-slate-400"}`}>
        <button onClick={() => setProyecto("consultora")} className={`py-3 rounded-xl border text-sm font-semibold transition-all ${proyecto === "consultora" ? "bg-emerald-600/30 border-emerald-500/50 text-emerald-300" : "bg-white/3 border-white/10 text-slate-400"}`}>
      </div>
      {/* Stats en tiempo real */}
      <div className="grid grid-cols-3 gap-3">
        <div className="bg-white/3 border border-white/10 rounded-xl p-3 text-center">
          <div className="text-2xl font-bold text-white">{msgHoy.length}</div>
          <div className="text-xs text-slate-400 mt-1">Hoy / {objetivo}</div>
          <div className="h-1 bg-white/5 rounded mt-2 overflow-hidden"><div className={`h-full ${proyecto === "agencia" ? "bg-indigo-500" : "bg-emerald-500"} transition-all`} style={{ width: `${Math.min(100, (msgHoy.length / objetivo) * 100)}%` }} /></div>
        </div>
        <div className="bg-white/3 border border-white/10 rounded-xl p-3 text-center">
          <div className={`text-2xl font-bold ${minDesdeUltimo !== null && minDesdeUltimo < 3 ? "text-red-400" : "text-white"}`}>{minDesdeUltimo !== null ? `${minDesdeUltimo}m` : "—"}</div>
          <div className="text-xs text-slate-400 mt-1">Desde último</div>
        </div>
        <div className="bg-white/3 border border-white/10 rounded-xl p-3 text-center">
          <div className={`text-2xl font-bold ${msgUltimaHora >= 15 ? "text-red-400" : "text-white"}`}>{msgUltimaHora}</div>
          <div className="text-xs text-slate-400 mt-1">Última hora</div>
        </div>
      </div>
 Antes de enviar, hacé esto:</h3>
      {/* Checklist interacción manual */}
      <div className="bg-white/3 border border-white/10 rounded-xl p-4">
        <h3 className="text-sm font-semibold text-white mb-3">
        <div className="space-y-2 text-sm text-slate-400">
          {["Ver el perfil del prospecto","Leer su bio","Mirar sus últimos posts","Dar like genuino si corresponde","Personalizar la apertura del mensaje"].map((item, i) => (
            <div key={i} className="flex items-center gap-2">
              <div className="w-4 h-4 rounded border border-white/20 flex-shrink-0" />
              <span>{item}</span>
            </div>
          ))}
        </div>
      </div>
      {/* Form registro */}
      <div className="bg-white/3 border border-white/10 rounded-xl p-4 space-y-3">
        <h3 className="text-sm font-semibold text-white">Registrar mensaje enviado</h3>
        <Field label="Plantilla usada (opcional)">
          <select className={selectCls} value={plantillaId} onChange={e => setPlantillaId(e.target.value)}>
            <option value="">Sin plantilla</option>
            {plantillas.filter(p => p.proyecto === proyecto).map(p => <option key={p.id} value={p.id}>{p.nombre} (
          </select>
        </Field>
        <div className="grid grid-cols-2 gap-3">
          <Field label="Emoji usado"><input className={inputCls} value={emoji} onChange={e => setEmoji(e.target.value)} placeholder="
          <Field label="Cierre usado"><input className={inputCls} value={cierre} onChange={e => setCierre(e.target.value)} placeholder="¿Hablamos?" /></Field>
        </div>
        <Field label="Notas rápidas (opcional)"><input className={inputCls} value={notas} onChange={e => setNotas(e.target.value)} placeholder="Perfil interesante, venta de muebles..." /></Field>
        <Btn
          variant={proyecto === "agencia" ? "primary" : "green"}
          cls="w-full justify-center"
          onClick={() => { setAlertas(evalAlertas()); registrar(); }}
        >
          <Icon name="send" size={16} />
          {enviado ? "¡Registrado!" : "Registrar mensaje enviado"}
        </Btn>
      </div>
      {/* Alertas */}
      {alertas.length > 0 && (
        <div className="space-y-2">
          {alertas.map((a, i) => (
            <div key={i} className={`border rounded-xl px-4 py-3 text-sm font-medium ${alertColor[a.tipo]}`}>{a.msg}</div>
          ))}
        </div>
      )}
      {/* Historial reciente */}
      <div>
        <h3 className="text-xs font-semibold text-slate-400 uppercase tracking-wider mb-2">Últimos mensajes registrados</h3>
        <div className="space-y-2">
          {mensajes.filter(m => m.proyecto === proyecto).slice(0, 5).map(m => (
            <div key={m.id} className="bg-white/3 border border-white/5 rounded-lg px-3 py-2 flex items-center justify-between text-sm">
              <span className="text-slate-400">{new Date(m.timestamp).toLocaleTimeString("es-AR", { hour: "2-digit", minute: "2-digit" })}</span>
              {m.emoji_usado && <span>{m.emoji_usado}</span>}
              {m.tiempo_desde_anterior && <span className="text-slate-500 text-xs">{Math.round(m.tiempo_desde_anterior / 60)}m antes</span>}
              {m.notas && <span className="text-slate-500 text-xs truncate max-w-[120px]">{m.notas}</span>}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// PLANTILLAS
// ═══════════════════════════════════════════════════════════════════════════════
const Plantillas = ({ plantillas, setPlantillas }) => {
  const [modal, setModal] = useState(false);
  const [editId, setEditId] = useState(null);
  const [filtro, setFiltro] = useState("todos");
  const [form, setForm] = useState({ nombre: "", proyecto: "agencia", nicho: "", texto: "", apertura: "", cierre: "", emoji: "" });
  const set = k => e => setForm(p => ({ ...p, [k]: e.target.value }));
  const filtered = plantillas.filter(p => filtro === "todos" || p.proyecto === filtro);
  const editPlt = plantillas.find(p => p.id === editId);
  const savePlt = () => {
    let updated;
    if (editId) {
      updated = plantillas.map(p => p.id === editId ? { ...p, ...form } : p);
    } else {
      updated = [{ id: uid(), ...form, fecha_ultimo_uso: null, veces_usada: 0 }, ...plantillas];
    }
    setPlantillas(updated); save(KEYS.plantillas, updated);
    setModal(false); setEditId(null);
    setForm({ nombre: "", proyecto: "agencia", nicho: "", texto: "", apertura: "", cierre: "", emoji: "" });
  };
  const deletePlt = (id) => {
    const updated = plantillas.filter(p => p.id !== id);
    setPlantillas(updated); save(KEYS.plantillas, updated);
  };
  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-white">Plantillas</h1>
          <p className="text-sm text-slate-400">{plantillas.length} plantillas</p>
        </div>
        <Btn size="sm" onClick={() => { setEditId(null); setForm({ nombre: "", proyecto: "agencia", nicho: "", texto: "", apertura: "", cierre: "", emoji: "" }); setModal(true); }}><Icon name="plus" size={14} />Nueva</Btn>
      </div>
      <div className="flex gap-2">
        {["todos","agencia","consultora"].map(f => (
          <button key={f} onClick={() => setFiltro(f)} className={`px-4 py-1.5 rounded-full text-xs font-medium border transition-all capitalize ${filtro === f ? "bg-white/10 border-white/20 text-white" : "bg-transparent border-white/10 text-slate-500"}`}>{f}</button>
        ))}
      </div>
      <div className="space-y-3">
        {filtered.length === 0 && <p className="text-center text-slate-500 py-10 text-sm">Sin plantillas. Creá la primera.</p>}
        {filtered.map(p => (
          <div key={p.id} className={`bg-white/3 border rounded-xl p-4 ${p.proyecto === "agencia" ? "border-indigo-500/20" : "border-emerald-500/20"}`}>
            <div className="flex items-start justify-between gap-2 mb-2">
              <div>
                <div className="flex items-center gap-2">
                  <span className="font-semibold text-white text-sm">{p.nombre}</span>
                  <Badge text={p.proyecto} cls={p.proyecto === "agencia" ? "bg-indigo-500/20 text-indigo-300 border-indigo-500/30" : "bg-emerald-500/20 text-emerald-300 border-emerald-500/30"} />
                  {p.emoji && <span>{p.emoji}</span>}
                </div>
                {p.nicho && <span className="text-xs text-slate-500">{p.nicho}</span>}
              </div>
              <div className="flex gap-1 flex-shrink-0">
                <button onClick={() => { setEditId(p.id); setForm({ ...p }); setModal(true); }} className="text-slate-500 hover:text-white transition-colors p-1"><Icon name="edit" size={14} /></button>
                <button onClick={() => deletePlt(p.id)} className="text-slate-500 hover:text-red-400 transition-colors p-1"><Icon name="trash" size={14} /></button>
              </div>
            </div>
            <p className="text-sm text-slate-300 bg-white/3 rounded-lg p-3 italic">"{p.texto}"</p>
            <div className="flex items-center gap-4 mt-2 text-xs text-slate-500">
              <span>Apertura: <span className="text-slate-400">{p.apertura || "—"}</span></span>
              <span>Cierre: <span className="text-slate-400">{p.cierre || "—"}</span></span>
              <span className={`ml-auto font-medium ${p.veces_usada >= 8 ? "text-amber-400" : "text-slate-500"}`}>
            <p className="text-sm text-slate-300 bg-white/3 rounded-lg p-3 italic">"{p.texto}"</p>
            <div className="flex items-center gap-4 mt-2 text-xs text-slate-500">
              <span>Apertura: <span className="text-slate-400">{p.apertura || "—"}</span></span>
              <span>Cierre: <span className="text-slate-400">{p.cierre || "—"}</span></span>
              <span className={`ml-auto font-medium ${p.veces_usada >= 8 ? "text-amber-400" : "text-slate-500"}`}>
            </div>
 Muchos usos — considerá crear una variante</p>}
            {p.veces_usada >= 8 && <p className="text-xs text-amber-400 mt-1">
          </div>
        ))}
      </div>
      <Modal open={modal} onClose={() => { setModal(false); setEditId(null); }} title={editId ? "Editar plantilla" : "Nueva plantilla"} wide>
        <div className="space-y-4">
          <div className="grid grid-cols-2 gap-3">
            <Field label="Nombre"><input className={inputCls} value={form.nombre} onChange={set("nombre")} placeholder="Apertura directa fitness" /></Field>
            <Field label="Proyecto">
              <select className={selectCls} value={form.proyecto} onChange={set("proyecto")}>
                <option value="agencia">Agencia</option>
                <option value="consultora">Consultora</option>
              </select>
            </Field>
          </div>
          <div className="grid grid-cols-2 gap-3">
            <Field label="Nicho"><input className={inputCls} value={form.nicho} onChange={set("nicho")} placeholder="Fitness, Carpintería..." /></Field>
            <Field label="Emoji"><input className={inputCls} value={form.emoji} onChange={set("emoji")} placeholder="
          </div>
          <Field label="Texto del mensaje"><textarea className={textareaCls} rows={4} value={form.texto} onChange={set("texto")} placeholder="Hola [nombre], vi tu contenido..." /></Field>
          <Field label="Variante de apertura"><input className={inputCls} value={form.apertura} onChange={set("apertura")} placeholder="Hola [nombre]! Vi que..." /></Field>
          <Field label="Variante de cierre"><input className={inputCls} value={form.cierre} onChange={set("cierre")} placeholder="¿Hablamos esta semana?" /></Field>
          <div className="flex gap-2 pt-2">
            <Btn variant="ghost" cls="flex-1 justify-center" onClick={() => { setModal(false); setEditId(null); }}>Cancelar</Btn>
            <Btn cls="flex-1 justify-center" onClick={savePlt}>Guardar plantilla</Btn>
          </div>
        </div>
      </Modal>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// SEGUIMIENTOS
// ═══════════════════════════════════════════════════════════════════════════════
const Seguimientos = ({ leadsA, leadsC, setLeadsA, setLeadsC }) => {
  const [filtro, setFiltro] = useState("hoy");
  const todayStr = hoy();
  const tomorrow = new Date(); tomorrow.setDate(tomorrow.getDate() + 1);
  const tomorrowStr = tomorrow.toISOString().slice(0, 10);
  const todos = [
    ...leadsA.filter(l => l.proximo_seguimiento).map(l => ({ ...l, proyecto: "agencia" })),
    ...leadsC.filter(l => l.proximo_seguimiento).map(l => ({ ...l, proyecto: "consultora", nombre: l.nombre_negocio })),
  ];
  const filtered = todos.filter(l => {
    if (filtro === "hoy") return l.proximo_seguimiento === todayStr;
    if (filtro === "mañana") return l.proximo_seguimiento === tomorrowStr;
    if (filtro === "vencidos") return l.proximo_seguimiento < todayStr;
    if (filtro === "agencia") return l.proyecto === "agencia";
    if (filtro === "consultora") return l.proyecto === "consultora";
    return true;
  }).sort((a, b) => a.proximo_seguimiento.localeCompare(b.proximo_seguimiento));
  const marcarHecho = (l) => {
    const nextDate = new Date(); nextDate.setDate(nextDate.getDate() + 3);
    const next = nextDate.toISOString().slice(0, 10);
    if (l.proyecto === "agencia") {
      const updated = leadsA.map(x => x.id === l.id ? { ...x, estado: "Seguimiento pendiente", proximo_seguimiento: next } : x);
      setLeadsA(updated); save(KEYS.leadsAgencia, updated);
    } else {
      const updated = leadsC.map(x => x.id === l.id ? { ...x, estado: "Seguimiento pendiente", proximo_seguimiento: next } : x);
      setLeadsC(updated); save(KEYS.leadsConsultora, updated);
    }
  };
  const filtros = ["hoy","mañana","vencidos","agencia","consultora","todos"];
  const counts = { hoy: todos.filter(l => l.proximo_seguimiento === todayStr).length, mañana: todos.filter(l => l.proximo_seguimiento === tomorrowStr).length, vencidos: todos.filter(l => l.proximo_seguimiento < todayStr).length };
  return (
    <div className="space-y-4">
      <div>
        <h1 className="text-2xl font-bold text-white">Seguimientos</h1>
        <p className="text-sm text-slate-400">{todos.length} pendientes en total</p>
      </div>
      <div className="flex gap-2 flex-wrap">
        {filtros.map(f => (
          <button key={f} onClick={() => setFiltro(f)} className={`px-3 py-1.5 rounded-full text-xs font-medium border transition-all capitalize ${filtro === f ? "bg-white/10 border-white/20 text-white" : "bg-transparent border-white/10 text-slate-500"}`}>
            {f} {counts[f] !== undefined && counts[f] > 0 ? <span className={`ml-1 ${f === "vencidos" ? "text-red-400" : "text-amber-400"}`}>({counts[f]})</span> : ""}
          </button>
        ))}
      </div>
      <div className="space-y-3">
        {filtered.length === 0 && <p className="text-center text-slate-500 py-10 text-sm">Sin seguimientos en este filtro. 
        {filtered.map(l => (
          <div key={l.id} className={`bg-white/3 border rounded-xl p-4 ${l.proximo_seguimiento < todayStr ? "border-red-500/30" : l.proyecto === "agencia" ? "border-indigo-500/20" : "border-emerald-500/20"}`}>
            <div className="flex items-start justify-between gap-2">
              <div className="flex-1">
                <div className="flex items-center gap-2 flex-wrap">
                  <span className="font-semibold text-white text-sm">{l.nombre || "Sin nombre"}</span>
                  <Badge text={l.proyecto} cls={l.proyecto === "agencia" ? "bg-indigo-500/20 text-indigo-300 border-indigo-500/30" : "bg-emerald-500/20 text-emerald-300 border-emerald-500/30"} />
                  {l.proximo_seguimiento < todayStr && <Badge text=" Vencido" cls="bg-red-500/20 text-red-400 border-red-500/30" />}
                </div>
                <div className="mt-1 flex items-center gap-2 flex-wrap">
                  <Badge text={l.estado} cls={l.proyecto === "agencia" ? estadoColorA(l.estado) : estadoColorC(l.estado)} />
                  {(l.nivel_interes === "alto" || l.calidad_lead === "alta") && <span className="text-amber-400 text-xs">
                </div>
                {l.ultimo_mensaje && <p className="text-xs text-slate-500 mt-2 line-clamp-2">Último: {l.ultimo_mensaje}</p>}
              </div>
              <div className="flex flex-col items-end gap-2 flex-shrink-0">
                <span className={`text-xs font-mono font-medium ${l.proximo_seguimiento < todayStr ? "text-red-400" : "text-slate-400"}`}>{l.proximo_seguimiento}</span>
                <Btn size="sm" variant={l.proyecto === "agencia" ? "primary" : "green"} onClick={() => marcarHecho(l)}>
                  <Icon name="check" size={12} />Hecho
                </Btn>
              </div>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// CLIPS VIRALES
// ═══════════════════════════════════════════════════════════════════════════════
const ClipsVirales = ({ clips, setClips }) => {
  const [modal, setModal] = useState(false);
  const [editId, setEditId] = useState(null);
  const [filtro, setFiltro] = useState("todos");
  const [form, setForm] = useState({ campaña: "", plataforma: "TikTok", link_original: "", clip_creado: "", fecha_subida: hoy(), canal: "", views: "", ganancia_estimada: "", estado: "idea", notas: "" });
  const set = k => e => setForm(p => ({ ...p, [k]: e.target.value }));
  const filtered = clips.filter(c => filtro === "todos" || c.estado === filtro);
  const saveClip = () => {
    let updated;
    if (editId) {
      updated = clips.map(c => c.id === editId ? { ...c, ...form } : c);
    } else {
      updated = [{ id: uid(), ...form }, ...clips];
    }
    setClips(updated); save(KEYS.clips, updated);
    setModal(false); setEditId(null);
    setForm({ campaña: "", plataforma: "TikTok", link_original: "", clip_creado: "", fecha_subida: hoy(), canal: "", views: "", ganancia_estimada: "", estado: "idea", notas: "" });
  };
  const deleteClip = (id) => {
    const updated = clips.filter(c => c.id !== id);
    setClips(updated); save(KEYS.clips, updated);
  };
  const estadoClipColor = { idea: "bg-slate-500/20 text-slate-300 border-slate-500/30", editado: "bg-amber-500/20 text-amber-300 border-amber-500/30", subido: "bg-sky-500/20 text-sky-300 border-sky-500/30", funcionando: "bg-emerald-500/20 text-emerald-300 border-emerald-500/30", descartado: "bg-red-500/20 text-red-400 border-red-500/30" };
  const totalViews = clips.reduce((acc, c) => acc + (parseInt(c.views) || 0), 0);
  const totalGanancias = clips.reduce((acc, c) => acc + (parseFloat(c.ganancia_estimada) || 0), 0);
  return (
    <div className="space-y-4">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-2xl font-bold text-white">Clips virales</h1>
          <p className="text-sm text-slate-400">{clips.length} clips registrados</p>
        </div>
        <Btn size="sm" onClick={() => { setEditId(null); setForm({ campaña: "", plataforma: "TikTok", link_original: "", clip_creado: "", fecha_subida: hoy(), canal: "", views: "", ganancia_estimada: "", estado: "idea", notas: "" }); setModal(true); }}><Icon name="plus" size={14} />Nuevo</Btn>
      </div>
      <div className="grid grid-cols-2 gap-3">
        <div className="bg-purple-500/10 border border-purple-500/20 rounded-xl p-3 text-center">
          <div className="text-2xl font-bold text-purple-300">{totalViews.toLocaleString()}</div>
          <div className="text-xs text-slate-400 mt-1">Views totales</div>
        </div>
        <div className="bg-purple-500/10 border border-purple-500/20 rounded-xl p-3 text-center">
          <div className="text-2xl font-bold text-purple-300">${totalGanancias.toFixed(0)}</div>
          <div className="text-xs text-slate-400 mt-1">Ganancia estimada</div>
        </div>
      </div>
      <div className="flex gap-2 flex-wrap">
        {["todos", ...ESTADOS_CLIP].map(f => (
          <button key={f} onClick={() => setFiltro(f)} className={`px-3 py-1.5 rounded-full text-xs font-medium border transition-all capitalize ${filtro === f ? "bg-white/10 border-white/20 text-white" : "bg-transparent border-white/10 text-slate-500"}`}>{f}</button>
        ))}
      </div>
      <div className="space-y-3">
        {filtered.length === 0 && <p className="text-center text-slate-500 py-10 text-sm">Sin clips en este filtro.</p>}
        {filtered.map(c => (
          <div key={c.id} className="bg-white/3 border border-purple-500/20 rounded-xl p-4">
            <div className="flex items-start justify-between gap-2">
              <div className="flex-1">
                <div className="flex items-center gap-2 flex-wrap">
                  <span className="font-semibold text-white text-sm">{c.campaña || "Sin nombre"}</span>
                  <Badge text={c.plataforma} cls="bg-purple-500/20 text-purple-300 border-purple-500/30" />
                  <Badge text={c.estado} cls={estadoClipColor[c.estado]} />
                </div>
                {c.canal && <span className="text-xs text-slate-500 mt-1 block">Canal: {c.canal}</span>}
                <div className="flex gap-4 mt-2 text-xs text-slate-400">
                  {c.views && <span> {parseInt(c.views).toLocaleString()} views</span>}
                  {c.ganancia_estimada && <span> ${c.ganancia_estimada}</span>}
                  {c.fecha_subida && <span> {c.fecha_subida}</span>}
                </div>
              </div>
              <div className="flex gap-1 flex-shrink-0">
                <button onClick={() => { setEditId(c.id); setForm({ ...c }); setModal(true); }} className="text-slate-500 hover:text-white transition-colors p-1"><Icon name="edit" size={14} /></button>
                <button onClick={() => deleteClip(c.id)} className="text-slate-500 hover:text-red-400 transition-colors p-1"><Icon name="trash" size={14} /></button>
              </div>
            </div>
            {c.notas && <p className="text-xs text-slate-500 mt-2 italic">{c.notas}</p>}
          </div>
        ))}
      </div>
      <Modal open={modal} onClose={() => { setModal(false); setEditId(null); }} title={editId ? "Editar clip" : "Nuevo clip"} wide>
        <div className="space-y-4">
          <div className="grid grid-cols-2 gap-3">
            <Field label="Campaña / Nombre"><input className={inputCls} value={form.campaña} onChange={set("campaña")} placeholder="Trending carpintería" /></Field>
            <Field label="Plataforma">
              <select className={selectCls} value={form.plataforma} onChange={set("plataforma")}>
                {PLATAFORMAS.map(p => <option key={p} value={p}>{p}</option>)}
              </select>
            </Field>
          </div>
          <div className="grid grid-cols-2 gap-3">
            <Field label="Estado">
              <select className={selectCls} value={form.estado} onChange={set("estado")}>
                {ESTADOS_CLIP.map(e => <option key={e} value={e}>{e}</option>)}
              </select>
            </Field>
            <Field label="Fecha de subida"><input type="date" className={inputCls} value={form.fecha_subida} onChange={set("fecha_subida")} /></Field>
          </div>
          <Field label="Canal"><input className={inputCls} value={form.canal} onChange={set("canal")} placeholder="@micanal" /></Field>
          <Field label="Link video original"><input className={inputCls} value={form.link_original} onChange={set("link_original")} placeholder="https://..." /></Field>
          <div className="grid grid-cols-2 gap-3">
            <Field label="Views"><input type="number" className={inputCls} value={form.views} onChange={set("views")} placeholder="15000" /></Field>
            <Field label="Ganancia estimada ($)"><input type="number" className={inputCls} value={form.ganancia_estimada} onChange={set("ganancia_estimada")} placeholder="12.50" /></Field>
          </div>
          <Field label="Notas"><textarea className={textareaCls} rows={2} value={form.notas} onChange={set("notas")} /></Field>
          <div className="flex gap-2 pt-2">
            <Btn variant="ghost" cls="flex-1 justify-center" onClick={() => { setModal(false); setEditId(null); }}>Cancelar</Btn>
            <Btn cls="flex-1 justify-center" style={{ background: "linear-gradient(135deg, #7c3aed, #4f46e5)" }} onClick={saveClip}>Guardar clip</Btn>
          </div>
        </div>
      </Modal>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// MÉTRICAS
// ═══════════════════════════════════════════════════════════════════════════════
const Metricas = ({ leadsA, leadsC, mensajes, clips }) => {
  const [periodo, setPeriodo] = useState("diario");
  const todayStr = hoy();
  const startOf = (days) => {
    const d = new Date(); d.setDate(d.getDate() - days); return d.toISOString().slice(0, 10);
  };
  const inRange = (dateStr, from) => dateStr >= from;
  const from = periodo === "diario" ? todayStr : periodo === "semanal" ? startOf(7) : startOf(30);
  const msgA = mensajes.filter(m => m.proyecto === "agencia" && m.timestamp.slice(0, 10) >= from);
  const msgC = mensajes.filter(m => m.proyecto === "consultora" && m.timestamp.slice(0, 10) >= from);
  const leadsAperiod = leadsA.filter(l => l.created_at?.slice(0, 10) >= from);
  const leadsCperiod = leadsC.filter(l => l.created_at?.slice(0, 10) >= from);
  const respondieronA = leadsA.filter(l => ["Respondió","Interesado","Cerrado"].includes(l.estado)).length;
  const respondieronC = leadsC.filter(l => ["Respondió","Calificado","Agendó llamada","Propuesta enviada","Cerrado"].includes(l.estado)).length;
  const tasaRespA = leadsA.length ? Math.round((respondieronA / leadsA.length) * 100) : 0;
  const tasaRespC = leadsC.length ? Math.round((respondieronC / leadsC.length) * 100) : 0;
  const cerradosA = leadsA.filter(l => l.estado === "Cerrado").length;
  const cerradosC = leadsC.filter(l => l.estado === "Cerrado").length;
  const clipsSubidos = clips.filter(c => c.fecha_subida >= from).length;
  const totalViews = clips.reduce((acc, c) => acc + (parseInt(c.views) || 0), 0);
  return (
    <div className="space-y-5">
      <div>
        <h1 className="text-2xl font-bold text-white">Métricas</h1>
      </div>
      <div className="flex gap-2">
        {["diario","semanal","mensual"].map(p => (
          <button key={p} onClick={() => setPeriodo(p)} className={`flex-1 py-2 rounded-xl text-sm font-medium border transition-all capitalize ${periodo === p ? "bg-white/10 border-white/20 text-white" : "bg-transparent border-white/10 text-slate-500"}`}>{p}</button>
        ))}
      </div>
      {/* Agencia */}
      <div>
        <div className="flex items-center gap-2 mb-3">
          <div className="w-2 h-2 rounded-full bg-indigo-500" />
          <h2 className="text-sm font-semibold text-white uppercase tracking-wider">Agencia</h2>
        </div>
        <div className="grid grid-cols-2 gap-3">
          <StatCard label="Mensajes enviados" value={msgA.length} max={periodo === "diario" ? 100 : periodo === "semanal" ? 500 : 2000} color="indigo" />
          <StatCard label="Leads nuevos" value={leadsAperiod.length} color="indigo" />
          <StatCard label="Tasa de respuesta" value={`${tasaRespA}%`} color="indigo" sub={`${respondieronA} de ${leadsA.length}`} />
          <StatCard label="Cierres" value={cerradosA} color="indigo" />
        </div>
      </div>
      {/* Consultora */}
      <div>
        <div className="flex items-center gap-2 mb-3">
          <div className="w-2 h-2 rounded-full bg-emerald-500" />
          <h2 className="text-sm font-semibold text-white uppercase tracking-wider">Consultora</h2>
        </div>
        <div className="grid grid-cols-2 gap-3">
          <StatCard label="Mensajes enviados" value={msgC.length} max={periodo === "diario" ? 50 : periodo === "semanal" ? 250 : 1000} color="emerald" />
          <StatCard label="Leads nuevos" value={leadsCperiod.length} color="emerald" />
          <StatCard label="Tasa de respuesta" value={`${tasaRespC}%`} color="emerald" sub={`${respondieronC} de ${leadsC.length}`} />
          <StatCard label="Cierres" value={cerradosC} color="emerald" />
        </div>
      </div>
      {/* Clips */}
      <div>
        <div className="flex items-center gap-2 mb-3">
          <div className="w-2 h-2 rounded-full bg-purple-500" />
          <h2 className="text-sm font-semibold text-white uppercase tracking-wider">Clips virales</h2>
        </div>
        <div className="grid grid-cols-2 gap-3">
          <StatCard label="Clips subidos" value={clipsSubidos} color="purple" />
          <StatCard label="Views totales" value={totalViews.toLocaleString()} color="purple" />
        </div>
      </div>
      {/* Estado de leads */}
      <div className="bg-white/3 border border-white/10 rounded-xl p-4">
        <h3 className="text-sm font-semibold text-white mb-4">Estado de leads — Agencia</h3>
        <div className="space-y-2">
          {ESTADOS_AGENCIA.map(e => {
            const count = leadsA.filter(l => l.estado === e).length;
            const pct = leadsA.length ? Math.round((count / leadsA.length) * 100) : 0;
            return count > 0 ? (
              <div key={e} className="flex items-center gap-2">
                <span className="text-xs text-slate-400 w-32 flex-shrink-0">{e}</span>
                <div className="flex-1 h-1.5 bg-white/5 rounded-full overflow-hidden">
                  <div className="h-full bg-indigo-500 rounded-full" style={{ width: `${pct}%` }} />
                </div>
                <span className="text-xs text-slate-500 w-8 text-right">{count}</span>
              </div>
            ) : null;
          })}
        </div>
      </div>
      <div className="bg-white/3 border border-white/10 rounded-xl p-4">
        <h3 className="text-sm font-semibold text-white mb-4">Estado de leads — Consultora</h3>
        <div className="space-y-2">
          {ESTADOS_CONSULTORA.map(e => {
            const count = leadsC.filter(l => l.estado === e).length;
            const pct = leadsC.length ? Math.round((count / leadsC.length) * 100) : 0;
            return count > 0 ? (
              <div key={e} className="flex items-center gap-2">
                <span className="text-xs text-slate-400 w-36 flex-shrink-0">{e}</span>
                <div className="flex-1 h-1.5 bg-white/5 rounded-full overflow-hidden">
                  <div className="h-full bg-emerald-500 rounded-full" style={{ width: `${pct}%` }} />
                </div>
                <span className="text-xs text-slate-500 w-8 text-right">{count}</span>
              </div>
            ) : null;
          })}
        </div>
      </div>
    </div>
  );
};
// ═══════════════════════════════════════════════════════════════════════════════
// APP ROOT
// ═══════════════════════════════════════════════════════════════════════════════
const NAV = [
  { id: "dashboard", label: "Inicio", icon: "dashboard" },
  { id: "rutina", label: "Rutina", icon: "clock" },
  { id: "agencia", label: "Agencia", icon: "building" },
  { id: "consultora", label: "Consultora", icon: "users" },
  { id: "ritmo", label: "Ritmo", icon: "shield" },
  { id: "plantillas", label: "Plantillas", icon: "template" },
  { id: "seguimientos", label: "Seguim.", icon: "bell" },
  { id: "clips", label: "Clips", icon: "play" },
  { id: "metricas", label: "Métricas", icon: "chart" },
];
export default function App() {
  const [tab, setTab] = useState("dashboard");
  const [sideOpen, setSideOpen] = useState(false);
  const [leadsA, setLeadsA] = useState(() => load(KEYS.leadsAgencia));
  const [leadsC, setLeadsC] = useState(() => load(KEYS.leadsConsultora));
  const [mensajes, setMensajes] = useState(() => load(KEYS.mensajes));
  const [plantillas, setPlantillas] = useState(() => {
    const stored = load(KEYS.plantillas);
    return stored.length ? stored : SEED_PLANTILLAS;
  });
  const [tareas, setTareas] = useState(() => {
    const stored = load(KEYS.tareas);
    return stored.length ? stored : SEED_TAREAS;
  });
  const [clips, setClips] = useState(() => load(KEYS.clips));
  const navTo = (id) => { setTab(id); setSideOpen(false); };
  const pendSegHoy = [...leadsA, ...leadsC].filter(l => l.proximo_seguimiento <= hoy() && l.proximo_seguimiento).length;
  const renderPage = () => {
    switch (tab) {
      case "dashboard": return <Dashboard leadsA={leadsA} leadsC={leadsC} mensajes={mensajes} tareas={tareas} clips={clips} onNav={navTo} />;
      case "rutina": return <RutinaDiaria tareas={tareas} setTareas={setTareas} />;
      case "agencia": return <LeadsAgencia leads={leadsA} setLeads={setLeadsA} />;
      case "consultora": return <LeadsConsultora leads={leadsC} setLeads={setLeadsC} />;
      case "ritmo": return <RitmoSeguro mensajes={mensajes} setMensajes={setMensajes} plantillas={plantillas} />;
      case "plantillas": return <Plantillas plantillas={plantillas} setPlantillas={setPlantillas} />;
      case "seguimientos": return <Seguimientos leadsA={leadsA} leadsC={leadsC} setLeadsA={setLeadsA} setLeadsC={setLeadsC} />;
      case "clips": return <ClipsVirales clips={clips} setClips={setClips} />;
      case "metricas": return <Metricas leadsA={leadsA} leadsC={leadsC} mensajes={mensajes} clips={clips} />;
      default: return null;
    }
  };
  return (
    <div className="min-h-screen bg-[#080b12] text-white font-sans">
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=DM+Mono:wght@400;500&display=swap');
        * { font-family: 'DM Sans', sans-serif; }
        .font-mono { font-family: 'DM Mono', monospace; }
        ::-webkit-scrollbar { width: 4px; } ::-webkit-scrollbar-track { background: transparent; } ::-webkit-scrollbar-thumb { background: #ffffff20; border-radius: 2px; }
        .line-clamp-2 { display:-webkit-box; -webkit-line-clamp:2; -webkit-box-orient:vertical; overflow:hidden; }
      `}</style>
      {/* Desktop sidebar */}
      <aside className="hidden lg:flex flex-col fixed left-0 top-0 h-full w-56 bg-[#0a0d16] border-r border-white/5 z-40">
        <div className="p-5 border-b border-white/5">
          <div className="text-lg font-bold text-white tracking-tight">ProspectOS</div>
          <div className="text-xs text-slate-500 mt-0.5">Sistema de prospección</div>
        </div>
        <nav className="flex-1 p-3 space-y-0.5">
          {NAV.map(n => (
            <button key={n.id} onClick={() => navTo(n.id)} className={`w-full flex items-center gap-3 px-3 py-2.5 rounded-lg text-sm font-medium transition-all text-left ${tab === n.id ? "bg-white/10 text-white" : "text-slate-500 hover:text-white hover:bg-white/5"}`}>
              <Icon name={n.icon} size={16} />
              {n.label}
              {n.id === "seguimientos" && pendSegHoy > 0 && <span className="ml-auto bg-amber-500 text-black text-xs font-bold px-1.5 py-0.5 rounded-full">{pendSegHoy}</span>}
            </button>
          ))}
        </nav>
        <div className="p-4 border-t border-white/5 text-xs text-slate-600">v1.0 — MVP</div>
      </aside>
      {/* Mobile sidebar overlay */}
      {sideOpen && (
        <div className="lg:hidden fixed inset-0 z-50" onClick={() => setSideOpen(false)}>
          <div className="absolute inset-0 bg-black/60 backdrop-blur-sm" />
          <aside className="absolute left-0 top-0 h-full w-64 bg-[#0a0d16] border-r border-white/10" onClick={e => e.stopPropagation()}>
            <div className="p-5 border-b border-white/5 flex items-center justify-between">
              <div>
                <div className="text-lg font-bold text-white">ProspectOS</div>
                <div className="text-xs text-slate-500">Sistema de prospección</div>
              </div>
              <button onClick={() => setSideOpen(false)} className="text-slate-400 p-1"><Icon name="x" size={20} /></button>
            </div>
            <nav className="p-3 space-y-0.5">
              {NAV.map(n => (
                <button key={n.id} onClick={() => navTo(n.id)} className={`w-full flex items-center gap-3 px-3 py-3 rounded-lg text-sm font-medium transition-all text-left ${tab === n.id ? "bg-white/10 text-white" : "text-slate-400 hover:text-white hover:bg-white/5"}`}>
                  <Icon name={n.icon} size={16} />
                  {n.label}
                  {n.id === "seguimientos" && pendSegHoy > 0 && <span className="ml-auto bg-amber-500 text-black text-xs font-bold px-1.5 py-0.5 rounded-full">{pendSegHoy}</span>}
                </button>
              ))}
            </nav>
          </aside>
        </div>
      )}
      {/* Mobile top bar */}
      <header className="lg:hidden fixed top-0 left-0 right-0 z-30 bg-[#080b12]/90 backdrop-blur-md border-b border-white/5 px-4 py-3 flex items-center justify-between">
        <div className="flex items-center gap-3">
          <button onClick={() => setSideOpen(true)} className="text-slate-400 hover:text-white transition-colors"><Icon name="menu" size={22} /></button>
          <span className="font-bold text-white text-sm">ProspectOS</span>
        </div>
        <div className="flex items-center gap-2">
          {pendSegHoy > 0 && <button onClick={() => navTo("seguimientos")} className="bg-amber-500/20 border border-amber-500/30 text-amber-400 text-xs font-bold px-2 py-1 rounded-full">{pendSegHoy} pend.</button>}
          <div className={`w-2 h-2 rounded-full ${tab === "agencia" ? "bg-indigo-500" : tab === "consultora" ? "bg-emerald-500" : tab === "clips" ? "bg-purple-500" : "bg-slate-600"}`} />
        </div>
      </header>
      {/* Mobile bottom nav */}
      <nav className="lg:hidden fixed bottom-0 left-0 right-0 z-30 bg-[#0a0d16]/95 backdrop-blur-md border-t border-white/5 px-2 py-2 flex items-center justify-around">
        {NAV.slice(0, 5).map(n => (
          <button key={n.id} onClick={() => navTo(n.id)} className={`flex flex-col items-center gap-0.5 px-2 py-1 rounded-lg transition-all ${tab === n.id ? "text-white" : "text-slate-600"}`}>
            <Icon name={n.icon} size={20} />
            <span className="text-[10px]">{n.label}</span>
            {n.id === "seguimientos" && pendSegHoy > 0 && <span className="absolute -top-1 -right-1 bg-amber-500 text-black text-[8px] font-bold px-1 rounded-full">{pendSegHoy}</span>}
          </button>
        ))}
        <button onClick={() => setSideOpen(true)} className={`flex flex-col items-center gap-0.5 px-2 py-1 rounded-lg text-slate-600`}>
          <Icon name="menu" size={20} />
          <span className="text-[10px]">Más</span>
        </button>
      </nav>
      {/* Main content */}
      <main className="lg:pl-56 pt-16 lg:pt-0 pb-20 lg:pb-0 min-h-screen">
        <div className="max-w-2xl mx-auto px-4 py-6">
          {renderPage()}
        </div>
      </main>
    </div>
  );
}
//