<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Inscrição de Novos Alunos | Academia de Música Ebenézer</title>
  <meta name="description" content="Formulário de inscrição para novos alunos da Academia de Música Ebenézer." />
  <style>
    :root{
      --bg:#0b1220;
      --card:#0f1b33;
      --card2:#0c162c;
      --text:#eaf0ff;
      --muted:#a8b4d6;
      --accent:#66e3c4;
      --accent2:#7aa8ff;
      --danger:#ff6b6b;
      --ok:#57d26c;
      --shadow: 0 12px 40px rgba(0,0,0,.35);
      --radius: 18px;
      --radius2: 14px;
      --max: 1100px;
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial, "Noto Sans", "Helvetica Neue", sans-serif;
      color:var(--text);
      background:
        radial-gradient(1200px 600px at 10% 10%, rgba(122,168,255,.22), transparent 60%),
        radial-gradient(900px 500px at 90% 20%, rgba(102,227,196,.18), transparent 55%),
        radial-gradient(800px 500px at 30% 90%, rgba(102,227,196,.10), transparent 55%),
        linear-gradient(180deg, #070c16 0%, var(--bg) 40%, #060a12 100%);
      line-height:1.45;
    }

    a{color:inherit}

    .wrap{max-width:var(--max); margin:0 auto; padding:28px 18px 70px}

    header{
      display:flex;
      align-items:flex-start;
      justify-content:space-between;
      gap:18px;
      margin: 8px 0 22px;
    }

    .brand{
      display:flex;
      align-items:center;
      gap:14px;
    }

    .logo{
      width:52px; height:52px;
      border-radius:16px;
      background:
        radial-gradient(circle at 30% 30%, rgba(255,255,255,.22), transparent 55%),
        linear-gradient(135deg, rgba(102,227,196,.9), rgba(122,168,255,.9));
      box-shadow: var(--shadow);
      display:grid;
      place-items:center;
      position:relative;
      overflow:hidden;
    }

    .logo svg{opacity:.92}

    .title h1{margin:0; font-size: clamp(22px, 3vw, 32px); letter-spacing:.2px}
    .title p{margin:6px 0 0; color:var(--muted); max-width: 58ch}

    .pill{
      display:inline-flex;
      align-items:center;
      gap:8px;
      padding:10px 12px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(15,27,51,.45);
      border-radius: 999px;
      color: var(--muted);
      font-size: 13px;
      white-space: nowrap;
      backdrop-filter: blur(8px);
    }

    .grid{
      display:grid;
      grid-template-columns: 1.1fr .9fr;
      gap:18px;
      align-items:start;
      margin-top: 18px;
    }

    @media (max-width: 960px){
      .grid{grid-template-columns: 1fr;}
      header{flex-direction:column;}
      .pill{align-self:flex-start}
    }

    .card{
      background: linear-gradient(180deg, rgba(15,27,51,.86), rgba(12,22,44,.86));
      border: 1px solid rgba(255,255,255,.10);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      overflow:hidden;
    }

    .card .head{
      padding: 18px 18px 0;
    }

    .card .head h2{margin:0; font-size:18px}
    .card .head p{margin:7px 0 0; color:var(--muted); font-size:14px}

    .card .body{padding: 18px}

    .two{display:grid; grid-template-columns: 1fr 1fr; gap:12px}
    @media (max-width: 560px){.two{grid-template-columns:1fr}}

    label{display:block; font-size:13px; color:var(--muted); margin: 0 0 6px}

    input, select, textarea{
      width:100%;
      padding: 12px 12px;
      border-radius: 12px;
      border:1px solid rgba(255,255,255,.14);
      background: rgba(8,12,22,.55);
      color: var(--text);
      outline:none;
      transition: border .15s ease, transform .06s ease;
    }

    input:focus, select:focus, textarea:focus{border-color: rgba(102,227,196,.6)}
    input:active, select:active, textarea:active{transform: translateY(1px)}

    textarea{min-height: 105px; resize: vertical}

    .hint{font-size:12px; color: var(--muted); margin-top:6px}

    .row{margin-bottom: 12px}

    .check{
      display:flex; gap:10px; align-items:flex-start;
      padding: 12px;
      border:1px solid rgba(255,255,255,.10);
      border-radius: 12px;
      background: rgba(8,12,22,.35);
    }

    .check input{width:18px; height:18px; margin-top:2px}
    .check p{margin:0; color: var(--muted); font-size: 13px}

    .actions{
      display:flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 14px;
    }

    .btn{
      border: none;
      cursor:pointer;
      padding: 12px 14px;
      border-radius: 14px;
      font-weight: 650;
      letter-spacing:.2px;
      color: #071019;
      background: linear-gradient(135deg, var(--accent), var(--accent2));
      box-shadow: 0 10px 26px rgba(102,227,196,.16);
      transition: transform .07s ease, filter .12s ease;
    }

    .btn:hover{filter: brightness(1.05)}
    .btn:active{transform: translateY(1px)}

    .btn.secondary{
      background: rgba(255,255,255,.08);
      color: var(--text);
      border:1px solid rgba(255,255,255,.14);
      box-shadow:none;
      font-weight:600;
    }

    .badge{
      display:inline-flex;
      align-items:center;
      gap:8px;
      padding: 10px 12px;
      border-radius: 12px;
      border:1px solid rgba(255,255,255,.12);
      background: rgba(8,12,22,.40);
      color: var(--muted);
      font-size: 13px;
    }

    .status{
      margin-top: 12px;
      padding: 12px;
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,.12);
      background: rgba(8,12,22,.35);
      color: var(--muted);
      display:none;
    }

    .status.ok{border-color: rgba(87,210,108,.35); color: #c9f7d1; display:block}
    .status.err{border-color: rgba(255,107,107,.45); color: #ffd3d3; display:block}

    .info{
      display:grid;
      gap: 12px;
    }

    .mini{
      background: rgba(8,12,22,.35);
      border:1px solid rgba(255,255,255,.10);
      border-radius: var(--radius);
      padding: 16px;
    }

    .mini h3{margin:0 0 8px; font-size: 16px}
    .mini p{margin: 0; color: var(--muted); font-size: 14px}

    .list{margin: 10px 0 0; padding:0 0 0 18px; color: var(--muted)}
    .list li{margin: 7px 0}

    .admin{
      display:none;
      margin-top: 14px;
      padding-top: 14px;
      border-top: 1px solid rgba(255,255,255,.10);
    }

    table{
      width:100%;
      border-collapse: collapse;
      font-size: 13px;
      color: var(--muted);
    }

    th, td{
      padding: 10px 8px;
      border-bottom: 1px solid rgba(255,255,255,.08);
      vertical-align: top;
      text-align:left;
    }

    th{color: #dfe8ff}

    .footer{
      margin-top: 18px;
      color: var(--muted);
      font-size: 12px;
      text-align:center;
    }

    .kbd{
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      font-size: 12px;
      padding: 2px 6px;
      border-radius: 8px;
      border: 1px solid rgba(255,255,255,.14);
      background: rgba(255,255,255,.06);
      color: #dfe8ff;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="brand">
        <div class="logo" aria-hidden="true">
          <svg width="28" height="28" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
            <path d="M9 18V6.5C9 5.12 10.12 4 11.5 4H12C13.1 4 14 4.9 14 6V18" stroke="white" stroke-width="1.7" stroke-linecap="round"/>
            <path d="M6 10H9" stroke="white" stroke-width="1.7" stroke-linecap="round"/>
            <path d="M6 14H9" stroke="white" stroke-width="1.7" stroke-linecap="round"/>
            <path d="M14 9.5C15.5 9 17.5 9.5 18 11C18.5 12.5 17.5 13.8 16.2 14.6C15.4 15.1 14.6 15.5 14 15.8" stroke="white" stroke-width="1.7" stroke-linecap="round"/>
          </svg>
        </div>
        <div class="title">
          <h1>Academia de Música Ebenézer</h1>
          <p>Inscrição de novos alunos — preencha os dados e nós entraremos em contato para confirmar matrícula, horários e valores.</p>
        </div>
      </div>
      <div class="pill" title="Dica">
        <span>📌</span>
        <span>Envio rápido • Leva menos de 2 minutos</span>
      </div>
    </header>

    <div class="grid">
      <section class="card" aria-label="Formulário de inscrição">
        <div class="head">
          <h2>Formulário de inscrição</h2>
          <p>Informações básicas para iniciarmos seu cadastro.</p>
        </div>
        <div class="body">
          <form id="form">
            <div class="two">
              <div class="row">
                <label for="nome">Nome do aluno *</label>
                <input id="nome" name="nome" autocomplete="name" required placeholder="Ex.: Maria Silva" />
              </div>
              <div class="row">
                <label for="idade">Idade *</label>
                <input id="idade" name="idade" type="number" min="1" max="120" required placeholder="Ex.: 12" />
              </div>
            </div>

            <div class="two">
              <div class="row">
                <label for="responsavel">Responsável (se menor de 18)</label>
                <input id="responsavel" name="responsavel" autocomplete="name" placeholder="Ex.: João Silva" />
              </div>
              <div class="row">
                <label for="whats">WhatsApp *</label>
                <input id="whats" name="whats" inputmode="tel" required placeholder="Ex.: (85) 9xxxx-xxxx" />
                <div class="hint">Dica: inclua DDD.</div>
              </div>
            </div>

            <div class="two">
              <div class="row">
                <label for="email">E-mail</label>
                <input id="email" name="email" type="email" autocomplete="email" placeholder="Ex.: aluno@email.com" />
              </div>
              <div class="row">
                <label for="cidade">Cidade/Bairro</label>
                <input id="cidade" name="cidade" placeholder="Ex.: Messejana, Fortaleza" />
              </div>
            </div>

            <div class="two">
              <div class="row">
                <label for="curso">Instrumento/Curso *</label>
                <select id="curso" name="curso" required>
                  <option value="" selected disabled>Selecione…</option>
                  <option>Violão</option>
                  <option>Guitarra</option>
                  <option>Baixo</option>
                  <option>Teclado/Piano</option>
                  <option>Bateria</option>
                  <option>Canto</option>
                  <option>Teoria Musical</option>
                  <option>Musicalização Infantil</option>
                  <option>Outro</option>
                </select>
              </div>
              <div class="row">
                <label for="nivel">Nível *</label>
                <select id="nivel" name="nivel" required>
                  <option value="" selected disabled>Selecione…</option>
                  <option>Iniciante</option>
                  <option>Intermediário</option>
                  <option>Avançado</option>
                  <option>Não sei / Quero avaliação</option>
                </select>
              </div>
            </div>

            <div class="two">
              <div class="row">
                <label for="turno">Turno preferido *</label>
                <select id="turno" name="turno" required>
                  <option value="" selected disabled>Selecione…</option>
                  <option>Manhã</option>
                  <option>Tarde</option>
                  <option>Noite</option>
                  <option>Indiferente</option>
                </select>
              </div>
              <div class="row">
                <label for="dias">Dias disponíveis *</label>
                <select id="dias" name="dias" required>
                  <option value="" selected disabled>Selecione…</option>
                  <option>Segunda a Sexta</option>
                  <option>Sábados</option>
                  <option>Segunda/Quarta/Sexta</option>
                  <option>Terça/Quinta</option>
                  <option>Somente 1 dia na semana</option>
                  <option>Indiferente</option>
                </select>
              </div>
            </div>

            <div class="row">
              <label for="objetivo">Objetivo do aluno</label>
              <select id="objetivo" name="objetivo">
                <option value="" selected>Selecione…</option>
                <option>Hobby / Lazer</option>
                <option>Ministério de louvor</option>
                <option>Profissionalização</option>
                <option>Preparação para prova/audição</option>
                <option>Outro</option>
              </select>
            </div>

            <div class="row">
              <label for="obs">Observações</label>
              <textarea id="obs" name="obs" placeholder="Ex.: já toca um pouco, tem instrumento próprio, restrição de horário, etc."></textarea>
            </div>

            <div class="check">
              <input id="lgpd" type="checkbox" required />
              <div>
                <p><strong>Consentimento (LGPD) *</strong><br>
                  Autorizo o uso dos meus dados para contato e organização da matrícula na Academia de Música Ebenézer.
                </p>
                <p class="hint" style="margin-top:8px">Se preferir, você pode solicitar remoção dos dados a qualquer momento.</p>
              </div>
            </div>

            <div class="actions">
              <button class="btn" type="submit">Enviar inscrição</button>
              <button class="btn secondary" type="button" id="btnLimpar">Limpar</button>
            </div>

            <div id="status" class="status" role="status" aria-live="polite"></div>
          </form>
        </div>
      </section>

      <aside class="info" aria-label="Informações">
        <div class="card">
          <div class="head">
            <h2>Como funciona</h2>
            <p>Após o envio, nossa equipe confirma disponibilidade e orienta os próximos passos.</p>
          </div>
          <div class="body">
            <div class="mini">
              <h3>✅ Próximos passos</h3>
              <ul class="list">
                <li>Recebemos sua inscrição</li>
                <li>Entramos em contato pelo WhatsApp</li>
                <li>Definimos horários/planos</li>
                <li>Agendamos aula experimental (se desejar)</li>
              </ul>
            </div>

            <div class="mini">
              <h3>⏱️ Tempo de resposta</h3>
              <p>Normalmente retornamos em até <strong>24 horas úteis</strong>.</p>
            </div>

            <div class="mini">
              <h3>📍 Contato e redes</h3>
              <p>Edite abaixo com seus dados oficiais:</p>
              <ul class="list" style="margin-top:8px">
                <li>WhatsApp: <span class="kbd" id="contatoWhats">(85) 9xxxx-xxxx</span></li>
                <li>Instagram: <span class="kbd" id="contatoInsta">@academiaebenezer</span></li>
                <li>Endereço: <span class="kbd" id="contatoEnd">(coloque aqui)</span></li>
              </ul>
              <div class="hint" style="margin-top:10px">Você pode personalizar esses textos direto no arquivo (procure por <span class="kbd">contatoWhats</span>, <span class="kbd">contatoInsta</span>, <span class="kbd">contatoEnd</span>).</div>
            </div>

            <div class="admin" id="admin">
              <div class="mini">
                <h3>🛠️ Área administrativa (local)</h3>
                <p>Este modo mostra inscrições armazenadas <strong>no navegador</strong> (localStorage). Ideal para testes. Para uso real, conecte a um Google Forms/Sheets, Firebase ou backend.</p>
                <div class="actions" style="margin-top:12px">
                  <button class="btn secondary" type="button" id="btnExport">Exportar CSV</button>
                  <button class="btn secondary" type="button" id="btnApagar">Apagar registros</button>
                </div>
                <div style="overflow:auto; margin-top:10px">
                  <table id="tabela">
                    <thead>
                      <tr>
                        <th>Data</th>
                        <th>Aluno</th>
                        <th>Curso</th>
                        <th>Nível</th>
                        <th>WhatsApp</th>
                        <th>Turno</th>
                      </tr>
                    </thead>
                    <tbody></tbody>
                  </table>
                </div>
                <p class="hint" style="margin-top:10px">Para abrir a área admin, acesse com <span class="kbd">?admin=1</span> no final do endereço.</p>
              </div>
            </div>
          </div>
        </div>

        <div class="footer">
          © <span id="year"></span> Academia de Música Ebenézer • Página de inscrição
        </div>
      </aside>
    </div>
  </div>

  <script>
    const $ = (s) => document.querySelector(s);
    const form = $('#form');
    const statusEl = $('#status');

    const STORAGE_KEY = 'ebenezer_inscricoes_v1';

    function nowISO(){
      const d = new Date();
      return d.toISOString();
    }

    function fmtDate(iso){
      try{
        const d = new Date(iso);
        return d.toLocaleString('pt-BR', { dateStyle: 'short', timeStyle: 'short' });
      }catch{ return iso; }
    }

    function onlyDigits(s){
      return (s || '').replace(/\D+/g,'');
    }

    function isValidEmail(s){
      if(!s) return true;
      return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(String(s).trim());
    }

    function normalizePhone(s){
      const d = onlyDigits(s);
      if(!d) return '';
      // Ex.: 85999998888
      if(d.length === 10) return `(${d.slice(0,2)}) ${d.slice(2,6)}-${d.slice(6)}`;
      if(d.length === 11) return `(${d.slice(0,2)}) ${d.slice(2,7)}-${d.slice(7)}`;
      return s;
    }

    function loadAll(){
      try{
        const raw = localStorage.getItem(STORAGE_KEY);
        return raw ? JSON.parse(raw) : [];
      }catch{ return []; }
    }

    function saveAll(arr){
      localStorage.setItem(STORAGE_KEY, JSON.stringify(arr));
    }

    function showStatus(kind, msg){
      statusEl.className = `status ${kind}`;
      statusEl.textContent = msg;
    }

    function clearStatus(){
      statusEl.className = 'status';
      statusEl.textContent = '';
    }

    function toCSV(rows){
      const headers = [
        'data','nome','idade','responsavel','whats','email','cidade','curso','nivel','turno','dias','objetivo','obs'
      ];
      const esc = (v) => `"${String(v ?? '').replaceAll('"','""')}"`;
      const lines = [headers.join(',')];
      for(const r of rows){
        lines.push(headers.map(h => esc(r[h])).join(','));
      }
      return lines.join('\n');
    }

    function download(filename, text){
      const blob = new Blob([text], { type: 'text/csv;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = filename;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);
    }

    function renderAdmin(){
      const adminOn = new URLSearchParams(location.search).get('admin') === '1';
      const admin = $('#admin');
      if(!adminOn) return;
      admin.style.display = 'block';

      const tbody = $('#tabela tbody');
      const rows = loadAll().slice().reverse();
      tbody.innerHTML = '';

      for(const r of rows){
        const tr = document.createElement('tr');
        tr.innerHTML = `
          <td>${fmtDate(r.data)}</td>
          <td>${(r.nome||'').replaceAll('<','&lt;')}</td>
          <td>${(r.curso||'').replaceAll('<','&lt;')}</td>
          <td>${(r.nivel||'').replaceAll('<','&lt;')}</td>
          <td>${(r.whats||'').replaceAll('<','&lt;')}</td>
          <td>${(r.turno||'').replaceAll('<','&lt;')}</td>
        `;
        tbody.appendChild(tr);
      }

      $('#btnExport').onclick = () => {
        const all = loadAll();
        if(all.length === 0){
          alert('Sem registros para exportar.');
          return;
        }
        download(`inscricoes-ebenezer-${new Date().toISOString().slice(0,10)}.csv`, toCSV(all));
      };

      $('#btnApagar').onclick = () => {
        const ok = confirm('Apagar TODOS os registros salvos neste navegador?');
        if(!ok) return;
        saveAll([]);
        renderAdmin();
      };
    }

    form.addEventListener('submit', (e) => {
      e.preventDefault();
      clearStatus();

      const data = {
        data: nowISO(),
        nome: $('#nome').value.trim(),
        idade: $('#idade').value.trim(),
        responsavel: $('#responsavel').value.trim(),
        whats: normalizePhone($('#whats').value.trim()),
        email: $('#email').value.trim(),
        cidade: $('#cidade').value.trim(),
        curso: $('#curso').value,
        nivel: $('#nivel').value,
        turno: $('#turno').value,
        dias: $('#dias').value,
        objetivo: $('#objetivo').value,
        obs: $('#obs').value.trim(),
      };

      // validações simples
      if(!data.nome || !data.idade || !data.whats || !data.curso || !data.nivel || !data.turno || !data.dias){
        showStatus('err', 'Por favor, preencha todos os campos obrigatórios (*).');
        return;
      }

      const idadeNum = Number(data.idade);
      if(Number.isNaN(idadeNum) || idadeNum < 1 || idadeNum > 120){
        showStatus('err', 'Idade inválida.');
        return;
      }

      if(idadeNum < 18 && !data.responsavel){
        showStatus('err', 'Para menores de 18 anos, informe o responsável.');
        return;
      }

      const d = onlyDigits(data.whats);
      if(!(d.length === 10 || d.length === 11)){
        showStatus('err', 'WhatsApp inválido. Informe com DDD.');
        return;
      }

      if(!isValidEmail(data.email)){
        showStatus('err', 'E-mail inválido.');
        return;
      }

      if(!$('#lgpd').checked){
        showStatus('err', 'É necessário aceitar o consentimento (LGPD).');
        return;
      }

      const all = loadAll();
      all.push(data);
      saveAll(all);

      showStatus('ok', '✅ Inscrição enviada! Em breve entraremos em contato pelo WhatsApp.');
      form.reset();
      renderAdmin();
    });

    $('#btnLimpar').addEventListener('click', () => {
      form.reset();
      clearStatus();
    });

    $('#year').textContent = String(new Date().getFullYear());
    renderAdmin();
  </script>
</body>
</html>

