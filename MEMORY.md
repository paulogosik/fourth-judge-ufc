# Diário do projeto

Entradas novas no topo de cada seção, com datas absolutas. O que é permanente fica no [CLAUDE.md](CLAUDE.md).

## Onde paramos

**30/12/2026.** Etapa 1 (auditoria) em andamento. A base bruta foi baixada na tag `db-2026-12-29-1833` (SHA-256 conferido) e explorada. Há duas propostas esperando o ok do autor: a ordem do card e o ano inicial do treino. Nenhum modelo foi treinado.

Cobertura das decisões do UFC na base:

| Período | Decisões | Com as 3 notas por round | Imprensa (mediana de jornalistas por ano) |
| --- | --- | --- | --- |
| até 2008 | 300 | 4% | 1 a 3, quando há |
| 2009 a 2012 | 521 | 51% | 4 a 6 |
| 2013 a 2019 | 1.625 | 89% | 11 a 17 |
| 2020 a 2026 | 1.745 | 99,5% | 10 a 17 |

As estatísticas por round do UFC Stats cobrem todas as decisões desde 1999, e as somas internas fecham em 100% das linhas.

**Antes do repositório.** Um teste rápido com os 43 eventos do UFC de 2026 mostrou que a ideia é viável:

- 546 lutas, 239 decisões, 238 com notas e estatísticas. Os três juízes concordaram em 80% dos rounds.
- Regressão logística por nota de juiz, sobre a diferença entre os lutadores no round. Treino com 1.749 notas e teste com as 474 dos 8 eventos mais recentes: 80% de acerto, contra 68% da regra "quem acertou mais golpes significativos".
- Em 9 das 52 decisões do teste, o vencedor oficial tinha menos de 50% no modelo. Caso mais extremo: Vagaev x Malkoun, UFC 333, com 10%.
- É só prova de viabilidade: amostra pequena, sem calibração e supondo rounds independentes. Será refeito do zero com o histórico.

## Pendências e decisões em aberto

Esperando o ok do autor:

- **Ordem do card.** Proposta: criar `card_position` pela ordem do `rowid` de `fight_participants` dentro do evento, gravada por nós na ingestão. Evento que falhar nos testes não é publicado e pode ser corrigido num arquivo pequeno de exceções. Testes: bloco contínuo de linhas por evento, luta que dá nome ao evento em primeiro, lutas de 5 rounds no topo (de 2010 em diante) e comparação com a ordem do MMA Decisions e do Sherdog.
- **Ano inicial do treino.** Proposta: 2017, com 2013 a 2016 como experimento que só entra se melhorar a validação. O período desde 06/08/2025 fica para teste, com uma validação logo antes dele.
- **Baixar a base de conferência** (nlbair/ufc-data). Ela traz as notas com o ponto descontado devolvido, o que resolve os descontos sem dono.

Cada ponto abaixo volta quando a etapa chegar, com uma recomendação:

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
- **Também entrou:** o resultado da exploração da base, neste diário.
- **Testes:** não há código. Foi conferido que os arquivos do `/checkpoint` são idênticos aos de origem e que o espelho só difere nas linhas previstas.

## Armadilhas e lições

Medidas em 30/12/2026 na tag `db-2026-12-29-1833`, só com eventos do UFC:

- **Ordem do card:** `fight_id` e o campo `card` do JSON seguem a ordem de inserção. A ordem quebra em 3 eventos, os mais recentes (21/11, 05/12 e 12/12/2026), porque as preliminares entraram na base antes do card principal.
- **O `rowid` de `fight_participants` guarda a ordem certa**, porque a fonte regrava essa tabela na ordem do UFC Stats a cada recarga. A luta que dá nome ao evento fica em primeiro em 628 de 628 eventos. A ordem é o inverso exato da do MMA Decisions em 271 de 285 eventos desde 2020, e igual à do Sherdog em 7 dos 8 eventos desde 17/10/2026. É um detalhe de implementação da fonte, não uma garantia: por isso os testes e a cópia própria.
- Antes de 2010 a ordem do próprio UFC Stats falha às vezes: UFC 73 e UFC 100 trazem no topo uma luta que não foi a principal.
- A base não diz onde o card principal começa.
- **`deduction` é sempre 0 nas notas do MMA Decisions**, que são quase todas as das decisões. Somar `deduction` só funciona para `ufc.com`. Placares 9-9, 9-8 e 8-8 indicam desconto: 61 rounds desde 2013, cerca de 0,5% das notas. Um 9-8 pode até inverter quem venceu o round.
- **Nomes de juízes:** 30 vêm com texto grudado, como "Point Deducted: Low Blow by Blanco Richard Bertrand". Há variações da mesma pessoa: Mike e Michael Bell, Doug e Douglas Crosby, D'Amato e D'amato, Dealejandro e De Alejandro, Gueary e Guery, Steve e Stephen Faragher, Maimunah, Mamunah e Munah Querido. Chris Lee e Chris Leben são pessoas diferentes. A confirmar: Jay e Jason Stafin, Dave e David Bruce.
- **Critérios de julgamento:** mudaram em 01/01/2017 e em 06/08/2025 (dano em primeiro lugar). Cada comissão adota no seu tempo. O que mais varia é o 10-8: 2,9% das notas em 2013 a 2016, 4,3% de 2017 até a mudança de 2025 e 2,7% depois.
- **A regra simples acerta mais no histórico do que no teste rápido:** 73% a 77% das notas desde 2013, contra 67% a 70% nos 8 eventos mais recentes. A faixa depende de como se tratam os rounds com o mesmo número de golpes. A meta do modelo sobe junto.
- Antes de 21/03/2010, o canto 0 venceu praticamente todas as lutas. Depois disso ainda vence de 54% a 63% por ano: não usar o canto como variável.
- As notas que faltam entre 2013 e 2019 não são aleatórias: Canadá (31% das decisões) e Austrália (27%) concentram a falta.
- `round_stats` mistura fontes na base inteira, mas nos eventos do UFC só há `ufcstats`. Manter o filtro mesmo assim.
- `ufc.com` só tem notas de 08/2020 a 11/2024, quase todas de rounds completos de lutas que terminaram antes da decisão.
- `media_scores` só tem o total da luta, sem rounds, e não aparece no JSON.
- As releases antigas da base são apagadas pela fonte.

## Ambiente

- Mac com Docker (8 CPUs e 8 GB de memória). O terminal do autor é fish.
- uv instalado. O Python do sistema é 3.9: usar o uv para uma versão nova.
- Faltam terraform, lstk e duckdb.
- O LocalStack Hobby exige conta e token (`LOCALSTACK_AUTH_TOKEN`).
- Base bruta: `data/raw/<tag>/canon.db`, baixada de `https://github.com/Jadevit/fight-canon-db/releases/download/<tag>/canon.db`. O esquema comentado é o `canon_db/schema.sql` daquele repositório.
- JSON por evento: `https://db.fightcanon.com/v1/e/<event_id>.json` e `/v1/events/y/<ano>.json`.
