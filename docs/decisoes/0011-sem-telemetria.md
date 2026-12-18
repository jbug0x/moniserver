# 0011 — Sem telemetria; toda chamada para fora é documentada

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

Quem instala uma ferramenta de monitoramento entrega a ela informações sensíveis sobre a própria infraestrutura. Num projeto self-hosted, a pessoa precisa saber exatamente o que sai da máquina dela.

## Decisão

- **Nenhuma telemetria**, estatística de uso ou relatório de erro enviado ao projeto ou a terceiros.
- Toda conexão que a mãe ou o agente faça para fora da instalação é **listada na documentação** e, quando não for essencial, **pode ser desligada**. Hoje a lista é:
  - consulta da versão mais recente do agente no GitHub ([0009](0009-atualizacao-do-agente.md)), que pode ser desligada.
- Fontes, ícones e scripts vão empacotados no build: nada de CDN.
- Notificações por serviços externos (push do mobile, Telegram etc.) entram nessa lista quando forem decididas.

## Consequências

- O projeto não tem dados de quantas instalações existem. A adoção vai ter que ser medida por outros sinais, como estrelas, downloads e issues.
- Cada recurso novo que fale com a internet precisa atualizar esta lista.
