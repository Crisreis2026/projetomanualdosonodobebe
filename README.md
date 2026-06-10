# projetomanualdosonodobebe
Projeto de rotina - Manual do sono do bebê
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="Sono · Conteúdo">
<title>Manual do Sono — Estratégia de Conteúdo</title>
<style>
  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }
  :root {
    --teal-50: #E1F5EE; --teal-600: #0F6E56; --teal-800: #085041;
    --purple-50: #EEEDFE; --purple-600: #534AB7; --purple-800: #3C3489;
    --pink-50: #FBEAF0; --pink-600: #993556; --pink-800: #72243E;
    --blue-50: #E6F1FB; --blue-600: #185FA5; --blue-800: #0C447C;
    --amber-50: #FAEEDA; --amber-600: #854F0B; --amber-800: #633806;
    --gray-50: #F1EFE8; --gray-800: #444441;
    --text-primary: #1a1a1a; --text-secondary: #6b6b6b; --text-tertiary: #9b9b9b;
    --border: #e5e5e5; --bg: #f7f7f5; --surface: #ffffff;
    --radius-md: 8px; --radius-lg: 14px;
  }
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: var(--bg); color: var(--text-primary); min-height: 100vh; padding-bottom: 100px; }

  .header { background: var(--surface); padding: 52px 20px 16px; border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 100; }
  .header-row { display: flex; align-items: center; gap: 12px; margin-bottom: 4px; }
  .logo { width: 36px; height: 36px; border-radius: 50%; background: var(--teal-50); display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }
  .app-title { font-size: 17px; font-weight: 600; color: var(--text-primary); }
  .app-sub { font-size: 12px; color: var(--text-secondary); padding-left: 48px; }

  .bottom-nav { position: fixed; bottom: 0; left: 0; right: 0; background: var(--surface); border-top: 1px solid var(--border); display: flex; padding-bottom: env(safe-area-inset-bottom); z-index: 100; }
  .nav-item { flex: 1; display: flex; flex-direction: column; align-items: center; padding: 10px 4px 8px; border: none; background: none; cursor: pointer; gap: 3px; color: var(--text-tertiary); font-size: 10px; font-family: inherit; transition: color 0.15s; }
  .nav-item.active { color: var(--teal-600); }
  .nav-icon { font-size: 22px; line-height: 1; }

  .panel { display: none; padding: 20px; }
  .panel.active { display: block; }
  .section-label { font-size: 11px; font-weight: 600; color: var(--text-tertiary); text-transform: uppercase; letter-spacing: 0.07em; margin-bottom: 14px; }

  /* SEMANA DE POSTS */
  .week-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg); overflow: hidden; margin-bottom: 12px; }
  .week-header { padding: 10px 16px; background: var(--bg); border-bottom: 1px solid var(--border); font-size: 11px; font-weight: 700; color: var(--text-tertiary); text-transform: uppercase; letter-spacing: 0.06em; }
  .post-row { display: flex; align-items: flex-start; gap: 12px; padding: 14px 16px; border-bottom: 1px solid var(--border); }
  .post-row:last-child { border-bottom: none; }
  .post-day-col { min-width: 36px; display: flex; flex-direction: column; align-items: center; gap: 4px; padding-top: 2px; }
  .post-day { font-size: 11px; font-weight: 700; color: var(--text-tertiary); text-transform: uppercase; }
  .format-pill { font-size: 10px; font-weight: 700; padding: 2px 7px; border-radius: 20px; white-space: nowrap; }
  .post-body { flex: 1; min-width: 0; }
  .post-desc { font-size: 14px; color: var(--text-primary); font-weight: 500; margin-bottom: 6px; line-height: 1.4; }
  .resp-row { display: flex; gap: 6px; flex-wrap: wrap; }
  .resp-chip { font-size: 11px; padding: 3px 9px; border-radius: 20px; display: flex; align-items: center; gap: 4px; }

  /* STORIES */
  .day-card { background: var(--surface); border-radius: var(--radius-lg); border: 1px solid var(--border); padding: 14px 16px; margin-bottom: 10px; display: flex; gap: 14px; align-items: flex-start; }
  .day-pill { min-width: 40px; height: 40px; border-radius: 10px; display: flex; align-items: center; justify-content: center; font-size: 12px; font-weight: 700; flex-shrink: 0; }
  .day-body { flex: 1; min-width: 0; }
  .day-title { font-size: 14px; font-weight: 600; color: var(--text-primary); margin-bottom: 4px; line-height: 1.3; }
  .day-desc { font-size: 13px; color: var(--text-secondary); line-height: 1.5; }
  .tags { display: flex; flex-wrap: wrap; gap: 6px; margin-top: 8px; }
  .tag { font-size: 11px; font-weight: 500; padding: 3px 9px; border-radius: 20px; }

  /* ROTINA */
  .tl-card { background: var(--surface); border-radius: var(--radius-lg); border: 1px solid var(--border); margin-bottom: 10px; overflow: hidden; }
  .tl-day-header { padding: 10px 16px; background: var(--bg); border-bottom: 1px solid var(--border); font-size: 12px; font-weight: 700; color: var(--text-secondary); text-transform: uppercase; letter-spacing: 0.05em; }
  .tl-task { display: flex; align-items: center; gap: 12px; padding: 12px 16px; border-bottom: 1px solid var(--border); }
  .tl-task:last-child { border-bottom: none; }
  .tl-icon-box { width: 32px; height: 32px; border-radius: 9px; display: flex; align-items: center; justify-content: center; font-size: 16px; flex-shrink: 0; }
  .tl-text { font-size: 14px; color: var(--text-primary); flex: 1; line-height: 1.3; }
  .resp-tag { font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 20px; flex-shrink: 0; }
  .freq-badge { font-size: 11px; font-weight: 500; padding: 3px 9px; border-radius: 20px; flex-shrink: 0; }

  /* RELATÓRIOS */
  .rel-card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg); overflow: hidden; margin-bottom: 10px; }
  .rel-header { padding: 10px 16px; background: var(--bg); border-bottom: 1px solid var(--border); font-size: 11px; font-weight: 700; color: var(--text-tertiary); text-transform: uppercase; letter-spacing: 0.06em; }
  .rel-row { display: flex; align-items: center; gap: 12px; padding: 12px 16px; border-bottom: 1px solid var(--border); }
  .rel-row:last-child { border-bottom: none; }
  .rel-num { width: 28px; height: 28px; border-radius: 50%; background: var(--blue-50); color: var(--blue-800); font-size: 12px; font-weight: 700; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
  .rel-date { font-size: 14px; font-weight: 600; color: var(--text-primary); flex: 1; }
  .rel-day { font-size: 12px; color: var(--text-tertiary); }
  .rel-done { background: var(--teal-50); color: var(--teal-600); font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 20px; }
  .rel-next { background: var(--amber-50); color: var(--amber-800); font-size: 11px; font-weight: 600; padding: 3px 9px; border-radius: 20px; }
  .rel-future { background: var(--gray-50); color: #888; font-size: 11px; padding: 3px 9px; border-radius: 20px; }

  /* CHECKLIST */
  .check-section-title { font-size: 14px; font-weight: 600; color: var(--text-primary); margin-bottom: 8px; margin-top: 20px; }
  .check-section-title:first-child { margin-top: 0; }
  .check-card { background: var(--surface); border-radius: var(--radius-lg); border: 1px solid var(--border); overflow: hidden; margin-bottom: 4px; }
  .check-item { display: flex; align-items: center; gap: 12px; padding: 13px 16px; border-bottom: 1px solid var(--border); cursor: pointer; user-select: none; -webkit-user-select: none; transition: background 0.1s; }
  .check-item:last-child { border-bottom: none; }
  .check-item:active { background: var(--bg); }
  .check-box { width: 22px; height: 22px; border-radius: 7px; border: 2px solid var(--border); flex-shrink: 0; display: flex; align-items: center; justify-content: center; transition: all 0.15s; background: var(--surface); }
  .check-item.done .check-box { background: var(--teal-600); border-color: var(--teal-600); }
  .check-icon { display: none; font-size: 13px; color: white; }
  .check-item.done .check-icon { display: block; }
  .check-label { font-size: 14px; color: var(--text-primary); line-height: 1.3; flex: 1; }
  .check-item.done .check-label { color: var(--text-tertiary); text-decoration: line-through; }
  .check-resp { font-size: 10px; font-weight: 700; padding: 2px 7px; border-radius: 20px; flex-shrink: 0; }

  .progress-bar-wrap { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 16px; margin-top: 20px; }
  .progress-top { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 10px; }
  .progress-label { font-size: 13px; color: var(--text-secondary); }
  .progress-pct { font-size: 20px; font-weight: 700; color: var(--teal-600); }
  .progress-track { height: 8px; background: var(--bg); border-radius: 10px; overflow: hidden; }
  .progress-fill { height: 100%; background: var(--teal-600); border-radius: 10px; transition: width 0.3s ease; width: 0%; }
  .progress-counts { display: flex; justify-content: space-between; margin-top: 8px; font-size: 12px; color: var(--text-tertiary); }
</style>
</head>
<body>

<div class="header">
  <div class="header-row">
    <div class="logo">🌙</div>
    <span class="app-title">Manual do Sono</span>
  </div>
  <div class="app-sub">Estratégia de Conteúdo · Bruna & Cris</div>
</div>

<!-- POSTS DO FEED -->
<div id="panel-posts" class="panel active">
  <div class="section-label">3 posts por semana — Feed</div>

  <div class="week-card">
    <div class="week-header">Toda semana — Feed</div>

    <div class="post-row">
      <div class="post-day-col">
        <div class="post-day">Ter</div>
        <span class="format-pill" style="background:var(--pink-50);color:var(--pink-600);">Reels</span>
      </div>
      <div class="post-body">
        <div class="post-desc">Reel 1 — roteiro enviado por Cris na quinta anterior, gravado por Bruna na segunda/terça, editado por Cris</div>
        <div class="resp-row">
          <span class="resp-chip" style="background:var(--purple-50);color:var(--purple-800);">✏️ Cris — roteiro</span>
          <span class="resp-chip" style="background:var(--teal-50);color:var(--teal-800);">🎬 Bruna — gravação</span>
          <span class="resp-chip" style="background:var(--amber-50);color:var(--amber-800);">✂️ Cris — edição</span>
        </div>
      </div>
    </div>

    <!-- CARROSSEL — copy e imagens feitos por Cris, sem gravação da Bruna -->
    <div class="post-row">
      <div class="post-day-col">
        <div class="post-day">Qui</div>
        <span class="format-pill" style="background:var(--blue-50);color:var(--blue-600);">Carrossel</span>
      </div>
      <div class="post-body">
        <div class="post-desc">Carrossel — copy e imagens criados e montados por Cris</div>
        <div class="resp-row">
          <span class="resp-chip" style="background:var(--purple-50);color:var(--purple-800);">✏️ Cris — copy</span>
          <span class="resp-chip" style="background:var(--amber-50);color:var(--amber-800);">🖼️ Cris — imagens e montagem</span>
        </div>
      </div>
    </div>

    <div class="post-row">
      <div class="post-day-col">
        <div class="post-day">Sáb</div>
        <span class="format-pill" style="background:var(--pink-50);color:var(--pink-600);">Reels</span>
      </div>
      <div class="post-body">
        <div class="post-desc">Reel 2 — roteiro enviado por Cris na quinta anterior, gravado por Bruna na segunda/terça, editado por Cris</div>
        <div class="resp-row">
          <span class="resp-chip" style="background:var(--purple-50);color:var(--purple-800);">✏️ Cris — roteiro</span>
          <span class="resp-chip" style="background:var(--teal-50);color:var(--teal-800);">🎬 Bruna — gravação</span>
          <span class="resp-chip" style="background:var(--amber-50);color:var(--amber-800);">✂️ Cris — edição</span>
        </div>
      </div>
    </div>
  </div>

  <div style="background:var(--teal-50);border-radius:var(--radius-md);padding:12px 14px;font-size:13px;color:var(--teal-800);line-height:1.6;">
    <strong>Resumo semanal:</strong> 2 Reels + 1 Carrossel · Cris envia roteiros toda quinta · Bruna grava segunda e terça (apenas Reels) · Cris edita quarta e quinta
  </div>
</div>

<!-- STORIES -->
<div id="panel-stories" class="panel">
  <div class="section-label">Stories — o que postar em cada dia</div>

  <div class="day-card">
    <div class="day-pill" style="background:var(--teal-50);color:var(--teal-800);">Seg</div>
    <div class="day-body">
      <div class="day-title">Bastidor da semana</div>
      <div class="day-desc">Mostra que a semana começou. Pode ser uma foto num lugar tranquilo, um cafezinho, ou uma frase curta sobre o que vem por aí.</div>
      <div class="tags">
        <span class="tag" style="background:var(--teal-50);color:var(--teal-800);">bastidor</span>
        <span class="tag" style="background:var(--gray-50);color:var(--gray-800);">leve</span>
      </div>
    </div>
  </div>

  <div class="day-card">
    <div class="day-pill" style="background:var(--purple-50);color:var(--purple-800);">Ter</div>
    <div class="day-body">
      <div class="day-title">Dica rápida sobre sono</div>
      <div class="day-desc">Uma dica de 1 frase ou enquete simples. Ex: "Você sabia que luz azul atrapalha o sono do bebê?" com caixinha ou enquete Sim/Não.</div>
      <div class="tags">
        <span class="tag" style="background:var(--purple-50);color:var(--purple-800);">dica</span>
        <span class="tag" style="background:var(--amber-50);color:var(--amber-800);">engajamento</span>
      </div>
    </div>
  </div>

  <div class="day-card">
    <div class="day-pill" style="background:var(--pink-50);color:var(--pink-800);">Qua</div>
    <div class="day-body">
      <div class="day-title">Momento pessoal ou motivacional</div>
      <div class="day-desc">Algo que te inspirou, uma frase, ou um momento real. Humaniza sem expor demais. Sem obrigação de postar muito.</div>
      <div class="tags">
        <span class="tag" style="background:var(--pink-50);color:var(--pink-800);">pessoal</span>
        <span class="tag" style="background:var(--gray-50);color:var(--gray-800);">opcional</span>
      </div>
    </div>
  </div>

  <div class="day-card">
    <div class="day-pill" style="background:var(--blue-50);color:var(--blue-800);">Qui</div>
    <div class="day-body">
      <div class="day-title">Divulga o post novo</div>
      <div class="day-desc">Reposte o Reel ou Carrossel que saiu — peça pra quem conhece uma mãe exausta compartilhar. CTA simples e direto.</div>
      <div class="tags">
        <span class="tag" style="background:var(--blue-50);color:var(--blue-800);">divulgação</span>
        <span class="tag" style="background:var(--amber-50);color:var(--amber-800);">CTA</span>
      </div>
    </div>
  </div>

  <div class="day-card">
    <div class="day-pill" style="background:var(--amber-50);color:var(--amber-800);">Sex</div>
    <div class="day-body">
      <div class="day-title">Enquete ou caixinha de perguntas</div>
      <div class="day-desc">Pergunta leve pro fim de semana. Ex: "Seu bebê dorme bem à noite?" Gera material pra posts futuros.</div>
      <div class="tags">
        <span class="tag" style="background:var(--amber-50);color:var(--amber-800);">engajamento</span>
        <span class="tag" style="background:var(--purple-50);color:var(--purple-800);">pesquisa</span>
      </div>
    </div>
  </div>

  <div class="day-card">
    <div class="day-pill" style="background:var(--gray-50);color:var(--gray-800);">Sáb</div>
    <div class="day-body">
      <div class="day-title">Descanso — sem obrigação</div>
      <div class="day-desc">Nada ou algo muito espontâneo. Se aparecer um momento bonito, posta. Se não, não posta.</div>
      <div class="tags"><span class="tag" style="background:var(--gray-50);color:var(--gray-800);">opcional</span></div>
    </div>
  </div>

  <div class="day-card">
    <div class="day-pill" style="background:var(--gray-50);color:var(--gray-800);">Dom</div>
    <div class="day-body">
      <div class="day-title">Descanso — sem obrigação</div>
      <div class="day-desc">Se quiser, um sticker de "boa semana". Ou nada mesmo.</div>
      <div class="tags"><span class="tag" style="background:var(--gray-50);color:var(--gray-800);">opcional</span></div>
    </div>
  </div>
</div>

<!-- ROTINA -->
<div id="panel-rotina" class="panel">
  <div class="section-label">Quem faz o quê em cada dia</div>

  <div class="tl-card">
    <div class="tl-day-header">Quinta (semana anterior)</div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--purple-50);">✏️</div>
      <div class="tl-text">Cris envia os roteiros dos 2 Reels da próxima semana para Bruna</div>
      <span class="resp-tag" style="background:var(--purple-50);color:var(--purple-800);">Cris</span>
    </div>
  </div>

  <div class="tl-card">
    <div class="tl-day-header">Segunda</div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--teal-50);">🎬</div>
      <div class="tl-text">Bruna grava os 2 Reels da semana</div>
      <span class="resp-tag" style="background:var(--teal-50);color:var(--teal-800);">Bruna</span>
    </div>
  </div>

  <div class="tl-card">
    <div class="tl-day-header">Terça</div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--teal-50);">🎬</div>
      <div class="tl-text">Bruna finaliza gravações dos Reels e envia arquivos para Cris</div>
      <span class="resp-tag" style="background:var(--teal-50);color:var(--teal-800);">Bruna</span>
    </div>
  </div>

  <div class="tl-card">
    <div class="tl-day-header">Quarta e Quinta</div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--amber-50);">✂️</div>
      <div class="tl-text">Cris edita os 2 Reels e cria o Carrossel (copy + imagens + montagem)</div>
      <span class="resp-tag" style="background:var(--amber-50);color:var(--amber-800);">Cris</span>
    </div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--purple-50);">✏️</div>
      <div class="tl-text">Cris envia roteiros dos Reels da semana seguinte para Bruna</div>
      <span class="resp-tag" style="background:var(--purple-50);color:var(--purple-800);">Cris</span>
    </div>
  </div>

  <div class="tl-card">
    <div class="tl-day-header">Publicação na semana</div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--pink-50);">📱</div>
      <div class="tl-text">Terça — Reel 1 publicado</div>
      <span class="resp-tag" style="background:var(--pink-50);color:var(--pink-800);">Reels</span>
    </div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--blue-50);">📱</div>
      <div class="tl-text">Quinta — Carrossel publicado</div>
      <span class="resp-tag" style="background:var(--blue-50);color:var(--blue-800);">Carrossel</span>
    </div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--pink-50);">📱</div>
      <div class="tl-text">Sábado — Reel 2 publicado</div>
      <span class="resp-tag" style="background:var(--pink-50);color:var(--pink-800);">Reels</span>
    </div>
  </div>

  <div class="tl-card">
    <div class="tl-day-header">A cada 15 dias</div>
    <div class="tl-task">
      <div class="tl-icon-box" style="background:var(--pink-50);">👥</div>
      <div class="tl-text">Reunião de estratégia — Bruna + Cris</div>
      <span class="freq-badge" style="background:var(--purple-50);color:var(--purple-800);">quinzenal</span>
    </div>
  </div>
</div>

<!-- RELATÓRIOS -->
<div id="panel-relatorios" class="panel">
  <div class="section-label">Cronograma de relatórios de anúncios — a cada 7 dias</div>

  <div class="rel-card">
    <div class="rel-header">Próximas datas · início 22/06/2025</div>

    <div class="rel-row">
      <div class="rel-num">1</div>
      <div>
        <div class="rel-date">22 de junho</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-next">1º relatório</span>
    </div>
    <div class="rel-row">
      <div class="rel-num">2</div>
      <div>
        <div class="rel-date">29 de junho</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-future">agendado</span>
    </div>
    <div class="rel-row">
      <div class="rel-num">3</div>
      <div>
        <div class="rel-date">6 de julho</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-future">agendado</span>
    </div>
    <div class="rel-row">
      <div class="rel-num">4</div>
      <div>
        <div class="rel-date">13 de julho</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-future">agendado</span>
    </div>
    <div class="rel-row">
      <div class="rel-num">5</div>
      <div>
        <div class="rel-date">20 de julho</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-future">agendado</span>
    </div>
    <div class="rel-row">
      <div class="rel-num">6</div>
      <div>
        <div class="rel-date">27 de julho</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-future">agendado</span>
    </div>
    <div class="rel-row">
      <div class="rel-num">7</div>
      <div>
        <div class="rel-date">3 de agosto</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-future">agendado</span>
    </div>
    <div class="rel-row">
      <div class="rel-num">8</div>
      <div>
        <div class="rel-date">10 de agosto</div>
        <div class="rel-day">domingo</div>
      </div>
      <span class="rel-future">agendado</span>
    </div>
  </div>

  <div style="background:var(--blue-50);border-radius:var(--radius-md);padding:12px 14px;font-size:13px;color:var(--blue-800);line-height:1.6;">
    📊 <strong>Responsável:</strong> Cris envia o relatório toda semana na data marcada · Bruna recebe e analisa os números
  </div>
</div>

<!-- CHECKLIST -->
<div id="panel-checklist" class="panel">
  <div class="section-label">Checklist da semana</div>

  <div class="check-section-title">Cris — roteiro, carrossel e edição</div>
  <div class="check-card">
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Roteiros dos Reels enviados para Bruna (quinta)</div>
      <span class="check-resp" style="background:var(--purple-50);color:var(--purple-800);">Cris</span>
    </div>
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Reel 1 editado e pronto</div>
      <span class="check-resp" style="background:var(--purple-50);color:var(--purple-800);">Cris</span>
    </div>
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Carrossel criado — copy, imagens e montagem (Cris)</div>
      <span class="check-resp" style="background:var(--purple-50);color:var(--purple-800);">Cris</span>
    </div>
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Reel 2 editado e pronto</div>
      <span class="check-resp" style="background:var(--purple-50);color:var(--purple-800);">Cris</span>
    </div>
  </div>

  <div class="check-section-title">Bruna — gravações e publicação</div>
  <div class="check-card">
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Reel 1 gravado e enviado para Cris</div>
      <span class="check-resp" style="background:var(--teal-50);color:var(--teal-800);">Bruna</span>
    </div>
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Reel 2 gravado e enviado para Cris</div>
      <span class="check-resp" style="background:var(--teal-50);color:var(--teal-800);">Bruna</span>
    </div>
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Reel 1 publicado (terça)</div>
      <span class="check-resp" style="background:var(--teal-50);color:var(--teal-800);">Bruna</span>
    </div>
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Carrossel publicado (quinta)</div>
      <span class="check-resp" style="background:var(--teal-50);color:var(--teal-800);">Bruna</span>
    </div>
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Reel 2 publicado (sábado)</div>
      <span class="check-resp" style="background:var(--teal-50);color:var(--teal-800);">Bruna</span>
    </div>
  </div>

  <div class="check-section-title">Relatório e reunião</div>
  <div class="check-card">
    <div class="check-item" onclick="toggleCheck(this)">
      <div class="check-box"><span class="check-icon">✓</span></div>
      <div class="check-label">Relatório de anúncios enviado (a cada 7 dias)</div>
      <span class="check-resp" style="background:var(--purple-50);color:var(--purple-800);">Cris</span>
    </div>
  </div>

  <div class="progress-bar-wrap">
    <div class="progress-top">
      <span class="progress-label">Progresso da semana</span>
      <span class="progress-pct" id="pct">0%</span>
    </div>
    <div class="progress-track">
      <div class="progress-fill" id="fill"></div>
    </div>
    <div class="progress-counts">
      <span id="done-lbl">0 concluídos</span>
      <span id="remain-lbl">10 restantes</span>
    </div>
  </div>
</div>

<!-- BOTTOM NAV -->
<nav class="bottom-nav">
  <button class="nav-item active" onclick="showPanel('posts', this)">
    <span class="nav-icon">📱</span>
    Posts
  </button>
  <button class="nav-item" onclick="showPanel('stories', this)">
    <span class="nav-icon">📅</span>
    Stories
  </button>
  <button class="nav-item" onclick="showPanel('rotina', this)">
    <span class="nav-icon">🗓️</span>
    Rotina
  </button>
  <button class="nav-item" onclick="showPanel('relatorios', this)">
    <span class="nav-icon">📊</span>
    Relatórios
  </button>
  <button class="nav-item" onclick="showPanel('checklist', this)">
    <span class="nav-icon">✅</span>
    Checklist
  </button>
</nav>

<script>
function showPanel(id, btn) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(b => b.classList.remove('active'));
  document.getElementById('panel-' + id).classList.add('active');
  if (btn) btn.classList.add('active');
}
function toggleCheck(el) {
  el.classList.toggle('done');
  updateProgress();
}
function updateProgress() {
  const all = document.querySelectorAll('.check-item');
  const done = document.querySelectorAll('.check-item.done').length;
  const total = all.length;
  const pct = Math.round((done / total) * 100);
  document.getElementById('pct').textContent = pct + '%';
  document.getElementById('fill').style.width = pct + '%';
  document.getElementById('done-lbl').textContent = done + ' concluído' + (done !== 1 ? 's' : '');
  document.getElementById('remain-lbl').textContent = (total - done) + ' restante' + ((total - done) !== 1 ? 's' : '');
}
</script>
</body>
</html>
