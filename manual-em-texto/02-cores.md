# Cores

## Paleta principal: a marca

| Cor | Token | Hex | Papel |
|---|---|---|---|
| Azul-marinho | `navy` | #0D1530 | A base. Fundos escuros e texto. |
| Papel | `papel` | #F5F3EE | A base clara. Fundos claros e o círculo do símbolo no escuro. |
| Âmbar | `ambar` | #E8A33D | O ponto. Destaques, sempre em pequena quantidade. |
| Âmbar escuro | `ambar-escuro` | #A8661A | "datalab" e títulos grandes em âmbar sobre fundo claro. |
| Âmbar texto | `ambar-texto` | #8A5216 | Texto pequeno em âmbar sobre fundo claro. |

## Paleta de apoio

| Cor | Token | Hex | Quando |
|---|---|---|---|
| Azul de apoio | `navy-2` | #162045 | Cartões e círculos decorativos sobre navy. |
| Turquesa | `turquesa` | #2EC4B6 | Gráficos e ícones sobre navy. |
| Laranja | `laranja` | #F4A52A | Gráficos com muitas séries. Nunca junto do âmbar. |
| Magenta | `magenta` | #C8408F | Um destaque pontual ou série de gráfico. |
| Branco | `branco` | #FFFFFF | Cartões sobre papel. |

As cores de apoio herdam as três linhas do conceito original da marca (laranja, turquesa e magenta) e mantêm a continuidade com a identidade antiga, mas **nunca entram no logo**.

## Proporção de uso

Pense em cada peça como **60 / 30 / 10**:

- **60%:** a base, `navy` (peças escuras) ou `papel` (peças claras).
- **30%:** a cor oposta da base, no texto e nos blocos.
- **10% ou menos:** `ambar`, no ponto, num número de destaque ou numa linha.

As cores de apoio somam no máximo 5% e aparecem principalmente em gráficos.

## Combinações aprovadas (texto)

| Texto | Fundo | Contraste | Uso |
|---|---|---|---|
| `navy` | `papel` | 16:1 | Qualquer texto. |
| `papel` | `navy` | 16:1 | Qualquer texto. |
| `ambar` | `navy` | 8,3:1 | Qualquer tamanho. |
| `ambar-texto` | `papel` | 5,8:1 | Texto pequeno em âmbar no claro. |
| `ambar-escuro` | `papel` | 4,1:1 | Só texto de 24px ou mais. |
| `tinta-suave` | `fundo` | acima de 7:1 | Texto secundário, nos dois temas. |

## Combinações proibidas

- `ambar` como texto sobre `papel` ou `branco`: fica ilegível.
- `turquesa` como texto sobre fundo claro.
- `navy-2` sobre `navy` para qualquer coisa que precise ser vista (logo, texto).
- `ambar` e `laranja` lado a lado: parecem um erro de cor.
- Gradientes entre as cores da marca.

## Temas

O sistema tem dois temas. Os tokens semânticos (`fundo`, `fundo-elevado`, `tinta`, `tinta-suave`, `linha`, `destaque`, `destaque-texto`) trocam de valor sozinhos:

- **Claro:** documentos, propostas, e-mails, posts educativos.
- **Escuro:** capas, avatar, stories, slides de abertura, peças de impacto.

## Cores em gráficos

Use as séries nesta ordem: `serie-1` (o dado do cliente, `navy` no claro), `serie-2` (âmbar, o número que importa: meta, projeção, resultado), `serie-3` turquesa, `serie-4` magenta, `serie-5` cinza para "outros". Um gráfico da marca tem **no máximo uma série em âmbar**: é ela que o leitor deve olhar primeiro.
