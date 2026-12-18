# 0005 — Postgres puro, particionado, com retenção em níveis

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

Com coleta a cada 10 s e servidores ilimitados, as métricas são de longe o maior volume do banco. O TimescaleDB foi considerado, mas é mais uma peça para quem instala, e parte dos recursos dele tem licença restrita (Timescale License).

## Decisão

- **PostgreSQL 18**, sem extensões obrigatórias, com Drizzle.
- Métricas numa tabela **particionada por dia** (particionamento declarativo do Postgres).
- **Três níveis de retenção** (padrões, configuráveis pelo admin):

  | Nível                          | Guardado por |
  | ------------------------------ | ------------ |
  | Bruto (cada envio do agente)   | 7 dias       |
  | Por minuto (mín., média, máx.) | 30 dias      |
  | Por hora (mín., média, máx.)   | 1 ano        |

- Tarefas na própria API agregam os dados e apagam as partições vencidas. Apagar uma partição inteira é instantâneo e não deixa o banco inchado, ao contrário de `DELETE` em massa.
- Os gráficos escolhem o nível pelo período pedido: últimas horas usam o bruto, semanas usam o por minuto, meses usam o por hora.

## Consequências

- Nada além do Postgres para instalar.
- O tamanho do banco cresce de forma previsível por servidor e se estabiliza no prazo de cada nível.
- Se um dia o volume pedir, o TimescaleDB pode ser adotado por uma nova decisão, sem mudar o formato dos dados para quem consulta.
- O ambiente de desenvolvimento na nuvem ainda tem o Postgres 16; precisa ser ajustado para o 18.
