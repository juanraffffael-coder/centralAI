<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Central de IA — Gestify / Nexo</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #130D10;
    --bg-raised: #1B1417;
    --burgundy: #6E2136;
    --burgundy-light: #8C3049;
    --cream: #F2E8DA;
    --terracotta: #C4682E;
    --gold: #B08D57;
    --line: rgba(242,232,218,0.12);
    --text-dim: rgba(242,232,218,0.58);
  }
  *{ box-sizing: border-box; }
  html,body{ margin:0; padding:0; }
  body{
    background: radial-gradient(ellipse at top left, #1D1215 0%, var(--bg) 55%);
    color: var(--cream);
    font-family: 'Inter', sans-serif;
    -webkit-font-smoothing: antialiased;
    min-height: 100vh;
  }
  ::selection{ background: var(--terracotta); color: var(--bg); }

  /* ---------- Header ---------- */
  header{
    padding: 64px 6vw 40px;
    border-bottom: 1px solid var(--line);
    position: relative;
    overflow: hidden;
  }
  header::before{
    content:"";
    position:absolute; inset:0;
    background: linear-gradient(120deg, transparent 40%, rgba(110,33,54,0.35) 100%);
    pointer-events:none;
  }
  .eyebrow{
    font-size: 12px;
    letter-spacing: 0.28em;
    text-transform: uppercase;
    color: var(--terracotta);
    font-weight: 600;
    margin-bottom: 18px;
  }
  h1{
    font-family: 'Fraunces', serif;
    font-weight: 600;
    font-size: clamp(38px, 6vw, 68px);
    line-height: 1.02;
    margin: 0 0 18px;
    max-width: 900px;
  }
  h1 em{
    font-style: italic;
    color: var(--terracotta);
  }
  header p.sub{
    max-width: 560px;
    color: var(--text-dim);
    font-size: 16px;
    line-height: 1.6;
    margin: 0;
  }

  /* ---------- Nav pills ---------- */
  .catnav{
    display:flex;
    gap: 10px;
    flex-wrap: wrap;
    padding: 28px 6vw 0;
  }
  .catnav a{
    color: var(--text-dim);
    text-decoration: none;
    font-size: 13px;
    font-weight: 600;
    letter-spacing: 0.02em;
    padding: 8px 16px;
    border: 1px solid var(--line);
    border-radius: 100px;
    transition: all .2s ease;
    white-space: nowrap;
  }
  .catnav a:hover{
    border-color: var(--terracotta);
    color: var(--cream);
    background: rgba(196,104,46,0.12);
  }

  /* ---------- Carousel rows ---------- */
  .row{
    padding: 40px 0 8px;
  }
  .row-head{
    display:flex;
    align-items: baseline;
    justify-content: space-between;
    padding: 0 6vw 18px;
  }
  .row-head h2{
    font-family: 'Fraunces', serif;
    font-size: 24px;
    font-weight: 600;
    margin: 0;
  }
  .row-head span{
    font-size: 12px;
    color: var(--text-dim);
    letter-spacing: 0.05em;
  }
  .track-wrap{
    position: relative;
  }
  .track{
    display:flex;
    gap: 16px;
    overflow-x: auto;
    padding: 4px 6vw 20px;
    scroll-behavior: smooth;
    scrollbar-width: none;
  }
  .track::-webkit-scrollbar{ display:none; }

  .card{
    flex: 0 0 auto;
    width: 260px;
    background: var(--bg-raised);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 22px;
    display:flex;
    flex-direction: column;
    gap: 14px;
    transition: transform .25s ease, border-color .25s ease, box-shadow .25s ease;
    cursor: default;
  }
  .card:hover{
    transform: translateY(-6px);
    border-color: var(--terracotta);
    box-shadow: 0 20px 40px -20px rgba(196,104,46,0.35);
  }
  .card .brand-row{
    display:flex;
    align-items:center;
    gap: 12px;
  }
  .card .brand-logo{
    width: 40px;
    height: 40px;
    border-radius: 10px;
    background: var(--cream);
    display:flex;
    align-items:center;
    justify-content:center;
    flex-shrink: 0;
    overflow: hidden;
  }
  .card .brand-logo img{
    width: 100%;
    height: 100%;
    object-fit: contain;
    padding: 6px;
  }
  .card .brand-logo .fallback{
    font-family: 'Fraunces', serif;
    font-weight: 700;
    font-size: 16px;
    color: var(--burgundy);
  }
  .card .tool-name{
    font-family: 'Fraunces', serif;
    font-size: 20px;
    font-weight: 600;
    color: var(--cream);
  }
  .card .tag{
    display:inline-block;
    font-size: 10px;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--terracotta);
    border: 1px solid rgba(196,104,46,0.4);
    padding: 3px 9px;
    border-radius: 100px;
    width: fit-content;
  }
  .card p{
    font-size: 13px;
    line-height: 1.55;
    color: var(--text-dim);
    margin: 0;
    flex-grow: 1;
  }
  .card a.go{
    display:flex;
    align-items:center;
    justify-content: center;
    gap: 8px;
    text-decoration:none;
    color: var(--bg);
    background: var(--cream);
    font-weight: 600;
    font-size: 13px;
    padding: 10px 0;
    border-radius: 8px;
    transition: background .2s ease;
  }
  .card a.go:hover{ background: var(--terracotta); color: var(--cream); }

  .scroll-btn{
    position:absolute;
    top: 50%;
    transform: translateY(-50%);
    width: 40px; height: 40px;
    border-radius: 50%;
    border: 1px solid var(--line);
    background: rgba(19,13,16,0.85);
    color: var(--cream);
    font-size: 16px;
    cursor: pointer;
    z-index: 3;
    display:flex; align-items:center; justify-content:center;
  }
  .scroll-btn:hover{ border-color: var(--terracotta); }
  .scroll-btn.left{ left: 1.2vw; }
  .scroll-btn.right{ right: 1.2vw; }

  /* ---------- Vault section ---------- */
  .vault{
    margin: 70px 6vw 90px;
    border-top: 1px solid var(--line);
    padding-top: 50px;
  }
  .vault-head h2{
    font-family: 'Fraunces', serif;
    font-size: 28px;
    font-weight: 600;
    margin: 0 0 8px;
  }
  .vault-head p{
    color: var(--text-dim);
    font-size: 14px;
    max-width: 560px;
    line-height: 1.6;
    margin: 0 0 28px;
  }

  .dropzone{
    border: 1.5px dashed rgba(242,232,218,0.28);
    border-radius: 16px;
    padding: 44px 24px;
    text-align:center;
    background: rgba(242,232,218,0.02);
    transition: all .2s ease;
  }
  .dropzone.drag{
    border-color: var(--terracotta);
    background: rgba(196,104,46,0.08);
  }
  .dropzone h3{
    font-family: 'Fraunces', serif;
    font-size: 18px;
    margin: 0 0 6px;
  }
  .dropzone p{
    color: var(--text-dim);
    font-size: 13px;
    margin: 0 0 18px;
  }
  .pick-btn{
    display:inline-block;
    background: var(--terracotta);
    color: var(--cream);
    font-weight: 600;
    font-size: 13px;
    padding: 11px 22px;
    border-radius: 8px;
    cursor:pointer;
    border: none;
  }
  .pick-btn:hover{ background: var(--burgundy-light); }
  .pick-btn[disabled]{ opacity: 0.6; cursor: wait; }
  #fileInput{ display:none; }

  .vault-filters{
    display:flex; gap: 8px; flex-wrap:wrap;
    margin: 24px 0 4px;
  }
  .vault-filters button{
    background: transparent;
    border: 1px solid var(--line);
    color: var(--text-dim);
    font-size: 12px;
    padding: 6px 14px;
    border-radius: 100px;
    cursor: pointer;
  }
  .vault-filters button.active{
    border-color: var(--terracotta);
    color: var(--cream);
    background: rgba(196,104,46,0.12);
  }

  .vault-list{
    margin-top: 20px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }
  .vault-item{
    display:flex;
    align-items:center;
    gap: 14px;
    background: var(--bg-raised);
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 12px 16px;
  }
  .vault-item .thumb{
    width: 44px; height: 44px;
    border-radius: 8px;
    background: var(--burgundy);
    display:flex; align-items:center; justify-content:center;
    font-size: 18px;
    flex-shrink: 0;
    overflow: hidden;
  }
  .vault-item .thumb img{ width:100%; height:100%; object-fit:cover; }
  .vault-item .meta{ flex-grow:1; min-width:0; }
  .vault-item .meta .name{
    font-size: 14px; font-weight:600; color: var(--cream);
    white-space: nowrap; overflow:hidden; text-overflow: ellipsis;
  }
  .vault-item .meta .sub{
    font-size: 11px; color: var(--text-dim);
    display:flex; gap:10px; margin-top:3px;
  }
  .vault-item .cat-badge{
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: var(--terracotta);
    border: 1px solid rgba(196,104,46,0.35);
    padding: 3px 8px;
    border-radius: 100px;
    flex-shrink:0;
  }
  .vault-item .actions{ display:flex; gap:8px; flex-shrink:0; }
  .vault-item button{
    background: transparent;
    border: 1px solid var(--line);
    color: var(--cream);
    font-size: 12px;
    padding: 6px 12px;
    border-radius: 6px;
    cursor:pointer;
  }
  .vault-item button:hover{ border-color: var(--terracotta); }
  .vault-item button.del:hover{ border-color: #C4682E; color: #E8846B; }
  .vault-item button[disabled]{ opacity: 0.5; cursor: wait; }

  .empty-state{
    text-align:center;
    color: var(--text-dim);
    font-size: 13px;
    padding: 30px 0;
  }

  .vault-status{
    font-size: 12px;
    color: var(--text-dim);
    margin-top: 10px;
    min-height: 16px;
  }
  .vault-status.error{ color: #E8846B; }

  .note{
    font-size: 12px;
    color: var(--text-dim);
    margin-top: 16px;
    line-height: 1.6;
    max-width: 640px;
  }
  .note strong{ color: var(--terracotta); }

  select.cat-select{
    background: var(--bg);
    color: var(--cream);
    border: 1px solid var(--line);
    border-radius: 6px;
    font-size: 12px;
    padding: 5px 8px;
  }

  footer{
    text-align:center;
    padding: 30px 6vw 50px;
    color: var(--text-dim);
    font-size: 12px;
    border-top: 1px solid var(--line);
  }

  @media (max-width: 640px){
    .card{ width: 220px; }
    .scroll-btn{ display:none; }
  }
</style>
</head>
<body>

<header>
  <div class="eyebrow">Estúdio de IA — Gestify &amp; Nexo</div>
  <h1>Todas as suas ferramentas de IA, <em>num só lugar.</em></h1>
  <p class="sub">Acesso direto às melhores IAs para site, design, imagem, vídeo, texto e pesquisa — e um cofre pra guardar tudo que você gerar, pra nunca mais perder um arquivo entre uma aba e outra.</p>
</header>

<nav class="catnav">
  <a href="#sites">Sites</a>
  <a href="#imagens">Imagens</a>
  <a href="#video">Vídeo</a>
  <a href="#texto">Texto</a>
  <a href="#pesquisa">Pesquisa</a>
  <a href="#cofre">Cofre de arquivos</a>
</nav>

<main id="rows"></main>

<section class="vault" id="cofre">
  <div class="vault-head">
    <h2>Cofre de arquivos</h2>
    <p>Suba aqui o que você gerar em cada IA (imagens, PDFs, textos) assim que terminar. Fica salvo neste navegador, associado à sua conta — e continua aqui mesmo se você fechar a aba ou voltar depois.</p>
  </div>

  <div class="dropzone" id="dropzone">
    <h3>Arraste um arquivo aqui</h3>
    <p>ou selecione manualmente do seu computador</p>
    <label class="pick-btn" id="pickBtn" for="fileInput">Escolher arquivo</label>
    <input type="file" id="fileInput" multiple>
    <div class="vault-status" id="vaultStatus"></div>
  </div>

  <p class="note">
    <strong>Sobre limites:</strong> arquivos até ~3,5MB (a maioria das imagens e PDFs) ficam salvos completos, prontos pra baixar de volta quando quiser. Vídeos e arquivos maiores são salvos como referência (nome, categoria e uma nota sua com o link de onde estão) — vídeos gerados por IA costumam pesar demais pra guardar aqui dentro com segurança.
  </p>

  <div class="vault-filters" id="vaultFilters"></div>

  <div class="vault-list" id="vaultList"></div>
</section>

<footer>Central de IA · feita para o fluxo de trabalho do Gestify e do Nexo</footer>

<script>
/* ---------------- Brand logos (embedded as base64 SVG data URIs) ----------------
   Generated locally so cards never depend on an external favicon service —
   they render instantly and never break if a third-party icon host is slow,
   blocked, or returns nothing for a given domain.
------------------------------------------------------------------------------- */
const LOGOS = {
  'Framer': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzBBMEEwQSIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0ZGRkZGRiI+RjwvdGV4dD48L3N2Zz4=',
  'Claude Code': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iI0RBNzc1NiIvPjxnIGZpbGw9IiNGMkU4REEiPgo8cGF0aCBkPSJNNDAgMTQgTDQ1IDM0IEw2NSA0MCBMNDUgNDYgTDQwIDY2IEwzNSA0NiBMMTUgNDAgTDM1IDM0IFoiLz4KPC9nPjwvc3ZnPg==',
  'Claude': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iI0RBNzc1NiIvPjxnIGZpbGw9IiNGMkU4REEiPgo8cGF0aCBkPSJNNDAgMTQgTDQ1IDM0IEw2NSA0MCBMNDUgNDYgTDQwIDY2IEwzNSA0NiBMMTUgNDAgTDM1IDM0IFoiLz4KPC9nPjwvc3ZnPg==',
  'Claude (com busca)': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iI0RBNzc1NiIvPjxnIGZpbGw9IiNGMkU4REEiPgo8cGF0aCBkPSJNNDAgMTQgTDQ1IDM0IEw2NSA0MCBMNDUgNDYgTDQwIDY2IEwzNSA0NiBMMTUgNDAgTDM1IDM0IFoiLz4KPC9nPjwvc3ZnPg==',
  'Hostinger AI Builder': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzY3M0RFNiIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0ZGRkZGRiI+SDwvdGV4dD48L3N2Zz4=',
  'Wix ADI': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzBBMEEwQSIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSIzOCIgZmlsbD0iI0ZGRkZGRiI+VzwvdGV4dD48L3N2Zz4=',
  'Midjourney': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzBBMEEwQSIvPjxwYXRoIGQ9Ik00MCAxMCBDNDEgMjggMzAgMzkgMTIgNDAgQzMwIDQxIDQxIDUyIDQwIDcwIEMzOSA1MiA1MCA0MSA2OCA0MCBDNTAgMzkgMzkgMjggNDAgMTAgWiIgZmlsbD0iI0ZGRkZGRiIvPjwvc3ZnPg==',
  'Nano Banana': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48ZGVmcz48bGluZWFyR3JhZGllbnQgaWQ9ImciIHgxPSIwJSIgeTE9IjAlIiB4Mj0iMTAwJSIgeTI9IjEwMCUiPjxzdG9wIG9mZnNldD0iMCUiIHN0b3AtY29sb3I9IiM0Mjg1RjQiLz48c3RvcCBvZmZzZXQ9IjEwMCUiIHN0b3AtY29sb3I9IiM5QjcyQ0IiLz48L2xpbmVhckdyYWRpZW50PjwvZGVmcz48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0idXJsKCNnKSIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0MCIgZmlsbD0iI0ZGRkZGRiI+RzwvdGV4dD48L3N2Zz4=',
  'Flux 2 Pro': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzEwMTgyMCIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0VBQjY3NiI+RjwvdGV4dD48L3N2Zz4=',
  'Ideogram v3': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzBBMEEwQSIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0ZGRkZGRiI+STwvdGV4dD48L3N2Zz4=',
  'Veo 3': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzQyODVGNCIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0ZGRkZGRiI+VjwvdGV4dD48L3N2Zz4=',
  'Sora': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzBBMEEwQSIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0ZGRkZGRiI+UzwvdGV4dD48L3N2Zz4=',
  'Kling': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzBFQTVBNSIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSIzOCIgZmlsbD0iI0ZGRkZGRiI+SzwvdGV4dD48L3N2Zz4=',
  'Runway': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzBBMEEwQSIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0ZGRkZGRiI+UjwvdGV4dD48L3N2Zz4=',
  'ChatGPT': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzEwQTM3RiIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0ZGRkZGRiIgc3Ryb2tlLXdpZHRoPSI1IiBzdHJva2UtbGluZWNhcD0icm91bmQiPgo8Y2lyY2xlIGN4PSI0MCIgY3k9IjI0IiByPSI4Ii8+CjxjaXJjbGUgY3g9IjU4IiBjeT0iNDYiIHI9IjgiLz4KPGNpcmNsZSBjeD0iMjIiIGN5PSI0NiIgcj0iOCIvPgo8Y2lyY2xlIGN4PSI0MCIgY3k9IjYwIiByPSI4Ii8+CjxwYXRoIGQ9Ik00MCAzMiBMNDAgNTIgTTMzIDI4IEwyNyA0MiBNNDcgMjggTDUzIDQyIE0zMyA1MiBMMjcgNDYgTTQ3IDUyIEw1MyA0NiIvPgo8L2c+PC9zdmc+',
  'ChatGPT (com busca)': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzEwQTM3RiIvPjxnIGZpbGw9Im5vbmUiIHN0cm9rZT0iI0ZGRkZGRiIgc3Ryb2tlLXdpZHRoPSI1IiBzdHJva2UtbGluZWNhcD0icm91bmQiPgo8Y2lyY2xlIGN4PSI0MCIgY3k9IjI0IiByPSI4Ii8+CjxjaXJjbGUgY3g9IjU4IiBjeT0iNDYiIHI9IjgiLz4KPGNpcmNsZSBjeD0iMjIiIGN5PSI0NiIgcj0iOCIvPgo8Y2lyY2xlIGN4PSI0MCIgY3k9IjYwIiByPSI4Ii8+CjxwYXRoIGQ9Ik00MCAzMiBMNDAgNTIgTTMzIDI4IEwyNyA0MiBNNDcgMjggTDUzIDQyIE0zMyA1MiBMMjcgNDYgTTQ3IDUyIEw1MyA0NiIvPgo8L2c+PC9zdmc+',
  'Perplexity': 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA4MCA4MCIgd2lkdGg9IjgwIiBoZWlnaHQ9IjgwIj48cmVjdCB3aWR0aD0iODAiIGhlaWdodD0iODAiIHJ4PSIxOCIgZmlsbD0iIzIwODA4RCIvPjx0ZXh0IHg9IjUwJSIgeT0iNTMlIiB0ZXh0LWFuY2hvcj0ibWlkZGxlIiBkb21pbmFudC1iYXNlbGluZT0ibWlkZGxlIiBmb250LWZhbWlseT0iQXJpYWwsIEhlbHZldGljYSwgc2Fucy1zZXJpZiIgZm9udC13ZWlnaHQ9IjgwMCIgZm9udC1zaXplPSI0NCIgZmlsbD0iI0ZGRkZGRiI+UDwvdGV4dD48L3N2Zz4='
};

/* ---------------- Data: categories + tools ---------------- */
const CATEGORIES = [
  {
    id: "sites",
    label: "Sites & Landing Pages",
    tools: [
      { name: "Framer", tag: "Recomendada", desc: "Design sofisticado com IA e controle visual fino. A melhor opção pra quem quer um site com cara editorial, sem parecer template.", url: "https://www.framer.com" },
      { name: "Claude Code", tag: "Controle total", desc: "IA que programa por você no terminal ou VS Code. Rota pra quem quer código real, animações customizadas e zero cara de site genérico.", url: "https://claude.com/product/claude-code" },
      { name: "Hostinger AI Builder", tag: "Rápido", desc: "Site completo com hospedagem, domínio e e-mail marketing já configurados. Bom pra MVP ou página institucional simples.", url: "https://www.hostinger.com/ai-website-builder" },
      { name: "Wix ADI", tag: "Iniciante", desc: "Responde perguntas simples e a IA monta a estrutura, design e conteúdo sozinha. Fácil, mas limitado pra projetos mais complexos.", url: "https://www.wix.com" }
    ]
  },
  {
    id: "imagens",
    label: "Imagens & Design",
    tools: [
      { name: "Midjourney", tag: "Recomendada", desc: "A que mais entrega o visual cinematográfico e com 'alma artística'. Ótima pra concept art, ilustração e identidade visual de marca.", url: "https://www.midjourney.com" },
      { name: "Nano Banana", tag: "Edição & texto", desc: "Forte em edição, consistência de personagem/produto e renderizar texto dentro da imagem — bom pra flyers e banners.", url: "https://gemini.google.com" },
      { name: "Flux 2 Pro", tag: "Fotorrealismo", desc: "Detalhes que enganam o olho: catchlights reais, fios de cabelo, vidro com refração. Ideal pra product shots e fotografia de arquitetura.", url: "https://bfl.ai" },
      { name: "Ideogram v3", tag: "Tipografia", desc: "Líder quando o texto dentro da imagem precisa sair legível de verdade — placas, capas, posts com copy embutida.", url: "https://ideogram.ai" }
    ]
  },
  {
    id: "video",
    label: "Vídeo",
    tools: [
      { name: "Veo 3", tag: "Recomendada", desc: "Resultados realistas e consistentes com o melhor custo-benefício do mercado hoje. Ideal pra vídeos de marketing sem estourar orçamento.", url: "https://labs.google/flow" },
      { name: "Sora", tag: "Qualidade máxima", desc: "Vídeos ultra-realistas, física precisa e iluminação cinematográfica. O nível mais alto de qualidade disponível.", url: "https://openai.com/sora" },
      { name: "Kling", tag: "Personagens consistentes", desc: "Treina rostos e mantém múltiplos personagens idênticos entre cenas diferentes. Bom pra série de vídeos narrativos.", url: "https://klingai.com" },
      { name: "Runway", tag: "Rápido", desc: "Prático e fácil de usar, mas não é a melhor escolha se você precisa de qualidade cinematográfica de verdade.", url: "https://runwayml.com" }
    ]
  },
  {
    id: "texto",
    label: "Texto & Copy",
    tools: [
      { name: "Claude", tag: "Recomendada", desc: "Melhor pra tudo que exige tom de marca, textos longos e refinados — proposta comercial, landing copy, e-mails.", url: "https://claude.ai" },
      { name: "ChatGPT", tag: "Generalista", desc: "Multimodal e versátil, bom assistente universal pra tarefas do dia a dia.", url: "https://chatgpt.com" }
    ]
  },
  {
    id: "pesquisa",
    label: "Pesquisa",
    tools: [
      { name: "Perplexity", tag: "Recomendada", desc: "Focado 100% em pesquisa com fontes claras e verificáveis — ótimo pra levantamento de mercado.", url: "https://www.perplexity.ai" },
      { name: "Claude (com busca)", tag: "Contexto profundo", desc: "Busca ativa combinada com raciocínio mais longo, bom pra pesquisa que exige análise, não só fatos soltos.", url: "https://claude.ai" },
      { name: "ChatGPT (com busca)", tag: "Rápido", desc: "Busca integrada pra respostas rápidas e diretas do dia a dia.", url: "https://chatgpt.com" }
    ]
  }
];

/* ---------------- Render carousels ---------------- */
const rowsEl = document.getElementById('rows');
CATEGORIES.forEach(cat => {
  const section = document.createElement('section');
  section.className = 'row';
  section.id = cat.id;
  section.innerHTML = `
    <div class="row-head">
      <h2>${cat.label}</h2>
      <span>${cat.tools.length} ferramentas</span>
    </div>
    <div class="track-wrap">
      <button class="scroll-btn left" aria-label="Rolar para esquerda">&#8249;</button>
      <div class="track">
        ${cat.tools.map(t => `
          <div class="card">
            <div class="brand-row">
              <div class="brand-logo">
                <img src="${LOGOS[t.name] || ''}" alt="${t.name}">
              </div>
              <div class="tool-name">${t.name}</div>
            </div>
            <span class="tag">${t.tag}</span>
            <p>${t.desc}</p>
            <a class="go" href="${t.url}" target="_blank" rel="noopener">Acessar &#8594;</a>
          </div>
        `).join('')}
      </div>
      <button class="scroll-btn right" aria-label="Rolar para direita">&#8250;</button>
    </div>
  `;
  rowsEl.appendChild(section);

  const track = section.querySelector('.track');
  section.querySelector('.scroll-btn.left').onclick = () => track.scrollBy({ left: -560, behavior: 'smooth' });
  section.querySelector('.scroll-btn.right').onclick = () => track.scrollBy({ left: 560, behavior: 'smooth' });
});

/* ---------------- Vault (persistent storage) ----------------
   Storage layout:
   - 'vault:index' (personal, not shared) -> JSON array of lightweight metadata entries
     { id, name, size, mime, category, date, hasFile, note }
   - 'vault:file:<id>' (personal, not shared) -> JSON { dataUrl } — only created when hasFile is true

   Splitting the big file payloads into their own keys (instead of one giant
   key holding everything) means the vault can hold many files without ever
   pushing a single key over the 5MB per-key storage limit.
------------------------------------------------------------- */
const VAULT_INDEX_KEY = 'vault:index';
// Raw file size cap before base64 encoding. Base64 inflates size by ~1.37x
// (4/3 ratio + the "data:mime;base64," prefix), so a 3.5MB raw file becomes
// roughly 4.7-4.8MB encoded — safely under the 5MB per-key storage limit.
const MAX_INLINE_BYTES = 3.5 * 1024 * 1024;

let vaultIndex = [];
let activeFilter = 'all';

const dropzone = document.getElementById('dropzone');
const fileInput = document.getElementById('fileInput');
const vaultList = document.getElementById('vaultList');
const vaultFilters = document.getElementById('vaultFilters');
const vaultStatus = document.getElementById('vaultStatus');
const pickBtn = document.getElementById('pickBtn');

const CATEGORY_OPTIONS = ['Sites', 'Imagens', 'Vídeo', 'Texto', 'Pesquisa', 'Outro'];

function setStatus(msg, isError){
  vaultStatus.textContent = msg || '';
  vaultStatus.classList.toggle('error', !!isError);
}

function iconFor(mime, name){
  if (mime && mime.startsWith('image/')) return '🖼️';
  if (mime && mime.startsWith('video/')) return '🎬';
  if (name && name.toLowerCase().endsWith('.pdf')) return '📄';
  return '📁';
}

function fmtSize(bytes){
  if (bytes < 1024) return bytes + ' B';
  if (bytes < 1024*1024) return (bytes/1024).toFixed(1) + ' KB';
  return (bytes/(1024*1024)).toFixed(1) + ' MB';
}

async function loadVaultIndex(){
  try{
    const res = await window.storage.get(VAULT_INDEX_KEY, false);
    vaultIndex = res && res.value ? JSON.parse(res.value) : [];
  }catch(e){
    // Key not found yet (first-time use) or transient error — start empty.
    vaultIndex = [];
  }
  renderFilters();
  renderVaultList();
}

async function saveVaultIndex(){
  try{
    const result = await window.storage.set(VAULT_INDEX_KEY, JSON.stringify(vaultIndex), false);
    if (!result) throw new Error('Resposta vazia do storage');
    return true;
  }catch(e){
    console.error('Erro ao salvar o índice do cofre:', e);
    setStatus('Não consegui salvar a lista de arquivos agora. Tente novamente.', true);
    return false;
  }
}

function renderFilters(){
  const cats = ['all', ...CATEGORY_OPTIONS];
  vaultFilters.innerHTML = cats.map(c => `
    <button data-cat="${c}" class="${activeFilter === c ? 'active' : ''}">${c === 'all' ? 'Tudo' : c}</button>
  `).join('');
  vaultFilters.querySelectorAll('button').forEach(btn => {
    btn.onclick = () => { activeFilter = btn.dataset.cat; renderFilters(); renderVaultList(); };
  });
}

function renderVaultList(){
  const items = activeFilter === 'all' ? vaultIndex : vaultIndex.filter(e => e.category === activeFilter);
  if (items.length === 0){
    vaultList.innerHTML = `<div class="empty-state">Nenhum arquivo aqui ainda. Suba o primeiro assim que sair de uma IA.</div>`;
    return;
  }
  vaultList.innerHTML = items.slice().reverse().map(entry => `
    <div class="vault-item" data-id="${entry.id}">
      <div class="thumb">${iconFor(entry.mime, entry.name)}</div>
      <div class="meta">
        <div class="name">${entry.name}</div>
        <div class="sub">
          <span>${fmtSize(entry.size)}</span>
          <span>${new Date(entry.date).toLocaleDateString('pt-BR')}</span>
          ${!entry.hasFile ? '<span>somente referência</span>' : ''}
        </div>
      </div>
      <div class="cat-badge">${entry.category}</div>
      <div class="actions">
        ${entry.hasFile ? `<button class="download">Baixar</button>` : (entry.note ? `<button class="viewnote">Ver link</button>` : '')}
        <button class="del">Remover</button>
      </div>
    </div>
  `).join('');

  vaultList.querySelectorAll('.vault-item').forEach(itemEl => {
    const id = itemEl.dataset.id;
    const entry = vaultIndex.find(e => e.id === id);

    const dl = itemEl.querySelector('.download');
    if (dl){
      dl.onclick = async () => {
        dl.disabled = true;
        const original = dl.textContent;
        dl.textContent = 'Buscando…';
        try{
          const fileRes = await window.storage.get('vault:file:' + id, false);
          if (!fileRes || !fileRes.value) throw new Error('Arquivo não encontrado');
          const data = JSON.parse(fileRes.value);
          const a = document.createElement('a');
          a.href = data.dataUrl;
          a.download = entry.name;
          a.click();
        }catch(e){
          console.error('Erro ao baixar arquivo:', e);
          alert('Não consegui recuperar esse arquivo agora. Tente novamente em instantes.');
        }finally{
          dl.disabled = false;
          dl.textContent = original;
        }
      };
    }

    const vn = itemEl.querySelector('.viewnote');
    if (vn){
      vn.onclick = () => alert(entry.note || 'Sem link salvo.');
    }

    itemEl.querySelector('.del').onclick = async () => {
      if (!confirm(`Remover "${entry.name}" do cofre?`)) return;
      const prevIndex = vaultIndex;
      vaultIndex = vaultIndex.filter(e => e.id !== id);
      const ok = await saveVaultIndex();
      if (!ok){
        vaultIndex = prevIndex; // revert on failure so UI doesn't lie about state
        renderVaultList();
        return;
      }
      if (entry.hasFile){
        try{ await window.storage.delete('vault:file:' + id, false); }
        catch(e){ /* file key cleanup best-effort; index is already the source of truth */ }
      }
      setStatus('Arquivo removido.', false);
      renderVaultList();
    };
  });
}

function fileToDataUrl(file){
  return new Promise((resolve, reject) => {
    const r = new FileReader();
    r.onload = () => resolve(r.result);
    r.onerror = reject;
    r.readAsDataURL(file);
  });
}

async function handleFiles(fileList){
  pickBtn.setAttribute('disabled', 'true');
  setStatus('Salvando…', false);
  let savedCount = 0;

  for (const file of Array.from(fileList)){
    let category = 'Outro';
    const guess = prompt(`Categoria de "${file.name}"?\n\nDigite: Sites, Imagens, Vídeo, Texto ou Pesquisa`, 'Imagens');
    if (guess && CATEGORY_OPTIONS.some(c => c.toLowerCase() === guess.trim().toLowerCase())){
      category = CATEGORY_OPTIONS.find(c => c.toLowerCase() === guess.trim().toLowerCase());
    }

    const id = 'f_' + Date.now() + '_' + Math.random().toString(36).slice(2, 8);
    const entry = {
      id,
      name: file.name,
      size: file.size,
      mime: file.type,
      category,
      date: Date.now(),
      hasFile: false,
      note: ''
    };

    if (file.size <= MAX_INLINE_BYTES){
      try{
        const dataUrl = await fileToDataUrl(file);
        const fileSaved = await window.storage.set('vault:file:' + id, JSON.stringify({ dataUrl }), false);
        if (!fileSaved) throw new Error('Falha ao gravar conteúdo do arquivo');
        entry.hasFile = true;
      }catch(e){
        console.error('Erro ao salvar conteúdo do arquivo, guardando só como referência:', e);
        entry.note = 'Falha ao guardar o arquivo completo — suba novamente se precisar dele salvo aqui.';
      }
    } else {
      const note = prompt(`"${file.name}" é grande demais pra guardar completo aqui (${fmtSize(file.size)}). Cole abaixo um link onde ele está salvo (Drive, etc.) — vou guardar essa referência:`, '');
      entry.note = note || '';
    }

    vaultIndex.push(entry);
    const ok = await saveVaultIndex();
    if (ok) savedCount++;
    else {
      // Roll back this entry if the index write failed, and clean up any orphaned file key.
      vaultIndex = vaultIndex.filter(e => e.id !== id);
      if (entry.hasFile){
        try{ await window.storage.delete('vault:file:' + id, false); } catch(e){}
      }
    }
  }

  pickBtn.removeAttribute('disabled');
  if (savedCount === fileList.length){
    setStatus(`${savedCount} arquivo(s) salvo(s) com sucesso.`, false);
  } else if (savedCount > 0){
    setStatus(`${savedCount} de ${fileList.length} arquivo(s) salvos. Alguns falharam — tente novamente.`, true);
  } else {
    setStatus('Não consegui salvar nenhum arquivo agora.', true);
  }
  renderVaultList();
}

dropzone.addEventListener('dragover', e => { e.preventDefault(); dropzone.classList.add('drag'); });
dropzone.addEventListener('dragleave', () => dropzone.classList.remove('drag'));
dropzone.addEventListener('drop', e => {
  e.preventDefault();
  dropzone.classList.remove('drag');
  if (e.dataTransfer.files.length) handleFiles(e.dataTransfer.files);
});
fileInput.addEventListener('change', e => {
  if (e.target.files.length) handleFiles(e.target.files);
  fileInput.value = '';
});

loadVaultIndex();
</script>

</body>
</html>
