# Estado do projeto — Esportes na TV

_Última verificação geral: 30/11/2026 (fim do chat 2), refeita em Opus / esforço alto por regra do dono._

## 1. Resumo
- Site de jogos **sem anúncios** com 7 esportes: futebol, basquete, vôlei, handebol, **Fórmula 1, MMA/UFC, rúgbi**.
  Horários, placares, escudos, canais de TV (só futebol), **classificação dos times** (posição depois do nome
  + tabela na página da liga), navegação por controle remoto e rolagem automática.
- Dados vêm de APIs; um robô no GitHub Actions atualiza a cada 30 min (disparo do cron-job.org) e publica no GitHub Pages.
- **Site no ar:** https://suportetecsolutions-coder.github.io/esportes-na-tv/ (repositório novo `esportes-na-tv`;
  o antigo está privado e com o robô desligado). Link do app da TV já trocado pelo dono.
- Auditoria de segurança/jurídica feita e corrigida (ver seção 6). Sem segredos nem dados pessoais no repositório.

## 2. 🔴 Pendências do DONO
1. **Testar o controle remoto no TV Box** (aparelho **Vivensis VX Smart**, Android TV, controle bluetooth) quando
   estiver com ele. **Ainda não testado (30/11, chat 3): o dono não tem nenhum TV Box disponível no momento.** No chat 2 corrigimos o site (aceita mais formatos de tecla), mas **não deu para confirmar no aparelho**.
   Ordem: (a) fechar e abrir o app, tela "O que você quer ver?" → ▶ e OK; (b) se falhar, atualizar **Android System
   WebView** (e Chrome) na Play Store; (c) se falhar, testar o link no navegador **TV Bro**; (d) mandar o **nome do
   app** + **foto da linha pequena** embaixo de "◀ ▶ escolhe · OK entra" (mostra versão do navegador e a tecla recebida).
   Atalho: `?esporte=futebol` no link do app pula a tela de abertura.
2. Guardar num lugar seguro a cópia de segurança do outro projeto (enviada no chat 1).
3. **API-Football (conta suspensa desde 25/11):** aguardar o suporte. Se mandarem chave nova, trocar o segredo
   `API_FOOTBALL_KEY` no repositório novo.
4. **Pix: adiado pelo dono** (prioridade baixa). Quando quiser: decidir (a) chave aleatória da conta pessoal
   (mostra nome do recebedor), (b) conta MEI/CNPJ separada ou (c) plataforma de apoio; preencher `apoio.json`;
   Pix teste de R$ 1; consultar um **contador** sobre doações para pessoa física.
5. **E-mail só do projeto** (sem nome do dono nem de empresa): libera o Contato do site (hoje "em breve"), o Pix por
   plataforma e uma conta neutra do GitHub/football-data. **Adiado pelo dono.** Domínio próprio (~R$40/ano) e conta
   GitHub neutra (o endereço atual mostra o nome da conta, ligado a outro negócio) também adiados. No-IP grátis **não
   recomendado** (expira, não serve para anúncios).
6. **Anúncios:** só depois de ler os termos de uso comercial das fontes (football-data.org, TheSportsDB, API-Sports),
   de preferência com domínio próprio; pesquisar a marca "Esportes na TV" no INPI.
7. **Conferir os canais** em `canais.json`: vários são palpites (Libertadores, Sul-Americana, Copa do Brasil, Séries
   B/C, Liga Europa, Conference, ligas europeias).
8. Recomendado: **regra de proteção da `main`** (ruleset) — pedir ao assistente o passo a passo; e apagar o ambiente
   de nuvem antigo do assistente que guarda credencial de teste (o assistente usa só o ambiente "esportes-na-tv").

✅ Já feitos pelo dono: mudança para o repositório novo (segredos, Pages, cron-job.org); repositório antigo privado e
robô antigo desligado (30/11); 2FA do GitHub; token antigo do cron apagado; chave da football-data trocada;
controle remoto confirmado OK **na Smart TV**.

## 3. 🟡 Pendências do ASSISTENTE (próximo chat)
- **Resultado do teste no TV Box** (item 1 do dono). Se falhar, ajustar pela foto da linha de diagnóstico.
  A **CSP foi retirada do index.html** por precaução (possível conflito com app de TV Box; não provado) —
  reavaliar e recolocar quando o TV Box estiver confirmado.
- Confirmar que os **escudos de basquete/vôlei/handebol** (TheSportsDB, sufixo `/small`) aparecem (dono ainda não confirmou).
- Se a API-Football voltar: conferir Libertadores/Copa do Brasil/Série B e as ligas extras.
- Conferir a duração das execuções no Actions (as de renovação completa, a cada 6 h, levam 10–20 min por pausas 429 do TheSportsDB).
- Quando o **Pix** for ativado: aviso "confira o nome do recebedor" no modal e validação do formato da chave.
- Quando houver **anúncios**: tirar `allow-popups-to-escape-sandbox`, só redes confiáveis, bloquear apostas/adulto, consentimento (LGPD).
- Dependabot abre pedido mensal de atualização das actions do workflow: **conferir antes de aceitar** (não entram sozinhos).
- **Verificação geral sempre em Opus / esforço alto** (regra do dono, também no `CLAUDE.md`).
- Atualizar este arquivo no fim de cada chat.
- `sobre.html` mantém uma CSP própria (`script-src 'none'`, página sem scripts); só a do `index.html` foi retirada.
- O assistente publica direto na `main` (o dono aprovou, `CLAUDE.md`); o push na `main` dispara o robô, e uma execução
  em andamento faz o disparo novo esperar na fila (não cancela).
- Ao conferir o site/dados publicados a partir do ambiente do assistente: hosts liberados são só `www.thesportsdb.com` e
  `suportetecsolutions-coder.github.io`; `crests.football-data.org` e `r2.thesportsdb.com` (escudos) ficam bloqueados,
  então testes no navegador do assistente mostram só as iniciais coloridas — isso **não** é bug do site.

## 4. Como o sistema funciona
| Parte | Onde | Observação |
|---|---|---|
| Site | `index.html`, `app.js`, `style.css`, `sobre.html` | Estático, sem build. `sobre.html` = sobre, termos, privacidade (LGPD), marcas, fontes. |
| Dados | `data/futebol.json`, `basquete.json`, `volei.json`, `handebol.json`, `f1.json`, `mma.json`, `rugbi.json` | `{ "AAAA-MM-DD": [jogos] }` (ontem/hoje/amanhã, horário de Brasília). F1/MMA/rúgbi têm também `_proximos`. |
| Classificação | `data/tabelas.json` | football-data `/standings` (BSA, PL, PD, BL1, SA, FL1, ELC, PPL, DED, CL), a cada 6 h, 7 s entre consultas (limite grátis 10/min). |
| Cota | `data/meta.json` | Horários das últimas consultas, datas já consultadas (`<esporte>Feitos`), pausa de 6 h se a API bloquear, `atualizado` (site mostra "Atualizado em…" e avisa se >2 h). |
| Robô | `scripts/atualizar.mjs` | Roda no Actions. Uma fonte com erro **não derruba as outras** (mantém o publicado); timeouts de 20 s; valida dados (escudo só `https://`, placar numérico). |
| Publicação | `.github/workflows/esportes-na-tv.yml` | `montar` → `publicar` (Pages). Permissões mínimas por job, actions fixadas por SHA, `timeout-minutes`, `cancel-in-progress: false` (disparo novo espera na fila), agendamento do GitHub a cada 3 h só como reserva. `dependabot.yml` mensal. Publica só os arquivos usados. |
| Disparo confiável | cron-job.org | POST no endpoint *dispatches* a cada 30 min. |
| Canais | `canais.json` | Por código de campeonato; `jogos` sobrescreve por partida. |
| Ligas | `esportes.json` | Filtros da API-Sports + ligas do TheSportsDB (`tsdb`); `proximos` = lista de próximos (F1/MMA 14 dias, rúgbi 0 = só o próximo de cada liga). |
| Pix | `apoio.json` | Vazio = botão escondido. QR gerado no navegador (`vendor/qrcode.js`, MIT, licença completa em `vendor/LICENSE.txt`). |
| Banners | `anuncios/esquerda.html`, `direita.html` | Só comentários = escondido. Só em tela ≥1640 px com mouse. |

### Fontes de dados
- **football-data.org** (chave grátis): jogos de Brasileirão A, Champions, Premier, La Liga, Bundesliga, Serie A, Ligue 1,
  Championship, Portugal, Holanda, Copa do Mundo, Eurocopa + classificações. Traz escudos.
- **API-Football / API-Sports** (conta grátis **SUSPENSA**; causa provável: IPs compartilhados do Actions + testes do
  ambiente do assistente). Quando ativa: plano grátis só libera ontem/hoje/amanhã, 100 consultas/dia por esporte; o robô
  pega Brasil (exceto Série A e base), Libertadores, Sul-Americana, Liga Europa, Conference, Copa América, Mundial de
  Clubes e basquete/vôlei/handebol.
- **TheSportsDB** (chave pública `123`): reserva de basquete/vôlei/handebol e **única fonte** de F1, MMA/UFC e rúgbi.
  Limites: 3 jogos por liga por dia, sem NBB/Superliga, placar/"encerrado" atrasa, ~1 consulta a cada 4 s (robô espera
  e tenta de novo se vier 429). **F1** = liga 4370 (cada sessão é um item: Treino Livre, Classificação, Sprint, Corrida).
  **MMA** = UFC 4443 + Jungle Fight 4604 (um item por evento; a fonte grátis não traz as lutas do card). **Rúgbi** =
  Seis Nações 4714, Rugby Championship 4986, Copa do Mundo 4574, Champions Cup 4550, Top 14 4430, Premiership 4414, URC 4446,
  Super Rugby 4551, Super Liga Americana 5169. No grátis `eventsseason` traz só 15 itens e `eventsnextleague` só 1, por
  isso os "próximos" são montados consultando dia a dia. Como a fonte demora a marcar "encerrado", o site mostra
  "Já começou" após o horário e "Encerrado" 3 h depois do início (só jogos de hoje dessa fonte).

### Funções do site
- Abas Agora / Ontem / Hoje / Amanhã (data no fuso de Brasília); agrupar por Liga ou Horário; Recolher tudo; Seguir ★.
- Páginas `#/ligas`, `#/liga/NOME` (com a tabela de classificação), `#/canais`, `#/canal/NOME`; busca no topo.
- Pergunta "O que você quer ver?" ao abrir (um esporte; continua sozinha em 25 s; `?esporte=f1|mma|rugbi|futebol|basquete|volei|handebol` pula).
- Cartão de **evento** para F1/MMA (nome, sessão, local 📍, sem escudos) e grupo **📅 Próximos eventos/jogos**.
- Posição depois do nome: "Flamengo (1º)"; tabela com faixas (Brasileirão: Libertadores/pré/rebaixamento; Europa:
  Champions/Liga Europa/rebaixamento), linhas navegáveis pelo controle, OK no título recolhe.
- Controle remoto: navegação própria por direção; aceita `key`, `code`, `keyIdentifier`, nomes antigos ("Right"), códigos
  37–40 e 19–22, OK = Enter/13/23/66/108 (também `keypress`/`keyup` de reserva); foco mantido ao redesenhar; ▶ num jogo vai à ★.
- Rolagem automática ligada (`?auto=0` desliga, `&vel=35`, `&espera=20`); `?debug=1` mostra teclas; tema claro/escuro.
- Recarrega dados a cada 5 min; aviso amarelo se os dados tiverem mais de 2 h; neon só com teclado/controle.

## 5. Decisões do dono e histórico
- Não copiar/raspar o futebolnatv nem outros sites; só APIs que permitem uso. Layout e código próprios.
- Site estático + GitHub Actions + Pages; cron-job.org para atualização confiável.
- Repositório antigo tinha pasta de outro projeto no histórico → mudança para repositório novo com histórico limpo.
- **NFL, MLB e NHL ficaram de fora** (limite de 3 jogos/liga/dia do TheSportsDB grátis); entram só F1, MMA/UFC e rúgbi.
- Não pagar fontes ainda (preços vistos, confirmar antes: API-Football Pro ~US$19/mês, API-Basketball ~US$10/mês,
  TheSportsDB Premium ~US$6–9/mês, sem NBB/Superliga). OneFootball não serve (sem API pública).
- Pix e e-mail do projeto **adiados** pelo dono em 25–30/11. Doação via Pix com chave aleatória esconde CPF/telefone,
  mas o nome do recebedor aparece.
- **Nunca chamar a API-Sports do ambiente do assistente** (regra do CLAUDE.md); robô só testado com respostas simuladas.

## 6. Chat 2 (25 a 30/11/2026) — o que foi feito
- **F1, MMA/UFC e rúgbi** no robô e no site (testado simulado e depois com dados reais no ar; conferência de 29/11 OK).
- **Auditoria** (Opus/alto, só leitura; relatório **não publicado**, repo é público): sem achado crítico. Corrigido: data
  "HOJE" em UTC (errava 21h–0h); "Atualizado em" + aviso de dados atrasados; robô resiliente (uma fonte com erro não para os
  outros), timeouts, validação de dados; escape de todos os textos e dados nulos não derrubam a lista; sem atributos
  `on*`; workflow endurecido; exemplo de futebol possivelmente copiado de terceiros removido; `sobre.html`; avisos de marcas;
  contraste de cores; `aria-label` na ★; licença MIT completa do qrcode.js; README reescrito; STAR+ → DISNEY+.
  Pendente da auditoria (jurídico/dono): termos comerciais das fontes, contador (Pix), INPI.
- **TV Box:** dono relatou que o controle não mudava de opção no app do Vivensis VX Smart. Código só entendia `key` moderno;
  teste com 7 formatos simulados: a versão antiga falhava em 4. Corrigido (ver Funções do site) + linha de diagnóstico na
  tela de abertura (versão do navegador, tecla recebida, erros). **Não confirmado no aparelho.**
- **Classificação** (pedido do dono): "(1º)" depois do nome + tabela na liga; conferido com dados reais (10 campeonatos,
  80 de 80 times com posição).
- **Workflow:** `cancel-in-progress: false` (a 1ª execução com os esportes novos passou de 30 min e foi cancelada).
- **Ambiente de nuvem do assistente** "esportes-na-tv": libera só `www.thesportsdb.com` e `suportetecsolutions-coder.github.io`.
- O robô antigo (repositório antigo) mandava e-mails de falha esperados; foi desligado pelo dono em 30/11.

- **Estado conferido no fim do chat 2 (30/11, 10:10 de Brasília):** últimas 6 execuções do robô ✅ (a cada 30 min),
  7 esportes + `tabelas.json` publicados, `sobre.html` no ar, branch `main` em dia com o repositório.
- Lembrete agendado de 29/11 (conferência de F1/rúgbi) já foi usado; **não há tarefas agendadas pendentes**.

## 7. 💡 Sugestões para evoluir (quando o dono quiser)
- ✅ **Termos lidos (chat 3, 30/11)** para o link protegido:
  - **football-data.org** (termos de 01/06/2018, na página /about, e FAQ): o grátis **não proíbe uso comercial**
    ("Free Plan is Free Forever"). Condições: **1 chave = 1 app/site; site = 1 domínio só** (o porteiro deve usar um
    único endereço para todos os apps e a loja); **crédito obrigatório** com o texto exato *"Football data provided by
    the Football-Data.org API"* (hoje o site diz só "Dados: football-data.org" → **ajustar em index.html e sobre.html**);
    escudos são dos clubes e a autorização é por conta do usuário (risco comum a esse tipo de site). Pagos: €12
    (ao vivo), €49 (30 campeonatos), €99 (50), €199 (100).
  - **TheSportsDB** (termos de 26/11/2026): grátis só para *development projects*; "cannot publish apps to an appstore
    unless you are a paid subscriber"; anúncios permitidos; proibido revender a API. Pagos: **US$ 9/mês** (chave de
    produção, 100 consultas/min) e US$ 20/mês (chave privada, suporte). → Guia nos apps/loja com os 6 esportes do
    TheSportsDB **exige plano pago** (ou confirmação escrita deles).
  - **Decisão pendente do dono:** (a) assinar TheSportsDB US$ 9/mês, (b) o assistente redige pergunta em inglês para o
    TheSportsDB e o dono envia do e-mail novo, ou (c) apps/loja só com futebol por enquanto. Em qualquer caminho, o
    próximo passo é criar o **e-mail do projeto** (sugestão: Gmail com nome neutro).
  - O ambiente "esportes-na-tv" do assistente agora libera também `www.football-data.org` (para ler termos).
- 🆕 **Pedido do dono (30/11): link protegido.** O dono quer pôr o guia nos **seus aplicativos** (vários; clientes
  instalam/desinstalam em vários aparelhos — tem que continuar funcionando) e na **sua loja**, mas que um link **vazado**
  não funcione em app/site de terceiros. Hoje impossível (GitHub Pages é público/estático, dados em JSON públicos).
  Proposta: "porteiro" grátis no **Cloudflare Workers** + site/dados servidos só por ele, combinando: (1) segredo enviado
  pelo app (cabeçalho ou User-Agent personalizado) se o dono puder mexer no app; (2) na loja, só embutido no domínio dela
  (`frame-ancestors`); (3) links separados por app/loja, com contagem de acessos, cancelamento e troca numa página de
  administrador. **Respostas do dono (30/11):** só cola o link num **painel** (a troca vale para todos os clientes); a loja tem
  domínio próprio e mostra sites como **botões** via painel; ~**5 apps** (pode crescer); clientes acessam **grátis**, pagam
  o suporte do dono (não a loja/apps). **Plano acordado:** porteiro Cloudflare (Workers + KV, grátis) com endereço neutro;
  site e dados servidos só por ele (desligar o GitHub Pages público no fim; robô envia os dados ao Cloudflare por token);
  página de administrador com senha para criar **um link por app/loja** (código longo), contar acessos/aparelhos por dia,
  **trocar/cancelar** um link sem afetar os outros; opcional: só Brasil. Link vale em qualquer aparelho e após reinstalar.
  Atenção ao WebView antigo: sessão por cookie **e** reserva em localStorage. Limite honesto: não impede 100% extração do
  link de dentro do app, mas permite perceber e cortar em 1 min. **Ordem no próximo chat (Opus/alto):** (1) ler termos da
  football-data.org e TheSportsDB sobre uso comercial (guia grátis dentro de apps de serviço pago); (2) se liberado,
  dono cria e-mail do projeto + conta Cloudflare (guiar tela a tela); (3) montar, testar, trocar links nos painéis;
  (4) desligar o endereço público. **Atenção:** uso dentro de apps/loja pagos =
  **uso comercial** → conferir termos de football-data.org e TheSportsDB antes (pode exigir plano pago). Precisa do
  **e-mail do projeto** para a conta Cloudflare (e endereço neutro). Executar em chat novo com **Opus / esforço alto**.
- Cores do selo de posição por zona (verde no G4, vermelho no Z4) — só se o dono pedir.
- Traduzir nomes de países no local dos eventos (hoje "Qatar", "United States", "Brazil").
- **Ligas brasileiras de basquete/vôlei (NBB, Superliga)**: só com fonte paga — pesquisar a mais barata (Opus/médio).
- Páginas **Vídeos** e **Times** ainda mostram "Em breve": decidir se faz ou remove os botões.
- Deixar o robô mais rápido (o TheSportsDB grátis é lento).
- Alerta automático se o robô falhar várias vezes seguidas (hoje o GitHub manda e-mail a cada falha).
