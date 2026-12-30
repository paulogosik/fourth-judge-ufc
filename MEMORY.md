# Diário do projeto

Entradas novas no topo de cada seção, com datas absolutas. O que é permanente fica no [CLAUDE.md](CLAUDE.md).

## Onde paramos

**30/12/2026.** Etapa 1 (auditoria) começou. A estrutura de documentação foi criada e a base bruta foi baixada na tag `db-2026-12-29-1833`. O próximo passo é explorar a base e propor a ordem do card e o ano inicial do treino. Nenhum modelo é treinado antes do ok do autor.

**Antes do repositório.** Um teste rápido com os 43 eventos do UFC de 2026 mostrou que a ideia é viável:

- 546 lutas, 239 decisões, 238 com notas e estatísticas. Os três juízes concordaram em 80% dos rounds.
- Regressão logística por nota de juiz, sobre a diferença entre os lutadores no round. Treino com 1.749 notas e teste com as 474 dos 8 eventos mais recentes: 80% de acerto, contra 68% da regra "quem acertou mais golpes significativos".
- Em 9 das 52 decisões do teste, o vencedor oficial tinha menos de 50% no modelo. Caso mais extremo: Vagaev x Malkoun, UFC 333, com 10%.
- É só prova de viabilidade: amostra pequena, sem calibração e supondo rounds independentes. Será refeito do zero com o histórico.

## Pendências e decisões em aberto

Cada ponto volta quando a etapa chegar, com uma recomendação:

- Idioma da página e do README (tendência: README em inglês).
- O README precisa dizer que o projeto é independente e sem ligação com o UFC, e dar crédito às fontes de dados.
- Onde hospedar o site.
- Qual LLM usar e quanto custa por evento (referência: Gemini Flash-Lite, usado em projeto anterior).
- Fonte dos cards futuros: não foram achados na base, e a previsão precisa deles.
- Quanto do código o autor escreve e quanto fica com os agentes, principalmente em Terraform.
- CI: ainda não existe. Entra no primeiro PR com código.

## Histórico de PRs

### PR #1: Estrutura de documentação do projeto

- **Branch:** `docs/project-structure`
- **Status:** aberto em 30/12/2026
- **O que mudou:** arquivos de contexto e o espelho deles, este diário, o ritual `/checkpoint` e um `.gitignore` que deixa `data/` e `.env` fora do git.
- **Testes:** não há código. Foi conferido que os arquivos do `/checkpoint` são idênticos aos de origem e que o espelho só difere nas linhas previstas.

## Armadilhas e lições

Levantadas no planejamento, ainda a confirmar na auditoria:

- **Ordem do card:** a base não tem essa coluna, e o campo `card` do JSON é só a ordem de inserção. Em 4 de 43 eventos de 2026 a luta que dá nome ao evento não aparece em primeiro. Nos 3 eventos mais recentes a sequência de ids tem buracos, e no UFC 335 o card principal ficou depois das preliminares. Precisamos de uma posição própria, com teste.
- `round_stats` mistura fontes: filtrar `source = 'ufcstats'`.
- `judge_scores.score` já vem com o ponto descontado: somar `deduction` para saber quem o juiz achou que venceu o round.
- Antes de 21/03/2010, a ordem dos lutadores tende a revelar o vencedor. Risco de vazamento.
- `judge_scores` vem de duas fontes: verificar se há juiz com o nome escrito de formas diferentes.
- `media_scores` só tem o total da luta, sem rounds, e não aparece no JSON.
- Os critérios de julgamento mudaram ao longo dos anos: não misturar épocas sem testar.
- As releases antigas da base são apagadas.

## Ambiente

- Mac com Docker (8 CPUs e 8 GB de memória). O terminal do autor é fish.
- uv instalado. O Python do sistema é 3.9: usar o uv para uma versão nova.
- Faltam terraform, lstk e duckdb.
- O LocalStack Hobby exige conta e token (`LOCALSTACK_AUTH_TOKEN`).
- Base bruta: `data/raw/<tag>/canon.db`, baixada de `https://github.com/Jadevit/fight-canon-db/releases/download/<tag>/canon.db`. O esquema comentado é o `canon_db/schema.sql` daquele repositório.
- JSON por evento: `https://db.fightcanon.com/v1/e/<event_id>.json` e `/v1/events/y/<ano>.json`.
