# Futebolando — fonte editorial

O catálogo reúne **oito artigos em português e inglês**, cinco séries piloto e uma série planejada. A rodada de 10/12/2026 concluiu a revisão assistida por IA dos 16 textos. O resultado, as fontes e os limites estão em [REVIEW-2026-12-10.md](REVIEW-2026-12-10.md); o fluxo de novas pautas está em [OPERACAO.md](OPERACAO.md).

## Estado do lote

Os artigos continuam com `status: draft` e `reviewedAt: null`. As fontes foram consultadas novamente em 10/12/2026, data da nova preparação do lote. A preparação original de 26/11/2026 está preservada no histórico Git e nos relatórios anteriores. A revisão assistida não é uma aprovação humana nem uma afirmação de revisão por falante nativo.

Não foi identificado um bloqueio factual que exija separar um dos oito artigos do lote para a decisão editorial final. A publicação depende do registro verdadeiro da revisão e da autorização no fluxo do núcleo. Não é necessário criar oito rodadas de aprovação: o responsável pode avaliar as duas edições e decidir sobre o lote de uma vez, identificando qualquer exceção.

## Conteúdo e integração

`articles.json` é a fonte dos textos, fontes, idiomas e referências de mídia. `series.json` organiza as sequências editoriais. As mudanças devem começar aqui; a integração com `estrutura-dos-blogs` atualiza depois a cópia de trabalho e a referência exata da versão utilizada. Uma cópia antiga no núcleo não deve sobrescrever a fonte editorial.

Os sete vetores locais são esquemas originais declarados no catálogo, sem fotografias de partidas. O exemplo de xG é fictício e identificado como tal. Imagens antigas sem licença verificada não foram migradas. Os quatro posts legados continuam preservados em `_posts`; esse acervo não deve ser apagado nem reativado como uma segunda publicação Jekyll durante a integração V2.

O guia da Libertadores está limitado ao regulamento de 2026. O texto extraído dos manuais oficiais foi conferido; a AFA também confirma em HTML os critérios de desempate de 2026, e a CONMEBOL confirma em HTML o formato e a transferência dos terceiros colocados à Sul-Americana. A tentativa de abrir as páginas do PDF como imagem recebeu HTTP 403. O relatório registra essa limitação, sem fingir uma inspeção visual que não ocorreu.
