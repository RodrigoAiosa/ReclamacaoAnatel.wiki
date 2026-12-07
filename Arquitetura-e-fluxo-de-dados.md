<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Arquitetura e fluxo de dados</h1>
<p>Do arquivo da Anatel até a tela, sem passo manual.</p>
<h2>Diagrama</h2>
<pre><code class="language-mermaid">flowchart LR
  A["Anatel&lt;br/&gt;arquivo ZIP (~100 MB)"] --&gt; C
  B["cron-job.org&lt;br/&gt;dias ímpares, 03:43 (Brasília)"] --&gt;|workflow_dispatch| C["GitHub Actions&lt;br/&gt;atualizar-dados.yml"]
  C --&gt; D{"SHA-256 do ZIP&lt;br/&gt;mudou?"}
  D -- não --&gt; L1[("logs/atualizacoes.csv&lt;br/&gt;status: sem_novidades")]
  D -- sim --&gt; E["scripts/etl.py&lt;br/&gt;DuckDB, ~25 s"]
  E --&gt; F["data/*.json.gz&lt;br/&gt;agregados"]
  E --&gt; L2[("logs/atualizacoes.csv&lt;br/&gt;status: atualizado")]
  F --&gt; G["Commit na main"]
  G --&gt; H["Vercel&lt;br/&gt;republica em ~1 min"]
  H --&gt; I["api/dados.py&lt;br/&gt;+ public/index.html"]
  I --&gt; J(["Painel online"])
</code></pre>
<h2>Passo a passo</h2>
<ol>
<li><strong>Fonte.</strong> A Anatel publica um ZIP de cerca de 100 MB, que vira um CSV de ~2,4 GB com mais de 12 milhões de linhas (uma por reclamação). A URL padrão fica no workflow e pode ser trocada pela variável <code>DATA_URL</code> do repositório.</li>
<li><strong>Disparo.</strong> O serviço cron-job.org chama o workflow por <code>workflow_dispatch</code>, nos dias ímpares às 03:43 (Brasília). O workflow também roda quando <code>scripts/etl.py</code> ou o próprio arquivo do workflow são alterados. Execuções repetidas no mesmo dia aparecem no log como <code>sem_novidades</code>.</li>
<li><strong>Verificação.</strong> O ETL calcula o SHA-256 do ZIP e compara com o da última carga (<code>data/meta.json</code>). Se for igual, apenas registra no log e atualiza <code>data/verificacao.json</code>.</li>
<li><strong>Processamento.</strong> Se houver arquivo novo, o <code>scripts/etl.py</code> lê o CSV com DuckDB e agrega por mês, serviço, prestadora e UF (<code>por_uf</code>), por mês, serviço, prestadora e assunto (<code>por_assunto</code>) e por dia (<code>por_dia</code>). Leva cerca de 25 segundos.</li>
<li><strong>Armazenamento.</strong> Os agregados, bem menores que a base, são gravados em <code>data/*.json.gz</code>, junto com <code>data/meta.json</code> (data da carga, SHA-256, período, nº de registros) e uma linha nova em <code>logs/atualizacoes.csv</code>.</li>
<li><strong>Publicação.</strong> O workflow faz commit na <code>main</code>. A Vercel detecta o commit e republica o painel em cerca de um minuto.</li>
<li><strong>Consulta.</strong> A cada filtro, o navegador chama <code>GET /api/dados</code> (função Python em <code>api/dados.py</code>), que lê os agregados e devolve indicadores, satisfação, séries e rankings. O navegador desenha os gráficos com Chart.js.</li>
</ol>
<h2>Arquivos principais</h2>

Caminho | Função
-- | --
.github/workflows/atualizar-dados.yml | Rotina de atualização (GitHub Actions)
scripts/etl.py | ETL com DuckDB: baixa, compara o SHA-256, agrega e grava
requirements-etl.txt | Dependências do ETL
data/ | Agregados *.json.gz, meta.json e verificacao.json
logs/atualizacoes.csv | Auditoria: uma linha por execução, com ou sem dados novos
api/dados.py | API do painel (Vercel, Python): filtros, indicadores e tooltips
public/index.html | Painel (versão computador) e capa
public/m.html | Versão para celular
vercel.json | Configuração da Vercel


<h2>Comportamento em caso de falha</h2>
<ul>
<li>O <strong>log é gravado mesmo quando o ETL falha</strong>, com status <code>erro</code>.</li>
<li>Os <strong>dados só são alterados quando o ETL termina com sucesso</strong>. Em caso de erro, o painel continua mostrando a última carga válida.</li>
<li>O workflow termina com falha quando o ETL falha, o que aparece na aba <strong>Actions</strong> do repositório.</li>
</ul>
<h2>Atualizando o formato dos agregados</h2>
<p>Se o formato dos agregados mudar, aumente a constante <code>VERSAO</code> no <code>scripts/etl.py</code>. Isso força o reprocessamento mesmo que o arquivo da Anatel não tenha mudado.</p></body></html><!--EndFragment-->
</body>
</html>