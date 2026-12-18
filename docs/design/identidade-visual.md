# Identidade visual do moniserver

Referência de cores, tipografia e logo para o painel web, o app mobile e o site. A decisão está em [ADR 0012](../decisoes/0012-paleta-tipografia-e-logo.md); a estrutura (tokens, escalas OKLCH, contraste testado) segue o [ADR 0010](../decisoes/0010-identidade-visual-propria.md).

Quando existir `packages/ui`, a paleta do código será conferida contra as tabelas deste documento por um teste: mudou aqui, muda lá.

## Princípio: a marca fica fora das cores de estado

Num painel de monitoramento, **verde, âmbar e vermelho significam estado** (ok, aviso, crítico). A cor da marca não pode ser uma delas, senão um botão verde vira "está tudo bem". Por isso a marca é **índigo** (primária) com **ciano** (acento).

## Escalas

Calculadas em OKLCH, de 50 (mais claro) a 950 (mais escuro). Valores em hex.

| Escala   | 50        | 100       | 200       | 300       | 400       | 500       | 600       | 700       | 800       | 900       | 950       |
| -------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- | --------- |
| índigo   | `#f4f6ff` | `#e6eafe` | `#cdd5fe` | `#adb8fe` | `#8b96fe` | `#6c71fe` | `#5453e1` | `#423dbd` | `#302a95` | `#1c1366` | `#0c023e` |
| ciano    | `#e7fbff` | `#caf4fc` | `#9ae6f4` | `#55d1e5` | `#0fb5cb` | `#0897a9` | `#087988` | `#04606d` | `#004952` | `#022c33` | `#011519` |
| verde    | `#e9fdec` | `#d2f6d8` | `#abe9b7` | `#78d68e` | `#45bd69` | `#03a14a` | `#00823a` | `#03672d` | `#004e20` | `#003011` | `#001706` |
| âmbar    | `#fef6e8` | `#fee8c5` | `#f6d295` | `#e9b454` | `#d19506` | `#ae7c02` | `#8c6306` | `#704e00` | `#553a01` | `#352300` | `#1a0f00` |
| vermelho | `#fff4f2` | `#fee4e1` | `#ffc8c1` | `#ffa196` | `#ff6c61` | `#ea3d38` | `#c90f1a` | `#a3000f` | `#7c0109` | `#500003` | `#2a0001` |
| neutro   | `#f4f6fe` | `#e9ebf3` | `#d4d7e4` | `#babdca` | `#9ea1ad` | `#838691` | `#686b77` | `#525560` | `#3d3f49` | `#24262f` | `#0f111a` |

Matizes OKLCH: índigo 277, ciano 210, verde 150, âmbar 80, vermelho 27. Os neutros levam um toque do índigo (matiz 275, croma baixo), em vez de cinza puro. Branco puro: `#ffffff`.

## Tokens (papéis)

O tema **escuro é o padrão**; o usuário pode trocar para o claro. Cada tema escolhe os próprios degraus das mesmas escalas, não é uma inversão automática.

| Token           | Escuro       | Claro        | Uso                                             |
| --------------- | ------------ | ------------ | ----------------------------------------------- |
| `background`    | neutro-950   | neutro-50    | Fundo das telas                                 |
| `card`          | neutro-900   | branco       | Cards, painéis, gráficos                        |
| `border`        | neutro-800   | neutro-200   | Divisórias e contorno dos cards                 |
| `text`          | neutro-100   | neutro-900   | Texto principal                                 |
| `textMuted`     | neutro-400   | neutro-600   | Descrições, rótulos de eixo                     |
| `primary`       | índigo-400   | índigo-600   | Links, item ativo do menu, destaques            |
| `primaryButton` | índigo-600   | índigo-600   | Fundo do botão principal (texto branco)         |
| `primaryHover`  | índigo-700   | índigo-700   | Botão principal pressionado                     |
| `accent`        | ciano-400    | ciano-700    | Realces, pulso da logo, foco                    |
| `ok`            | verde-400    | verde-700    | Servidor online, métrica normal                 |
| `warning`       | âmbar-400    | âmbar-700    | Perto do limite                                 |
| `critical`      | vermelho-400 | vermelho-600 | Limite estourado, servidor fora do ar           |
| `offline`       | neutro-500   | neutro-600   | Agente sem enviar dados                         |
| `statusSoft`    | degrau 900   | degrau 50    | Fundo de etiqueta de estado (com o texto acima) |

No escuro, os cards se separam do fundo pela **borda**, não por sombra. No claro, vale a sombra suave do Hub: `0 1px 6px 1px rgb(0 0 0 / .10)`, com cantos de 12px.

## Contrastes verificados (WCAG)

Medidos sobre o `card` de cada tema. Texto comum exige 4,5 (AA); elementos gráficos, 3.

| Combinação                        | Escuro    | Claro     | Nível                                      |
| --------------------------------- | --------- | --------- | ------------------------------------------ |
| `text` sobre `card`               | 12,7      | 15,1      | AAA                                        |
| `textMuted` sobre `card`          | 5,9       | 5,3       | AA                                         |
| `primary` sobre `card`            | 5,7       | 5,7       | AA                                         |
| Branco sobre `primaryButton`      | 5,7       | 5,7       | AA                                         |
| `accent` sobre `card`             | 6,1       | 7,2       | AA                                         |
| `ok` sobre `card`                 | 6,3       | 7,0       | AA                                         |
| `warning` sobre `card`            | 5,8       | 7,6       | AA                                         |
| `critical` sobre `card`           | 5,4       | 5,9       | AA                                         |
| `offline` sobre `card`            | 4,2       | 5,3       | Escuro: só ícone e texto grande; claro: AA |
| Etiqueta de estado (`statusSoft`) | 5,6 a 6,1 | 5,5 a 7,0 | AA (offline: 4,2 no escuro, só com ícone)  |

Combinações reprovadas, e por isso proibidas:

- **Texto branco sobre índigo-400** (2,7): no escuro, o índigo-400 é só para links e destaques; o botão usa o índigo-600.
- **Neutro-500 como texto no tema claro** (3,6): por isso `offline` no claro é neutro-600.

## Estados

Estado **nunca é só cor**: vai sempre com ícone e texto (por exemplo, ● "Online", ▲ "Aviso", ✕ "Crítico", ○ "Offline"), por causa de quem tem daltonismo. As cores `ok`, `warning`, `critical` e `offline` são reservadas para estado e **nunca** viram cor de série de gráfico.

## Gráficos

### Séries (cores categóricas)

Sempre nesta ordem, nunca recomeçando o ciclo:

| #   | Cor     | Escuro    | Claro     |
| --- | ------- | --------- | --------- |
| 1   | índigo  | `#6770cb` | `#5056b6` |
| 2   | ciano   | `#0fafbd` | `#05a5b3` |
| 3   | laranja | `#b75f0b` | `#964c04` |
| 4   | magenta | `#da74a7` | `#d4679f` |
| 5   | lima    | `#678811` | `#536f04` |
| 6   | lilás   | `#b681dc` | `#ae75d6` |

Validadas nos dois temas (superfície `#24262f` no escuro e `#ffffff` no claro): faixa de claridade, croma mínimo, separação para daltonismo entre vizinhas (pior caso ΔE 14,4 no escuro e 18,2 no claro; a meta é 8), separação para visão normal e contraste mínimo de 3:1 com a superfície.

Regras:

- **A cor segue a métrica, não a posição.** CPU é sempre a mesma cor, mesmo quando um filtro esconde outras séries.
- **No máximo 6 séries por gráfico.** Mais que isso vira "Outros" ou vários gráficos pequenos.
- **Um eixo só.** Duas grandezas de escala diferente (ex.: CPU em % e rede em MB/s) vão em gráficos separados.
- Com duas ou mais séries, sempre há legenda, e o nome também aparece junto da linha quando há até 4.
- Valores e rótulos usam as cores de texto (`text`, `textMuted`), nunca a cor da série.

### Escala de intensidade (sequencial)

Mapas de calor e intensidade usam **uma escala só**, do claro ao escuro: o **índigo**.

## Tipografia

Todas com licença SIL OFL, **empacotadas** no build, nunca carregadas de serviços externos ([ADR 0011](../decisoes/0011-sem-telemetria.md)).

| Fonte              | Papel                                        | Por quê                                                                                 |
| ------------------ | -------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Inter**          | Toda a interface: títulos, texto, botões     | Feita para tela e legível em tamanhos pequenos; tem algarismos de largura fixa (`tnum`) |
| **JetBrains Mono** | Valores de métrica, hostnames, IPs, comandos | Monoespaçada: números alinham em colunas, e IP ou comando fica com cara de terminal     |
| **Space Grotesk**  | Só títulos do site de divulgação (opcional)  | Dá personalidade à marca no site sem pesar no painel                                    |

Regras:

- Números que mudam em tempo real (CPU, RAM, tráfego) usam algarismos tabulares (`font-variant-numeric: tabular-nums`), para não "dançarem" quando o valor muda.
- Comandos para copiar (como o de instalação do agente) sempre em JetBrains Mono.

## Logo

Conceito: **pulso**. Uma linha de batimento cardíaco (o sinal de vida do servidor) em **ciano** cortando um bloco de servidor em **índigo**.

Precisa funcionar em:

- **Favicon (16 px):** o pulso tem de continuar legível; se não der, uma versão simplificada só com o pulso.
- **Ícone do app** (iOS e Android).
- **Cabeçalho do painel**, ao lado do nome `moniserver` em minúsculas.
- **Fundo claro e escuro.**

O desenho da logo ainda será feito; quando existir, os arquivos ficam em `docs/design/img/` e este documento ganha as regras de uso.
