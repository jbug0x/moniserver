# 0001 — Stack TypeScript em monorepo, agente à parte em Go

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

O moniserver tem uma máquina-mãe (API, coleta e painel web), um app mobile para iPhone e Android, um site de divulgação e um agente que roda em cada servidor monitorado. Será open source e mantido por uma equipe pequena. O projeto [hub-procon-es](https://github.com/jbug0x/hub-procon-es) já usa uma stack TypeScript em monorepo que a equipe conhece.

O agente tem exigências diferentes do resto: roda em servidores de terceiros, precisa ser leve, não pode depender de runtime instalado e tem que funcionar em amd64 e arm64.

## Decisão

- **TypeScript em modo strict** em tudo, menos no agente.
- **Monorepo com pnpm workspaces + Turborepo**, Node 24 LTS.
- Estrutura:

  | Pasta             | O que é                                                                                          |
  | ----------------- | ------------------------------------------------------------------------------------------------ |
  | `apps/api`        | Node + Fastify: API, recepção dos dados dos agentes, agregação, alertas                          |
  | `apps/web`        | Painel web em React + Vite, servido pela própria API em produção                                 |
  | `apps/mobile`     | App em Expo (React Native) para iOS e Android                                                    |
  | `apps/site`       | Site de divulgação em Astro (estático), publicado no Cloudflare Pages                            |
  | `packages/shared` | Schemas Zod e tipos usados pela API, pela web e pelo mobile                                      |
  | `packages/ui`     | Tokens de design (cores, tipografia, espaçamento), ver [0010](0010-identidade-visual-propria.md) |
  | `agent/`          | Agente em Go, fora do workspace do pnpm ([0002](0002-agente-com-conexao-de-saida.md))            |
  | `infra/`          | Docker Compose e roteiros de implantação ([0008](0008-implantacao-docker-compose.md))            |
  | `docs/`           | Documentação e estas decisões                                                                    |

- **Banco:** PostgreSQL com Drizzle (schema e migrations versionados), ver [0005](0005-postgres-e-retencao-das-metricas.md).
- **Qualidade:** Vitest, ESLint, Prettier; no agente, `go test` e `go vet`.
- **Contrato entre agente e mãe:** definido e versionado em `packages/shared`. O agente em Go segue o mesmo formato, e os dois lados são testados com os mesmos exemplos (fixtures) para não divergirem.

## Consequências

- Uma linguagem só para API, web e mobile; mudar um tipo compartilhado acusa erro em todo lugar afetado.
- O agente vira um binário único, sem dependências, fácil de instalar em qualquer distribuição Linux.
- Duas linguagens no repositório: quem mexer no protocolo precisa mexer nos dois lados.
- O build de iOS exige macOS ou um serviço de build (pendência no [índice](README.md)).
