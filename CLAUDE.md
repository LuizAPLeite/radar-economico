# Radar Econômico

Projeto de portfólio full stack + dados. Coleta dados públicos brasileiros
(preços de combustíveis da ANP e indicadores do Banco Central e IBGE),
processa em camadas e exibe num dashboard web com gráficos e mapa.

## Objetivo
Demonstrar para recrutadores domínio de engenharia de dados, back-end,
front-end e deploy em um sistema real, de ponta a ponta, rodando em produção.
Qualidade e clareza importam mais que quantidade de features.

## Stack e responsabilidades
- **collector/** – Go. Coleta concorrente das fontes (goroutines), com retry,
  timeout e logs estruturados (slog). Grava os dados BRUTOS no schema `raw`.
  Não transforma dados.
- **pipeline/** – Python. Lê `raw`, limpa, padroniza e valida (pandera),
  grava em `staging` e `mart`. Também faz as análises (previsões, correlações).
  Usar polars de preferência.
- **api/** – Go. API REST somente leitura sobre o schema `mart`.
  chi (rotas), pgx + sqlc (acesso ao banco), cache em memória, spec OpenAPI.
- **web/** – Next.js + TypeScript + Tailwind. Gráficos (ECharts ou Recharts)
  e mapa (MapLibre).
- **db/migrations/** – schemas `raw`, `staging`, `mart` no PostgreSQL.
- Infra: Docker Compose para desenvolvimento local; GitHub Actions para CI
  e para a coleta agendada.
- Deploy: front na Vercel, API no Render, banco no Neon (ver "Decisões tomadas").

## Decisões tomadas
- Monorepo com `go.work` na raiz unindo os módulos `collector` e `api`
  (rodar `go test ./collector/... ./api/...` da raiz).
- Migrations com golang-migrate (SQL puro, pares up/down), aplicadas pelo
  serviço `migrate` do Compose; CI testa up → down -all → up.
- Python gerenciado com uv (`pipeline/uv.lock` versionado); lint/format com ruff.
- Front gerado com create-next-app (App Router, `src/`); CI roda lint,
  typecheck e build.
- Branch principal: `main`.
- raw do BCB: `raw.collection_runs` (uma linha por execução) e
  `raw.bcb_sgs_responses` (corpo JSON da API intacto, append-only).
  Séries do MVP: 432 (meta Selic), 433 (IPCA), 1 (dólar venda).
- Collector: séries diárias em janelas de até 10 anos desde `SGS_START_DATE`;
  4 consultas simultâneas (`errgroup.SetLimit`); uma falha não interrompe as
  demais. Imagem distroless.
- Coleta do BCB incremental: cada série volta 30 dias (IPCA, mensal: 120)
  antes de até onde as coletas bem-sucedidas já foram (`store.BCBCoverage`:
  fim da janela, ou o dia da coleta nas consultas sem datas). A primeira
  coleta, ou `SGS_FULL_HISTORY=true`, traz o histórico completo. A API SGS
  aceita período também no IPCA e responde 404 em período vazio. Às vezes
  responde 304 sem o cliente pedir cache (nov/2026): o cliente repete, como
  num 5xx, e envia `Cache-Control`/`Pragma: no-cache` (o canário, que baixa
  o histórico inteiro, falhava com 304 em sequência).
- Testes de integração Go usam `TEST_DATABASE_URL` e são pulados sem ela;
  no CI o job Go sobe um Postgres e aplica as migrations antes.
- Pipeline BCB incremental: processa as coletas bem-sucedidas depois da
  última já processada (`runs.last_source_run`: maior `source_run_id` com
  sucesso em `mart.pipeline_runs`); entre coletas, vale a mais recente para
  cada data; grava com upsert (`pg.upsert_frame`: COPY para tabela temporária
  + INSERT ... ON CONFLICT DO UPDATE ... WHERE IS DISTINCT FROM), sem apagar
  nada. `PIPELINE_FULL_REFRESH=true` relê todo o raw e reconstrói com
  DELETE + COPY + ANALYZE.
- ANP e IBGE: o job termina como skipped se o maior `run_id` do raw não
  passou do último processado; com novidade, reconstrói tudo (poucos
  segundos; reprocessar só o mês que mudou não compensa).
- Validação pandera ANTES de gravar: contrato violado = job falha e a mart
  fica intacta. Datas repetidas na mesma coleta falham (não são deduplicadas
  em silêncio).
- mart: `mart.indicators` (ids `selic`, `ipca`, `usd_brl`, com limites de
  sanidade em `pipeline/.../bcb/indicators.py`) e `mart.indicator_values`
  (numeric). Datas após o dia da coleta (horário de Brasília) não entram.
- Testes de integração Python usam a mesma `TEST_DATABASE_URL` e rodam numa
  transação com `force_rollback`: não deixam rastro no banco.
- API: chi + pgx + sqlc. Queries em `api/queries/`, código gerado em
  `api/internal/db` com sqlc via Docker (`sqlc/sqlc:1.31.1`); CI roda
  `sqlc diff`. numeric → float64 na API; datas como `AAAA-MM-DD`.
- API conecta com `default_transaction_read_only=on`: o Postgres recusa escrita.
- Rotas: `/health`, `/health/data`, `/v1/indicators`,
  `/v1/indicators/{id}/values?from&to`,
  `/v1/fuels`, `/v1/fuels/{id}/prices?scope&from&to` (scope `BR` ou UF),
  `/v1/fuels/{id}/municipalities?month=AAAA-MM` (padrão: mês mais recente;
  traz `available_months`), `/v1/fuels/{id}/pass-through` (períodos,
  correlações por defasagem e móvel), `/v1/fuels/{id}/forecast` (modelo,
  base_week, previsão com faixa de 80%, backtests e as últimas 104 semanas da
  série oficial; null/vazio sem previsão), `/v1/fuels/{id}/history` (série
  oficial semanal inteira, desde 2004), `/openapi.yaml` (spec embutida com
  go:embed).
  Erros sempre `{"error":{"code","message"}}`; 500 nunca expõe o erro interno.
- `/health/data`: idade do dado mais recente de cada conjunto (selic, usd_brl,
  ipca, fuels, brent, fuels_series) contra o prazo da fonte (5, 5, 75, 60, 15
  e 21 dias, no horário de Brasília; tzdata embutido), última execução de cada job e avisos da última
  carga (que um skipped não esconde). 200 se tudo em dia; 503 se algo
  atrasou, está vazio ou o último job falhou. Leituras pelo cache;
  `Cache-Control: no-store`; a mensagem de erro do job não sai.
- Teste de contrato (`httpapi/contract_test.go`, kin-openapi 0.153, só nos
  testes): valida a própria `openapi.yaml` (inclusive os exemplos) e cada
  resposta das rotas, de sucesso e de erro (400, 500, 503), contra ela. Rota
  nova = caso novo na tabela do teste.
- `httpapi.Store` embute uma interface por recurso (`IndicatorStore`,
  `FuelStore`, `AnalysisStore`, `HealthStore`); nos testes, `fakeStore`
  embute `fakeFuelStore`, `fakeAnalysisStore` e `fakeHealthStore`. Testes
  que apagam `mart.fuel_products` precisam apagar antes as tabelas que a
  referenciam (série oficial e análises): ver `deleteFuelData`.
- Cache em memória na API: `internal/cache` (TTL + mutex, genérico; escrito
  pelo usuário) e `internal/cachedstore`, um decorator de `httpapi.Store`.
  Séries guardadas inteiras por chave e recortadas por período em memória;
  erros (inclusive "não encontrado") não entram; listas saem copiadas. Mês de
  municípios fora de `available_months` responde vazio sem consultar o banco
  (limita as chaves). TTL em `CACHE_TTL`: padrão e produção 30m, Compose 1m,
  `0` desliga. Sem Redis: uma instância da API e dados que mudam uma vez por dia.
- Web: Next.js 16 com Cache Components (ler a doc em
  `web/node_modules/next/dist/docs/` antes de mexer: a API mudou). Dados
  buscados no servidor (Server Component dentro de `<Suspense>`), sem cache
  no Next por enquanto; `next build` não chama a API. URL em `API_URL`
  (runtime; no Compose `http://api:8080`). Navegador nunca fala com a API.
- Web: gráficos com echarts + echarts-for-react (import modular); cores como
  variáveis CSS em `globals.css`, da paleta do guia de dataviz, validadas com
  o script dele nos dois modos. Um seletor de período único para todos os
  gráficos (sem zoom por gráfico); tabela acessível ao lado de cada gráfico.
- Web: testes de funções puras com `node --test` (Node 26 roda TS direto,
  imports com extensão `.ts`); imagem Docker com `output: "standalone"`.
- Web, combustíveis (`/combustiveis`): filtros na URL (`combustivel`, `uf`,
  `mes`; valor inválido vira o padrão), trocados com `router.push` numa
  transição + `useOptimistic` (padrão da doc do Next 16): o conteúdo antigo
  esmaece, sem voltar ao esqueleto. Navegação entre páginas no layout
  (`SiteNav`); títulos com o template "%s · Radar Econômico".
- Mapa: MapLibre GL 6, só no cliente (`next/dynamic` com `ssr: false`), sem
  serviço de mapas: o fundo é o contorno das UFs do IBGE
  (`web/public/geo/ufs.json`, com `bbox` por UF, gerado por
  `web/scripts/build-ufs-geojson.mjs`). O worker do MapLibre 6 precisa ser
  servido: `predev`/`prebuild` copiam para `web/public/vendor/` (fora do git)
  e o mapa chama `setWorkerUrl`. Cores em 5 faixas por quintis (comparando em
  centavos, arredondados como na tela), uma escala só para o país; no escuro
  a escala inverte. A tabela com todos os municípios só é montada quando
  aberta (os dados já vêm para o mapa).
- Deploy PUBLICADO (09/nov/2026), custo zero e sem cartão (exigência do
  usuário: não gastar nada por enquanto; Fly.io e Cloud Run descartados por
  exigirem cartão). Neon Free (Postgres 16, `sa-east-1`); API no Render Free
  (`render.yaml`, Blueprint, região Virginia, https://radar-economico-api.onrender.com);
  web na Vercel Hobby (`gru1`, raiz `web`, https://radar-economico-phi.vercel.app).
  O Render dorme após 15 min sem uso: um monitor do UptimeRobot (grátis, conta
  do usuário) chama `/health` a cada 5 min e alerta por e-mail; o web espera
  até 70 s. O workflow `keepalive.yml` foi removido (nov/2026): o GitHub
  atrasava o cron de 10 min em até 8 h. Segredo `DATABASE_URL` no GitHub e no
  Render; `API_URL` na Vercel (a variável `API_URL` do repositório sobrou
  sem uso). Coleta em produção pelo `data.yml`: diária às 9h
  de Brasília (variável `COLETA_AGENDADA=true`, ligada), ou manual; o
  pipeline roda mesmo se uma fonte falhar. Coleta BCB, ANP, série da ANP e
  FRED (o IBGE não).
- O IBGE recusa conexões vindas de fora do Brasil (o Actions roda nos EUA:
  dial tcp timeout). Municípios em produção: carregar a partir de uma máquina
  no Brasil (comando no README, Deploy); mudam quase nunca.
- Desde 20/11/2026 a ANP (gov.br) também derruba as conexões do Actions
  (connection reset by peer). Decisão do usuário: só avisar por ora. No
  `data.yml` e no canário, a coleta da ANP roda num passo separado com
  `continue-on-error`: a falha vira `::warning::` e o resto segue; o canário,
  sem a ANP, roda o pipeline só com `bcb,fred` e confere só os conjuntos do
  BCB e do Brent. O `/health/data` acusa quando a ANP passar do prazo.
  Ferramentas (setup-uv, setup-go) ficam ANTES de qualquer passo que possa
  falhar: um passo pulado depois de uma falha travou o pipeline de 20 a 25/11.
- Canário `fontes.yml`: diário às 7h30, também roda quando o próprio arquivo
  muda. Postgres temporário, coleta real de BCB, ANP (só 2 meses), série da
  ANP e FRED, municípios do retrato `.github/canario/municipios.csv.gz`
  (comando para regerar no workflow), pipeline `bcb,fred,anp,anp_serie,analysis`
  e API com `CACHE_TTL=0`; falha se `/health/data` não der 200 ou se a
  previsão da gasolina não tiver 8 semanas. Erros do coletor viram anotações; o JSON da
  saúde vai para o resumo. Não cobre mudanças de formato do IBGE.
- Neon: usar a connection string DIRETA (sem `-pooler`): o pooler recusa o
  parâmetro `default_transaction_read_only` que a API envia ao conectar.
  O Neon dorme após 5 min sem consultas e derruba as conexões, por isso o
  pool da API fecha conexões ociosas após 1 min.
- Plano grátis do Neon tem 100 CU-horas/mês: por isso a API guarda as
  respostas em memória (ver o cache acima) e não acorda o banco a cada visita.

- Collector com várias fontes (`bcb_sgs`, `ibge`, `anp`, `anp_serie`, `fred`) em goroutines, cada
  uma com sua linha em `raw.collection_runs`; `COLLECTOR_SOURCES` escolhe
  quais rodar. Pacote `fetch` (GET com retry/backoff) compartilhado.
- IBGE (`raw.ibge_responses`) e ANP (`raw.anp_files`) só gravam quando o
  SHA-256 do conteúdo muda. Arquivos da ANP guardados intactos, compactados
  com gzip (coluna com STORAGE EXTERNAL, sem recompressão do Postgres).
- ANP: os nomes dos arquivos mensais não seguem padrão e meses podem faltar;
  o collector descobre os links lendo a página de dados abertos. O servidor
  recusa HEAD (403) e é lento (~200 KB/s): só GET, 2 downloads por vez,
  coleta incremental (só baixa meses novos + os mais recentes).

- Pipeline com seis jobs independentes (`bcb`, `fred`, `ibge`, `anp`,
  `anp_serie`, `analysis`, nessa ordem; `PIPELINE_JOBS` escolhe): um que
  falha não impede os outros. O job da ANP lê os municípios que o do IBGE
  gravou em `staging.municipalities`; o `analysis` lê a mart.
- `pg.copy_frame`: COPY em formato CSV (polars `write_csv`), compartilhado.
  Staging grande (`staging.fuel_prices`) é esvaziado com TRUNCATE; a mart,
  lida pela API, com DELETE (MVCC). `mart.municipalities` é atualizada com
  upsert (é referenciada por chave estrangeira).
- ANP no pipeline: produto ou unidade fora do catálogo (`anp/products.py`) e
  município sem par no IBGE fazem o job falhar; exceções de nome em
  `MUNICIPALITY_EXCEPTIONS` (`anp/transform.py`). Cópias idênticas (mesmo
  posto, produto, dia e preço) são removidas; preços diferentes no mesmo
  dia falham.
- Fase 3, plano aprovado (nov/2026): cache só em memória (o Redis sai do
  Compose); coleta agendada no `data.yml` desligada por variável até o deploy,
  mais um canário diário no CI (fontes reais num Postgres temporário);
  testes de contrato da API contra a `openapi.yaml` com kin-openapi.
- Cada execução de job vira uma linha em `mart.pipeline_runs` (success,
  skipped quando não há nada no raw, failed; coleta de origem, linhas
  gravadas, avisos). Carga e registro do sucesso na mesma transação (a do job
  vira SAVEPOINT); a falha é registrada depois do rollback. A mensagem de
  erro fica só no banco: a API não a expõe.
- Validação em dois níveis: contrato pandera (falha o job, mart intacta) e
  avisos de qualidade (`bcb/quality.py`, `anp/quality.py`, IBGE no job), que
  não impedem a carga e vão para `pipeline_runs.warnings`. Avisos só olham o
  que é NOVO na carga (valores/semanas depois do último que a mart tinha;
  primeira carga não checa), para não repetir o histórico. Limites
  calibrados nos dados reais: dólar 10%/dia, Selic e IPCA 2 p.p. (no
  catálogo `indicators.py`), média semanal 15%, mês < 70% da mediana do
  produto, UFs < mediana do produto − 2, mais de 10 municípios sem
  coordenadas. Mensagens em português, com números no padrão brasileiro.
- Média semanal: semana começa na segunda; semanas com menos de 50% da
  mediana de postos do produto (ex.: bordas de um mês que a ANP não
  publicou) saem do Brasil e de todas as UFs.

- Fase 4 (nov/2026). Fontes novas gravadas inteiras em `raw.source_files`
  (`collect.Files`: valida o formato, gzip, só grava se o SHA-256 mudou):
  `anp_serie` (planilhas da série histórica semanal do Brasil, 2004-2012 e
  desde 2013; o pipeline procura a linha "DATA INICIAL" em vez de fixar o
  cabeçalho; lidas com fastexcel) e `fred` (CSV do Brent DCOILBRENTEU, sem
  chave; o validador era exercício do usuário, que pediu a resposta).
- Série oficial da ANP em `mart.fuel_prices_anp_weekly` (semana de domingo
  vira a segunda seguinte; GLP fica de fora; "ÓLEO DIESEL" até 2012 = diesel).
  A média oficial não é a média simples dos postos (fica abaixo de qualquer
  média simples; provavelmente pondera por volume): o aviso que compara as
  duas (limite 2%) só olha gasolina, aditivada, diesel e S10 (0,4% a 1,1%);
  etanol (5%) e GNV (2,6%) ficam fora.
- Brent como indicador `brent` (fonte FRED) em `mart.indicators`; a carga
  completa do BCB apaga só os indicadores do BCB. Card e gráfico na home.
- Job `analysis`: roda quando `bcb`, `fred` ou `anp_serie` carregaram coleta
  nova (maior `source_run_id` deles). Variação log em 4 semanas; correlação
  com `usd_brl`, `brent_usd`, `brent_brl` (Brent × dólar do dia), defasagem
  0-12, por período (`analysis/regimes.py`: até 14/10/2016, PPI até
  16/05/2023, atual); móvel de 52 semanas na melhor defasagem do período
  atual. Produtos: gasolina, etanol, diesel, diesel_s10.
- Previsão: naive contra regressão (numpy, janela de 156 semanas, variações
  do Brent em R$ até a semana anterior), backtest nas últimas 104 semanas,
  publica o de menor MAE médio, faixa de 80% pelos percentis 10/90 dos erros
  do backtest. Resultado real: naive vence em todos (a regressão erra 19% a
  47% a mais); uma variável de "atraso" bomba × petróleo piorou. A página diz
  isso abertamente.
- Web `/analises?combustivel=`: links (não router.push), quatro gráficos
  (`components/analysis/`) com duas cores (destaque = petróleo em R$, cinza =
  dólar), eixo de correlação com marcas fixas e limites alinhados, tabela
  acessível em cada um; textos com a preposição certa (`ANALYSIS_FUELS.of`).
- O usuário roda os comandos de teste no PowerShell 5.1: usar `curl.exe` com
  `http://`.

- Fase 5 (nov/2026). Assistente em `api/internal/assistant`: `Planner`
  (interface do provedor; `GeminiPlanner` por HTTP puro na API Interactions,
  `POST /v1beta/interactions`, `Api-Revision: 2026-05-20`, `store: false`,
  saída estruturada em `response_format`, chave só no cabeçalho
  `x-goog-api-key`), `CheckSQL` (um SELECT/WITH, sem `;` nem comentários),
  `PgExecutor` (transação READ ONLY + `SET LOCAL ROLE radar_assistant` +
  `statement_timeout` 3 s + subconsulta com LIMIT 501), `Service` (pergunta
  de 3 a 300 caracteres, cache de 24 h por pergunta normalizada, limite
  diário em memória com virada em Brasília, `checkChart`). Uma chamada ao LLM
  por pergunta. Rota `POST /v1/ask` (via `httpapi.WithAssistant`, functional
  option); erros invalid_body/invalid_question 400, unanswerable 422,
  assistant_limit 429, assistant_unavailable 502, assistant_disabled 503.
  `WriteTimeout` do servidor: 60 s.
- Papel `radar_assistant` (migration 000008): NOLOGIN, SELECT em tabelas da
  mart listadas uma a uma (nunca `pipeline_runs`, `raw`, `staging`);
  `GRANT ... TO CURRENT_USER WITH INHERIT FALSE, SET TRUE`. Criação
  idempotente (papel é do servidor inteiro); o down revoga uma a uma, porque
  `DROP OWNED` exigiria herdar o papel. Testado como não-superusuário (o
  `neondb_owner` do Neon tem CREATEROLE, não é superusuário).
- Gemini no plano grátis do projeto `radar-economico-1236` (sem faturamento):
  `gemini-3.5-flash-lite` (15/min, 500/dia, conferido em 12/11/2026); o
  `gemini-3.8-flash` (5/min, 20/dia) não respondia. `GEMINI_MODEL`,
  `ASSISTANT_DAILY_LIMIT` (padrão 400). Chave no `.env` e no Render; nunca no
  chat nem no repositório (o usuário cria e cola; eu só confiro o tamanho).
- Web `/assistente`: página estática; Server Action (`app/assistente/actions.ts`,
  `useActionState`) chama a API; datas formatadas pela granularidade (ano,
  mês, dia); série noutra escala (razão > 5) fica fora do gráfico, com aviso;
  legenda sempre; no máximo 2 séries. Menu com `flex-wrap` (5 links).

- Fase 6 (nov/2026). README como vitrine: links, GIF, galeria das quatro
  páginas (claro/escuro com `<picture>`), destaques técnicos, diagrama
  Mermaid (o GitHub desenha) e a evolução por fases; o detalhe de cada parte
  fica nas seções de baixo. Imagens em `docs/img/`, geradas do site publicado
  por `docs/scripts/shoot.mjs` (Edge headless via CDP, roteiros em JSON) e o
  GIF por `make_gif.py` (Pillow via `uv run --with`, 128 cores por quadro,
  ~0,2 MB). Atualizar as imagens quando as páginas mudarem.

- Identidade visual "papel-moeda" (nov/2026, guiada pela skill
  frontend-design): papel `#edf0ea`, tinta `#1b2420`, destaque verde-cédula
  `--accent` (`#3f7d5c`; escuro `#7fb896`), linhas de cédula `--guilloche`;
  séries e mapa seguem na paleta validada. Fonte única Archivo (next/font,
  eixo `wdth`); classe `.figure` (largura 72%, algarismos tabulares) para
  números grandes de totem. Sem cards arredondados com sombra: indicadores
  em colunas separadas por fio; botões `rounded-sm`, selecionado em
  `bg-accent`; menu com sublinhado. Movimento: um único efeito automático, a
  linha do tempo da home (`components/home/PriceTimeline.tsx`): seção de
  260vh com conteúdo `sticky`, a rolagem percorre as médias mensais da série
  oficial da gasolina (mês pelo índice, não pelo comprimento do traço);
  mouse/toque/setas inspecionam qualquer mês (`role="slider"`);
  `prefers-reduced-motion` mostra a linha inteira e parada; tabela por ano
  ao lado. Se a série falhar, a home segue sem ela. Hover só onde revela
  dado; nada de "card que pula".

## Segurança
DevSecOps concluído (nov/2026; roteiro em `PROMPT-DEVSECOPS.md`, local).
Modelo de ameaças em `docs/security/threat-model.md` (achados AM-xx);
antes e depois em `docs/security/relatorio.md`; `SECURITY.md` na raiz.
- Banco: a API conecta como `radar_api` (migration 000009): só SELECT nas
  tabelas da mart (no `pipeline_runs`, todas as colunas menos `error`) e
  `SET` no papel `radar_assistant`. Toda tabela nova da mart que a API ou o
  assistente leiam precisa de GRANT explícito ao `radar_api` (e ao
  `radar_assistant`, se for pública) na própria migration; o canário roda a
  API como `radar_api` e falha se faltar. Senha do `radar_api` fora do git:
  em produção, só no Render e em `.env.neon-api` local; no Compose, o
  serviço `db-users` define `RADAR_API_PASSWORD`. Coleta e pipeline ainda
  usam a credencial de dono (AM-02 em parte; risco aceito no relatório).
- Assistente: `CheckSQL` barra funções que mudam a sessão ou executam outro
  SQL (`set_config`, `*_to_xml`, `dblink`...), inclusive com aspas, esquema
  ou `U&`. Limite por IP no `/v1/ask` (`ASK_RATE_LIMIT`/min, padrão 10;
  `TRUST_PROXY=true` no Render usa o ÚLTIMO item do X-Forwarded-For), além
  do diário. Texto que vem do LLM e vira HTML passa por `escapeHtml`.
- Cabeçalhos: API em `httpapi/security.go` (CSP `default-src 'none'`, CORP
  same-origin, sem CORS); web em `next.config.ts` (CSP sem nonce, com
  `'unsafe-inline'` aceito; COOP/CORP; sem X-Powered-By). Recurso novo no
  site (outro domínio, worker, fonte) exige ajustar a CSP.
- CI: `security.yml` (gitleaks, gosec, govulncheck, bandit, pip-audit, npm
  audit, Trivy em imagens e configuração, ZAP no Compose) falha em crítico
  e alto; `codeql.yml`; Dependabot semanal. Falso positivo: suprimir no
  ponto, com justificativa (`#nosec G404 -- motivo`, `.zap/rules.tsv`), e
  registrar no relatório. Lint do web com `--max-warnings 0`.
- Workflows: `permissions: contents: read`; Actions fixadas pelo SHA do
  commit com a tag em comentário; segredos só nos passos que os usam.
- Imagens: Go em distroless `:nonroot`; finais sem npm/pip; Go de build
  fixado no patch (`golang:1.27.4-alpine`, igual ao `go.work`).
- Pre-commit: `uvx pre-commit install` (gitleaks).
- Regras: testes de segurança só contra o nosso próprio sistema; falha aberta
  em produção só é publicada junto com a correção; cada achado é registrado
  antes de corrigir.

## Privacidade e conformidade (LGPD)
- Sem cookies, analytics, pixels ou rastreamento (conferido nas respostas do
  site e da API): por isso não há banner de consentimento. Se algum dia entrar
  algo assim, o consentimento vem ANTES, e a `/privacidade` muda junto.
- Páginas `/privacidade` e `/termos` (componente `LegalPage`), com links no
  rodapé comum do layout. Projeto pessoal sem venda: sem política de
  reembolso nem dados de empresa; o controlador é o mantenedor (perfil do
  GitHub). Mudou o que o site trata (dado novo, provedor novo)? Atualizar a
  política e a data no topo.
- Minimização: o log da API não guarda o texto das perguntas
  (`questionRef`: tamanho + SHA-256 curto); o IP só fica na memória do
  limitador (1 min); perguntas em cache por 24 h, na memória.
- Acessibilidade: axe-core sem violações (WCAG 2.1 A/AA + boas práticas) nas
  6 páginas em nov/2026; contraste AA nos tokens (`--muted` e `--accent` do
  claro escurecidos); link "Pular para o conteúdo"; um `<main>` por página
  envolvendo título e rodapé da página (cabeçalho e rodapé do site são os
  únicos landmarks banner/contentinfo).

## Regra de arquitetura
Coletor e pipeline NÃO se chamam diretamente: eles se comunicam pelo banco
(raw → staging → mart). A API só lê `mart`.

## Roteiro
- Fase 0: monorepo, Docker Compose (Postgres; o Redis saiu na Fase 3), migrations, CI básico.
- Fase 1: Banco Central (Selic, IPCA, dólar) de ponta a ponta, com deploy. ← MVP
  Concluída e publicada (nov/2026).
- Fase 2: ANP (combustíveis) + filtros + mapa por município.
  Concluída e publicada.
- Fase 3: cargas incrementais, testes, validação de dados, cache, coleta agendada,
  endpoint de saúde dos dados. Concluída (nov/2026).
- Fase 4: análises (previsão de preços, correlação dólar × gasolina).
  Concluída (nov/2026).
- Fase 5: assistente com LLM (pergunta em português → SQL → resposta + gráfico).
  Concluída (nov/2026).
- Fase 6: README caprichado, diagrama, GIF de demo.
  Concluída (nov/2026).
- DevSecOps: modelo de ameaças, scanners no CI, hardening, relatório.
  Concluída (nov/2026).
Não avançar de fase sem a anterior estar funcionando.

## Como trabalhamos juntos
- Estou aprendendo Go; explique as decisões e os padrões idiomáticos quando
  aparecerem pela primeira vez, de forma breve.
- Trabalhe em passos pequenos e verificáveis. Ao final de cada passo, diga
  como eu testo (comando para rodar e resultado esperado).
- Antes de mudanças grandes (nova dependência, mudança de estrutura ou de schema),
  proponha e espere meu ok.
- De vez em quando, deixe partes menores para eu implementar e depois revise
  meu código.
- Antes de escrever um coletor, confira o formato atual da fonte de dados
  (endpoints, layout dos CSVs), porque eles mudam.
- Commits pequenos, mensagens no padrão Conventional Commits, em português.
- Código e nomes de variáveis em inglês; README e documentação em português.

## Padrões de qualidade
- Testes para lógica de transformação, validação e endpoints da API.
- Sem credenciais no código: usar .env (com .env.example versionado).
- Todo componente deve subir com `docker compose up`.
- Mantenha este arquivo atualizado quando decisões importantes forem tomadas.