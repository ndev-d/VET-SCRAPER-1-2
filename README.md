<!DOCTYPE html>

<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VetScraper — Extraction Numéros Vétérinaires</title>
  <link href="https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Fraunces:ital,opsz,wght@0,9..144,300;0,9..144,700;1,9..144,300&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0d0f0e;
      --surface: #151817;
      --surface2: #1c201e;
      --border: #2a2f2c;
      --accent: #4ade8a;
      --accent2: #2db86d;
      --warn: #f5a623;
      --err: #ff5f57;
      --text: #e8ede9;
      --muted: #7a8c7d;
      --mono: 'DM Mono', monospace;
      --serif: 'Fraunces', serif;
    }

    * { margin: 0; padding: 0; box-sizing: border-box; }

    body {
      background: var(--bg);
      color: var(--text);
      font-family: var(--mono);
      min-height: 100vh;
      overflow-x: hidden;
    }

    /* Grid background */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image:
        linear-gradient(rgba(74,222,138,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(74,222,138,0.03) 1px, transparent 1px);
      background-size: 40px 40px;
      pointer-events: none;
      z-index: 0;
    }

    .container {
      position: relative;
      z-index: 1;
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Header */
    header {
      padding: 40px 0 32px;
      border-bottom: 1px solid var(--border);
      margin-bottom: 40px;
    }

    .header-inner {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 24px;
      flex-wrap: wrap;
    }

    .logo-block h1 {
      font-family: var(--serif);
      font-size: 2.6rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      color: var(--text);
      line-height: 1;
    }

    .logo-block h1 span {
      color: var(--accent);
    }

    .logo-block p {
      color: var(--muted);
      font-size: 0.78rem;
      margin-top: 8px;
      letter-spacing: 0.08em;
      text-transform: uppercase;
    }

    .badge {
      background: var(--surface2);
      border: 1px solid var(--border);
      border-radius: 6px;
      padding: 8px 14px;
      font-size: 0.75rem;
      color: var(--muted);
    }

    .badge span {
      color: var(--accent);
    }

    /* Tabs */
    .tabs {
      display: flex;
      gap: 2px;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 4px;
      margin-bottom: 32px;
      width: fit-content;
    }

    .tab-btn {
      background: none;
      border: none;
      color: var(--muted);
      padding: 8px 20px;
      border-radius: 7px;
      cursor: pointer;
      font-family: var(--mono);
      font-size: 0.82rem;
      letter-spacing: 0.03em;
      transition: all 0.15s;
    }

    .tab-btn.active {
      background: var(--surface2);
      color: var(--accent);
      border: 1px solid var(--border);
    }

    .tab-panel { display: none; }
    .tab-panel.active { display: block; }

    /* Cards */
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 28px;
      margin-bottom: 20px;
    }

    .card-title {
      font-family: var(--serif);
      font-size: 1.1rem;
      font-weight: 300;
      color: var(--text);
      margin-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .card-title .dot {
      width: 8px; height: 8px;
      border-radius: 50%;
      background: var(--accent);
      flex-shrink: 0;
    }

    .card-sub {
      color: var(--muted);
      font-size: 0.76rem;
      margin-bottom: 20px;
      line-height: 1.6;
    }

    /* Input area */
    .input-group {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-bottom: 16px;
    }

    label {
      font-size: 0.75rem;
      color: var(--muted);
      letter-spacing: 0.06em;
      text-transform: uppercase;
    }

    textarea, input[type="text"], input[type="url"] {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      color: var(--text);
      font-family: var(--mono);
      font-size: 0.82rem;
      padding: 12px 14px;
      width: 100%;
      resize: vertical;
      transition: border-color 0.15s;
      line-height: 1.6;
    }

    textarea:focus, input:focus {
      outline: none;
      border-color: var(--accent);
    }

    textarea { min-height: 160px; }

    /* Buttons */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      font-family: var(--mono);
      font-size: 0.82rem;
      font-weight: 500;
      padding: 11px 22px;
      transition: all 0.15s;
      letter-spacing: 0.03em;
    }

    .btn-primary {
      background: var(--accent);
      color: #0a1a10;
    }
    .btn-primary:hover { background: #6eebb3; }
    .btn-primary:disabled { background: var(--border); color: var(--muted); cursor: not-allowed; }

    .btn-secondary {
      background: var(--surface2);
      color: var(--text);
      border: 1px solid var(--border);
    }
    .btn-secondary:hover { border-color: var(--accent); color: var(--accent); }

    .btn-danger {
      background: transparent;
      color: var(--err);
      border: 1px solid rgba(255,95,87,0.3);
    }
    .btn-danger:hover { background: rgba(255,95,87,0.1); }

    .btn-group {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      margin-top: 16px;
    }

    /* Progress */
    .progress-bar-wrap {
      background: var(--surface2);
      border-radius: 4px;
      height: 6px;
      overflow: hidden;
      margin: 16px 0 8px;
    }

    .progress-bar {
      height: 100%;
      background: linear-gradient(90deg, var(--accent2), var(--accent));
      border-radius: 4px;
      transition: width 0.3s ease;
      width: 0%;
    }

    .progress-label {
      font-size: 0.73rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
    }

    /* Log console */
    .log-console {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 14px;
      height: 200px;
      overflow-y: auto;
      font-size: 0.75rem;
      line-height: 1.8;
      margin-top: 16px;
    }

    .log-console::-webkit-scrollbar { width: 4px; }
    .log-console::-webkit-scrollbar-track { background: transparent; }
    .log-console::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }

    .log-entry { display: flex; gap: 10px; }
    .log-entry .ts { color: var(--border); min-width: 60px; }
    .log-entry.info .msg { color: var(--muted); }
    .log-entry.success .msg { color: var(--accent); }
    .log-entry.warn .msg { color: var(--warn); }
    .log-entry.error .msg { color: var(--err); }

    /* Results table */
    .results-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 16px;
      flex-wrap: wrap;
      gap: 12px;
    }

    .stat-chips {
      display: flex;
      gap: 8px;
      flex-wrap: wrap;
    }

    .chip {
      background: var(--surface2);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 4px 12px;
      font-size: 0.72rem;
      color: var(--muted);
    }

    .chip span { color: var(--accent); font-weight: 500; }

    .table-wrap {
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: 10px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.78rem;
    }

    thead tr {
      background: var(--surface2);
      border-bottom: 1px solid var(--border);
    }

    th {
      padding: 12px 14px;
      text-align: left;
      font-size: 0.72rem;
      color: var(--muted);
      letter-spacing: 0.08em;
      text-transform: uppercase;
      font-weight: 500;
      white-space: nowrap;
    }

    tbody tr {
      border-bottom: 1px solid var(--border);
      transition: background 0.1s;
    }

    tbody tr:last-child { border-bottom: none; }
    tbody tr:hover { background: var(--surface); }

    td {
      padding: 11px 14px;
      vertical-align: top;
      line-height: 1.5;
    }

    .td-name { color: var(--text); max-width: 240px; }
    .td-phone { color: var(--accent); font-weight: 500; }
    .td-email { color: #7fc8ff; font-size: 0.73rem; }
    .td-url { color: var(--muted); font-size: 0.72rem; max-width: 180px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }

    .status-badge {
      display: inline-block;
      padding: 2px 8px;
      border-radius: 4px;
      font-size: 0.68rem;
      font-weight: 500;
    }

    .status-found { background: rgba(74,222,138,0.12); color: var(--accent); }
    .status-not-found { background: rgba(255,95,87,0.1); color: var(--err); }
    .status-pending { background: rgba(245,166,35,0.1); color: var(--warn); }
    .status-processing { background: rgba(74,222,138,0.06); color: var(--muted); animation: pulse 1s infinite; }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.4; }
    }

    /* Info box */
    .info-box {
      background: var(--surface2);
      border: 1px solid var(--border);
      border-left: 3px solid var(--accent);
      border-radius: 0 8px 8px 0;
      padding: 14px 18px;
      margin-bottom: 20px;
      font-size: 0.78rem;
      color: var(--muted);
      line-height: 1.7;
    }

    .info-box strong { color: var(--text); }

    /* Deploy guide */
    .step {
      display: flex;
      gap: 18px;
      margin-bottom: 24px;
      align-items: flex-start;
    }

    .step-num {
      width: 32px;
      height: 32px;
      border-radius: 50%;
      background: var(--surface2);
      border: 1px solid var(--accent);
      color: var(--accent);
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 0.8rem;
      flex-shrink: 0;
      font-weight: 500;
    }

    .step-content h3 {
      font-family: var(--serif);
      font-size: 1rem;
      font-weight: 300;
      color: var(--text);
      margin-bottom: 6px;
    }

    .step-content p {
      color: var(--muted);
      font-size: 0.78rem;
      line-height: 1.7;
    }

    .code-block {
      background: var(--bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 12px 16px;
      margin-top: 10px;
      font-size: 0.76rem;
      color: var(--accent);
      line-height: 1.7;
      overflow-x: auto;
      white-space: pre;
    }

    .platform-cards {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 12px;
      margin: 20px 0;
    }

    .platform-card {
      background: var(--surface2);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 18px;
      transition: border-color 0.2s;
    }

    .platform-card:hover { border-color: var(--accent); }

    .platform-card h4 {
      font-family: var(--serif);
      font-weight: 700;
      font-size: 1rem;
      color: var(--text);
      margin-bottom: 6px;
    }

    .platform-card .free { color: var(--accent); font-size: 0.72rem; }
    .platform-card p { color: var(--muted); font-size: 0.75rem; line-height: 1.6; margin-top: 8px; }

    .divider {
      height: 1px;
      background: var(--border);
      margin: 32px 0;
    }

    /* Scrollbar global */
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 3px; }

    /* Responsive */
    @media (max-width: 600px) {
      .logo-block h1 { font-size: 1.8rem; }
      .header-inner { flex-direction: column; align-items: flex-start; }
    }
  </style>
</head>
<body>
<div class="container">

  <header>
    <div class="header-inner">
      <div class="logo-block">
        <h1>Vet<span>Scraper</span></h1>
        <p>Extraction automatique · Numéros de téléphone · Cabinets vétérinaires</p>
      </div>
      <div class="badge">
        Belgique · <span id="totalCount">0</span> cabinets chargés
      </div>
    </div>
  </header>

  <div class="tabs">
    <button class="tab-btn active" onclick="switchTab('scrape')">⚙ Extraction</button>
    <button class="tab-btn" onclick="switchTab('results')">📋 Résultats</button>
    <button class="tab-btn" onclick="switchTab('export')">📥 Export</button>
    <button class="tab-btn" onclick="switchTab('deploy')">🚀 Déploiement</button>
  </div>

  <!-- TAB: SCRAPE -->

  <div id="tab-scrape" class="tab-panel active">

    <div class="info-box">
      <strong>Comment ça fonctionne :</strong> Collez vos URLs de cabinets vétérinaires (une par ligne), puis lancez l'extraction. Le programme visite chaque site et tente de trouver les numéros de téléphone via l'API proxy <code>allorigins.win</code> (contournement CORS gratuit). Les résultats sont stockés localement et exportables en CSV/Excel.
    </div>

    <div class="card">
      <div class="card-title"><span class="dot"></span>Données d'entrée</div>
      <div class="card-sub">Collez les URLs des sites à analyser — une par ligne. Format : <code>nom_cabinet|url</code> ou juste <code>url</code>.</div>

      <div class="input-group">
        <label>URLs des cabinets (une par ligne)</label>
        <textarea id="urlInput" placeholder="Cabinet Vétérinaire Dupont|https://www.vetdupont.be/
Clinique VetTeam|https://www.vetteamherstal.be/
https://www.animali.be/
…"></textarea>
      </div>

      <div class="btn-group">
        <button class="btn btn-primary" id="btnStart" onclick="startScraping()">
          ▶ Lancer l'extraction
        </button>
        <button class="btn btn-secondary" onclick="loadSampleData()">
          ↓ Charger données exemple
        </button>
        <button class="btn btn-secondary" onclick="document.getElementById('fileInput').click()">
          📂 Importer CSV
        </button>
        <input type="file" id="fileInput" accept=".csv,.txt" style="display:none" onchange="importFile(event)">
        <button class="btn btn-danger" onclick="clearAll()">
          ✕ Effacer tout
        </button>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span class="dot"></span>Progression</div>
      <div class="progress-bar-wrap">
        <div class="progress-bar" id="progressBar"></div>
      </div>
      <div class="progress-label">
        <span id="progressText">En attente...</span>
        <span id="progressPct">0%</span>
      </div>
      <div class="log-console" id="logConsole">
        <div class="log-entry info"><span class="ts">--:--</span><span class="msg">Système prêt. Chargez des URLs et lancez l'extraction.</span></div>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span class="dot"></span>Configuration</div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-top:4px;">
        <div class="input-group">
          <label>Délai entre requêtes (ms)</label>
          <input type="text" id="delay" value="1200" />
        </div>
        <div class="input-group">
          <label>Timeout par page (ms)</label>
          <input type="text" id="timeout" value="8000" />
        </div>
      </div>
      <div style="display:flex;align-items:center;gap:10px;margin-top:8px;">
        <input type="checkbox" id="chkRetry" checked style="accent-color:var(--accent)">
        <label style="text-transform:none;letter-spacing:0;font-size:0.78rem;color:var(--muted)">
          Retenter les URLs échouées (1 fois)
        </label>
      </div>
    </div>

  </div>

  <!-- TAB: RESULTS -->

  <div id="tab-results" class="tab-panel">
    <div class="results-header">
      <div style="font-family:var(--serif);font-size:1.1rem;font-weight:300">
        Résultats de l'extraction
      </div>
      <div class="stat-chips" id="statChips">
        <div class="chip">Total : <span id="statTotal">0</span></div>
        <div class="chip">✓ Trouvé : <span id="statFound">0</span></div>
        <div class="chip">✗ Non trouvé : <span id="statNotFound">0</span></div>
        <div class="chip">⏳ En attente : <span id="statPending">0</span></div>
      </div>
    </div>

    <div style="margin-bottom:14px;display:flex;gap:10px;align-items:center;flex-wrap:wrap;">
      <input type="text" id="searchInput" placeholder="Filtrer par nom, téléphone, email..." style="max-width:320px;min-height:36px;" oninput="filterResults()">
      <select id="filterStatus" onchange="filterResults()" style="background:var(--surface2);border:1px solid var(--border);border-radius:8px;color:var(--text);font-family:var(--mono);font-size:0.8rem;padding:8px 12px;">
        <option value="all">Tous les statuts</option>
        <option value="found">Numéro trouvé</option>
        <option value="not_found">Non trouvé</option>
        <option value="pending">En attente</option>
      </select>
    </div>

    <div class="table-wrap">
      <table id="resultsTable">
        <thead>
          <tr>
            <th>#</th>
            <th>Nom du cabinet</th>
            <th>Téléphone(s)</th>
            <th>Email(s)</th>
            <th>URL</th>
            <th>Statut</th>
          </tr>
        </thead>
        <tbody id="resultsBody">
          <tr>
            <td colspan="6" style="text-align:center;color:var(--muted);padding:40px">
              Aucun résultat. Lancez l'extraction d'abord.
            </td>
          </tr>
        </tbody>
      </table>
    </div>

  </div>

  <!-- TAB: EXPORT -->

  <div id="tab-export" class="tab-panel">
    <div class="card">
      <div class="card-title"><span class="dot"></span>Exporter les résultats</div>
      <div class="card-sub">Téléchargez vos données dans le format de votre choix.</div>

      <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:12px;margin-top:8px;">

        <div class="platform-card" style="cursor:pointer" onclick="exportCSV()">
          <h4>📄 CSV</h4>
          <div class="free">Recommandé</div>
          <p>Compatible Excel, Google Sheets, LibreOffice. Séparateur point-virgule, encodage UTF-8 BOM.</p>
        </div>

        <div class="platform-card" style="cursor:pointer" onclick="exportJSON()">
          <h4>{ } JSON</h4>
          <div class="free">Développeurs</div>
          <p>Format structuré, idéal pour traitement programmatique ou import dans une base de données.</p>
        </div>

        <div class="platform-card" style="cursor:pointer" onclick="exportTXT()">
          <h4>📝 TXT</h4>
          <div class="free">Simple</div>
          <p>Liste texte brute, uniquement les cabinets avec numéro trouvé.</p>
        </div>

      </div>

      <div class="divider"></div>

      <div class="card-title" style="margin-bottom:10px"><span class="dot"></span>Aperçu export CSV</div>
      <div class="code-block" id="csvPreview">Nom;Téléphone;Email;URL
(aucune donnée)</div>

    </div>

  </div>

  <!-- TAB: DEPLOY -->

  <div id="tab-deploy" class="tab-panel">

    <div class="info-box">
      <strong>Ce fichier est une application web autonome</strong> — un seul fichier HTML, zéro dépendance, zéro backend. Pour le déployer, il suffit de l'héberger n'importe où.
    </div>

    <div class="card">
      <div class="card-title"><span class="dot"></span>Plateformes d'hébergement gratuites</div>
      <div class="card-sub">Choisissez selon vos préférences. Toutes sont gratuites pour cet usage.</div>

      <div class="platform-cards">
        <div class="platform-card">
          <h4>Netlify Drop</h4>
          <div class="free">⭐ Le plus simple — Gratuit</div>
          <p>Glissez-déposez votre fichier HTML sur <strong>app.netlify.com/drop</strong>. En ligne en 10 secondes, URL publique fournie.</p>
        </div>
        <div class="platform-card">
          <h4>GitHub Pages</h4>
          <div class="free">Gratuit · URL stable</div>
          <p>Créez un repo GitHub, uploadez le fichier, activez Pages dans Settings. URL permanente.</p>
        </div>
        <div class="platform-card">
          <h4>Vercel</h4>
          <div class="free">Gratuit</div>
          <p>Connectez GitHub, déployez automatiquement. Très performant, CDN mondial.</p>
        </div>
        <div class="platform-card">
          <h4>Cloudflare Pages</h4>
          <div class="free">Gratuit · Très rapide</div>
          <p>Même principe que Vercel. Excellent pour usage intensif, CDN Cloudflare inclus.</p>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span class="dot"></span>Guide pas-à-pas · Netlify (recommandé)</div>

      <div class="step">
        <div class="step-num">1</div>
        <div class="step-content">
          <h3>Téléchargez ce fichier HTML</h3>
          <p>Faites clic droit sur la page → "Enregistrer sous..." → <code>index.html</code>. C'est le seul fichier nécessaire.</p>
        </div>
      </div>

      <div class="step">
        <div class="step-num">2</div>
        <div class="step-content">
          <h3>Allez sur Netlify Drop</h3>
          <p>Ouvrez votre navigateur et allez sur :</p>
          <div class="code-block">https://app.netlify.com/drop</div>
        </div>
      </div>

      <div class="step">
        <div class="step-num">3</div>
        <div class="step-content">
          <h3>Déposez votre fichier</h3>
          <p>Glissez-déposez le fichier <code>index.html</code> dans la zone prévue sur Netlify. Le déploiement prend moins de 10 secondes.</p>
        </div>
      </div>

      <div class="step">
        <div class="step-num">4</div>
        <div class="step-content">
          <h3>Récupérez votre URL</h3>
          <p>Netlify vous donne une URL du type <code>https://amazing-name-123456.netlify.app</code>. Partagez-la ou accédez-y depuis n'importe quel appareil.</p>
        </div>
      </div>

      <div class="step">
        <div class="step-num">5</div>
        <div class="step-content">
          <h3>(Optionnel) Personnalisez l'URL</h3>
          <p>Dans le dashboard Netlify → Site settings → Domain management → vous pouvez changer le sous-domaine en quelque chose de mémorable comme <code>vet-scraper-belgique.netlify.app</code>.</p>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span class="dot"></span>Guide pas-à-pas · GitHub Pages</div>

      <div class="step">
        <div class="step-num">1</div>
        <div class="step-content">
          <h3>Créez un compte GitHub</h3>
          <p>Allez sur <code>github.com</code> → Sign up (gratuit).</p>
        </div>
      </div>

      <div class="step">
        <div class="step-num">2</div>
        <div class="step-content">
          <h3>Créez un nouveau repository</h3>
          <p>Cliquez "New repository" → nommez-le <code>vet-scraper</code> → cochez "Public" → Create.</p>
        </div>
      </div>

      <div class="step">
        <div class="step-num">3</div>
        <div class="step-content">
          <h3>Uploadez index.html</h3>
          <p>Dans le repo → "Add file" → "Upload files" → déposez votre fichier → Commit changes.</p>
        </div>
      </div>

      <div class="step">
        <div class="step-num">4</div>
        <div class="step-content">
          <h3>Activez GitHub Pages</h3>
          <p>Settings → Pages → Source : "Deploy from a branch" → Branch : <code>main</code> → Save. Votre URL sera :</p>
          <div class="code-block">https://votre-username.github.io/vet-scraper/</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="card-title"><span class="dot"></span>Limitations techniques importantes</div>
      <div class="card-sub">À lire avant de lancer des extractions massives.</div>

      <div style="display:flex;flex-direction:column;gap:12px;font-size:0.78rem;color:var(--muted);line-height:1.7">
        <div>
          <strong style="color:var(--warn)">⚠ CORS (Cross-Origin)</strong> — Les navigateurs bloquent les requêtes vers d'autres sites. Cette app utilise le proxy <code>api.allorigins.win</code> pour contourner cela. Si un site bloque ce proxy, il ne sera pas extractible depuis le navigateur.
        </div>
        <div>
          <strong style="color:var(--warn)">⚠ Robots.txt & Rate Limiting</strong> — Certains sites limitent les accès automatisés. Le délai configurable (défaut : 1.2s) aide à éviter les blocages.
        </div>
        <div>
          <strong style="color:var(--accent)">✓ Solution professionnelle</strong> — Pour un scraping massif et fiable, une version Node.js avec Puppeteer sur un VPS (ex: Hetzner à 4€/mois) serait plus adaptée. Contactez un développeur si vous avez > 500 URLs à traiter régulièrement.
        </div>
        <div>
          <strong style="color:var(--accent)">✓ Données sauvegardées</strong> — Les résultats sont automatiquement sauvegardés dans le localStorage du navigateur. Ils persistent entre les sessions.
        </div>
      </div>
    </div>

  </div>

</div>

<script>
// ============================================================
// STATE
// ============================================================
let cabinets = [];
let results = [];
let isRunning = false;
let shouldStop = false;

// ============================================================
// PHONE EXTRACTION PATTERNS
// ============================================================
const PHONE_PATTERNS = [
  // Belgian patterns
  /(?:(?:\+32|0032|0)\s?)?(?:\d{1,2}[\s.\-]?){3,5}\d{2}/g,
  /\+32\s?[\d\s.\-]{8,14}/g,
  /0[0-9]{1,2}[\s.\-/][\d]{2}[\s.\-/][\d]{2}[\s.\-/][\d]{2}/g,
  /0[0-9]{1,2}[\s.\-/][\d]{2}[\s.\-/][\d]{2}[\s.\-/][\d]{2}[\s.\-/][\d]{2}/g,
  // General EU phone
  /(?:tel|tél|phone|telefoon|téléphone|gsm|mob)[^0-9\+]{0,10}([\+\d][\d\s\-\.\/\(\)]{7,18}\d)/gi,
];

const PHONE_SELECTORS = [
  'a[href^="tel:"]',
  '[itemprop="telephone"]',
  '.phone', '.tel', '.telephone', '.contact-phone',
  '[class*="phone"]', '[class*="tel"]',
  'footer', '.contact', '.coordonnees', '.adresse',
];

function extractPhones(html) {
  const phones = new Set();

  // 1. Extract from tel: links
  const telLinks = [...html.matchAll(/href="tel:([^"]+)"/gi)];
  for (const m of telLinks) {
    const p = cleanPhone(m[1]);
    if (p) phones.add(p);
  }

  // 2. Extract from itemprop
  const itemprops = [...html.matchAll(/itemprop="telephone"[^>]*>([^<]+)</gi)];
  for (const m of itemprops) {
    const p = cleanPhone(m[1]);
    if (p) phones.add(p);
  }

  // 3. Context-based extraction (near "tel", "tél", etc.)
  const contextMatches = [...html.matchAll(/(?:tel|tél|phone|telefoon|téléphone|gsm|mob|numéro)[^0-9\+]{0,30}([\+\d][\d\s\-\.\/\(\)]{6,18}\d)/gi)];
  for (const m of contextMatches) {
    const p = cleanPhone(m[1]);
    if (p) phones.add(p);
  }

  // 4. Belgian number patterns
  const belgianMatterns = [
    /\b(0[1-9]\d[\s.\-]?\d{2}[\s.\-]?\d{2}[\s.\-]?\d{2})\b/g,
    /\b(0[1-9]\d\s?\d{2}\s?\d{2}\s?\d{2})\b/g,
    /\b(\+32[\s]?[1-9]\d[\s.\-]?\d{2}[\s.\-]?\d{2}[\s.\-]?\d{2})\b/g,
    /\b(0032[\s]?[1-9]\d[\s.\-]?\d{2}[\s.\-]?\d{2}[\s.\-]?\d{2})\b/g,
  ];
  for (const pat of belgianMatterns) {
    const ms = [...html.matchAll(pat)];
    for (const m of ms) {
      const p = cleanPhone(m[1]);
      if (p) phones.add(p);
    }
  }

  return [...phones].filter(isValidPhone).slice(0, 5);
}

function cleanPhone(raw) {
  if (!raw) return null;
  return raw.replace(/\s+/g, ' ').trim()
    .replace(/^tel:/i, '')
    .trim();
}

function isValidPhone(phone) {
  const digits = phone.replace(/\D/g, '');
  if (digits.length < 8 || digits.length > 15) return false;
  // Exclude things like zip codes or pure numbers
  if (/^\d{4,5}$/.test(phone.trim())) return false;
  // Must start with 0, +, or be a known country code
  if (!/^[\+\d]/.test(phone.trim())) return false;
  return true;
}

// ============================================================
// FETCHING VIA PROXY
// ============================================================
async function fetchViaProxy(url, timeoutMs = 8000) {
  const proxies = [
    `https://api.allorigins.win/get?url=${encodeURIComponent(url)}`,
    `https://api.codetabs.com/v1/proxy?quest=${encodeURIComponent(url)}`,
  ];

  for (const proxyUrl of proxies) {
    try {
      const ctrl = new AbortController();
      const tid = setTimeout(() => ctrl.abort(), timeoutMs);

      const resp = await fetch(proxyUrl, { signal: ctrl.signal });
      clearTimeout(tid);

      if (!resp.ok) continue;

      const data = await resp.json();
      // allorigins returns { contents: "..." }
      if (data && data.contents) return data.contents;
      // codetabs returns raw text
      if (typeof data === 'string') return data;

    } catch (e) {
      // Try next proxy
    }
  }
  throw new Error('All proxies failed');
}

// ============================================================
// SCRAPING LOGIC
// ============================================================
async function scrapeCabinet(cabinet) {
  if (!cabinet.url) return { ...cabinet, phones: [], status: 'no_url' };

  try {
    const html = await fetchViaProxy(cabinet.url, parseInt(document.getElementById('timeout').value) || 8000);
    const phones = extractPhones(html);

    return {
      ...cabinet,
      phones,
      status: phones.length > 0 ? 'found' : 'not_found',
    };
  } catch (e) {
    return { ...cabinet, phones: [], status: 'error', error: e.message };
  }
}

// ============================================================
// MAIN START FUNCTION
// ============================================================
async function startScraping() {
  if (isRunning) {
    shouldStop = true;
    document.getElementById('btnStart').textContent = '▶ Lancer l\'extraction';
    isRunning = false;
    return;
  }

  const raw = document.getElementById('urlInput').value.trim();
  if (!raw) {
    log('Aucune URL fournie.', 'warn');
    return;
  }

  // Parse input
  cabinets = parseInput(raw);
  if (cabinets.length === 0) {
    log('Aucune URL valide trouvée.', 'warn');
    return;
  }

  document.getElementById('totalCount').textContent = cabinets.length;

  // Initialize results
  results = cabinets.map(c => ({ ...c, phones: [], status: 'pending' }));
  renderResults();

  isRunning = true;
  shouldStop = false;
  document.getElementById('btnStart').textContent = '⏹ Arrêter';

  log(`Démarrage : ${cabinets.length} cabinets à traiter`, 'success');

  const delay = parseInt(document.getElementById('delay').value) || 1200;
  let retryList = [];

  for (let i = 0; i < results.length; i++) {
    if (shouldStop) {
      log('Extraction interrompue par l\'utilisateur.', 'warn');
      break;
    }

    updateProgress(i, results.length);
    results[i].status = 'processing';
    renderResults();

    log(`[${i + 1}/${results.length}] ${results[i].name || results[i].url}`, 'info');

    const res = await scrapeCabinet(results[i]);
    results[i] = res;

    if (res.status === 'found') {
      log(`✓ ${res.name || res.url} → ${res.phones.join(', ')}`, 'success');
    } else if (res.status === 'error') {
      log(`✗ Erreur : ${res.name || res.url}`, 'error');
      if (document.getElementById('chkRetry').checked) {
        retryList.push(i);
      }
    } else {
      log(`— Non trouvé : ${res.name || res.url}`, 'info');
    }

    renderResults();
    saveToStorage();
    updateExportPreview();

    if (i < results.length - 1) await sleep(delay);
  }

  // Retry failed
  if (retryList.length > 0 && !shouldStop) {
    log(`↻ Reprise de ${retryList.length} URL(s) échouées...`, 'warn');
    for (const idx of retryList) {
      if (shouldStop) break;
      await sleep(delay * 2);
      const res = await scrapeCabinet(results[idx]);
      results[idx] = res;
      renderResults();
      saveToStorage();
    }
  }

  updateProgress(results.length, results.length);
  isRunning = false;
  shouldStop = false;
  document.getElementById('btnStart').textContent = '▶ Lancer l\'extraction';

  const found = results.filter(r => r.status === 'found').length;
  log(`✅ Terminé ! ${found}/${results.length} numéros trouvés.`, 'success');
  updateExportPreview();
}

// ============================================================
// HELPERS
// ============================================================
function parseInput(raw) {
  return raw.split('\n')
    .map(l => l.trim())
    .filter(l => l.length > 0)
    .map(l => {
      if (l.includes('|')) {
        const [name, url] = l.split('|').map(s => s.trim());
        return { name, url };
      }
      if (l.includes('\t')) {
        const parts = l.split('\t').map(s => s.trim());
        return { name: parts[0], url: parts[2] || parts[1] || '' };
      }
      return { name: '', url: l };
    })
    .filter(c => c.url && (c.url.startsWith('http') || c.url.startsWith('www')));
}

function sleep(ms) {
  return new Promise(r => setTimeout(r, ms));
}

function log(msg, type = 'info') {
  const console = document.getElementById('logConsole');
  const now = new Date();
  const ts = `${String(now.getHours()).padStart(2,'0')}:${String(now.getMinutes()).padStart(2,'0')}`;
  const div = document.createElement('div');
  div.className = `log-entry ${type}`;
  div.innerHTML = `<span class="ts">${ts}</span><span class="msg">${msg}</span>`;
  console.appendChild(div);
  console.scrollTop = console.scrollHeight;
}

function updateProgress(done, total) {
  const pct = total > 0 ? Math.round((done / total) * 100) : 0;
  document.getElementById('progressBar').style.width = pct + '%';
  document.getElementById('progressPct').textContent = pct + '%';
  document.getElementById('progressText').textContent =
    done >= total ? `Terminé : ${done} cabinets traités` : `${done} / ${total} traités`;

  const found = results.filter(r => r.status === 'found').length;
  const notFound = results.filter(r => r.status === 'not_found').length;
  const pending = results.filter(r => r.status === 'pending').length;

  document.getElementById('statTotal').textContent = results.length;
  document.getElementById('statFound').textContent = found;
  document.getElementById('statNotFound').textContent = notFound;
  document.getElementById('statPending').textContent = pending;
}

// ============================================================
// RENDER TABLE
// ============================================================
let filteredResults = [];

function renderResults() {
  filterResults();
}

function filterResults() {
  const search = document.getElementById('searchInput').value.toLowerCase();
  const statusFilter = document.getElementById('filterStatus').value;

  filteredResults = results.filter(r => {
    const matchSearch = !search ||
      (r.name || '').toLowerCase().includes(search) ||
      (r.url || '').toLowerCase().includes(search) ||
      (r.phones || []).join(' ').toLowerCase().includes(search) ||
      (r.email || '').toLowerCase().includes(search);

    const matchStatus = statusFilter === 'all' ||
      (statusFilter === 'found' && r.status === 'found') ||
      (statusFilter === 'not_found' && r.status === 'not_found') ||
      (statusFilter === 'pending' && (r.status === 'pending' || r.status === 'processing'));

    return matchSearch && matchStatus;
  });

  const tbody = document.getElementById('resultsBody');

  if (filteredResults.length === 0) {
    tbody.innerHTML = '<tr><td colspan="6" style="text-align:center;color:var(--muted);padding:40px">Aucun résultat.</td></tr>';
    return;
  }

  tbody.innerHTML = filteredResults.map((r, i) => {
    const statusClass = {
      found: 'status-found', not_found: 'status-not-found',
      pending: 'status-pending', processing: 'status-processing',
      error: 'status-not-found', no_url: 'status-not-found',
    }[r.status] || 'status-pending';

    const statusLabel = {
      found: '✓ Trouvé', not_found: '✗ Non trouvé',
      pending: '⏳ En attente', processing: '↻ En cours',
      error: '✗ Erreur', no_url: '— Pas d\'URL',
    }[r.status] || r.status;

    return `<tr>
      <td style="color:var(--muted)">${i + 1}</td>
      <td class="td-name">${escHtml(r.name || '—')}</td>
      <td class="td-phone">${(r.phones || []).join('<br>') || '—'}</td>
      <td class="td-email">${escHtml(r.email || '—')}</td>
      <td class="td-url" title="${escHtml(r.url || '')}">${escHtml(r.url || '—')}</td>
      <td><span class="status-badge ${statusClass}">${statusLabel}</span></td>
    </tr>`;
  }).join('');
}

function escHtml(s) {
  return String(s).replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

// ============================================================
// EXPORT
// ============================================================
function exportCSV() {
  if (results.length === 0) { alert('Aucune donnée à exporter.'); return; }
  const bom = '\uFEFF';
  const header = 'Nom;Téléphone(s);Email;URL;Statut\n';
  const rows = results.map(r =>
    [r.name||'', (r.phones||[]).join(' / '), r.email||'', r.url||'', r.status]
      .map(v => `"${String(v).replace(/"/g,'""')}"`)
      .join(';')
  ).join('\n');
  downloadFile(bom + header + rows, 'veterinaires_telephones.csv', 'text/csv;charset=utf-8');
}

function exportJSON() {
  if (results.length === 0) { alert('Aucune donnée.'); return; }
  downloadFile(JSON.stringify(results, null, 2), 'veterinaires_telephones.json', 'application/json');
}

function exportTXT() {
  if (results.length === 0) { alert('Aucune donnée.'); return; }
  const lines = results
    .filter(r => r.status === 'found')
    .map(r => `${r.name || r.url} : ${r.phones.join(' / ')}`)
    .join('\n');
  downloadFile(lines, 'veterinaires_telephones.txt', 'text/plain;charset=utf-8');
}

function downloadFile(content, filename, mime) {
  const blob = new Blob([content], { type: mime });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = filename;
  a.click();
}

function updateExportPreview() {
  const preview = results.slice(0, 5).map(r =>
    `"${r.name||''}";"${(r.phones||[]).join(' / ')}";"${r.email||''}";"${r.url||''}";"${r.status}"`
  ).join('\n');
  document.getElementById('csvPreview').textContent =
    'Nom;Téléphone(s);Email;URL;Statut\n' + (preview || '(aucune donnée)');
}

// ============================================================
// STORAGE
// ============================================================
function saveToStorage() {
  try { localStorage.setItem('vetScraper_results', JSON.stringify(results)); } catch(e) {}
}

function loadFromStorage() {
  try {
    const s = localStorage.getItem('vetScraper_results');
    if (s) {
      results = JSON.parse(s);
      renderResults();
      updateProgress(results.filter(r => r.status !== 'pending').length, results.length);
      updateExportPreview();
      document.getElementById('totalCount').textContent = results.length;
      log(`${results.length} résultats chargés depuis la sauvegarde locale.`, 'success');
    }
  } catch(e) {}
}

// ============================================================
// MISC UI
// ============================================================
function switchTab(name) {
  document.querySelectorAll('.tab-panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
  document.getElementById('tab-' + name).classList.add('active');
  event.target.classList.add('active');
}

function loadSampleData() {
  document.getElementById('urlInput').value = `AniCura Clinique Vétérinaire VetTeam - Liège|https://www.anicura.be/fr-be/nos-cliniques-et-cabinets/liege/clinique-veterinaire-vetteam-liege/
Cabinet vétérinaire Mascetti|https://www.veterinaire-mascetti.be/
Animalclinic|https://www.animalclinic.be/
AlterVet|https://www.altervet.be/
Dierenarts Katty|https://dierenartskatty.be/
Centre vétérinaire Vetes|https://www.vetes.be/
Cabinet Vétérinaire Hiernaut|https://www.hiernaut.be/
DAP Assisi|https://www.dapassisi.be/
Cale'Vets|https://calevets.be/
Cap Santé Vétérinaire|https://www.capsante-vet.be/`;
  log('Données exemple chargées (10 cabinets).', 'success');
}

function clearAll() {
  if (!confirm('Effacer toutes les données ?')) return;
  results = [];
  cabinets = [];
  document.getElementById('urlInput').value = '';
  document.getElementById('progressBar').style.width = '0%';
  document.getElementById('progressPct').textContent = '0%';
  document.getElementById('progressText').textContent = 'En attente...';
  document.getElementById('totalCount').textContent = '0';
  renderResults();
  updateExportPreview();
  localStorage.removeItem('vetScraper_results');
  log('Données effacées.', 'warn');
}

function importFile(event) {
  const file = event.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = e => {
    const content = e.target.result;
    const lines = content.split('\n').filter(l => l.trim());
    const urls = [];
    for (const line of lines) {
      const parts = line.split(/[,;\t]/);
      // Try to find URL in any column
      for (const p of parts) {
        const t = p.trim().replace(/"/g,'');
        if (t.startsWith('http')) {
          const name = parts[0].trim().replace(/"/g,'');
          urls.push(`${name}|${t}`);
          break;
        }
      }
    }
    document.getElementById('urlInput').value = urls.join('\n');
    log(`${urls.length} URLs importées depuis ${file.name}`, 'success');
  };
  reader.readAsText(file, 'utf-8');
}

// ============================================================
// INIT
// ============================================================
window.addEventListener('load', () => {
  loadFromStorage();
});
</script>

</body>
</html>
