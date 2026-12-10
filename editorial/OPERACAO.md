# Como manter o Futebolando

## Uma rotina que cabe no início do projeto

A proposta inicial é preparar **um guia novo e uma atualização útil por semana**, em português e inglês, com um único lote para leitura do responsável. É uma cadência sugerida, não uma publicação agendada já em funcionamento. Se não houver uma pauta com boa evidência, é melhor melhorar um texto existente do que preencher uma quota.

O acervo de regras, história, tática e dados permite crescer sem assumir cobertura de resultados em tempo real. Notícias podem entrar quando houver um fato confirmado e tempo para atualizá-las; a data do acontecimento precisa ser distinguida da data de consulta e da data de publicação.

## Como pedir a próxima rodada

Uma solicitação prática é: “Prepare a próxima rodada do Futebolando, com um guia e uma atualização, usando fontes oficiais, nas duas línguas, e deixe o lote pronto para eu conferir”. A partir disso, o trabalho é reunir pautas, checar as fontes, redigir e revisar os textos, atualizar referências e imagens quando necessário, validar o catálogo e apresentar o resultado. O responsável decide sobre a versão concreta, sem precisar escrever os artigos ou executar comandos.

A pesquisa não acontece continuamente só porque o site está online. Uma tarefa recorrente, quando configurada de fato, pode produzir uma lista de fatos e pautas para avaliação. Ela não deve ser descrita como ativa antes de existir, nem usada como prova de que um artigo foi revisado. A publicação continua ligada à versão aprovada e ao fluxo de entrega do projeto.

## Da pauta ao texto disponível

1. **Escolher uma pergunta.** Registrar público, objetivo, formato e uma fonte primária inicial. Evitar refazer um artigo do acervo com outro título.
2. **Conferir a evidência.** Abrir o documento oficial, registrar edição e data, resolver divergências e distinguir o que é fato, exemplo hipotético ou interpretação. Se um fato central não puder ser comprovado, reduzir o escopo ou manter a pauta em preparação.
3. **Escrever as duas edições.** Seguir `estrutura-dos-blogs/docs/WRITING.md`, adaptar o inglês ao vocabulário do futebol e manter números, fontes, exceções e limites equivalentes.
4. **Preparar o lote.** Alterar `editorial/articles.json` e, quando necessário, as séries ou a configuração de mídia. Validar a fonte antes de atualizar a cópia integrada no núcleo. Preservar o slug de um artigo existente.
5. **Apresentar para a decisão editorial.** Mostrar os textos completos, imagens e mudanças relevantes em uma única rodada. Registrar quem decidiu, quando e sobre qual versão; nunca preencher aprovação humana em nome de uma pessoa.
6. **Entregar e conferir.** Atualizar a referência da fonte editorial, executar os testes e o build do núcleo, verificar links e leitura no celular e publicar pelo fluxo autorizado do portal. Se uma mudança substantiva ocorrer depois da aprovação, a nova versão precisa de um registro correspondente.

O arquivo original do catálogo pode continuar como `draft`: a publicação é controlada pelo registro próprio do núcleo. Não trocar campos à mão para forçar um texto a aparecer. O site deve mostrar apenas uma data de revisão ou publicação que corresponda a um ato real.

## Fontes e frequência de atualização

| Assunto | Fonte inicial | Quando conferir novamente |
| --- | --- | --- |
| Regras e arbitragem | [IFAB](https://www.theifab.com/laws/latest/), regulamento da competição e comunicação oficial da organização | Ao preparar a pauta, na mudança anual da edição e quando houver alteração anunciada. Aplicar a edição que rege a partida em questão. |
| Libertadores e Sul-Americana | [CONMEBOL](https://www.conmebol.com/), manuais da edição e comunicados; associação membro como confirmação adicional | Antes de cada edição, de um guia de classificação ou de uma correção relevante. Manter “2026” nos textos que descrevem 2026. |
| História e títulos | Arquivos oficiais de clubes, confederações e [UEFA](https://www.uefa.com/) | Na criação do texto; rever totais após o encerramento da competição correspondente. Datas históricas comprovadas não exigem revisão semanal. |
| Tática | [FIFA Training Centre](https://www.fifatrainingcentre.com/), materiais de treinadores e partidas identificadas | Quando a análise depender de uma partida ou de uma proposta específica. Um exercício didático não prova como um time histórico jogava. |
| Estatísticas | Metodologia do fornecedor e dados cuja origem e uso possam ser documentados | A cada novo conjunto de dados ou mudança de modelo. Informar competição, período, minutos e fornecedor; exemplos inventados devem permanecer identificados. |
| Notícias | Organização da competição, clube ou entidade responsável pelo fato | Na preparação e imediatamente antes de publicar; atualizar quando surgir confirmação ou correção relevante. Rumor não vira anúncio oficial. |

Os links de referência de cada artigo devem apontar para a página ou documento específico que sustenta a afirmação, e não apenas para a página inicial da entidade.

## Manutenção técnica e correções

Uma revisão semanal curta pode verificar se o último deploy terminou, se as páginas e as imagens abrem, se algum leitor apontou erro e se existe texto que ficou desatualizado. Uma revisão mensal pode agrupar ajustes de dependências, acessibilidade, desempenho e links. Problemas que derrubem o site ou afetem a integridade do conteúdo devem ser tratados quando detectados.

No núcleo, os comandos existentes são `npm run intake:check`, `npm test` e `npm run build`, executados na pasta `v2` após sincronizar a fonte correta. A publicação do portal deve usar sua automação de entrega e manter a referência da versão anterior para recuperação. Passar nos testes não significa que um cronograma de pesquisa esteja ativo.

Para corrigir um fato publicado, registrar o trecho anterior, a fonte da correção, a alteração e a data. Preservar a URL sempre que possível. Uma mudança que altere a conclusão precisa de uma nota clara para o leitor; um ajuste de pontuação não precisa de uma notícia separada. Não apagar o histórico da mudança.

## Como evitar gastos antes de haver receita

Esta rotina editorial não depende de banco de dados, API paga de resultados ou geração automática de textos em volume. O repositório guarda as versões do conteúdo e o site entrega as páginas geradas. Fotografias ou dados de terceiros só devem entrar com uma origem e condições de uso verificadas. Para começar, os esquemas originais já disponíveis atendem aos oito guias.

Apoio voluntário e eventual publicidade são decisões operacionais separadas da escolha de pautas. Aumentar a frequência, contratar serviços ou mudar a hospedagem deve responder a uma necessidade concreta de conteúdo, tráfego ou receita, com o custo conhecido antes de ativar o serviço.
