# 0009 — Versões do agente assinadas; atualização automática depois

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

Com o agente instalado em muitos servidores, é preciso saber quais estão desatualizados e, no futuro, atualizá-los sem entrar em cada um. Um mecanismo de atualização é também o maior risco do projeto: quem conseguir publicar uma versão falsa passa a controlar os servidores de todo mundo que usa o moniserver.

## Decisão

- Cada versão do agente sai como release no GitHub, com os binários **assinados com minisign**. A chave pública vai embutida no agente e no script de instalação.
- **O agente nunca roda um binário cuja assinatura não confira**, nem na instalação nem na atualização.
- O agente informa a versão a cada conexão, e o painel mostra quais servidores estão desatualizados.
- A mãe consulta a versão mais recente nas releases do GitHub. Essa consulta pode ser desligada ([0011](0011-sem-telemetria.md)).
- **Atualização automática fica para depois**, como opção desligada por padrão, registrada numa nova decisão. Até lá, atualiza-se pelo painel (via SSH, se a chave foi mantida) ou reexecutando o comando de instalação.

## Consequências

- A chave privada de assinatura vira o segredo mais importante do projeto: fica fora do repositório, com acesso restrito, e o procedimento de troca precisa ser documentado.
- Um agente nunca se atualiza sozinho sem a pessoa ter ligado essa opção.
