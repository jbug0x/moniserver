# Registro de decisões (ADRs)

Cada arquivo registra uma decisão de arquitetura: contexto, decisão e consequências.

- Numeração sequencial (`0001-…`, `0002-…`), nunca reaproveitada.
- Uma decisão não é editada depois de aceita: se mudar, cria-se uma nova que a **substitui** e a antiga é marcada como `Substituída por NNNN`.
- Status possíveis: `Proposta`, `Aceita`, `Substituída por NNNN`, `Descartada`.

| #                                                 | Decisão                                                                   | Status |
| ------------------------------------------------- | ------------------------------------------------------------------------- | ------ |
| [0001](0001-stack-typescript-monorepo.md)         | Stack TypeScript em monorepo, agente à parte em Go                        | Aceita |
| [0002](0002-agente-com-conexao-de-saida.md)       | Coleta por agente, que abre a conexão até a máquina-mãe                   | Aceita |
| [0003](0003-instalacao-do-agente-via-ssh.md)      | Instalação do agente pelo painel via SSH, ou por comando                  | Aceita |
| [0004](0004-metricas-obrigatorias-e-opcionais.md) | Métricas obrigatórias e coletores opcionais por servidor                  | Aceita |
| [0005](0005-postgres-e-retencao-das-metricas.md)  | Postgres puro, particionado, com retenção em níveis                       | Aceita |
| [0006](0006-papeis-admin-e-observador.md)         | Dois papéis: admin e observador                                           | Aceita |
| [0007](0007-licenca-agpl-e-cla.md)                | Licença AGPL-3.0 com CLA                                                  | Aceita |
| [0008](0008-implantacao-docker-compose.md)        | Implantação com Docker Compose, HTTPS obrigatório                         | Aceita |
| [0009](0009-atualizacao-do-agente.md)             | Versões do agente assinadas; atualização automática depois                | Aceita |
| [0010](0010-identidade-visual-propria.md)         | Identidade visual própria, na estrutura do design do Hub                  | Aceita |
| [0011](0011-sem-telemetria.md)                    | Sem telemetria; toda chamada para fora é documentada                      | Aceita |
| [0012](0012-paleta-tipografia-e-logo.md)          | Paleta índigo e ciano, tema escuro, Inter e JetBrains Mono, logo do pulso | Aceita |

## Pendências (ainda sem decisão)

- **Alertas e notificações:** regras, canais (push, e-mail, Telegram, ntfy) e como o push do mobile funciona num projeto self-hosted.
- **Autenticação em detalhe:** segundo fator (TOTP), recuperação de senha sem e-mail configurado.
- **Distribuição do app mobile:** publicar nas lojas ou só instruções de build; o build de iOS exige macOS ou um serviço de build.
- **Idiomas:** português e inglês desde o início, ou só português no começo.
- **Desenho da logo** (o conceito já está no [0012](0012-paleta-tipografia-e-logo.md)) e **domínio** do projeto.
