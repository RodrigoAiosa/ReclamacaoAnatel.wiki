<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Runbook de operação</h1>
<p>Guia rápido para operar e diagnosticar a atualização automática do dashboard. Complementa [[Arquitetura e fluxo de dados]] e [[Decisões técnicas]].</p>
<h2>1. Como a atualização roda</h2>
<ul>
<li><strong>Gatilho normal:</strong> cron-job.org dispara o <code>workflow_dispatch</code> do workflow <code>atualizar-dados.yml</code> em dias ímpares, às 03:43 (Brasília).</li>
<li><strong>O que o workflow faz:</strong> executa <code>scripts/etl.py</code>, que baixa o ZIP da Anatel, compara o SHA-256 e, se houver novidade, reprocessa com DuckDB (~25 s para ~12 milhões de linhas) e grava <code>data/*.json.gz</code>, <code>meta.json</code> e <code>verificacao.json</code>.</li>
<li><strong>Deploy:</strong> o commit na <code>main</code> faz a Vercel publicar de novo. Se não houver novidade, só o log é commitado.</li>
</ul>
<h2>2. Disparar manualmente</h2>
<pre><code class="language-bash">gh workflow run atualizar-dados.yml --repo RodrigoAiosa/ReclamacaoAnatel --ref main
</code></pre>
<p>Também é possível: aba <strong>Actions</strong> → <strong>atualizar-dados</strong> → <strong>Run workflow</strong>.</p>
<h2>3. Acompanhar a execução</h2>
<pre><code class="language-bash">gh run list --workflow=atualizar-dados.yml --repo RodrigoAiosa/ReclamacaoAnatel --limit 5
</code></pre>
<p>Depois, confira a última linha de <code>logs/atualizacoes.csv</code>.</p>
<h2>4. Status no log</h2>

Status | Significado | Ação
-- | -- | --
atualizado | Arquivo novo processado; dados e meta.json commitados | Nenhuma. Confirme a data de abertura na capa
sem_novidades | SHA-256 igual ao anterior; só verificacao.json e o log mudam | Nenhuma. É o esperado quando a Anatel não publicou arquivo novo
erro | Falha no download ou no processamento; dados anteriores preservados | Ver seção 6


<p>Em caso de erro, <strong>os dados publicados não mudam</strong>: o dashboard continua com a última carga boa, e o log registra o erro.</p>
<h2>7. Datas na capa do dashboard</h2>
<ul>
<li><strong>Data de abertura:</strong> última reclamação presente no arquivo da Anatel.</li>
<li><strong>Última carga:</strong> muda só quando entra arquivo novo.</li>
<li><strong>Última verificação:</strong> muda a cada execução, mesmo sem novidades.</li>
</ul>
<p>Por isso é normal a abertura estar dias atrás: a Anatel não publica diariamente.</p>
<h2>8. Checklist de diagnóstico</h2>
<ol>
<li>O último run no Actions terminou com sucesso?</li>
<li>A última linha do log é <code>atualizado</code> ou <code>sem_novidades</code>?</li>
<li>A "Última verificação" da capa está recente?</li>
<li>Se não: o cron-job.org está ativo e sem falhas no histórico?</li>
<li>Se há <code>erro</code>: leia a mensagem no log e use a seção 6.</li>
</ol></body></html><!--EndFragment-->
</body>
</html>