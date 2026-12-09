# OAB — Estudos para a 1ª fase

Repositório de estudos para a **1ª fase do Exame de Ordem (OAB/FGV)**, com foco em **resolver questões**.
Tudo em português do Brasil, em Markdown.

## A prova
- 80 questões objetivas, alternativas A–D, banca FGV, 5 horas de prova.
- Aprovação com 40 acertos (50%).
- Distribuição nos Exames 38º a 47º (igual nos dez, ver `acervo/`): Ética 8; Constitucional, Civil, Processo Civil, Penal e Processo Penal 6 cada; Tributário, Administrativo, Trabalho e Processo do Trabalho 5 cada; Empresarial 4; Filosofia, Direitos Humanos, Eleitoral, Internacional, Financeiro, Ambiental, ECA, Consumidor e Previdenciário 2 cada. Para um exame novo, confira no edital. Não invente números.

## Estrutura
| Caminho | Conteúdo |
|---|---|
| `resumos/<disciplina>/<tema>.md` | Resumos focados no que a FGV cobra |
| `mapas-mentais/<disciplina>/<tema>.md` | Mapas mentais em Mermaid (`mindmap`), que o GitHub desenha |
| `questoes/<disciplina>/<tema>.md` | Questões comentadas, com gabarito no fim do arquivo |
| `cronograma/plano.md` | Plano de estudos semana a semana |
| `cronograma/desempenho.md` | Registro de acertos por disciplina e tema |
| `acervo/questoes.json` | Índice das 800 questões oficiais dos Exames 38º a 47º: exame, número, página, disciplina, tema, base legal e gabarito. Só metadados, nunca o texto da questão |
| `acervo/comentarios/<exame>.json` | Fundamentação de cada questão oficial (resumo do caso, por que cada alternativa está certa ou errada, com a lei). Resume o enunciado, nunca copia. O artefato mostra depois da resposta |
| `acervo/indice.md` | O mesmo índice por disciplina, com link para a página da prova oficial e sem gabarito |

Nomes de pastas e arquivos: minúsculas, sem acento, palavras separadas por hífen (ex.: `processo-civil/recursos.md`).

Disciplinas: `etica`, `constitucional`, `administrativo`, `tributario`, `civil`, `processo-civil`, `penal`, `processo-penal`, `trabalho`, `processo-trabalho`, `empresarial`, `consumidor`, `eca`, `ambiental`, `direitos-humanos`, `internacional`, `filosofia`, `eleitoral`, `financeiro`, `previdenciario`. Se o edital trouxer outra, crie o nome no mesmo padrão e acrescente aqui.

## Regras de conteúdo
- **Lei seca primeiro.** Todo ponto importante cita o dispositivo: `art. 5º, LXVIII, CF`, `art. 34, XX, EAOAB`, `Súmula 593/STJ`.
- **Nunca invente** artigo, súmula, tese ou número de questão. Na dúvida, diga e marque com `⚠️ conferir`.
- Sempre que possível, confira na fonte oficial antes de afirmar: planalto.gov.br, stf.jus.br, stj.jus.br, tst.jus.br, oab.org.br.
- Use a legislação vigente. Se o tema mudou recentemente (reforma, súmula nova ou cancelada), avise.
- Questões criadas aqui são **inéditas, no estilo FGV**. Só identifique uma questão como de um exame específico se ela estiver em `acervo/` ou se o original foi colado aqui. Nunca copie para o repositório o texto das questões oficiais: o acervo guarda só o índice e o link.
- Destaque as **pegadinhas** da FGV: exceções, prazos, "salvo", "exclusivamente", "independentemente".
- Seja direto: frases curtas, listas e tabelas, sem introduções longas.

## Como trabalhar
- Antes de criar muito conteúdo de uma vez, mostre um plano curto (tópicos) e espere o OK.
- Ao terminar um arquivo, revise todas as citações legais antes de entregar.
- Depois de corrigir questões, atualize `cronograma/desempenho.md`.
- Comandos prontos em `.claude/commands/`: `/resumo`, `/mapa`, `/questoes`, `/corrigir`, `/cronograma`.
- Commits: mensagem curta em português no formato `tipo: disciplina/tema` (ex.: `resumo: constitucional/remedios`). Envie ao GitHub (push) só quando eu pedir: o repositório é público.
