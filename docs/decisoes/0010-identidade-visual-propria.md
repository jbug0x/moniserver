# 0010 — Identidade visual própria, na estrutura do design do Hub

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

O painel deve ter o mesmo cuidado visual do [hub-procon-es](https://github.com/jbug0x/hub-procon-es). Mas as cores e a logo do Hub vêm da identidade do Procon-ES e do Governo do ES, que não podem ir para um projeto open source independente.

## Decisão

- **Reaproveitar a estrutura** do `@hub/ui` em `packages/ui`:
  - escalas de cor calculadas em OKLCH;
  - tokens semânticos (papéis como `primary`, `text`, `card`) em vez de cores soltas;
  - contraste WCAG verificado por teste;
  - variáveis CSS geradas a partir dos tokens.
- **Paleta, logo e nome visual próprios.** Nada das cores, logos ou formas do Procon-ES e do Governo do ES.
- **Tema claro e escuro** desde o início, já que painel de monitoramento costuma ficar aberto o dia todo.
- Fontes com licença aberta (OFL), empacotadas no build e nunca carregadas de serviços externos ([0011](0011-sem-telemetria.md)).
- Web, mobile e site usam os mesmos tokens.

## Consequências

- A paleta e a logo ainda precisam ser criadas (pendência no [índice](README.md)).
- Um teste garante que nenhuma combinação de cor do tema fique abaixo do contraste mínimo.
