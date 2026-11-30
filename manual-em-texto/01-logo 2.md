# Logo

## Os dois elementos

| Elemento | O que é | Quando usar |
|---|---|---|
| **Símbolo** | O "a" minúsculo (Sora SemiBold) com o ponto âmbar, dentro de um círculo. | Avatar das redes, favicon, verso do cartão, canto de posts e slides, selo em capas. |
| **Nome** | "absolutos" + ponto âmbar + "datalab" (Sora Medium), em duas cores. | Sempre que houver espaço para ler o nome: capas, cabeçalhos, propostas, assinatura. |

O nome repete o @ do Instagram (`absolutos.datalab`): o ponto do @ vira o ponto da marca. Ele é sempre um **círculo** do tamanho de 20% da fonte (`ponto-no-nome`), nunca o caractere "." da fonte.

## Versões

1. **Horizontal (principal):** símbolo à esquerda, nome à direita, centralizados na altura. Espaço entre os dois = metade do diâmetro do símbolo.
2. **Vertical:** símbolo em cima, nome embaixo, centralizados. Use em peças quadradas ou estreitas.
3. **Só o nome:** quando o símbolo já aparece na mesma tela (por exemplo, perfil do Instagram com o avatar ao lado).
4. **Só o símbolo:** avatar, favicon, ícone de aplicativo, carimbo em canto de peça.
5. **Com frase:** versão horizontal + "Menos tarefa. Mais decisão." em IBM Plex Sans, alinhada ao início do nome.

## Regra de fundo

| Fundo | Círculo do símbolo | "a" | Ponto | "absolutos" | "datalab" |
|---|---|---|---|---|---|
| Escuro (`navy`) | `papel` | `navy` | `ambar` | `papel` | `ambar` |
| Claro (`papel` ou `branco`) | `navy` | `papel` | `ambar` | `navy` | `ambar-escuro` |
| Avatar das redes | `navy` | `papel` | `ambar` | n/a | n/a |
| Foto | Use a versão de fundo escuro sobre uma área escura e calma da foto, ou aplique uma faixa `navy` atrás do logo. | | | | |

Nunca coloque o círculo `navy-2` sobre fundo `navy`: os dois azuis se confundem e o símbolo desaparece.

## Construção do símbolo

- O "a" ocupa **69%** do diâmetro do círculo (`letra-no-avatar`), e o ponto **13%** (`ponto-no-avatar`).
- O ponto fica apoiado na linha de base do "a", à direita, separado por cerca de 3% do diâmetro.
- **Centralização:** o "a" é centralizado no círculo **pela letra**, sem contar o ponto, e deslocado **3,5% para a esquerda** (`deslocamento-avatar`) para compensar o peso do ponto. É a mesma lógica do "D." da Deloitte: a letra no centro, o ponto avançando sobre a margem direita.
- Na vertical, o "a" é centralizado pela altura visível da letra (da base ao topo do "a"), não pela linha de texto.

## Área de respiro

Deixe livre em volta do logo, em todos os lados, no mínimo **a altura do "a"** (`respiro-logo`). Nenhum texto, borda, foto recortada ou outro logo entra nessa área.

## Tamanho mínimo

- Símbolo: **24px** em tela, **8mm** impresso. Como favicon, até 16px.
- Nome: **120px** de largura em tela, **30mm** impresso. Abaixo disso, use só o símbolo.

## Usos proibidos

- Redigitar o logo em outra fonte, ou trocar o ponto redondo pelo caractere ".".
- Mudar as cores: o ponto é sempre âmbar, e "datalab" nunca fica em turquesa, laranja ou magenta.
- Esticar, inclinar, girar, contornar, aplicar sombra, brilho, gradiente ou efeito 3D.
- Colocar o símbolo `navy` (ou `navy-2`) sobre fundo `navy`.
- Usar o nome em CAIXA ALTA, em negrito ou com "DataLab" em maiúsculas dentro do logo. No texto corrido, o nome da empresa se escreve "Absolutos DataLab".
- Usar o logo antigo (ícone 3D com tubos coloridos) em qualquer peça nova.
- Pôr o logo sobre fotos movimentadas sem a faixa `navy`.

## Arquivos

| Arquivo (Assets › Logos) | Uso |
|---|---|
| `simbolo-navy.svg` | Avatar, favicon, símbolo em fundos claros |
| `simbolo-papel.svg` | Símbolo em fundos escuros |
| `logo-horizontal-fundo-claro.svg` / `-fundo-escuro.svg` | Versão principal |
| `logo-vertical-fundo-claro.svg` / `-fundo-escuro.svg` | Peças quadradas e estreitas |
| `nome-fundo-claro.svg` / `-fundo-escuro.svg` | Só o nome |

Os SVG não têm fundo: a versão "fundo escuro" deve ser aplicada sobre `navy`. As letras foram convertidas em desenho a partir da fonte Sora (Medium e SemiBold). O pacote .zip traz os mesmos arquivos em PNG transparente, o avatar quadrado de 1080px para as redes e os favicons de 512 e 32px. A capa do Facebook (1640×624) está no canvas do logo.
