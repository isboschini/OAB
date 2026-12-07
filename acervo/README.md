# Acervo de questões oficiais

Índice das **800 questões** da 1ª fase dos **Exames de Ordem 38º a 47º** (FGV), 80 por exame.
O enunciado fica na prova oficial: aqui ficam só o índice, o gabarito e o link para a página certa do PDF.

| Arquivo | Para quê |
|---|---|
| [`indice.md`](indice.md) | Lista por disciplina, com tema, base legal e link para a página da prova. Sem gabarito, para não estragar a resolução |
| [`questoes.json`](questoes.json) | Os mesmos dados com o gabarito, para o artefato de resolução e para os comandos do Claude |

## Campos de cada questão

| Campo | Exemplo | Observação |
|---|---|---|
| `id` | `47-05` | Exame e número |
| `exame`, `n` | `47`, `5` | Numeração da **prova Tipo 1** |
| `pagina` | `4` | Página do PDF oficial onde a questão começa |
| `disciplina` | `etica` | Bloco da prova (a FGV agrupa as questões por disciplina) |
| `tema` | `Incompatibilidades e impedimentos de parlamentar` | Rótulo de estudo |
| `base` | `EAOAB arts. 28 e 30` | Dispositivo central, quando dá para apontar com segurança |
| `gabarito` | `B` | Gabarito definitivo da FGV; `null` se anulada |
| `anulada` | `false` | Anulada pela FGV: conta como acerto para todos |

## De onde vieram os dados
- Provas Tipo 1 e gabaritos definitivos publicados em [oab.fgv.br](https://oab.fgv.br) (links em `questoes.json`, campo `exames`).
- Anuladas: 38º (45, 60, 62), 39º (18, 49, 63), 40º (5, 46), 42º (43), 43º (1, 74) e 47º (47). A 46 do 40º foi anulada em comunicado posterior ao gabarito definitivo.
- Distribuição por disciplina, a mesma nos dez exames: Ética 8; Constitucional, Civil, Processo Civil, Penal e Processo Penal 6 cada; Tributário, Administrativo, Trabalho e Processo do Trabalho 5 cada; Empresarial 4; as demais 2 cada.

## Limites
- **Tema e base legal** foram atribuídos lendo o enunciado e as alternativas, sem resolver cada questão. São um guia para estudar por assunto: antes de confiar num artigo, confira na lei seca. Questões de Filosofia não têm base legal.
- O gabarito é o oficial, mas a lei pode ter mudado depois da prova. Desconfie de questões antigas sobre temas reformados.
