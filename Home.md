<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Reclamações Anatel — Dashboard de Qualidade de Atendimento</h1>
<p>Painel interativo dos <strong>Indicadores de Qualidade de Atendimento</strong> do Anatel Consumidor (telecomunicações), construído com os dados abertos da Anatel e <strong>atualizado de forma 100% automática</strong>.</p>
<p><strong><a href="https://reclamacaoanatel.vercel.app/">Abrir o painel</a></strong> · <a href="https://reclamacaoanatel.vercel.app/m.html">Versão para celular</a> · <a href="https://github.com/RodrigoAiosa/ReclamacaoAnatel">Código no GitHub</a></p>
<hr>
<h2>O que o painel mostra</h2>
<p>A base da Anatel tem <strong>uma linha por reclamação</strong>, com mais de 12 milhões de registros desde novembro de 2019. O painel transforma esse arquivo em respostas, organizadas em abas:</p>

Aba | Pergunta que responde
-- | --
Análise Geral | Quanto se reclama, de quem e de quê?
Análise Regional | Onde as reclamações se concentram? (mapa e tabela por UF)
Análise Operadora | Quem atende melhor?
Qualidade do Atendimento | O problema foi resolvido, em quanto tempo e com que nota? (6 indicadores e 8 gráficos)
Serviços e Assuntos | O que gera o problema?
Metodologia | Como cada número é calculado e quais são as limitações.


<h2>Indicadores principais</h2>
<p>Taxa de resposta, taxa de resolução, taxa de reabertura, tempo médio de resposta (TMR), nota média (1 a 5) e saldo de satisfação (% satisfeitos − % insatisfeitos). As fórmulas estão na aba <strong>Metodologia</strong> do painel.</p>
<h2>Atualização automática</h2>
<p>Todo dia previsto, uma rotina consulta o site da Anatel. Se o arquivo mudou, os dados são processados, publicados e o painel é atualizado, sem nenhuma intervenção humana. A capa do painel mostra três datas:</p>
<ul>
<li><strong>Dados atualizados até (Data de Abertura):</strong> a reclamação mais recente do arquivo.</li>
<li><strong>Última carga de dados:</strong> quando o painel recebeu um arquivo novo da Anatel.</li>
<li><strong>Última verificação na Anatel:</strong> quando o sistema consultou o site pela última vez, com ou sem arquivo novo.</li>
</ul>
<p>A Anatel não publica todos os dias, por isso a data de abertura costuma ficar alguns dias atrás.</p>
<h2>Índice da wiki</h2>
<ul>
<li>[[Arquitetura e fluxo de dados]]</li>
<li>[[Decisões técnicas]]</li>
<li>[[Runbook de operação]]</li>
</ul>
<h2>Créditos e licença</h2>
<p>Criado por <strong>Rodrigo Aiosa</strong>, da <strong>Sky Data Solution</strong>.
Dados: Anatel, Painéis de Dados Abertos, "Consumidor — Indicadores de Qualidade de Atendimento", licença Creative Commons Attribution.</p></body></html><!--EndFragment-->
</body>
</html># Reclamações Anatel — Dashboard de Qualidade de Atendimento

Painel interativo dos **Indicadores de Qualidade de Atendimento** do Anatel Consumidor (telecomunicações), construído com os dados abertos da Anatel e **atualizado de forma 100% automática**.

**[[Abrir o painel](https://reclamacaoanatel.vercel.app/)](https://reclamacaoanatel.vercel.app)** · [[Versão para celular](https://reclamacaoanatel.vercel.app/m.html)](https://reclamacaoanatel.vercel.app/m.html) · [[Código no GitHub](https://github.com/RodrigoAiosa/ReclamacaoAnatel)](https://github.com/RodrigoAiosa/ReclamacaoAnatel)

---

## O que o painel mostra

A base da Anatel tem **uma linha por reclamação**, com mais de 12 milhões de registros desde novembro de 2019. O painel transforma esse arquivo em respostas, organizadas em abas:

| Aba | Pergunta que responde |
|---|---|
| **Análise Geral** | Quanto se reclama, de quem e de quê? |
| **Análise Regional** | Onde as reclamações se concentram? (mapa e tabela por UF) |
| **Análise Operadora** | Quem atende melhor? |
| **Qualidade do Atendimento** | O problema foi resolvido, em quanto tempo e com que nota? (6 indicadores e 8 gráficos) |
| **Serviços e Assuntos** | O que gera o problema? |
| **Metodologia** | Como cada número é calculado e quais são as limitações. |

## Indicadores principais

Taxa de resposta, taxa de resolução, taxa de reabertura, tempo médio de resposta (TMR), nota média (1 a 5) e saldo de satisfação (% satisfeitos − % insatisfeitos). As fórmulas estão na aba **Metodologia** do painel.

## Atualização automática

Todo dia previsto, uma rotina consulta o site da Anatel. Se o arquivo mudou, os dados são processados, publicados e o painel é atualizado, sem nenhuma intervenção humana. A capa do painel mostra três datas:

- **Dados atualizados até (Data de Abertura):** a reclamação mais recente do arquivo.
- **Última carga de dados:** quando o painel recebeu um arquivo novo da Anatel.
- **Última verificação na Anatel:** quando o sistema consultou o site pela última vez, com ou sem arquivo novo.

A Anatel não publica todos os dias, por isso a data de abertura costuma ficar alguns dias atrás.

## Índice da wiki

- [[Arquitetura e fluxo de dados]]
- [[Decisões técnicas]]
- [[Runbook de operação]]

## Créditos e licença

Criado por **Rodrigo Aiosa**, da **Sky Data Solution**.
Dados: Anatel, Painéis de Dados Abertos, "Consumidor — Indicadores de Qualidade de Atendimento", licença Creative Commons Attribution.