# 0004 — Métricas obrigatórias e coletores opcionais por servidor

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

Há o que todo mundo quer saber de um servidor e há o que só parte das pessoas quer, às vezes com custo de privilégio (Docker) ou de configuração (certificados, portas).

## Decisão

**Obrigatórias**, sempre coletadas e sem opção de desligar:

- **CPU:** uso total e por núcleo, load average.
- **Memória:** usada, disponível, swap.
- **Disco:** uso por ponto de montagem, leitura e escrita.
- **Rede:** tráfego por interface.
- **Uptime** e estado online/offline ([0002](0002-agente-com-conexao-de-saida.md)).

**Opcionais**, uma caixa de seleção por servidor no painel, **todas desligadas por padrão**:

- **Certificados TLS:** domínios e portas informados pelo admin, com os dias até vencer.
- **Docker:** containers, estado, CPU e memória de cada um. O painel avisa ao ligar que isso exige acesso ao `docker.sock`, que na prática equivale a root.
- **Portas:** se portas TCP informadas estão aceitando conexão.
- **Serviços do systemd:** estado das units escolhidas.

Regras:

- **Coletor desligado não roda no agente.** Não é só esconder no painel.
- Coletores novos entram sempre como opcionais. A lista de obrigatórias só muda por uma nova decisão.

## Consequências

- Instalar o agente nunca dá a ele mais acesso do que o necessário. Os acessos extras são escolha explícita do admin, servidor a servidor.
- O agente precisa ser modular: cada coletor é uma unidade que liga e desliga pela configuração vinda da mãe.
