# Mecânicas e Ferramentas

No **Code Orbs**, os conceitos abstratos de memória computacional são traduzidos em uma interface dividida em três núcleos interdependentes: **Orbes**, **Mochila** e **Bancada**.

## A Metáfora do Jogo e Mapa Conceitual

A interface e o **Mapa Conceitual** do **Code Orbs** organizam-se em torno de três núcleos visuais de cores interdependentes:

* **Núcleo Laranja — Orbes e Identidade:** Esferas coloridas que dão corpo aos valores numéricos. Cada cor identifica o [[tipo de dado|Tipos-de-Dados-e-Orbes]] (tons frios para inteiros — Azul `int` e Azul-claro `short int`; Vermelho `float`, Rosa `double`, Amarelo `FP16` e Branco `FP8` para ponto flutuante; e Cinza `RAW` para valores ainda sem tipo) e define seu "peso" físico em bytes e a fração de *slot* ocupada.
* **Núcleo Azul — Mochila e Hardware:** Representa a memória RAM física do computador. É uma grade com limite rígido em bytes dividida em *slots* fixos (variando de `1/4` de *slot* no `FP8` até `2` *slots* no `double`). Tentar guardar dados pesados demais esgota o espaço disponível e impede a alocação dos orbes restantes.
* **Núcleo Verde — Bancada e Ferramentas:** Espaço de trabalho que reúne o *Inspecionador Binário*, o *Conversor* e a *Calculadora*. É onde o jogador analisa os bits internos, transforma os orbes e revela fenômenos de precisão antes de alocá-los na Mochila ou nas Caixas de Tipagem.

## Ferramentas da Bancada

| Ferramenta | Função no Jogo | Conceito Computacional Associado |
| :--- | :--- | :--- |
| **Conversor** | Altera o tipo de um orbe para reduzir ou ampliar seu tamanho em bytes. | *Type casting* (*downcasting* e *upcasting*), truncamento, *overflow* e quantização. |
| **Calculadora** | Soma ou combina orbes com limite de usos por fase. | Promoção implícita de tipos, coerção e *overflow* aritmético. |
| **Inspecionador Binário** | Funciona como um raio-X que exibe os bits internos do orbe. | Complemento de dois, sinal/expoente/mantissa (IEEE 754) e bits ociosos. |

## Modalidades de Fases

A progressão da [[campanha de 14 fases|Catalogo-de-Fases]] utiliza três tipos de quebra-cabeças:

1. **Tipagem Direta (`TYPE_BOX` — Fases 1 e 2):** O jogador recebe orbes brutos (`RAW`) sem tipo definido e deve classificá-los nas caixas corretoras adequadas.
2. **Otimização de Memória (`MOCHILA` — Fases 3 a 12):** Inspirada no Problema da Mochila (*Knapsack Problem*), entrega orbes já tipados que excedem o limite da RAM, exigindo inspeção, cálculo e conversão sem corromper os dados.
3. **Desafios Híbridos (`RAW_MOCHILA` — Fases 13 e 14):** Combina os dois modos anteriores — os orbes nascem brutos (`RAW`) e precisam ser tipados em Estações de Tipagem antes de serem alocados dentro do limite rígido da Mochila.

## Transpilador Pedagógico (Python / NumPy)

Para mediar a transição da manipulação visual para a programação textual sem introduzir erros de sintaxe durante as partidas, o jogo registra internamente as ações do jogador. Exclusivamente ao concluir toda a sequência de fases (na tela de coleção de estrelas), o estudante pode abrir o console de código para visualizar, copiar ou baixar (`code_orbs_fases.py`) o script equivalente em **Python/NumPy** gerado a partir das suas decisões.

## Ver também
* [[Tipos de Dados e Orbes|Tipos-de-Dados-e-Orbes]]
* [[Catálogo de Fases|Catalogo-de-Fases]]
