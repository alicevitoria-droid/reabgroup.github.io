<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>REAB GRUPE - Gestão de Reabilitação</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700&display=swap');
        :root { --reab-purple: #4c1d95; --upe-red: #cc0000; }
        body { font-family: 'Inter', sans-serif; background-color: #f8fafc; color: #1e293b; }
        .sidebar { background: linear-gradient(180deg, #1e1b4b 0%, #2e1065 100%); }
        .glass-panel { background: white; border-radius: 1rem; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1); border: 1px solid #e2e8f0; }
        .input-field { background: #ffffff; border: 1px solid #cbd5e1; border-radius: 0.5rem; padding: 8px 12px; width: 100%; font-size: 0.875rem; transition: all 0.2s; }
        .input-field:focus { border-color: var(--reab-purple); outline: none; ring: 2px solid rgba(76, 29, 149, 0.1); }
        .sidebar-btn { display: flex; align-items: center; gap: 12px; padding: 12px 16px; border-radius: 12px; font-size: 0.875rem; width: 100%; color: #cbd5e1; transition: all 0.2s; }
        .sidebar-btn:hover { background: rgba(255,255,255,0.1); color: white; }
        .active-tab { background: white !important; color: #1e1b4b !important; font-weight: 600; }
        .section-title { border-left: 4px solid var(--upe-red); padding-left: 10px; font-weight: 700; color: #334155; margin-bottom: 1.5rem; text-transform: uppercase; font-size: 0.75rem; letter-spacing: 0.05em; display: flex; align-items: center; gap: 8px; }
        table { width: 100%; border-collapse: collapse; }
        th { background: #f1f5f9; text-align: left; padding: 10px; font-size: 0.7rem; text-transform: uppercase; color: #64748b; border-bottom: 2px solid #e2e8f0; }
        td { padding: 8px; border-bottom: 1px solid #f1f5f9; }
        .badge-label { font-size: 10px; font-weight: 800; color: #94a3b8; margin-bottom: 4px; display: block; }
    </style>
</head>
<body class="flex h-screen overflow-hidden">

    <!-- Sidebar -->
    <aside class="w-64 sidebar p-6 flex flex-col text-white shrink-0">
        <div class="mb-10 text-center">
            <div class="bg-white p-2 rounded-xl mb-3 inline-block shadow-lg">
                <img src="https://lh3.googleusercontent.com/d/1X_mDqA7f_V5TzX0g_v_uX6L4j_m9mP_k" alt="Logo" class="h-12 w-auto">
            </div>
            <h1 class="text-lg font-bold tracking-tight">REAB GRUPE</h1>
            <p class="text-[9px] text-purple-300 font-semibold tracking-widest uppercase">UPE - PETROLINA</p>
        </div>

        <nav class="space-y-1 flex-1">
            <button onclick="switchTab('pacientes')" id="btn-pacientes" class="sidebar-btn active-tab"><i class="fas fa-users"></i> Pacientes</button>
            <button onclick="switchTab('avaliacao')" id="btn-avaliacao" class="sidebar-btn"><i class="fas fa-clipboard-check"></i> Avaliação Inicial</button>
            <button onclick="switchTab('evolucao')" id="btn-evolucao" class="sidebar-btn"><i class="fas fa-heart-pulse"></i> Evolução Diária</button>
        </nav>

        <div id="auth-status" class="mt-auto p-3 bg-white/5 rounded-lg text-[10px] flex items-center gap-2">
            <div class="w-2 h-2 rounded-full bg-amber-500 animate-pulse"></div> Conectando...
        </div>
    </aside>

    <!-- Main Content -->
    <main class="flex-1 overflow-y-auto p-8">
        
        <!-- ABA: PACIENTES -->
        <section id="tab-pacientes" class="tab-content">
            <div class="flex justify-between items-center mb-8">
                <div>
                    <h2 class="text-2xl font-bold text-slate-800">Prontuários Ativos</h2>
                    <p class="text-sm text-slate-500">Gestão centralizada de pacientes REAB</p>
                </div>
                <button onclick="openModal('modal-paciente')" class="bg-indigo-600 hover:bg-indigo-700 text-white px-6 py-2.5 rounded-xl font-bold text-sm shadow-md transition-all flex items-center gap-2">
                    <i class="fas fa-user-plus"></i> Novo Cadastro
                </button>
            </div>
            <div id="grid-pacientes" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- ABA: AVALIAÇÃO INICIAL -->
        <section id="tab-avaliacao" class="tab-content hidden">
            <div class="glass-panel p-6 mb-8 flex justify-between items-center bg-white border-l-4 border-indigo-600">
                <div>
                    <h2 class="text-xl font-bold text-slate-800">Protocolo de Avaliação Inicial</h2>
                    <p class="text-xs text-slate-400">Preencha os dados clínicos e testes funcionais</p>
                </div>
                <div class="w-72">
                    <span class="badge-label">SELECIONAR PACIENTE</span>
                    <select id="sel-pac-av" class="input-field font-bold text-indigo-700 border-indigo-200"></select>
                </div>
            </div>

            <div class="grid grid-cols-1 xl:grid-cols-2 gap-8">
                <!-- Parte Clínica -->
                <div class="space-y-6">
                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-capsules text-indigo-500"></i> Clínica e Terapêutica</div>
                        
                        <div class="mb-4">
                            <span class="badge-label">MEDICAÇÕES EM USO</span>
                            <textarea id="av-meds" class="input-field h-24" placeholder="Liste as medicações e dosagens..."></textarea>
                        </div>

                        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-4">
                            <div>
                                <span class="badge-label">DIAGNÓSTICO ETIOLÓGICO</span>
                                <input type="text" id="av-etio" class="input-field" placeholder="Ex: ICC Isquêmica">
                            </div>
                            <div>
                                <span class="badge-label">CLASSIFICAÇÃO NYHA</span>
                                <select id="av-nyha" class="input-field">
                                    <option>Classe I</option>
                                    <option>Classe II</option>
                                    <option>Classe III</option>
                                    <option>Classe IV</option>
                                </select>
                            </div>
                        </div>

                        <div>
                            <span class="badge-label">ANAMNESE / HISTÓRIA CLÍNICA</span>
                            <textarea id="av-historia" class="input-field h-32" placeholder="Descreva o histórico do paciente..."></textarea>
                        </div>
                    </div>

                    <!-- SPPB Detalhado -->
                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-walking text-indigo-500"></i> Protocolo SPPB</div>
                        <div class="grid grid-cols-3 gap-4">
                            <div class="bg-slate-50 p-3 rounded-lg border border-slate-100">
                                <span class="badge-label">EQUILÍBRIO</span>
                                <input type="number" id="av-sppb-equi" class="input-field text-center font-bold" placeholder="0-4">
                            </div>
                            <div class="bg-slate-50 p-3 rounded-lg border border-slate-100">
                                <span class="badge-label">VELOC. MARCHA</span>
                                <input type="number" id="av-sppb-vel" class="input-field text-center font-bold" placeholder="0-4">
                            </div>
                            <div class="bg-slate-50 p-3 rounded-lg border border-slate-100">
                                <span class="badge-label">SENTA/LEVANTA</span>
                                <input type="number" id="av-sppb-lev" class="input-field text-center font-bold" placeholder="0-4">
                            </div>
                        </div>
                        <div class="mt-4 p-3 bg-indigo-50 rounded-lg flex justify-between items-center">
                            <span class="text-xs font-bold text-indigo-800">PONTUAÇÃO TOTAL SPPB:</span>
                            <span id="av-sppb-total" class="text-lg font-black text-indigo-700">0</span>
                        </div>
                    </div>
                </div>

                <!-- Testes Funcionais -->
                <div class="space-y-6">
                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-stopwatch text-indigo-500"></i> Teste de Caminhada de 6 Minutos</div>
                        <div class="flex gap-4 items-end">
                            <div class="flex-1">
                                <span class="badge-label">DISTÂNCIA PERCORRIDA (m)</span>
                                <input type="number" id="av-tc6m-valor" class="input-field h-12 text-lg font-bold" placeholder="0.00">
                            </div>
                            <div class="w-1/2">
                                <span class="badge-label">CLASSIFICAÇÃO FUNCIONAL</span>
                                <input type="text" id="av-tc6m-class" class="input-field h-12" placeholder="Ex: Moderada">
                            </div>
                        </div>
                    </div>

                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-lungs text-indigo-500"></i> Força Muscular Respiratória (Manovacuometria)</div>
                        <div class="grid grid-cols-2 gap-6">
                            <div class="relative">
                                <span class="badge-label">PI (Inspiratória)</span>
                                <div class="flex items-center">
                                    <input type="number" id="av-pi" class="input-field h-12 text-center font-bold text-blue-600 border-blue-200" placeholder="cmH2O">
                                </div>
                            </div>
                            <div class="relative">
                                <span class="badge-label">PE (Exspiratória)</span>
                                <div class="flex items-center">
                                    <input type="number" id="av-pe" class="input-field h-12 text-center font-bold text-red-600 border-red-200" placeholder="cmH2O">
                                </div>
                            </div>
                        </div>
                    </div>

                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-chart-line text-indigo-500"></i> Outras Mensurações</div>
                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <span class="badge-label">LUS SCORE (ECO Pulmonar)</span>
                                <input type="number" id="av-lus" class="input-field" placeholder="Pontuação total">
                            </div>
                            <div>
                                <span class="badge-label">FRAQUEZA MUSCULAR?</span>
                                <div class="flex gap-4 mt-2">
                                    <label class="text-xs flex items-center gap-1"><input type="radio" name="av-fraqueza" value="sim"> Sim</label>
                                    <label class="text-xs flex items-center gap-1"><input type="radio" name="av-fraqueza" value="nao"> Não</label>
                                </div>
                            </div>
                        </div>
                    </div>

                    <button onclick="salvarAvaliacao()" class="w-full bg-emerald-600 hover:bg-emerald-700 text-white py-4 rounded-xl font-bold shadow-xl transition-all flex items-center justify-center gap-2">
                        <i class="fas fa-save"></i> SALVAR AVALIAÇÃO INICIAL NA NUVEM
                    </button>
                </div>
            </div>
        </section>

        <!-- ABA: EVOLUÇÃO DIÁRIA -->
        <section id="tab-evolucao" class="tab-content hidden">
            <div class="glass-panel p-6 mb-8 flex justify-between items-center bg-white border-l-4 border-amber-500">
                <div class="w-1/3">
                    <span class="badge-label">PACIENTE EM ATENDIMENTO</span>
                    <select id="sel-pac-ev" class="input-field font-bold text-amber-700 border-amber-200"></select>
                </div>
                <div class="flex gap-4">
                    <div class="text-right">
                        <span class="badge-label">DATA DA SESSÃO</span>
                        <span class="text-sm font-bold text-slate-600" id="data-atual"></span>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-8">
                <div class="lg:col-span-2 space-y-6">
                    <!-- Resistidos -->
                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-dumbbell text-amber-500"></i> Exercícios Resistidos</div>
                        <div class="overflow-x-auto">
                            <table>
                                <thead>
                                    <tr>
                                        <th class="w-1/2">Exercício</th>
                                        <th>Carga (kg)</th>
                                        <th>OMNI</th>
                                        <th>Série/Rep</th>
                                    </tr>
                                </thead>
                                <tbody id="lista-resistidos">
                                    <tr>
                                        <td><input type="text" placeholder="Ex: Leg Press" class="input-field py-1"></td>
                                        <td><input type="text" class="input-field py-1 w-20 text-center"></td>
                                        <td><input type="number" class="input-field py-1 w-16 text-center"></td>
                                        <td><input type="text" placeholder="3x10" class="input-field py-1 w-24 text-center"></td>
                                    </tr>
                                </tbody>
                            </table>
                        </div>
                        <button onclick="addLinhaResistido()" class="mt-4 text-xs font-bold text-amber-600 hover:text-amber-700 flex items-center gap-1">
                            <i class="fas fa-plus-circle"></i> ADICIONAR EXERCÍCIO
                        </button>
                    </div>

                    <!-- Respiratórios -->
                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-mask-ventilator text-amber-500"></i> Condicionamento Respiratório</div>
                        <div class="grid grid-cols-2 gap-4">
                            <div>
                                <span class="badge-label">TÉCNICA / DISPOSITIVO</span>
                                <input type="text" id="ev-resp-tipo" class="input-field" placeholder="Ex: PowerBreathe">
                            </div>
                            <div>
                                <span class="badge-label">CARGA / VOLUME / SÉRIES</span>
                                <input type="text" id="ev-resp-carga" class="input-field" placeholder="Ex: 30cmH2O - 3x15">
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Lado: Observações e Ação -->
                <div class="space-y-6">
                    <div class="glass-panel p-6">
                        <div class="section-title"><i class="fas fa-comment-medical text-amber-500"></i> Observações da Sessão</div>
                        <textarea id="ev-obs" class="input-field h-64" placeholder="Descreva intercorrências, sinais vitais anormais ou progressão notável..."></textarea>
                    </div>
                    <button onclick="salvarEvolucao()" class="w-full bg-amber-600 hover:bg-amber-700 text-white py-5 rounded-2xl font-bold shadow-xl transition-all transform hover:-translate-y-1">
                        FINALIZAR E REGISTRAR SESSÃO
                    </button>
                </div>
            </div>
        </section>

    </main>

    <!-- Modal Paciente -->
    <div id="modal-paciente" class="hidden fixed inset-0 bg-slate-900/60 backdrop-blur-sm z-50 flex items-center justify-center p-4">
        <div class="bg-white w-full max-w-lg rounded-3xl p-8 shadow-2xl border border-white/20">
            <h3 class="text-2xl font-black text-slate-800 mb-6 flex items-center gap-3">
                <i class="fas fa-id-card-clip text-indigo-600"></i> Novo Paciente
            </h3>
            <div class="space-y-5">
                <div>
                    <span class="badge-label">NOME COMPLETO</span>
                    <input type="text" id="p-nome" class="input-field py-3 font-semibold">
                </div>
                <div class="grid grid-cols-2 gap-4">
                    <div>
                        <span class="badge-label">IDADE</span>
                        <input type="number" id="p-idade" class="input-field">
                    </div>
                    <div>
                        <span class="badge-label">SEXO</span>
                        <select id="p-sexo" class="input-field">
                            <option value="M">Masculino</option>
                            <option value="F">Feminino</option>
                        </select>
                    </div>
                </div>
                <div>
                    <span class="badge-label">NÚMERO DO PRONTUÁRIO (UPE)</span>
                    <input type="text" id="p-pront" class="input-field py-3 font-mono">
                </div>
            </div>
            <div class="flex gap-3 mt-10">
                <button onclick="closeModal('modal-paciente')" class="flex-1 bg-slate-100 hover:bg-slate-200 text-slate-600 py-3 rounded-xl font-bold transition-all">Cancelar</button>
                <button onclick="apiCadastrarPaciente()" class="flex-1 bg-indigo-700 hover:bg-indigo-800 text-white py-3 rounded-xl font-bold shadow-lg shadow-indigo-200 transition-all">Cadastrar</button>
            </div>
        </div>
    </div>

    <!-- Scripts de Lógica e Nuvem -->
    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
        import { getFirestore, collection, addDoc, onSnapshot, serverTimestamp, doc, setDoc } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";
        import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";

        const firebaseConfig = JSON.parse(__firebase_config);
        const app = initializeApp(firebaseConfig);
        const auth = getAuth(app);
        const db = getFirestore(app);
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'reab-v5-pro';

        let user = null;
        let pacientes = [];

        // Inicialização Data
        document.getElementById('data-atual').innerText = new Date().toLocaleDateString('pt-BR');

        // Auth Flow
        const initAuth = async () => {
            if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                await signInWithCustomToken(auth, __initial_auth_token);
            } else {
                await signInAnonymously(auth);
            }
        };
        initAuth();

        onAuthStateChanged(auth, (u) => {
            if(u) {
                user = u;
                document.getElementById('auth-status').innerHTML = '<div class="w-2 h-2 rounded-full bg-emerald-500"></div> Nuvem Sincronizada';
                vincularFirestore();
            }
        });

        function vincularFirestore() {
            const col = collection(db, 'artifacts', appId, 'public', 'data', 'pacientes');
            onSnapshot(col, (snap) => {
                pacientes = snap.docs.map(d => ({ id: d.id, ...d.data() }));
                renderPacientes();
                updateSelects();
            }, (err) => console.error(err));
        }

        // Funções de Negócio
        window.apiCadastrarPaciente = async () => {
            const nome = document.getElementById('p-nome').value;
            if(!nome) return;
            const data = {
                nome,
                idade: document.getElementById('p-idade').value,
                sexo: document.getElementById('p-sexo').value,
                prontuario: document.getElementById('p-pront').value,
                timestamp: serverTimestamp()
            };
            await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'pacientes'), data);
            closeModal('modal-paciente');
        };

        window.salvarAvaliacao = async () => {
            const pacId = document.getElementById('sel-pac-av').value;
            if(!pacId) return alert("Selecione um paciente!");

            const data = {
                pacienteId: pacId,
                tipo: 'AVALIAÇÃO_INICIAL',
                medicações: document.getElementById('av-meds').value,
                etiologia: document.getElementById('av-etio').value,
                nyha: document.getElementById('av-nyha').value,
                anamnese: document.getElementById('av-historia').value,
                sppb: {
                    equilibrio: document.getElementById('av-sppb-equi').value,
                    velocidade: document.getElementById('av-sppb-vel').value,
                    sentarLevantar: document.getElementById('av-sppb-lev').value
                },
                tc6m: {
                    valor: document.getElementById('av-tc6m-valor').value,
                    classificacao: document.getElementById('av-tc6m-class').value
                },
                manovacuometria: {
                    pi: document.getElementById('av-pi').value,
                    pe: document.getElementById('av-pe').value
                },
                lusScore: document.getElementById('av-lus').value,
                timestamp: serverTimestamp()
            };

            await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'avaliacoes'), data);
            alert("Avaliação salva com sucesso!");
        };

        window.salvarEvolucao = async () => {
            const pacId = document.getElementById('sel-pac-ev').value;
            if(!pacId) return alert("Selecione um paciente!");

            const resistidos = [];
            document.querySelectorAll('#lista-resistidos tr').forEach(tr => {
                const inputs = tr.querySelectorAll('input');
                if(inputs[0].value) resistidos.push({
                    nome: inputs[0].value, carga: inputs[1].value, omni: inputs[2].value, serie: inputs[3].value
                });
            });

            const data = {
                pacienteId: pacId,
                tipo: 'EVOLUÇÃO_DIÁRIA',
                resistidos,
                respiratorio: {
                    tipo: document.getElementById('ev-resp-tipo').value,
                    carga: document.getElementById('ev-resp-carga').value
                },
                obs: document.getElementById('ev-obs').value,
                timestamp: serverTimestamp()
            };

            await addDoc(collection(db, 'artifacts', appId, 'public', 'data', 'evolucoes'), data);
            alert("Evolução registrada!");
        };

        // UI Helpers
        window.renderPacientes = () => {
            const grid = document.getElementById('grid-pacientes');
            grid.innerHTML = pacientes.map(p => `
                <div class="glass-panel p-6 border-t-4 border-indigo-900 hover:shadow-xl transition-all">
                    <div class="flex justify-between items-start mb-4">
                        <div>
                            <h4 class="font-bold text-slate-800 text-lg">${p.nome}</h4>
                            <span class="text-[10px] font-mono text-slate-400">ID: ${p.prontuario}</span>
                        </div>
                        <span class="text-[10px] bg-indigo-100 text-indigo-700 px-2 py-1 rounded font-bold uppercase">${p.sexo}</span>
                    </div>
                    <p class="text-xs text-slate-500 mb-6">${p.idade} anos • Hospitalar REAB</p>
                    <div class="flex gap-2">
                        <button onclick="iniciarEvolucao('${p.id}')" class="flex-1 bg-amber-50 text-amber-700 py-2 rounded-lg text-[10px] font-bold border border-amber-100 hover:bg-amber-100 transition">EVOLUÇÃO</button>
                        <button onclick="iniciarAvaliacao('${p.id}')" class="flex-1 bg-indigo-50 text-indigo-700 py-2 rounded-lg text-[10px] font-bold border border-indigo-100 hover:bg-indigo-100 transition">AVALIAÇÃO</button>
                    </div>
                </div>
            `).join('');
        };

        window.updateSelects = () => {
            const opts = '<option value="">Selecione o Paciente...</option>' + pacientes.map(p => `<option value="${p.id}">${p.nome}</option>`).join('');
            document.getElementById('sel-pac-av').innerHTML = opts;
            document.getElementById('sel-pac-ev').innerHTML = opts;
        };

        window.iniciarEvolucao = (id) => {
            switchTab('evolucao');
            document.getElementById('sel-pac-ev').value = id;
        };

        window.iniciarAvaliacao = (id) => {
            switchTab('avaliacao');
            document.getElementById('sel-pac-av').value = id;
        };

        window.addLinhaResistido = () => {
            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td><input type="text" placeholder="Novo Exercício" class="input-field py-1"></td>
                <td><input type="text" class="input-field py-1 w-20 text-center"></td>
                <td><input type="number" class="input-field py-1 w-16 text-center"></td>
                <td><input type="text" placeholder="3x10" class="input-field py-1 w-24 text-center"></td>
            `;
            document.getElementById('lista-resistidos').appendChild(tr);
        };

        window.switchTab = (tab) => {
            document.querySelectorAll('.tab-content').forEach(c => c.classList.add('hidden'));
            document.querySelectorAll('.sidebar-btn').forEach(b => b.classList.remove('active-tab'));
            document.getElementById('tab-' + tab).classList.remove('hidden');
            document.getElementById('btn-' + tab).classList.add('active-tab');
        };

        window.openModal = (id) => document.getElementById(id).classList.remove('hidden');
        window.closeModal = (id) => document.getElementById(id).classList.add('hidden');

        // Cálculo Automático SPPB
        ['av-sppb-equi', 'av-sppb-vel', 'av-sppb-lev'].forEach(id => {
            document.getElementById(id).addEventListener('input', () => {
                const e = parseInt(document.getElementById('av-sppb-equi').value) || 0;
                const v = parseInt(document.getElementById('av-sppb-vel').value) || 0;
                const l = parseInt(document.getElementById('av-sppb-lev').value) || 0;
                document.getElementById('av-sppb-total').innerText = e + v + l;
            });
        });
    </script>
</body>
</html>
