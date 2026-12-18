# 0008 — Implantação com Docker Compose, HTTPS obrigatório

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

A pessoa baixa o moniserver num servidor (por exemplo, Ubuntu), sobe e passa a monitorar a partir de uma porta desse servidor. Os agentes precisam alcançar essa máquina-mãe por HTTPS ([0002](0002-agente-com-conexao-de-saida.md)). O mantenedor usa Cloudflare, mas um projeto open source não pode depender dela.

## Decisão

- **Docker Compose** em `infra/`, com dois serviços: `api` (que também serve o painel web) e `postgres`. Uma porta só, configurável (`MONISERVER_PORT`, padrão `8080`).
- Instalação: clonar o repositório, preencher o `.env` (inclusive `MONISERVER_SECRET_KEY`, ver [0003](0003-instalacao-do-agente-via-ssh.md)) e rodar `docker compose up -d`. Mais adiante, imagens prontas publicadas no GitHub Container Registry.
- **HTTPS é obrigatório**, com dois caminhos documentados:
  - **Cloudflare Tunnel**, como perfil opcional do Compose (container `cloudflared`). O servidor não abre nenhuma porta para a internet.
  - **Proxy reverso próprio**, com um exemplo em Caddy (certificado automático do Let's Encrypt).
- **O Cloudflare Access não fica na frente da API:** ele bloquearia os agentes e o app mobile. A autenticação é a do próprio moniserver ([0006](0006-papeis-admin-e-observador.md)).

## Consequências

- Um comando para subir e um para atualizar (`git pull` + `docker compose up -d --build`, ou a imagem nova).
- Quem não usa Cloudflare tem o caminho do proxy próprio, igualmente documentado.
- Backup obrigatório: o volume do Postgres e a `MONISERVER_SECRET_KEY`.
