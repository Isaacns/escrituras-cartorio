# CHANGELOG — Escrituras Cartório Praia do Forte

Esquema de versão: `APP_VERSION` (const no `index.html`/`consulta.html`), também exibido no rodapé da sidebar.

## v2.7.0 — 2026-12-02 · Armazenamento por ano (backend "anos-1")
- `Code-AUTH.gs`: a aba `dados` guarda um JSON por ano — A2 = 2026 (layout antigo, B2 = 2026), linha 3+ = coluna A JSON / coluna B ano. Limite de 45 mil caracteres passa a ser POR ANO (teto total de sanidade 2 mi). Save separa por ano e só regrava/historia o ano que mudou (`historico` ganha coluna D = ano). GET junta tudo e devolve `backend: 'anos-1'`. Ano fora de 2026–2100 = 400.
- API inalterada: painel, portal, widget e app Visita seguem lendo/gravando a base inteira. Front: aviso de tamanho agora por ano. Cache `esc26-v2.7.0`.
- Backup do backend anterior: `_auth-2026-09-11/_backup-Code-AUTH-2026-12-02-antes-anos.gs`.
- Grava 2026 (A2) por último; leitura ignora linha 3+ sem ano válido em B. **Rollback** para o backend antigo: editar só 2026 enquanto estiver nele (2027+ fica invisível e a linha própria do ano prevaleceria ao voltar). Verificador cego: APROVADO com ressalvas (R1, 02/12/2026).

## v2.6.1 — 2026-12-02 · Total gravado no fechamento do mês
- `fecharMes` grava `config.fechamento = { total, em, versao }`; `calcMes` virou um invólucro de `calcMesRegra`: mês **fechado** com total gravado exibe esse total (`c.totalRegra` guarda o recalculado; `c.divergente` avisa se a regra atual daria outro valor).
- Reabrir não apaga o registro; fechar de novo regrava. Confirmação de fechamento mostra o total.
- Meses fechados antes da 2.6.1: `gravarFechamentosFaltantes()` grava uma vez o valor atual (`retroativo: true`), só com sessão de admin e base vinda do servidor (`dbServidor`, zerado a cada `apiLoad`), e só no `boot()` logo após a leitura — nunca no login, para não sobrescrever o servidor com base velha. A confirmação de fechamento mostra o total já com `emAndamento=false` (o mesmo que é gravado).
- Fechamento e relatório mostram "Valor gravado no fechamento em …". Cache `esc26-v2.6.1`.

## v2.6.0 — 2026-12-01 · Meta de 4h + excedente como cortesia (decisão do Isaac)
- Tempo segue contado só no cartório (chegada → saída); deslocamento = R$ 300 da visita.
- `META_VISITA = 240`: relógio e listas mostram a meta do plano (4h). Limite do contrato segue 6h (`MIN_VISITA`).
- Acima de 6h: por padrão **cortesia (isento)** — `calcMesNovo` separa `horas` (só visitas com `cobrarExtra: true`) de `cortesia`; relatórios mostram a linha de cortesia com o valor não cobrado. Modal da visita: "Cobrar a hora extra desta visita".
- Meses fechados: nenhuma visita até Novembro/2026 passou de 6h → nenhum total muda (Novembro segue R$ 1.385). Cache `esc26-v2.6.0`.

## v2.5.1 — 2026-11-27 · Celular (prints do iPhone do Isaac)
- Campos com letra < 16 px faziam o Safari do iPhone ampliar a tela ao tocar (e não voltar): em tela de toque (`pointer:coarse`) input/select/textarea passam a 16 px; `text-size-adjust:100%`.
- App instalado (`black-translucent` + `viewport-fit=cover`): painel `.hdr` com `padding-top:env(safe-area-inset-top)`; Portal com a capa recuada, abas fixas em `top:env(safe-area-inset-top)` e faixa verde sob o relógio; modais respeitam o topo. Medido a 375 px: sem rolagem lateral em nenhuma aba (painel e Portal). Cache `esc26-v2.5.1`.

## v2.5.0 — 2026-11-27 · Virada de ano (decisão do Isaac na Mesa: "um ano por vez, com seletor de ano")
- Chaves: 2026 segue "Janeiro"…"Dezembro" (base intocada, sem migração); de 2027 em diante "Janeiro/2027". Helpers `chaveMes`, `nomeMes`, `anoDe`, `mesesDoAno`, `rotulo`, `anosDisponiveis` (2026 até o maior entre o ano atual e os anos da base), `chaveHoje`.
- `acordoNovo`: ano > 2026 ou mês ≥ Novembro. `calcMes` não mudou.
- Seletor de ano (`#anoSel`) dentro da navegação de mês; ‹ › atravessam o ano; abre no mês atual do ano atual. Relatórios por período, gráfico do ano, formulários e Visita (Cheguei/visita aberta) seguem a chave com ano. Marca "Escrituras 2026" → "Escrituras".
- Backend sem mudança: `validarShape_` aceita qualquer chave de mês. Cache `esc26-v2.5.0`.

## v2.4.1 — 2026-11-27 · Ida à gráfica avulsa
- Tipo de registro `Ida à gráfica` (`SO_GRAF`), só nos meses do acordo novo: R$ 15 cada, fora do pacote; não conta como E/R (`c.regs` passa a ser só entregas/retiradas) nem consome as 2 impressões do pacote. Gráfica travada em Sim no formulário. Status `servico` nas tabelas e no relatório; linha "Idas à gráfica avulsas" no cálculo.
- Observação padrão de registro novo segue o acordo do mês (antes dizia "n/4" também em Novembro). Cache `esc26-v2.4.1`.

## v2.4.0 — 2026-11-27 · Novo acordo com o cartório (a partir de Novembro/2026) + controle de horas da visita
- `calcMes` desvia para `calcMesNovo` quando `acordoNovo(mes)` (índice ≥ 10 = Novembro). Outubro para trás: regra antiga intocada.
- Regra nova: pacote fixo R$ 750 (2 visitas × R$ 300 + 2 E/R × R$ 60 + 2 impressões × R$ 15); visita extra R$ 300; E/R extra R$ 60; impressão extra R$ 15; diligência R$ 130; sem abatimento por visita faltante.
- Hora além de 6h por visita: R$ 70/h em blocos de 30 min (bloco iniciado conta = R$ 35). Visita abaixo de 6h: só registro ("Xh abaixo de 6h").
- Admin: "📍 Cheguei no cartório" / "Encerrar visita" (grava `chegada`/`saida` HH:MM em `idasPF`), contador ao vivo, lançamento manual com chegada/saída no modal. Portal: horários e tempo de cada visita, só leitura.
- Relatórios mensal e por período, Fechamento, Visão Geral e aba Idas mostram a composição nova. Cache `esc26-v2.4.0`.
- Proteções (verificador cego R1): "Encerrar" mede pela data real (grava `saidaData` quando encerra em outro dia) e pede confirmação acima de 12h; lançamento manual pede confirmação quando a saída é antes da chegada, recusa acima de 16h, exige saída em data passada e recusa segunda visita aberta; "Fechar mês" recusa com visita em andamento; campos de horário seguem o mês escolhido no modal.
- Limitação conhecida: a base não guarda ano ("Escrituras 2026"); `acordoNovo` usa o índice do mês. A virada para 2027 precisa ser tratada antes de 01/01/2027.

## v2.3.2 — 2026-10-29 · Abre no mês atual
- `boot()` (painel e portal): `curMonth = MONTHS[new Date().getMonth()]` no lugar do `'Julho'` fixo. Abre no mês corrente mesmo sem registros. Cache `esc26-v2.3.2`.

## v2.3.1 — 2026-10-29 · Versão nova visível (§19) + correções do verificador cego R1 (STAGING — não publicado)
- **Aviso de atualização** (admin e portal): banner fixo "Nova versão disponível — Atualizar agora" (alvo ≥ 40 px, botão "Deixar para depois"). Detecta de dois jeitos: pelo SW (`updatefound`/`statechange` → `installed` com controller, `reg.waiting`, e `controllerchange` quando já havia SW) e por checagem leve do servidor (`fetch(location.pathname, {cache:'no-store'})` ao abrir, ao voltar à aba e a cada 10 min, comparando o `APP_VERSION` do HTML). "Atualizar agora" manda `SKIP_WAITING` ao SW em espera (o `sw.js` agora escuta a mensagem) e recarrega.
- **Tela de Novidades:** `const NOVIDADES` (todas as versões do CHANGELOG, da mais recente para a mais antiga, sem limite) em modal próprio. Admin: item "✨ Novidades" no menu do usuário; portal: link "✨ Novidades" no rodapé (lista no que faz sentido para quem consulta). Abre sozinha na primeira abertura de uma versão nova (última vista em `esc26_nov_vista` / `esc26_nov_vista_portal`).
- **Copiar com confirmação real:** `fallbackCopy` confere o booleano de `document.execCommand('copy')` (copiando a partir do próprio campo do link, que fica selecionado); sucesso só confirmado; falha → toast de erro "Copie o link manualmente — ele já está selecionado". Rejeição do `navigator.share` que não é `AbortError` → abre o modal com o motivo ("Use Copiar ou WhatsApp abaixo — o compartilhamento do aparelho respondeu: …").
- **Página offline do `sw.js`** com a identidade do cartório (verde, placa creme, serif do produto): "Aguardando a internet — o sistema abre assim que a conexão voltar" + botão "Tentar agora". Cache `esc26-v2.3.1`.
- **Safe area no celular:** `viewport-fit=cover` nas duas páginas; toast, banner, conteúdo (`.view`) e rodapé do portal (`.pfoot`) com `env(safe-area-inset-bottom)`. (Nenhuma das páginas tem barra fixa no rodapé — a barra de abas do portal é sticky no topo.)
- `calcMes`, API/token, auth e `apiSave`: inalterados.

## v2.3.0 — 2026-10-29 · Abas no topo (Opção C) + Portal de Consulta + PWA real (STAGING — não publicado)
Implementa o mockup aprovado pelo Isaac em 29/10 (`_mockups-abas-2026-10-29\mockup.html`: **Opção C** para o admin e o **Portal** para a consulta). Mudança de casca; a lógica não foi tocada.
- **Admin (`index.html`):** o rail lateral sai; entram **abas no topo** com ícone + rótulo + contador (Registros · Idas à PF · Diligências), topbar grafite "command center" com **busca** (atalho `/`), navegação de mês, **menu do usuário no topo direito** (Meu perfil · Alterar senha · Tema claro/escuro · Instalar app · Sair · versão), tema claro/escuro **salvo no aparelho** (`esc26_tema`). No celular: topbar quebra em 2 linhas + busca em linha própria; tema vai para o menu; Compartilhar vira ícone 40×40; gráfico "Movimento por mês" fica só leitura (mês troca por ‹ ›). **Alvos de toque ≥ 40 px a 375 px em todas as seções e modais (252 medidos, 0 abaixo).**
- **Botão 📲 Instalar app** (admin e portal): usa `beforeinstallprompt` (botão só aparece quando instalável; some em `display-mode: standalone`); no iPhone/iPad (sem prompt) abre a instrução "Compartilhar → Adicionar à Tela de Início".
- **Botão 🔗 Compartilhar (só leitura)** (admin): no celular `navigator.share` com o link do portal; no computador (ou sem Web Share) modal com o link + **Copiar** (`navigator.clipboard`, toast "Link copiado") + WhatsApp + "Ver o portal".
- **Portal (`consulta.html`):** casca nova — capa verde com logo, "Portal de Consulta", chip "Somente visualização", Instalar app, navegação de mês por extenso, abas no topo (centralizadas por `margin:auto` nas pontas, nunca `justify-content:center`), rodapé com status de sincronização + INPERSON. **Nenhum caminho de escrita** (provado: 0 `<form>`, 0 `<iframe>`, `apiSave/saveReg/delReg/saveML/delML/openForm/openManage/fecharMes/reabrirMes/doLogin/postAction/salvarSenha` indefinidos; grep = 0). Leitura (`apiLoad` com token), `calcMes`, relatórios com detalhamento de preço, filtros, Obs e cards no mobile preservados. O CSS de login (sem uso nesta página) foi removido.
- **PWA de verdade:** `manifest.json` (admin: `id:"/"`, `start_url:"/"`, nome "Escrituras — Cartório Praia do Forte") e **`manifest-portal.json`** (`id:"/consulta.html"`, nome "Portal de Consulta — Cartório") — dois apps distintos na tela inicial; `theme_color` verde `#0f6b43` (sai o laranja `#F59E0B` antigo). **Ícones novos a partir do logo oficial** (`gera_icones.py` no scratchpad da sessão): admin = placa creme; portal = fundo verde com placa; `any` + `maskable` 192/512 + `apple-touch-icon` (os ícones genéricos antigos ficaram em `_backup-2026-10-29\`).
- **`sw.js`** deixa de ser no-op: **navegação/HTML em network-first** (com rede nunca serve index velho; cache só para offline), **nunca intercepta `script.google.com`** nem outra origem, cache-first só para ícones/manifests, `skipWaiting` + `clients.claim`, nome de cache versionado (`esc26-v2.3.0`) com limpeza dos antigos no `activate`. Registrado nas duas páginas.
- **Preservado byte a byte (diff contra `3991fba`):** `calcMes`, `emptyMonth`, `getConfig`, `uid`, `fmtD`, `toISO`, `R`, `esc`, `jsonpLoad`, `apiLoad`, `lsSave`, `lsLoad`, `buildSeed`, `savePFExig`, `saveEmAndamento` e as constantes `API_URL`/`API_TOKEN`/`MONTHS`/`LSKEY`/`PACOTE`/`VAL_ER`/`VAL_GRAF`. Mantidos a auth v2.2.0 (`postAction`, sessão `esc26_sessao`, `doLogin`, `onSessaoExpirada`, `changepw` com mínimo de 10) e o endurecimento do `apiSave` (fallback honesto `sync('err', 'Sem confirmação do servidor…')`).
- **Backend (Apps Script): intocado.** Publicação segue a sequência da SOLIC-2026-10-29-1133 (Etapa A da auth → push do front → validar em 2 aparelhos). Backup do que foi substituído: `_backup-2026-10-29\` (gitignored).

## v2.2.0 — 2026-09-11 · Autenticação real server-side
Substitui o login client-side (senha embutida no fonte + usuários no localStorage por aparelho) por **autenticação real no servidor** (Apps Script). Objetivo: **uma senha** que vale em qualquer aparelho, guardada como **hash salgado** fora do código.
- **Backend novo `Code-AUTH.gs`** (`_auth-2026-09-11\`) estende o Code-NOVO deployado (preserva API_TOKEN/shape/histórico/lock): `action=login` (valida senha vs `ADMIN_HASH` → devolve token de **sessão assinado por HMAC**, exp ~12h); `action=save` (exige sessão quando `EXIGIR_SESSAO=true`); `action=changepw` (troca a senha no servidor, sincroniza entre aparelhos). `doGet` (leitura) mantém API_TOKEN, sem sessão — a `consulta.html` continua lendo.
- **Rollout seguro:** flag `EXIGIR_SESSAO` começa `false` (o save aceita o fluxo antigo só-token E o novo com sessão) → publica o front → valida → vira `true` (só sessão). Setup no editor: `setupAuth('<senha>')` / recuperação `resetAdminPassword('<nova>')`.
- **Front `index.html`:** login chama o backend e guarda o **token de sessão** no localStorage (`esc26_sessao`); `apiSave` envia a sessão e lê a resposta (401 de sessão → desloga e pede login); "Alterar senha" chama `action=changepw`. **Removidos** o array `_ap` (senha sai do fonte) e o store `esc26_usuarios`. Foto do perfil segue local (`esc26_foto`, conveniência). Sessão restaurada no reload (UX). Mantidos Aura 2, olho de senha, Versão C, movimento vivo.
- **`calcMes` e a `consulta.html` (leitura): inalterados.**
- Pendente do Isaac: aplicar o `Code-AUTH.gs` no editor + `setupAuth`, reimplantar na MESMA URL, e o push do front. Ver `_auth-2026-09-11\PASSO-A-PASSO-AUTH.md`.

## v2.1.0 — 2026-08-19 · Movimento vivo (§20)
Aplicação do padrão de ecossistema "sistemas vivos" (§20), na versão **sutil**, com a identidade do cartório (verde), nos dois arquivos de produção (`index.html` admin e `consulta.html` leitura).
- **Gráfico "Movimento por mês"** (Visão Geral): as barras preenchem de baixo para cima (`fillUp`, `transform:scaleY`) com stagger por coluna; reanima ao trocar de mês.
- **Anel de Idas à PF**: preenche de 0 até o valor (`ringFill` via `@property --p`); reanima ao trocar de mês.
- **Count-up** nos KPIs da Visão Geral (Entregas, Retiradas, Idas à PF, Diligências, A receber — este formatado em R$).
- **Entrada fade + subida (~8px) com stagger** em KPIs, cards e itens de lista; **hover leve** (`scale 1.01`) nas barras do gráfico.
- `@media (prefers-reduced-motion: reduce)` desliga ondas/count-up e mostra os valores finais estáticos.
- Só `transform`/`opacity`/`--p`; sem `will-change` permanente; a marca do login continua **respirando** (não pisca).
- **`calcMes` e regras financeiras: inalterados.**
- Versão visível no rodapé da sidebar.

_Pendência:_ Tela de **Novidades (§19)** — o Escrituras não tem hoje e não há backend de versões; criar do zero é um item à parte, a decidir com o Isaac (ver relatório).

## v2.0.0 — base (Versão C publicada)
Command center: login exclusivo do admin + página de consulta somente-leitura; edição in-place de registros/idas/diligências; fechar/reabrir mês com trava; relatórios por período (mensal/trimestral/semestral/anual) imprimíveis; perfil de usuário (foto + trocar senha); responsivo mobile (tabelas viram cards); olho de mostrar/ocultar senha.
