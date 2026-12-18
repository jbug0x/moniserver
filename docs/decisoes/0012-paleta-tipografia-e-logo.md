# 0012 — Paleta índigo e ciano, tema escuro, Inter e JetBrains Mono, logo do pulso

**Status:** Aceita · **Data:** 2026-12-18

## Contexto

O [ADR 0010](0010-identidade-visual-propria.md) definiu a estrutura da identidade visual (tokens, escalas OKLCH, contraste testado) e deixou pendentes a paleta e a logo. Num painel de monitoramento, verde, âmbar e vermelho já significam estado, então a cor da marca precisa ficar fora dessas faixas. Foram avaliadas três direções: índigo e ciano, violeta e coral, azul elétrico e âmbar. O usuário escolheu em 2026-12-18:

- direção **índigo + ciano**;
- **tema escuro** como padrão;
- fontes **Inter + JetBrains Mono**;
- logo no conceito **pulso**.

## Decisão

- **Primária índigo** (matiz OKLCH 277) e **acento ciano** (210). Violeta com coral foi descartada porque o coral fica perto do vermelho de "crítico"; azul elétrico com âmbar, por ser genérica, parecida com o Hub, e porque o âmbar se confunde com "aviso".
- **Cores de estado reservadas:** verde (ok), âmbar (aviso), vermelho (crítico) e neutro (offline). Nunca usadas como cor de série de gráfico, e sempre acompanhadas de ícone e texto.
- **Tema escuro por padrão**, com o claro disponível. Cada tema escolhe os próprios degraus das mesmas escalas.
- **Seis cores de série** para gráficos, em ordem fixa (índigo, ciano, laranja, magenta, lima, lilás), validadas para daltonismo nos dois temas.
- **Tipografia:** Inter na interface, JetBrains Mono em valores, hostnames, IPs e comandos; Space Grotesk opcional nos títulos do site.
- **Logo:** linha de pulso em ciano cortando um bloco de servidor em índigo.
- Os valores exatos (escalas, tokens, contrastes e séries) ficam em [`docs/design/identidade-visual.md`](../design/identidade-visual.md), que é a referência para `packages/ui`.

## Consequências

- Botão principal usa índigo-600 nos dois temas: texto branco sobre o índigo-400 do escuro reprova no contraste (2,7).
- No máximo seis séries por gráfico; mais que isso vira "Outros" ou gráficos menores.
- O desenho da logo ainda precisa ser feito e testado em 16 px (favicon).
- Quando `packages/ui` existir, um teste confere a paleta do código contra o documento de identidade visual.
