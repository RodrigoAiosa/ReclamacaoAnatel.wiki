<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Decisões técnicas</h1>
<p>Por que o projeto foi montado assim, o que cada escolha traz e quais são os limites. Complementa a página [[Arquitetura e fluxo de dados]].</p>
<h2>Visão em uma tabela</h2>

# | Decisão | Em uma frase
-- | -- | --
1 | DuckDB só no ETL, em memória | Processa 12 milhões de linhas em ~25 s e não deixa banco para trás
2 | Agregados em JSON compactado no repositório | ~4 MB de dados versionados no lugar de um banco de dados
3 | API em Python na Vercel, sem banco | Lê os arquivos, filtra e soma a cada consulta
4 | Verificação por SHA-256 e VERSAO | Só reprocessa quando o arquivo ou o formato mudou
5 | Disparo pelo cron-job.org | O workflow é chamado por workflow_dispatch nos dias ímpares, 03:43 (Brasília)
6 | Log de auditoria em CSV | Uma linha por execução, com ou sem dados novos
7 | Painel em um único HTML com Chart.js | Sem etapa de build; versão própria para celular


<hr>
<h2>1. DuckDB apenas no ETL, em memória</h2>
<p><strong>Contexto.</strong> A Anatel publica um ZIP de ~100 MB que vira um CSV de ~2,4 GB, com mais de 12 milhões de linhas. É grande demais para planilha e lento em Python puro.</p>
<p><strong>Decisão.</strong> O <code>scripts/etl.py</code> usa DuckDB com <code>duckdb.connect()</code> (sem arquivo): lê o CSV direto com <code>read_csv</code>, usa todos os núcleos e agrega em SQL.</p>
<p><strong>Consequências.</strong></p>
<ul>
<li>Leva cerca de 25 segundos no GitHub Actions.</li>
<li>Não existe arquivo <code>.duckdb</code>: ao fim da execução, nada do DuckDB permanece.</li>
<li>O painel e a API <strong>não</strong> usam DuckDB.</li>
</ul>
<h2>2. Agregados em JSON compactado, versionados no repositório</h2>
<p><strong>Contexto.</strong> O painel precisa de totais por mês, serviço, operadora, UF e assunto, não de reclamações individuais.</p>
<p><strong>Decisão.</strong> O ETL grava <code>data/por_uf.json.gz</code>, <code>data/por_assunto.json.gz</code> e <code>data/por_dia.json.gz</code>, mais <code>meta.json</code> e <code>verificacao.json</code>. Juntos têm cerca de 4 MB (~370 mil linhas agregadas).</p>
<p><strong>Consequências.</strong></p>
<ul>
<li>Sem servidor de banco para pagar, administrar ou proteger.</li>
<li>Cada atualização é um commit, então há histórico e dá para voltar atrás.</li>
<li>Nenhuma reclamação individual é guardada no projeto.</li>
<li><strong>Limite:</strong> as dimensões são fixas. Perguntas fora delas exigem mudar o ETL. Exemplo: "respondidas dentro do prazo" não é possível hoje, porque só o prazo médio é guardado.</li>
</ul>
<h2>3. API em Python na Vercel, sem banco</h2>
<p><strong>Decisão.</strong> <code>api/dados.py</code> é uma função serverless que lê os <code>.json.gz</code>, filtra por ano, mês, serviço, operadora e UF, soma em Python e devolve um JSON já com os dados dos tooltips. Mantém os arquivos em cache em memória enquanto a instância estiver ativa e responde com <code>Cache-Control: public, s-maxage=3600, stale-while-revalidate=86400</code>.</p>
<p><strong>Consequências.</strong></p>
<ul>
<li>Não há dependências além da biblioteca padrão do Python.</li>
<li>Respostas rápidas, porque os agregados são pequenos.</li>
<li><strong>Limite:</strong> se os agregados crescerem muito (mais dimensões ou granularidade diária por operadora e UF), será preciso um banco de consulta, como DuckDB em arquivo ou Postgres.</li>
</ul>
<h2>4. Verificação por SHA-256 e constante <code>VERSAO</code></h2>
<p><strong>Decisão.</strong> O ETL calcula o SHA-256 do ZIP e compara com o da última carga (<code>data/meta.json</code>). Se for igual, registra <code>sem_novidades</code> e atualiza só <code>data/verificacao.json</code>. A constante <code>VERSAO</code> no ETL força o reprocessamento quando o formato dos agregados muda.</p>
<p><strong>Consequências.</strong></p>
<ul>
<li>Execuções repetidas no mesmo dia não reprocessam nem geram commit de dados.</li>
<li>Por isso a capa distingue <strong>última carga</strong> (muda só com arquivo novo) de <strong>última verificação</strong> (muda sempre).</li>
</ul>
<h2>5. Disparo pelo cron-job.org e <code>workflow_dispatch</code></h2>
<p><strong>Decisão.</strong> O workflow <code>atualizar-dados.yml</code> é chamado diariamente por um serviço externo (cron-job.org) via <code>workflow_dispatch</code>, nos dias ímpares às 03:43 (Brasília). Também roda quando <code>scripts/etl.py</code> ou o próprio workflow mudam.</p>
<p><strong>Consequências.</strong></p>
<ul>
<li>A Anatel atualiza a base a cada ~2 dias, então o disparo em dias alternados cobre a publicação sem rodar à toa.</li>
<li>O disparo pode acontecer mais de uma vez no mesmo dia. Execuções repetidas aparecem como <code>sem_novidades</code>.</li>
<li>O agendamento depende de um serviço externo. Se o cron-job.org parar, as atualizações param: conferir em <code>logs/atualizacoes.csv</code>.</li>
</ul>
<h2>6. Log de auditoria em CSV versionado</h2>
<p><strong>Decisão.</strong> Cada execução acrescenta uma linha a <code>logs/atualizacoes.csv</code>: horário, status (<code>atualizado</code>, <code>sem_novidades</code> ou <code>erro</code>), gatilho, número da execução, commit, SHA-256, tamanho, registros, período, última data de abertura, duração e mensagem.</p>
<p><strong>Consequências.</strong></p>
<ul>
<li>O log é gravado mesmo quando o ETL falha.</li>
<li>Os dados (<code>data/</code>) só são alterados quando o ETL termina com sucesso, então o painel mantém a última carga válida.</li>
<li>O arquivo cresce uma linha por execução. Se ficar grande, vale arquivar linhas antigas.</li>
</ul>
<h2>7. Painel em um único HTML com Chart.js</h2>
<p><strong>Decisão.</strong> <code>public/index.html</code> reúne HTML, CSS e JavaScript, com Chart.js 4.4.4 carregado por CDN e sem etapa de build. Celulares são redirecionados para <code>public/m.html</code>. A Vercel serve a pasta <code>public/</code> e a API.</p>
<p><strong>Consequências.</strong></p>
<ul>
<li>Fácil de publicar e de editar, com deploy automático a cada commit.</li>
<li>O arquivo é grande e concentra a interface inteira. Se continuar crescendo, vale separar CSS e JavaScript em arquivos próprios.</li>
<li>Depende do CDN para carregar o Chart.js.</li>
</ul>
<hr>
<h2>Quando reavaliar</h2>
<ul>
<li>Os agregados passarem de algumas dezenas de MB ou surgirem filtros novos que multipliquem as combinações.</li>
<li>For preciso consultar reclamações individuais ou faixas de prazo.</li>
<li>A Anatel mudar o formato do arquivo (o ETL registraria <code>erro</code> no log).</li>
</ul></body></html><!--EndFragment-->
</body>
</html>