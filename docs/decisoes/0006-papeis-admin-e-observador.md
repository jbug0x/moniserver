# 0006 — Dois papéis: admin e observador

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

Quem instala o moniserver costuma querer dar acesso só de leitura a outras pessoas (equipe, cliente, gestor) sem que elas possam mexer em servidores, chaves ou configurações.

## Decisão

- **admin:** tudo. Cadastra, instala e remove servidores, gerencia chaves, tokens, coletores, retenção e usuários.
- **observador:** vê painéis, gráficos e alertas. Não vê chaves, tokens nem senhas, e não altera nada.
- O primeiro usuário é criado no primeiro acesso, por um assistente de instalação, e é admin.
- Senhas com argon2id. O painel web usa cookie de sessão `httpOnly`; o mobile usa token de sessão revogável.

## Consequências

- O controle de acesso é simples: duas regras para testar em cada rota da API.
- Permissões mais finas (por servidor ou por grupo) ficam para uma decisão futura, se houver pedido.
