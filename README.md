import React, { useState, useMemo, useEffect, useRef } from 'react';
import { 
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer, 
  PieChart, Pie, Cell, LineChart, Line, AreaChart, Area
} from 'recharts';
import { 
  Activity, CheckCircle, Clock, AlertTriangle, Layers, 
  Cpu, Target, ChevronRight, BarChart2, Terminal, Search,
  Sparkles, Bot, X, FileText, Zap, MessageSquare, Send, List, Shield
} from 'lucide-react';

// --- GEMINI API SETUP ---
const apiKey = ""; // La API key se inyecta automáticamente en el entorno de ejecución

const callGemini = async (prompt, systemInstruction = "") => {
  try {
    const response = await fetch(
      `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`,
      {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          contents: [{ parts: [{ text: prompt }] }],
          systemInstruction: systemInstruction ? { parts: [{ text: systemInstruction }] } : undefined
        })
      }
    );
    const data = await response.json();
    return data.candidates?.[0]?.content?.parts?.[0]?.text || "Error: No se pudo conectar con el NÚCLEO DE IA.";
  } catch (error) {
    console.error("Error calling Gemini:", error);
    return "Error de conexión: Sistema offline.";
  }
};

// --- DATA MOCKUP BASED ON USER CSV UPLOADS ---
const RAW_PROJECTS = [
  { id: 'PY-001', name: 'Mantenimiento Preventivo y Limpieza de Usuarios', status: 'closed', priority: 'high', quarter: 'Q1' },
  { id: 'PY-002', name: 'Revisión del CRM', status: 'closed', priority: 'medium', quarter: 'Q1' },
  { id: 'PY-003', name: 'Amelia 2.0', status: 'open', priority: 'low', quarter: 'Q1' },
  { id: 'PY-004', name: 'Automatización del Match Making', status: 'open', priority: 'low', quarter: 'Q1' },
  { id: 'PY-005', name: 'Wolkbox(Fivo)', status: 'open', priority: 'low', quarter: 'Q1' },
  { id: 'PY-006', name: 'Escala ADN Etapa #2', status: 'open', priority: 'low', quarter: 'Q2' },
  { id: 'PY-007', name: 'Control total de TI (Transicion con nubesti)', status: 'closed', priority: 'high', quarter: 'Q1' },
  { id: 'PY-008', name: 'Capacitacción Elisa', status: 'open', priority: 'low', quarter: 'Q1' },
  { id: 'PY-009', name: 'Lider Consciente', status: 'open', priority: 'high', quarter: 'Q1' },
  { id: 'PY-010', name: 'Contruir Area TI', status: 'open', priority: 'medium', quarter: 'Q1' },
  { id: 'PY-011', name: 'Lider Consciente', status: 'open', priority: 'low', quarter: 'Q2' },
  { id: 'PY-012', name: 'Escala ADN etapa #1', status: 'open', priority: 'low', quarter: 'Q1' },
  { id: 'PY-013', name: 'Escala ADN Etapa #3', status: 'open', priority: 'low', quarter: 'Q3' },
  { id: 'PY-014', name: 'Sistema de Tickets', status: 'closed', priority: 'low', quarter: 'Tareas Sin Relevancia Operativa' },
  { id: 'PY-015', name: 'Agentes entrenado de IA', status: 'open', priority: 'low', quarter: 'Q2' },
  { id: 'PY-016', name: 'Interrupciones en BBBROOMS', status: 'open', priority: 'high', quarter: 'Tareas Sin Relevancia Operativa' },
  { id: 'PY-017', name: 'Examen de Capacitación', status: 'open', priority: 'low', quarter: 'Tareas Sin Relevancia Operativa' },
  { id: 'PY-018', name: 'Experiencia de simulacro', status: 'open', priority: 'medium', quarter: 'Q2' },
  { id: 'PY-019', name: 'Manuales de Usuario', status: 'open', priority: 'medium', quarter: 'Q2' },
  { id: 'PY-020', name: 'Capacitacion de soporte', status: 'open', priority: 'medium', quarter: 'Q2' },
  { id: 'PY-021', name: 'Automatización de procesos', status: 'open', priority: 'high', quarter: 'Q3' },
  { id: 'PY-022', name: 'Migracion de servidores', status: 'open', priority: 'high', quarter: 'Q3' },
];

const RAW_TASKS = [
  // PY-001 (Closed - 100%)
  { id: 'T-0001', project: 'PY-001', name: 'Revision y estudio de la plataforma', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0002', project: 'PY-001', name: 'Exploración de Plugins', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0003', project: 'PY-001', name: 'Documentacion de la plataforma', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0004', project: 'PY-001', name: 'Eliminacion De usuarios', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0005', project: 'PY-001', name: 'Estudio de Roles Actuales', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0006', project: 'PY-001', name: 'Creacion de Nuevos Roles', status: 'Completado', type: 'Subtarea', progress: 100 },
  
  // PY-002 (Closed - 100%)
  { id: 'T-0008', project: 'PY-002', name: 'Definir campos obligatorios', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0009', project: 'PY-002', name: 'Definir alcances', status: 'Completado', type: 'Subtarea', progress: 100 },

  // PY-003 (Mixed)
  { id: 'T-0010', project: 'PY-003', name: 'Identificar inconformidades', status: 'Pendiente', type: 'Subtarea', progress: 0 },
  { id: 'T-0011', project: 'PY-003', name: 'Reuniones de feedback', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0012', project: 'PY-003', name: 'Diseño de arquitectura', status: 'Pendiente', type: 'Subtarea', progress: 20 },

  // PY-007 (Closed)
  { id: 'T-0040', project: 'PY-007', name: 'Inventario de activos', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0041', project: 'PY-007', name: 'Migración de credenciales', status: 'Completado', type: 'Subtarea', progress: 100 },
  
  // PY-009 (Lider Consciente - Open)
  { id: 'T-0060', project: 'PY-009', name: 'Definición de temario', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0061', project: 'PY-009', name: 'Grabación de módulos', status: 'Pendiente', type: 'Subtarea', progress: 40 },
  { id: 'T-0062', project: 'PY-009', name: 'Edición de video', status: 'Pendiente', type: 'Subtarea', progress: 0 },

  // PY-015 (IA Agents)
  { id: 'T-0090', project: 'PY-015', name: 'Selección de LLM', status: 'Completado', type: 'Subtarea', progress: 100 },
  { id: 'T-0091', project: 'PY-015', name: 'Entrenamiento inicial', status: 'Pendiente', type: 'Subtarea', progress: 60 },
  { id: 'T-0092', project: 'PY-015', name: 'Integración API', status: 'Pendiente', type: 'Subtarea', progress: 10 },

  // PY-021 (Automatización)
  { id: 'T-0120', project: 'PY-021', name: 'Consultar posibles automatizaciones', status: 'Pendiente', type: 'Subtarea', progress: 0 },
  { id: 'T-0121', project: 'PY-021', name: 'Crear informe', status: 'Pendiente', type: 'Subtarea', progress: 0 },

  // PY-022 (Migración)
  { id: 'T-0123', project: 'PY-022', name: 'Evaluar plataformas actuales', status: 'Pendiente', type: 'Subtarea', progress: 0 },
  { id: 'T-0124', project: 'PY-022', name: 'Presentar informe', status: 'Pendiente', type: 'Subtarea', progress: 0 },
];

// --- COLORS ---
const COLORS = {
  primary: '#06b6d4', // Cyan 500
  secondary: '#8b5cf6', // Violet 500
  success: '#10b981', // Emerald 500
  warning: '#f59e0b', // Amber 500
  danger: '#ef4444', // Red 500
  dark: '#0f172a', // Slate 900
  card: '#1e293b', // Slate 800
  text: '#f8fafc', // Slate 50
  textMuted: '#94a3b8', // Slate 400
};

const CHART_COLORS = ['#06b6d4', '#8b5cf6', '#10b981', '#f59e0b', '#ec4899'];

// --- AI MODAL COMPONENT ---
const AIModal = ({ isOpen, onClose, title, content, isLoading }) => {
  if (!isOpen) return null;

  return (
    <div className="fixed inset-0 z-[100] flex items-center justify-center p-4">
      <div className="absolute inset-0 bg-slate-900/80 backdrop-blur-sm" onClick={onClose}></div>
      <div className="relative bg-slate-800 border border-cyan-500/50 w-full max-w-2xl rounded-2xl shadow-[0_0_50px_rgba(6,182,212,0.2)] overflow-hidden flex flex-col max-h-[80vh]">
        {/* Header */}
        <div className="p-4 bg-slate-900/50 border-b border-slate-700 flex justify-between items-center">
          <div className="flex items-center gap-2 text-cyan-400">
            <Bot size={20} className={isLoading ? "animate-bounce" : ""} />
            <h3 className="font-bold tracking-wider uppercase text-sm">{title}</h3>
          </div>
          <button onClick={onClose} className="text-slate-400 hover:text-white transition-colors">
            <X size={20} />
          </button>
        </div>
        
        {/* Content */}
        <div className="p-6 overflow-y-auto custom-scrollbar font-mono text-sm leading-relaxed text-slate-300">
          {isLoading ? (
            <div className="flex flex-col items-center justify-center py-10 space-y-4">
              <div className="relative w-16 h-16">
                <div className="absolute inset-0 border-t-2 border-cyan-500 rounded-full animate-spin"></div>
                <div className="absolute inset-2 border-r-2 border-violet-500 rounded-full animate-spin reverse"></div>
                <div className="absolute inset-4 border-b-2 border-emerald-500 rounded-full animate-pulse"></div>
              </div>
              <p className="text-cyan-400 animate-pulse text-xs uppercase tracking-widest">Procesando Datos...</p>
            </div>
          ) : (
            <div className="whitespace-pre-wrap">
              {content}
            </div>
          )}
        </div>

        {/* Footer */}
        <div className="p-3 bg-slate-900/50 border-t border-slate-700 text-[10px] text-slate-500 flex justify-between uppercase">
          <span>AI Core: Gemini 2.0 Flash</span>
          <span>Security Level: Alpha</span>
        </div>
      </div>
    </div>
  );
};

// --- CHAT WIDGET COMPONENT ---
const ChatWidget = ({ data }) => {
  const [isOpen, setIsOpen] = useState(false);
  const [messages, setMessages] = useState([
    { role: 'assistant', text: 'Bienvenido, Líder. Soy NEXUS. Tengo acceso total a la base de datos del Roadmap 2026. ¿En qué puedo asistirte hoy?' }
  ]);
  const [input, setInput] = useState('');
  const [isLoading, setIsLoading] = useState(false);
  const messagesEndRef = useRef(null);

  const scrollToBottom = () => {
    messagesEndRef.current?.scrollIntoView({ behavior: "smooth" });
  };

  useEffect(() => {
    scrollToBottom();
  }, [messages, isOpen]);

  const handleSend = async () => {
    if (!input.trim()) return;

    const userMsg = { role: 'user', text: input };
    setMessages(prev => [...prev, userMsg]);
    setInput('');
    setIsLoading(true);

    // Prepare context for Gemini
    const projectSummary = data.projects.map(p => 
      `- ${p.name} (ID: ${p.id}): Estado ${p.status}, Prioridad ${p.priority}, Avance ${p.progress}%, Q${p.quarter}`
    ).join('\n');

    const globalStats = `Total: ${data.globalStats.totalProjects}, Completados: ${data.globalStats.completedProjects}, Avance Global: ${data.globalStats.globalProgress}%`;

    const systemPrompt = `Eres NEXUS, una IA avanzada de gestión de proyectos en un entorno cyberpunk corporativo.
    Tienes acceso a los siguientes datos en tiempo real del Roadmap 2026:
    
    Estadísticas Globales:
    ${globalStats}

    Lista de Proyectos:
    ${projectSummary}

    Responde a las preguntas del usuario de forma concisa, profesional y tecnológica. Usa emojis futuristas. Si te preguntan por detalles que no están en la lista, indícalo.`;

    const responseText = await callGemini(input, systemPrompt);
    
    setMessages(prev => [...prev, { role: 'assistant', text: responseText }]);
    setIsLoading(false);
  };

  return (
    <>
      {/* Floating Button */}
      <button 
        onClick={() => setIsOpen(!isOpen)}
        className={`fixed bottom-8 right-8 z-50 p-4 rounded-full shadow-[0_0_30px_rgba(139,92,246,0.5)] transition-all duration-300 hover:scale-110 flex items-center justify-center
        ${isOpen ? 'bg-rose-500 rotate-90' : 'bg-gradient-to-r from-violet-600 to-indigo-600'}`}
      >
        {isOpen ? <X size={24} className="text-white" /> : <MessageSquare size={24} className="text-white" />}
      </button>

      {/* Chat Window */}
      <div className={`fixed bottom-24 right-8 w-80 md:w-96 bg-slate-900/95 backdrop-blur-xl border border-violet-500/30 rounded-2xl shadow-2xl z-40 transition-all duration-300 transform origin-bottom-right flex flex-col overflow-hidden
        ${isOpen ? 'scale-100 opacity-100 translate-y-0' : 'scale-0 opacity-0 translate-y-10 pointer-events-none'}`}
        style={{ height: '500px' }}
      >
        {/* Header */}
        <div className="p-4 bg-gradient-to-r from-violet-900/50 to-indigo-900/50 border-b border-violet-500/20 flex items-center gap-3">
          <div className="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></div>
          <span className="font-bold text-white text-sm tracking-wider">NEXUS AI ASSISTANT</span>
        </div>

        {/* Messages */}
        <div className="flex-1 overflow-y-auto p-4 space-y-4 custom-scrollbar bg-slate-900/50">
          {messages.map((msg, idx) => (
            <div key={idx} className={`flex ${msg.role === 'user' ? 'justify-end' : 'justify-start'}`}>
              <div className={`max-w-[85%] p-3 rounded-2xl text-xs md:text-sm leading-relaxed ${
                msg.role === 'user' 
                  ? 'bg-violet-600 text-white rounded-br-none' 
                  : 'bg-slate-800 border border-slate-700 text-slate-200 rounded-bl-none'
              }`}>
                {msg.text}
              </div>
            </div>
          ))}
          {isLoading && (
            <div className="flex justify-start">
              <div className="bg-slate-800 border border-slate-700 p-3 rounded-2xl rounded-bl-none flex gap-1">
                <div className="w-1.5 h-1.5 bg-slate-500 rounded-full animate-bounce"></div>
                <div className="w-1.5 h-1.5 bg-slate-500 rounded-full animate-bounce delay-75"></div>
                <div className="w-1.5 h-1.5 bg-slate-500 rounded-full animate-bounce delay-150"></div>
              </div>
            </div>
          )}
          <div ref={messagesEndRef} />
        </div>

        {/* Input */}
        <div className="p-3 bg-slate-800 border-t border-slate-700 flex gap-2">
          <input
            type="text"
            value={input}
            onChange={(e) => setInput(e.target.value)}
            onKeyPress={(e) => e.key === 'Enter' && handleSend()}
            placeholder="Comando o pregunta..."
            className="flex-1 bg-slate-900 border border-slate-700 rounded-lg px-3 py-2 text-sm text-white focus:outline-none focus:border-violet-500 transition-colors"
          />
          <button 
            onClick={handleSend}
            disabled={!input.trim() || isLoading}
            className="bg-violet-600 hover:bg-violet-500 disabled:opacity-50 disabled:cursor-not-allowed text-white p-2 rounded-lg transition-colors"
          >
            <Send size={18} />
          </button>
        </div>
      </div>
    </>
  );
};

const App = () => {
  const [selectedProjectId, setSelectedProjectId] = useState(null);
  const [filterQuarter, setFilterQuarter] = useState('All');
  
  // AI States
  const [aiModalOpen, setAiModalOpen] = useState(false);
  const [aiTitle, setAiTitle] = useState("");
  const [aiContent, setAiContent] = useState("");
  const [isAiLoading, setIsAiLoading] = useState(false);

  // --- DATA PROCESSING ---
  const processedData = useMemo(() => {
    // 1. Enrich Projects with Task Stats
    const enrichedProjects = RAW_PROJECTS.map(project => {
      const projectTasks = RAW_TASKS.filter(t => t.project === project.id);
      
      let progress = 0;
      if (projectTasks.length > 0) {
        const totalProgress = projectTasks.reduce((acc, curr) => acc + curr.progress, 0);
        progress = Math.round(totalProgress / projectTasks.length);
      } else {
        // Fallback logic if no tasks listed but project is closed
        progress = project.status === 'closed' ? 100 : 0;
      }

      return {
        ...project,
        tasks: projectTasks,
        progress: progress,
        taskCount: projectTasks.length
      };
    });

    // 2. Filter Logic
    const filteredProjects = filterQuarter === 'All' 
      ? enrichedProjects 
      : enrichedProjects.filter(p => p.quarter === filterQuarter);

    // 3. Global Stats
    const totalProjects = filteredProjects.length;
    const completedProjects = filteredProjects.filter(p => p.progress === 100).length;
    const globalProgress = totalProjects > 0 
      ? Math.round(filteredProjects.reduce((acc, p) => acc + p.progress, 0) / totalProjects)
      : 0;

    // 4. Chart Data: Progress by Quarter
    const quarterDataMap = {};
    enrichedProjects.forEach(p => {
      if (!quarterDataMap[p.quarter]) quarterDataMap[p.quarter] = { name: p.quarter, count: 0, completed: 0 };
      quarterDataMap[p.quarter].count += 1;
      if (p.progress === 100) quarterDataMap[p.quarter].completed += 1;
    });
    const quarterChartData = Object.values(quarterDataMap);

    // 5. Chart Data: Priority Distribution
    const priorityDataMap = {};
    filteredProjects.forEach(p => {
      if (!priorityDataMap[p.priority]) priorityDataMap[p.priority] = { name: p.priority.toUpperCase(), value: 0 };
      priorityDataMap[p.priority].value += 1;
    });
    const priorityChartData = Object.values(priorityDataMap);

    return { 
      projects: filteredProjects, 
      allProjects: enrichedProjects, // Added for global summary
      globalStats: { totalProjects, completedProjects, globalProgress }, 
      quarterChartData, 
      priorityChartData 
    };
  }, [filterQuarter]);

  const selectedProject = useMemo(() => {
    return processedData.projects.find(p => p.id === selectedProjectId);
  }, [selectedProjectId, processedData.projects]);

  // --- AI HANDLERS ---
  
  const handleGlobalAnalysis = async () => {
    setAiTitle("NODO ESTRATÉGICO: ANÁLISIS GLOBAL");
    setAiContent("");
    setIsAiLoading(true);
    setAiModalOpen(true);

    const highPriority = processedData.allProjects.filter(p => p.priority === 'high' && p.status === 'open').map(p => p.name).join(", ");
    const stats = `Total Proyectos: ${processedData.allProjects.length}, Completados: ${processedData.allProjects.filter(p => p.status === 'closed').length}, Promedio Avance: ${processedData.globalStats.globalProgress}%`;
    
    const prompt = `Actúa como un Director de Tecnología (CTO) futurista. Genera un reporte ejecutivo estratégico breve sobre el estado del Roadmap 2026. 
    Datos: ${stats}. 
    Proyectos de Alta Prioridad Abiertos (Riesgo): ${highPriority}.
    
    Estructura la respuesta así:
    1. 📊 Estado de la Red (Resumen de salud del portafolio).
    2. 🚨 Alertas Críticas (Cuellos de botella).
    3. 🚀 Victorias Tácticas (Lo que va bien).
    4. 🔮 Predicción Estratégica.
    
    Usa un tono profesional pero tecnológico/cyberpunk. Sé conciso y directo.`;

    const result = await callGemini(prompt);
    setAiContent(result);
    setIsAiLoading(false);
  };

  const handleProjectAnalysis = async (project) => {
    setAiTitle(`ANÁLISIS TÁCTICO: ${project.id}`);
    setAiContent("");
    setIsAiLoading(true);
    setAiModalOpen(true);

    const taskList = project.tasks.map(t => `- ${t.name} (${t.status}, ${t.progress}%)`).join("\n");
    const prompt = `Actúa como un Gestor de Proyectos de IA. Analiza el proyecto "${project.name}" (Prioridad: ${project.priority}, Estado: ${project.status}, Avance: ${project.progress}%).
    
    Tareas:
    ${taskList}
    
    Provee:
    1. 🛡️ Evaluación de Riesgos (Bajo/Medio/Alto con justificación).
    2. ⚡ Recomendaciones Operativas (3 pasos inmediatos para avanzar).
    3. 💡 Insight Técnico.
    
    Si no hay tareas listadas, sugiera 3 tareas iniciales lógicas basadas en el nombre del proyecto.
    Mantén un tono profesional y útil.`;

    const result = await callGemini(prompt);
    setAiContent(result);
    setIsAiLoading(false);
  };

  const handleGenerateTasks = async (project) => {
    setAiTitle(`GENERADOR DE PROTOCOLOS: ${project.id}`);
    setAiContent("");
    setIsAiLoading(true);
    setAiModalOpen(true);

    const prompt = `Genera un protocolo de ejecución técnica (lista de 5 a 8 tareas secuenciales) para el proyecto "${project.name}".
    El proyecto es de prioridad ${project.priority} y está en ${project.quarter}.
    
    Formato de salida: Lista numerada con nombre de tarea y breve descripción técnica.
    Estilo: Cyberpunk / Militar Corporativo.`;

    const result = await callGemini(prompt);
    setAiContent(result);
    setIsAiLoading(false);
  }

  // --- UI COMPONENTS ---

  const KPICard = ({ title, value, subtext, icon: Icon, colorClass }) => (
    <div className="bg-slate-800/50 backdrop-blur-md border border-slate-700 p-5 rounded-xl shadow-lg hover:border-cyan-500/50 transition-all duration-300 group">
      <div className="flex justify-between items-start">
        <div>
          <h3 className="text-slate-400 text-sm font-medium uppercase tracking-wider">{title}</h3>
          <div className="text-3xl font-bold text-white mt-2 group-hover:scale-105 transition-transform origin-left">
            {value}
          </div>
          <p className={`text-xs mt-1 ${colorClass}`}>{subtext}</p>
        </div>
        <div className={`p-3 rounded-lg bg-slate-700/50 ${colorClass.replace('text-', 'text-opacity-80 ')}`}>
          <Icon size={24} className={colorClass} />
        </div>
      </div>
    </div>
  );

  const ProgressBar = ({ percentage, color = "bg-cyan-500" }) => (
    <div className="w-full bg-slate-700 rounded-full h-2.5 overflow-hidden">
      <div 
        className={`${color} h-2.5 rounded-full transition-all duration-1000 ease-out shadow-[0_0_10px_rgba(6,182,212,0.5)]`} 
        style={{ width: `${percentage}%` }}
      ></div>
    </div>
  );

  return (
    <div className="min-h-screen bg-slate-900 text-slate-100 font-sans selection:bg-cyan-500 selection:text-white pb-10">
      
      <AIModal 
        isOpen={aiModalOpen} 
        onClose={() => setAiModalOpen(false)} 
        title={aiTitle} 
        content={aiContent} 
        isLoading={isAiLoading} 
      />

      <ChatWidget data={processedData} />

      {/* HEADER */}
      <header className="sticky top-0 z-50 bg-slate-900/80 backdrop-blur-lg border-b border-slate-700 mb-8">
        <div className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="bg-cyan-500 p-2 rounded-lg shadow-[0_0_15px_rgba(6,182,212,0.6)]">
              <Cpu className="text-white" size={24} />
            </div>
            <div>
              <h1 className="text-2xl font-bold tracking-tight text-white flex items-center gap-2">
                ROADMAP <span className="text-cyan-400">2026</span>
              </h1>
              <p className="text-xs text-slate-400 font-mono tracking-widest uppercase">Escala Consciencia y Negocios</p>
            </div>
          </div>
          <div className="flex items-center gap-4">
            <button 
              onClick={handleGlobalAnalysis}
              className="hidden md:flex items-center gap-2 px-4 py-2 rounded-lg bg-gradient-to-r from-violet-600 to-indigo-600 hover:from-violet-500 hover:to-indigo-500 text-white text-xs font-bold uppercase tracking-wider shadow-lg shadow-violet-500/20 transition-all hover:scale-105 border border-violet-400/30"
            >
              <Sparkles size={14} className="animate-pulse" />
              Reporte Ejecutivo IA
            </button>
            <div className="hidden md:flex items-center gap-2 px-3 py-1 rounded-full bg-slate-800 border border-slate-700 text-xs text-emerald-400">
              <div className="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></div>
              SYSTEM ONLINE
            </div>
            <div className="text-right">
              <p className="text-xs text-slate-400">Current Date</p>
              <p className="text-sm font-mono text-cyan-400">FEB 17, 2026</p>
            </div>
          </div>
        </div>
      </header>

      <main className="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-6">
        
        {/* KPI SECTION */}
        <div className="grid grid-cols-1 md:grid-cols-4 gap-4">
          <KPICard 
            title="Avance Global" 
            value={`${processedData.globalStats.globalProgress}%`} 
            subtext="Promedio ponderado"
            icon={Activity}
            colorClass="text-cyan-400"
          />
          <KPICard 
            title="Proyectos Activos" 
            value={processedData.projects.filter(p => p.status === 'open').length} 
            subtext={`De ${processedData.globalStats.totalProjects} totales`}
            icon={Layers}
            colorClass="text-violet-400"
          />
          <KPICard 
            title="Completados" 
            value={processedData.globalStats.completedProjects} 
            subtext="Objetivos alcanzados"
            icon={CheckCircle}
            colorClass="text-emerald-400"
          />
          <KPICard 
            title="Prioridad Alta" 
            value={processedData.projects.filter(p => p.priority === 'high').length} 
            subtext="Atención requerida"
            icon={AlertTriangle}
            colorClass="text-rose-400"
          />
        </div>

        {/* MAIN DASHBOARD GRID */}
        <div className="grid grid-cols-1 lg:grid-cols-12 gap-6">
          
          {/* LEFT COLUMN: Charts & List (7 cols) */}
          <div className="lg:col-span-7 space-y-6">
            
            {/* CHARTS ROW */}
            <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
              {/* Quarter Chart */}
              <div className="bg-slate-800 border border-slate-700 rounded-xl p-5 shadow-lg">
                <h3 className="text-sm font-semibold text-slate-300 mb-4 flex items-center gap-2">
                  <BarChart2 size={16} /> Distribución Trimestral
                </h3>
                <div className="h-48">
                  <ResponsiveContainer width="100%" height="100%">
                    <BarChart data={processedData.quarterChartData}>
                      <CartesianGrid strokeDasharray="3 3" stroke="#334155" />
                      <XAxis dataKey="name" stroke="#94a3b8" fontSize={10} tickLine={false} />
                      <Tooltip 
                        contentStyle={{ backgroundColor: '#0f172a', borderColor: '#334155', color: '#f8fafc' }}
                        itemStyle={{ color: '#06b6d4' }}
                      />
                      <Bar dataKey="count" fill="#3b82f6" radius={[4, 4, 0, 0]} name="Total" />
                      <Bar dataKey="completed" fill="#10b981" radius={[4, 4, 0, 0]} name="Completados" />
                    </BarChart>
                  </ResponsiveContainer>
                </div>
              </div>

              {/* Priority Chart */}
              <div className="bg-slate-800 border border-slate-700 rounded-xl p-5 shadow-lg">
                <h3 className="text-sm font-semibold text-slate-300 mb-4 flex items-center gap-2">
                  <Target size={16} /> Distribución de Prioridad
                </h3>
                <div className="h-48">
                  <ResponsiveContainer width="100%" height="100%">
                    <PieChart>
                      <Pie
                        data={processedData.priorityChartData}
                        cx="50%"
                        cy="50%"
                        innerRadius={40}
                        outerRadius={70}
                        paddingAngle={5}
                        dataKey="value"
                      >
                        {processedData.priorityChartData.map((entry, index) => (
                          <Cell key={`cell-${index}`} fill={CHART_COLORS[index % CHART_COLORS.length]} />
                        ))}
                      </Pie>
                      <Tooltip 
                         contentStyle={{ backgroundColor: '#0f172a', borderColor: '#334155', color: '#f8fafc' }}
                      />
                      <Legend verticalAlign="bottom" height={36} iconType="circle" wrapperStyle={{ fontSize: '10px' }}/>
                    </PieChart>
                  </ResponsiveContainer>
                </div>
              </div>
            </div>

            {/* PROJECT LIST FILTERABLE */}
            <div className="bg-slate-800 border border-slate-700 rounded-xl shadow-lg overflow-hidden flex flex-col h-[500px]">
              <div className="p-4 border-b border-slate-700 flex justify-between items-center bg-slate-800/80 backdrop-blur">
                <h3 className="text-lg font-bold text-white flex items-center gap-2">
                  <Layers className="text-cyan-400" size={20} />
                  Lista de Proyectos
                </h3>
                <div className="flex gap-2">
                  <select 
                    className="bg-slate-900 border border-slate-600 text-xs rounded-md px-2 py-1 focus:ring-1 focus:ring-cyan-500 outline-none text-slate-300"
                    value={filterQuarter}
                    onChange={(e) => setFilterQuarter(e.target.value)}
                  >
                    <option value="All">Todos los Trimestres</option>
                    <option value="Q1">Q1</option>
                    <option value="Q2">Q2</option>
                    <option value="Q3">Q3</option>
                  </select>
                </div>
              </div>
              
              <div className="overflow-y-auto flex-1 p-2 space-y-2 custom-scrollbar">
                {processedData.projects.map((project) => (
                  <div 
                    key={project.id}
                    onClick={() => setSelectedProjectId(project.id)}
                    className={`
                      group p-4 rounded-lg border cursor-pointer transition-all duration-200 relative overflow-hidden
                      ${selectedProjectId === project.id 
                        ? 'bg-slate-700/60 border-cyan-500 shadow-[0_0_20px_rgba(6,182,212,0.15)]' 
                        : 'bg-slate-800 border-slate-700 hover:border-slate-500 hover:bg-slate-700/40'
                      }
                    `}
                  >
                    {selectedProjectId === project.id && (
                      <div className="absolute left-0 top-0 bottom-0 w-1 bg-cyan-500 animate-pulse"></div>
                    )}
                    
                    <div className="flex justify-between items-center mb-2">
                      <div className="flex items-center gap-2">
                         <span className={`text-[10px] font-mono px-1.5 py-0.5 rounded ${
                           project.priority === 'high' ? 'bg-rose-500/20 text-rose-400 border border-rose-500/30' :
                           project.priority === 'medium' ? 'bg-amber-500/20 text-amber-400 border border-amber-500/30' :
                           'bg-emerald-500/20 text-emerald-400 border border-emerald-500/30'
                         }`}>
                           {project.priority.toUpperCase()}
                         </span>
                         <span className="text-xs text-slate-400 font-mono">{project.id}</span>
                      </div>
                      <span className="text-xs font-bold text-slate-300">{project.progress}%</span>
                    </div>
                    
                    <h4 className={`font-medium text-sm truncate ${selectedProjectId === project.id ? 'text-cyan-300' : 'text-slate-200'}`}>
                      {project.name}
                    </h4>
                    
                    <div className="mt-3">
                      <ProgressBar 
                        percentage={project.progress} 
                        color={project.progress === 100 ? 'bg-emerald-500' : 'bg-cyan-500'} 
                      />
                    </div>
                  </div>
                ))}
              </div>
            </div>

          </div>

          {/* RIGHT COLUMN: Detail View (5 cols) */}
          <div className="lg:col-span-5">
            <div className="bg-slate-800 border border-slate-700 rounded-xl shadow-2xl h-full flex flex-col relative overflow-hidden">
               {/* TECH DECORATION */}
               <div className="absolute top-0 right-0 p-4 opacity-10 pointer-events-none">
                 <Activity size={120} />
               </div>

               {selectedProject ? (
                 <>
                   <div className="p-6 border-b border-slate-700 relative z-10 bg-slate-800/90 backdrop-blur">
                     <div className="flex justify-between items-start mb-4">
                       <div>
                         <span className="text-xs font-mono text-cyan-400 mb-1 block">PROYECTO SELECCIONADO</span>
                         <h2 className="text-xl font-bold text-white leading-tight">{selectedProject.name}</h2>
                       </div>
                       <div className="text-right">
                         <div className="inline-flex items-center justify-center w-12 h-12 rounded-full bg-slate-900 border-2 border-cyan-500 text-cyan-400 font-bold text-sm shadow-[0_0_15px_rgba(6,182,212,0.4)]">
                           {selectedProject.progress}%
                         </div>
                       </div>
                     </div>
                     
                     <div className="flex flex-col gap-2 mb-4">
                       <button 
                         onClick={() => handleProjectAnalysis(selectedProject)}
                         className="w-full bg-cyan-500/10 border border-cyan-500/50 hover:bg-cyan-500/20 text-cyan-300 text-xs py-2 px-3 rounded flex items-center justify-center gap-2 transition-all group"
                       >
                         <Shield size={14} className="group-hover:text-cyan-200" />
                         ANÁLISIS DE RIESGOS (IA)
                       </button>
                       <button 
                         onClick={() => handleGenerateTasks(selectedProject)}
                         className="w-full bg-violet-500/10 border border-violet-500/50 hover:bg-violet-500/20 text-violet-300 text-xs py-2 px-3 rounded flex items-center justify-center gap-2 transition-all group"
                       >
                         <List size={14} className="group-hover:text-violet-200" />
                         GENERAR PROTOCOLO DE TAREAS (IA)
                       </button>
                     </div>

                     <div className="grid grid-cols-2 gap-4 text-xs">
                       <div className="bg-slate-900 p-2 rounded border border-slate-700">
                         <span className="text-slate-400 block mb-1">Estado</span>
                         <span className={`font-mono ${selectedProject.status === 'closed' ? 'text-emerald-400' : 'text-amber-400'}`}>
                           {selectedProject.status.toUpperCase()}
                         </span>
                       </div>
                       <div className="bg-slate-900 p-2 rounded border border-slate-700">
                         <span className="text-slate-400 block mb-1">Trimestre</span>
                         <span className="text-slate-200 font-mono">{selectedProject.quarter}</span>
                       </div>
                     </div>
                   </div>

                   <div className="flex-1 overflow-y-auto p-4 custom-scrollbar bg-slate-900/30">
                     <div className="flex items-center gap-2 mb-4 text-slate-300 text-sm font-semibold">
                       <Terminal size={16} className="text-cyan-400" />
                       REGISTRO DE TAREAS
                     </div>

                     {selectedProject.tasks && selectedProject.tasks.length > 0 ? (
                       <div className="space-y-3">
                         {selectedProject.tasks.map((task) => (
                           <div key={task.id} className="bg-slate-800 p-3 rounded border-l-2 border-slate-600 hover:border-l-cyan-400 transition-colors">
                             <div className="flex justify-between items-start mb-1">
                               <p className="text-sm text-slate-200">{task.name}</p>
                               {task.progress === 100 ? (
                                 <CheckCircle size={14} className="text-emerald-500 mt-1" />
                               ) : (
                                 <Clock size={14} className="text-amber-500 mt-1" />
                               )}
                             </div>
                             <div className="flex justify-between items-center mt-2">
                               <span className="text-[10px] text-slate-500 font-mono">{task.id}</span>
                               <span className={`text-xs font-bold ${task.progress === 100 ? 'text-emerald-400' : 'text-amber-400'}`}>
                                 {task.progress}%
                               </span>
                             </div>
                             <div className="w-full bg-slate-900 h-1.5 rounded-full mt-1">
                               <div 
                                 className={`h-1.5 rounded-full ${task.progress === 100 ? 'bg-emerald-500' : 'bg-amber-500'}`} 
                                 style={{ width: `${task.progress}%` }}
                               ></div>
                             </div>
                           </div>
                         ))}
                       </div>
                     ) : (
                       <div className="flex flex-col items-center justify-center h-48 text-slate-500">
                         <Search size={32} className="mb-2 opacity-50" />
                         <p className="text-sm">No hay tareas detalladas registradas.</p>
                         <p className="text-xs mt-1">El avance se basa en el estado del proyecto.</p>
                       </div>
                     )}
                   </div>
                 </>
               ) : (
                 <div className="flex flex-col items-center justify-center h-full text-slate-500 p-8 text-center">
                   <div className="relative">
                     <div className="absolute inset-0 bg-cyan-500 blur-xl opacity-20 animate-pulse"></div>
                     <Activity size={64} className="relative text-cyan-500/50 mb-4" />
                   </div>
                   <h3 className="text-lg font-medium text-slate-300">Esperando Selección</h3>
                   <p className="text-sm mt-2 max-w-xs">Selecciona un proyecto del panel izquierdo para visualizar su métricas detalladas y desglose de tareas.</p>
                 </div>
               )}
            </div>
          </div>

        </div>
      </main>

      {/* FOOTER DECORATION */}
      <footer className="fixed bottom-0 w-full bg-slate-900 border-t border-slate-800 py-2 px-6 text-[10px] text-slate-600 flex justify-between uppercase tracking-widest pointer-events-none">
        <span>Secure Connection: TLS 1.3</span>
        <span>Render Time: 14ms</span>
        <span>Version 2.4.0-RC</span>
      </footer>

      <style>{`
        .custom-scrollbar::-webkit-scrollbar {
          width: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
          background: #0f172a; 
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
          background: #334155; 
          border-radius: 3px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
          background: #475569; 
        }
      `}</style>
    </div>
  );
};

export default App;
