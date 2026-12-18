# 0002 — Coleta por agente, que abre a conexão até a máquina-mãe

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

Duas formas de coletar foram avaliadas:

1. **Sem agente:** a mãe entra via SSH em cada servidor de tempos em tempos e lê as métricas. Não instala nada, mas a coleta é espaçada (30–60 s) e o custo de abrir sessões SSH limita a escala.
2. **Com agente:** um programa leve roda em cada servidor e envia os dados.

A ideia do projeto é monitorar **quantos servidores a pessoa quiser**, limitada só pelo hardware da máquina-mãe. O usuário escolheu o agente em 2026-12-18.

## Decisão

- Um agente em Go, binário estático para Linux amd64 e arm64, roda como serviço do systemd com um usuário próprio sem privilégios (`moniserver-agent`).
- As métricas vêm de `/proc`, `/sys` e chamadas do sistema. O agente não executa comandos de shell para coletar.
- **A conexão é sempre de saída:** o agente abre um WebSocket com TLS (`wss://`) até a mãe. O servidor monitorado não abre nenhuma porta e funciona atrás de NAT ou firewall.
- **Autenticação por token próprio de cada agente**, criado na instalação ([0003](0003-instalacao-do-agente-via-ssh.md)). A mãe guarda só o hash do token. Revogar um token derruba só aquele agente.
- O agente envia os dados em lotes, no intervalo configurado (padrão: 10 s). Se a mãe estiver fora do ar, guarda em memória os últimos 15 minutos e reenvia quando a conexão volta.
- **A configuração vem da mãe:** intervalo e quais coletores opcionais estão ligados ([0004](0004-metricas-obrigatorias-e-opcionais.md)) chegam pela mesma conexão. Nada de configuração local para editar à mão.
- **Online/offline:** a mãe considera o servidor fora do ar quando passam 3 intervalos sem receber nada.
- Conexão sem TLS só com uma opção explícita de teste. Ela fica desligada por padrão, porque o token iria às claras.

## Consequências

- Escala para muito mais servidores do que o SSH, com dados de 10 em 10 segundos.
- É preciso instalar e atualizar o agente em cada servidor (ver [0003](0003-instalacao-do-agente-via-ssh.md) e [0009](0009-atualizacao-do-agente.md)).
- A máquina-mãe precisa ser alcançável pelos agentes num endereço HTTPS ([0008](0008-implantacao-docker-compose.md)).
