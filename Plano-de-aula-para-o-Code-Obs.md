# Catálogo de Fases 

Esta página reúne todas as **16 fases** do **Code Orbs**, divididas entre as modalidades **Tipagem**, **Mochila** e **Híbrida**, detalhando o que o estudante encontra na tela, como acontece a experimentação prática em cada desafio e quais parâmetros podem ser configurados no jogo ou no Módulo de Autoria.

### Pesos Físicos de Referência no Jogo
* **`FP8` (Orbe Branco):** `1 byte` 
* **`Short Int` (Orbe Azul-claro) / `FP16` (Orbe Amarelo):** `2 bytes` 
* **`Int` (Orbe Azul) / `Float` (Orbe Vermelho):** `4 bytes`
* **`Double` (Orbe Rosa):** `8 bytes`

---

## Lista Geral das Fases 
| Fase | Nome da Fase | Modalidade | Limite / Mochila | Insumos na Bancada | Ferramentas Ativas |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Ponto de Partida Inicial / Tipagem | Tipagem | 2 int e 3 floats | `5`, `-18`, `5.0`, `0.25`, `0.0`, `10.5` | Caixas (`int` / `float`) |
| **2** | Tipos de Dados | Tipagem | 1 orbe por tipo | `5`, `-18`, `5.0`, `0.25`, `0.0`, `10.5` | Caixas de Tipo (`short`, `int`, `float`, `double`, `fp16`, `fp8`) |
| **3** | Está Apertado | Mochila | 8 bytes - slots de 1B | `10 (short)`, `5 (int)`, `8.5 (double)` | Conversor (`short`, `int`, `float`, `double`) |
| **4** | Agora Explodiu | Mochila | 8 bytes - slots de 1B | `15.000 (int)`, `32.000 (int)`, `50.000 (int)` | Conversor (`short`, `int`) |
| **5** | Conversão pela Adição | Mochila | 8 bytes - slots de 1B | `100 (short)`, `0.25 (float)`, `10.5 (double)` | Calculadora |
| **6** | A Soma Explosiva | Mochila | 6 bytes - slots de 1B | `20.000 (short)`, `18.000 (short)`, `5.000 (short)` | Calculadora + Conversor (`short`, `int`) |
| **7** | O Corte Seco | Mochila | 6 bytes - slots de 1B | `4.5 (float)`, `3.5 (float)`, `2.25 (double)` | Calculadora + Conversor |
| **8** | A Ilusão do Float | Mochila | 12 bytes - slots de 1B | `16.777.219.0 (double)`, `1.024.5 (double)` | Conversor (`float`, `double`) |
| **9** | Espremendo a Mantissa | Mochila | 8 bytes - slots de 1B | `3.1415926 (float)`, `2.7182818 (float)`, `500.000.0 (float)` | Conversor (`fp16`, `float`) |
| **10** | O Abismo do Underflow | Mochila | 5 bytes - slots de 1B | `1.5 (fp16)`, `2.25 (fp16)`, `0.5 (fp16)`, `0.00008 (fp16)` | Conversor (`fp8`, `fp16`) |
| **11** | Quantização em Lote | Mochila | 7 bytes - slots de 1B | `1.25`, `3.5`, `3.33333`, `120.0`, `1000.0` (todos `float`) | Conversores (`fp8`, `fp16`, `short`, `float`) |
| **12** | O Mestre dos Dados | Mochila  | 15 bytes - slots de 1B | `30k (short)`, `10k (short)`, `16.777.216.0 (float)`, `1.0 (float)`, `0.0005 (double)`, `1.5 (double)` | Arsenal Completo |
| **13** | Do Zero ao Byte | Híbrida | 10 bytes - slots de 4B | `15`, `-300`, `4.5`, `0.5` | Conversor (`short`, `int`, `fp16`, `float`, `double`) |
| **14** | Olho Clínico nos Limites | Híbrida | 12 bytes - slots de 4B) | `100`, `30.000`, `45.000`, `2.5` | Conversor (`short`, `int`, `float`, `double`) |
| **15** | A Escada de Precisão | Híbrida | 11 bytes - slots de 4B | `1.5`, `0.0002`, `16.777.219.0` | Conversor (`fp8`, `fp16`, `float`, `double`) |
| **16** | O Arquiteto de Sistema  | Híbrida  | 13 bytes - slots de 4B | `12`, `-40.000`, `0.25`, `0.00008`, `3.1415926`  | Todas as 6 Conversores de Tipagem |

---

# Parte 1: Fases de Tipagem

## Fase 1: Ponto de Partida Inicial 
* O aluno começa o jogo e é introduzido à interface e verá à direita, na bancada, vê 6 orbes esperando classificação: dois inteiros (`5` e `-18`) e quatro com ponto decimal (`5.0`, `0.25`, `0.0` e `10.5`). À esquerda, em vez de uma mochila com limite de peso, existem duas grandes Caixas Coletoras identificadas `Int`, com 2 espaços e `Float`, com 4 espaços. O aluno arrasta os orbes da bancada para dentro das caixas. Se ele tentar colocar `5.0` ou `0.0` na caixa `Int` levado pelo hábito da matemática onde $5 = 5,0$, o orbe muda viszualmente para mostrar a falha de conversão (mudança ao valor inicial). Ao testar o **Inspecionador**, ele nota que números com `.0` têm estrutura interna de ponto flutuante e que o zero (`0.0`) também ocupa lugar e exige tipo. Para vencer com 3 estrelas, basta colocar `5` e `-18` na caixa `Int`, e `5.0`, `0.25`,`10,5` e `0.0` na caixa `Float` sem desperdiçar movimentos.
* **Configurações da Fase:**
  - **Tipo de Fase:** Tipagem
  - **Limite de Alocação:** 2 Ints e 4 Floats .
  - **Insumo Inicial:** `5` ; `5.0` ; `-18` ; `0.25` ; `0.0` ; `10.5`
  - **Mediação:** Ressaltar a diferença estrutural de `5.0` para `5` e mostrar que `0.0` não apenas ocupa espaço real para representar um valor nulo, como também exige um tipo específico.


---

## Fase 2: Tipos de Dados
* O aluno vê a bancada que traz exatamente os mesmos 5 valores da Fase 1 (`5`, `-18`, `5.0`, `0.25` e `0.0`), mas o lado esquerdo da tela mudou: agora existem 6 caixas diferentes (`short int`, `int`, `fp8`, `fp16`, `float` e `double`), e cada caixa possui **apenas 1 único slot disponível**. Assim que o aluno coloca o primeiro inteiro (ex: `5`) na caixa `int`, ela fica cheia e trava. Para guardar o `-18`, ele é obrigado a experimentar a caixa `short int`. O mesmo acontece com os quatro números de ponto flutuante (`5.0`, `0.25`,`10.5`  e `0.0`): ele precisa distribuí-los entre `double`, `float`, `fp16` e fp8`, descobrindo na prática que todas essas caixas aceitam frações potências de 2 exatas, mas vestem os orbes com cores e tamanhos diferentes.
* **Configurações da Fase:**
  - **Tipo de Fase:** Tipagem
  - **Limite de Alocação:** Máximo de 1 orbe por tipo de dado (`short int`, `int`, `fp8`, `fp16`, `float`, `double`).
  - **Insumo Inicial:** `5` ; `5.0` ; `-18` ; `0.25` ; `0.0` ; `10.5` *(Igual à Fase 1)*
  - **Mediação:** Fazer uma apresentação rápida e provocativa sobre cada tipo de dado, questionando os alunos sobre o motivo de a computação precisar de tantas variações para guardar números.

---

# Parte 2: Fases de Mochila

## Fase 3: Está Apertado
* As caixas desaparecem e dão lugar à **Mochila ** à esquerda, exibindo uma grade de **8 bytes**. Na bancada à direita estão 3 orbes já coloridos e tipados: um `10` azul-claro (`short`, 2B), um `5` azul (`int`, 4B) e um enorme `8.5` rosa (`double`, 8B). Quando o aluno tenta arrastar os três orbes direto para a mochila, percebe o bloqueio físico: se colocar o `double (8.5)`, ele sozinho consome todos os 8 slots e não sobra espaço para mais nada; se colocar o `short (10)` e o `int (5)`, gasta 6 bytes e o `double` não entra. Se o aluno usar o **Conversor** para transformar o `8.5` em inteiro (`int` ou `short`), um aviso de perda de precisão aparece o `.5` é cortado e ele perde 1 estrela. A experimentação correta é olhar os bits ociosos no **Inspecionador**, converter o `int (5)` para `short (2B)` e o `double (8.5)` para `float (4B)`, encaixando `2B + 2B + 4B = 8 bytes` sem perder precisão.
* **Configurações da Fase:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada)*.
  - **Ferramentas:** Conversor (`short int`, `int`, `float`, `double`).
  - **Insumo Inicial:** `10 (short)` ; `5 (int)` ; `8.5 (double)`
  - **Mediação:** Deixar os alunos experimentarem o bloqueio físico da mochila e retomar os conceitos de conversão e precisão sob a ótica do peso em bytes. Usar o Inspecionador para mostrar os bits zeros "inúteis" (ociosos) dentro do `int (5)` e do `double (8.5)`.
  - **Vitória e 3 Estrelas:** Solução ótima `"10_s, 5_s, 8.5_f"`.

---

## Fase 4: Agora Explodiu
* A Mochila continua como na ultima fase. Na bancada estão 3 orbes azuis do tipo `int` (4 bytes cada, somando 12 bytes): `15.000`, `32.000` e `50.000`.Como aprendeu na fase anterior que reduzir `int` (4B) para `short` (2B) economiza metade do espaço, o aluno tenta passar os três orbes pelo **Conversor** para `short int`. Nos orbes `15.000` e `32.000`, a conversão funciona perfeitamente. Porém, ao jogar o `50.000` no Conversor para `short`, dispara o alerta de **Overflow**: o valor ultrapassa o limite de 16 bits (`32.767`) e estoura. O aluno percebe na prática que o `50.000` precisa continuar sendo um `int` de 4 bytes, enquanto os outros dois ficam como `short` de 2 bytes cada (`2B + 2B + 4B = 8 bytes`).
* **Configurações da Fase:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador e Conversor (`short int`, `int`).
  - **Insumo Inicial:** `15.000 (int)` ; `32.000 (int)` ; `50.000 (int)`
  - **Mediação:** Provocar o aluno a tentar economizar espaço em todos os orbes para que ele testemunhe o estouro acontecer e use o Inspecionador para ver o bit de sinal sendo invadido pelo número `50.000`.
  - **Vitória e 3 Estrelas:** Solução ótima `"15000_s, 32000_s, 50000_i"`.

## Fase 5: Conversão pela Adição
- A Mochila tem **8 bytes**, e na bancada estão três orbes de tipos diferentes somando 14 bytes: `100` (`short`, 2B), `0.25` (`float`, 4B) e `10.5` (`double`, 8B). O painel do **Conversor está desligado**; apenas a **Calculadora** e o **Inspecionador** estão disponíveis na bancada. Sem o Conversor para encolher o `double`, o aluno é forçado a usar a Calculadora para fundir os orbes pela adição e reduzir a quantidade de itens, com uso limitado da mesma. Ao testar combinações, ele descobre a regra de promoção de tipos da máquina: quando junta dois tipos diferentes na Calculadora, o resultado puxa o tipo mais forte (ou a precisão escolhida na operação), podendo consumir os 8 bytes inteiros se mantiver tudo em `double` ou perder casas decimais se tentar forçar um resultado inteiro. Ao somar preservando as frações em `float` (4B) junto ao orbe restante, ele fecha os 8 bytes da mochila.

- **Configurações da Fase:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada)*.
  - **Ferramentas:** Calculadora (uso limitado) e Inspecionador.
  - **Insumo Inicial:** `100 (short int)` ; `0.25 (float)` ; `10.5 (double)`
  - **Mediação:** Mostrar na prática o comportamento da soma entre tipos diferentes (coerção/promoção de tipos), destacando como a escolha do tipo resultante impacta diretamente a precisão ou o consumo da mochila.
  - **Vitória e 3 Estrelas:** Solução ótima `"100.25_f, 10.5_f"`.

---

## Fase 6: A Soma Explosiva (Overflow Aritmético)
- A Mochila agora é menor, com apenas **6 bytes**. Na bancada há três orbes azul-claros do tipo `short int` (2 bytes cada): `20.000`, `18.000` e `5.000`. O objetivo da fase pede que a mochila guarde o orbe `5.000` e o resultado da soma `20.000 + 18.000`. Vendo que `20.000` e `18.000` são orbes `short int` válidos e sem erro, o aluno arrasta os dois direto para a **Calculadora** e clica em somar. Imediatamente ocorre um **Overflow Aritmético**: como os dois operandos eram `short`, a calculadora tenta colocar `38.000` dentro de 2 bytes e o número estoura o teto de `32.767`. Para consertar, o aluno precisa primeiro usar o **Conversor** para promover `20.000` (ou ambos) para `int` (4 bytes) *antes* de somar na Calculadora, gerando um orbe `38.000 (int, 4B)` saudável que, junto ao `5.000 (short, 2B)`, preenche os 6 bytes da mochila.

- **Configurações da Fase:**
  - **Mochila:** 6 bytes *(6 slots de 1 byte cada)*.
  - **Ferramentas:** Calculadora, Inspecionador e Conversor (`short int`, `int`).
  - **Insumo Inicial:** `20.000 (short int)` ; `18.000 (short int)` ; `5.000 (short int)`
  - **Mediação:** Questionar por que a Calculadora quebrou o número se `20.000` e `18.000` funcionavam perfeitamente antes da soma, levando o aluno a prever o tamanho do resultado antes de executar a conta.
  - **Vitória e 3 Estrelas:** Solução ótima `"38000_i, 5000_s"`.

---

## Fase 7: O Corte Seco
- A Mochila tem **6 bytes**. Na bancada estão dois orbes vermelhos `float` (`4.5` e `3.5`, de 4 bytes cada) e um orbe rosa `double` (`2.25`, de 8 bytes). A fase pede na mochila o valor `2.25` e a soma dos outros dois (`8`). Se o aluno tentar passar `4.5` ou `3.5` pelo **Conversor** para `short int` (2 bytes) antes de somar, o jogo avisa que houve **Truncamento**: a parte `.5` é descartada à força (virando `4` e `3`) e ele perde estrelas por erro de precisão. Porém, se ele colocar `4.5` e `3.5` na **Calculadora** primeiro, a soma resulta em `8.0 (float, 4B)`. Como a parte decimal agora é `.0`, ele pode jogar o `8.0` no Conversor para `short int` (2B) sem perder nenhum valor! Por fim, converte o `2.25` de `double` (8B) para `float` (4B) e guarda ambos na mochila (`2B + 4B = 6 bytes`).

- **Configurações da Fase:**
  - **Mochila:** 6 bytes *(6 slots de 1 byte cada)*.
  - **Ferramentas:** Calculadora, Inspecionador e Conversor (`short int`, `int`, `float`, `double`).
  - **Insumo Inicial:** `4.5 (float)` ; `3.5 (float)` ; `2.25 (double)`
  - **Mediação:** Mostrar a diferença entre truncar um número que ainda possui fração ativa (`4.5` para `4`) e converter um ponto flutuante cuja operação resultou em um inteiro exato (`8.0` para `8`).
  - **Vitória e 3 Estrelas:** Solução ótima `"8_s, 2.25_f"`.

---

## Fase 8: A Ilusão do Float
- A Mochila tem **12 bytes**. Na bancada estão dois pesados orbes rosa do tipo `double` (8 bytes cada, totalizando 16 bytes): `16.777.219.0` e `1.024.5`. Para fazer os 16 bytes caberem nos 12 bytes da mochila, o aluno sabe que precisa converter um dos `double` (8B) para `float` (4B). Se ele jogar o `16.777.219.0` no **Conversor** para `float`, o jogo emite um alerta de perda de precisão na mantissa e o número muda sozinho para `16.777.220.0`! Ao colocar o orbe no **Inspecionador**, o aluno vê que os 23 bits de mantissa do `float` esgotaram sua resolução acima de $2^{24}$. Ele descobre então que `16.777.219.0` precisa continuar intacto como `double` (8B), enquanto `1.024.5` pode ser convertido para `float` (4B) sem perder precisão (`8B + 4B = 12 bytes`).

- **Configurações da Fase:**
  - **Mochila:** 12 bytes *(12 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador e Conversor (`float`, `double`).
  - **Insumo Inicial:** `16.777.219.0 (double)` ; `1.024.5 (double)`
  - **Mediação:** Abrir o Inspecionador com os alunos e perguntar por que o `float` consegue guardar bilhões, mas erra por 1 unidade ao tentar guardar `16.777.219.0`, apontando para o esgotamento dos 23 bits da mantissa.
  - **Vitória e 3 Estrelas:** Solução ótima `"16777219.0_d, 1024.5_f"`.

---

## Fase 9: Espremendo a Mantissa (Meia Precisão / FP16)
- A Mochila tem **8 bytes**. Na bancada estão três orbes vermelhos `float` (4 bytes cada, total de 12 bytes): `3.1415926` (Pi), `2.7182818` (Euler) e `500.000.0`. O **Conversor** agora libera o tipo amarelo **`fp16` (2 bytes)**. Para caber em 8 bytes, dois orbes precisam cair de `float` (4B) para `fp16` (2B). Se o aluno tentar converter o `500.000.0` para `fp16`, o orbe estoura em **Infinito (`Inf`)**, pois os 5 bits de expoente do `fp16` só alcançam até `65.504`! Já quando ele converte Pi (`3.1415926`) e Euler (`2.7182818`) para `fp16`, os 10 bits de mantissa arredondam levemente as últimas casas decimais (para `3.140625` e `2.71875`). O aluno percebe que a mochila aceita esse pequeno arredondamento dentro da margem de tolerância da fase (`0.1%`), guardando `2B (fp16) + 2B (fp16) + 4B (float) = 8 bytes`.

- **Configurações da Fase:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador e Conversor (`fp16`, `float`).
  - **Insumo Inicial:** `3.1415926 (float)` ; `2.7182818 (float)` ; `500.000.0 (float)`
  - **Mediação:** Contrastar o que aconteceu na Mantissa de Pi/Euler (arredondamento aceitável nas últimas casas) com o que aconteceu no Expoente de `500.000.0` (estouro para Infinito).
  - **Vitória e 3 Estrelas:** Solução ótima `"3.1415926_fp16, 2.7182818_fp16, 500000.0_f"`.

---

## Fase 10: O Abismo do Underflow
- A Mochila tem apenas **5 bytes**. Na bancada há 4 orbes amarelos do tipo `fp16`, somando 8 bytes: `1.5`, `2.25`, `0.5` e `0.00008`. O **Conversor** libera o menor tipo do jogo: o orbe branco **`fp8` (1 byte)**. Tentando economizar o máximo de espaço, o aluno passa os orbes pelo Conversor para `fp8` (1B). Nos valores `1.5`, `2.25` e `0.5`, a conversão é limpa e exata. Porém, ao converter `0.00008` para `fp8`, dispara o alerta de **Underflow**: o número é pequeno demais para os 4 bits de expoente do `fp8` e colapsa para **`0.0`**, travando a vitória da fase. O aluno descobre que precisa proteger o `0.00008` mantendo-o em `fp16` (2 bytes) e converter apenas os outros três para `fp8` (1 byte cada), fechando `1B + 1B + 1B + 2B = 5 bytes`.

- **Configurações da Fase:**
  - **Mochila:** 5 bytes *(5 slots de 1 byte cada; proibido zerar orbes)*.
  - **Ferramentas:** Inspecionador e Conversor (`fp8`, `fp16`).
  - **Insumo Inicial:** `1.5 (fp16)` ; `2.25 (fp16)` ; `0.5 (fp16)` ; `0.00008 (fp16)`
  - **Mediação:** Comparar o *Overflow* (quando o número é grande demais e explode) com o *Underflow* (quando a fração é pequena demais para os poucos bits de um `fp8` e colapsa para `0.0`).
  - **Vitória e 3 Estrelas:** Solução ótima `"1.5_fp8, 2.25_fp8, 0.5_fp8, 0.00008_fp16"`.

---

## Fase 11: Quantização em Lote
- A Mochila tem **7 bytes**. Na bancada estão 5 orbes vermelhos `float`, totalizando 20 bytes: `1.25`, `3.5`, `3.33333`, `120.0` e `1000.0`. Os conversores `fp8` (1B), `fp16` (2B), `short int` (2B) e `float` (4B) estão liberados. O aluno precisa comprimir 20 bytes para caberem em 7 bytes testando a anatomia de cada número no **Inspecionador** e no **Conversor**. Se jogar `1000.0` em `fp8` (1B), dá **Overflow** (o máximo do `fp8` padrão é `448`). Como `1000.0` não tem fração, ele pode ir para `short int` ou `fp16` (2 bytes). Se jogar `3.33333` em `fp8` (1B), os 3 bits de mantissa deformam o número para `3.5` (erro alto que tira estrelas). Convertendo para `fp16` (2 bytes), o valor mantém altíssima precisão (`3.33398`). Já `1.25`, `3.5` e `120.0` têm representação binária curtíssima e cabem perfeitamente em `fp8` (1 byte cada) com erro zero! Resultado na mochila: `1B + 1B + 1B + 2B + 2B = 7 bytes`.

- **Configurações da Fase:**
  - **Mochila:** 7 bytes *(7 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador e Conversor (`fp8`, `fp16`, `short int`, `float`).
  - **Insumo Inicial:** `1.25 (float)` ; `3.5 (float)` ; `3.33333 (float)` ; `120.0 (float)` ; `1000.0 (float)`
  - **Mediação:** Instigar o aluno a observar no Inspecionador por que `3.5` e `1.25` não sofrem nenhum arredondamento em 1 byte (`fp8`), enquanto `3.33333` (dízima binária) exige os bits extras do `fp16`.
  - **Vitória e 3 Estrelas:** Solução ótima `"1.25_fp8, 3.5_fp8, 3.33333_fp16, 120.0_fp8, 1000.0_s"`.

---

## Fase 12: O Mestre dos Dados
- A Mochila tem **15 bytes** e todas as ferramentas do jogo estão ligadas na bancada. O aluno recebe 6 orbes iniciais: `30.000 (short)`, `10.000 (short)`, `16.777.216.0 (float)`, `1.0 (float)`, `0.0005 (double)` e `1.5 (double)`. O aluno precisa entregar 4 resultados finais na mochila desviando de todas as armadilhas das fases anteriores. A soma de `30.000 + 10.000` direto em `short` causa **Overflow** (`-25.536`), exigindo converter para `int` (4B) antes de somar, gerando `40.000 (int, 4 bytes)`. A soma de `16.777.216.0 + 1.0` direto em `float` sofre **Absorção de Mantissa**, ignorando o `+ 1.0` por falta de bits; é preciso promover ambos para `double` (8B) antes de somar, gerando `16.777.217.0 (double, 8 bytes)`. Para comprimir `0.0005`, reduzir de `double` (8B) para `fp8` (1B) causa **Underflow** (`0.0`), devendo ser convertido para `fp16` (2 bytes). Por fim, `1.5` é potência exata de base 2 e pode descer de `double` (8B) direto para `fp8` (1 byte). A alocação final fecha em `4B (int) + 8B (double) + 2B (fp16) + 1B (fp8) = 15 bytes exatos`.

- **Configurações da Fase:**
  - **Mochila:** 15 bytes *(15 slots de 1 byte cada)*.
  - **Ferramentas:** Arsenal Completo *(Calculadora, Inspecionador IEEE 754 e Conversores `fp8`, `fp16`, `short int`, `int`, `float`, `double`)*.
  - **Insumo Inicial:** `30.000 (short)` ; `10.000 (short)` ; `16.777.216.0 (float)` ; `1.0 (float)` ; `0.0005 (double)` ; `1.5 (double)`
  - **Mediação:** Observar a reação do aluno quando `16.777.216.0 + 1.0` resultar em `16.777.216.0` na Calculadora e questionar o que faltou na mantissa do `float` para enxergar aquela 1 unidade adicionada.
  - **Vitória e 3 Estrelas:** Valores obrigatórios na mochila `"40000, 16777217, 0.0005, 1.5"`.

---

## Fase 13: Do Zero ao Byte — Primeira Declaração
- Na bancada estão 4 orbes brutos cinzas (`RAW`): `15`, `-300`, `4.5` e `0.5`. No centro ficam as Estações de Tipagem (`short int`, `int`, `fp16`, `float`, `double`), e à esquerda está uma Mochila de **10 bytes**. Se o aluno tentar batizar um número decimal (`4.5` ou `0.5`) nas estações `short` ou `int`, a estação bloqueia a entrada por perda da parte fracionária. Se ele batizar `15` e `-300` na estação `int` (4B cada = 8B) e `4.5` e `0.5` na estação `float` (4B cada = 8B), os orbes ganham cor, mas somam 16 bytes e travam a Mochila de 10 bytes! O aluno experimenta então dimensionar cada variável com economia antes de alocar: batiza `15` e `-300` na estação `short int` (2B + 2B = 4B) e distribui `4.5` e `0.5` entre `float` (4B) e `fp16` (2B), fechando os 10 bytes da mochila.

- **Configurações da Fase:**
  - **Modalidade:** `RAW_MOCHILA` (Tipagem Bruta + Mochila).
  - **Mochila:** 10 bytes *(10 slots de 1 byte cada)*.
  - **Ferramentas:** Estações de Tipagem (`short int`, `int`, `fp16`, `float`, `double`).
  - **Insumo Inicial (`RAW`):** `"15"` ; `"-300"` ; `"4.5"` ; `"0.5"`
  - **Mediação:** Fazer um paralelo direto com a declaração de variáveis no código: *"Quando você escreve `int x = 15;` sem pensar, está gastando o dobro da memória que precisava. Qual é a menor fôrma segura para cada um desses 4 números?"*

---

## Fase 14: Olho Clínico nos Limites — Triagem de Escala
- A bancada traz 4 orbes brutos (`RAW`): `100`, `30.000`, `45.000` e `2.5`. A Mochila possui **12 bytes** de capacidade, e as estações abertas são `short int` (2B), `int` (4B), `float` (4B) e `double` (8B). O aluno precisa descobrir quais inteiros brutos cabem em 2 bytes e qual exige 4 bytes. Se ele arrastar o orbe bruto `45.000` para a estação `short int`, a estação recusa a tipagem acusando **Overflow** (pois `45.000 > 32.767`). Por outro lado, se ele jogar `30.000` na estação `int` (4B) por medo de estourar, vai faltar espaço na mochila no final. Ele experimenta e confirma que `100` e `30.000` passam na estação `short int` (2B + 2B = 4B), `45.000` vai na estação `int` (4B) e `2.5` vai na estação `float` (4B), preenchendo os 12 bytes exatos.

- **Configurações da Fase:**
  - **Modalidade:** `RAW_MOCHILA`
  - **Mochila:** 12 bytes *(12 slots de 1 byte cada)*.
  - **Ferramentas:** Estações de Tipagem (`short int`, `int`, `float`, `double`).
  - **Insumo Inicial (`RAW`):** `"100"` ; `"30000"` ; `"45000"` ; `"2.5"`
  - **Mediação:** Questionar os alunos antes de arrastarem os orbes: *"Olhando apenas para `30.000` e `45.000`, os dois parecem números da mesma família das dezenas de milhar. Por que a estação `short` aceita o primeiro de braços abertos e bloqueia o segundo?"*

---

## Fase 15: A Escada de Precisão — Triagem de Ponto Flutuante
- Na bancada há apenas 3 orbes brutos (`RAW`), todos fracionários: `1.5`, `0.0002` e `16.777.219.0`. A Mochila tem **11 bytes**, e as estações de ponto flutuante (`fp8` de 1B, `fp16` de 2B, `float` de 4B e `double` de 8B) estão abertas. As estações de tipagem da modalidade híbrida rejeitam qualquer conversão que degrade o número bruto. Ao testar os orbes nas estações, o aluno vivencia a escada completa da norma IEEE 754. Tentar tipar `16.777.219.0` na estação `float` (4B) é bloqueado por perda de precisão na mantissa; o aluno é obrigado a usar a estação `double` (**8 bytes**). Restam apenas **3 bytes** vagos na Mochila! Tentar tipar `0.0002` na estação `fp8` (1B) é bloqueado por **Underflow**; ele usa então a estação `fp16` (**2 bytes**). O último byte da Mochila é preenchido tipando `1.5` na estação `fp8` (**1 byte**), somando `8B + 2B + 1B = 11 bytes`.

- **Configurações da Fase:**
  - **Modalidade:** `RAW_MOCHILA`
  - **Mochila:** 11 bytes *(11 slots de 1 byte cada)*.
  - **Ferramentas:** Estações de Tipagem (`fp8`, `fp16`, `float`, `double`).
  - **Insumo Inicial (`RAW`):** `"1.5"` ; `"0.0002"` ; `"16777219.0"`
  - **Mediação:** Destacar como três números com vírgula exigem arquiteturas completamente diferentes: um pede mantissa gigante (`double`), outro pede proteção contra o zero (`fp16`) e o terceiro é uma potência de 2 tão simples que vive feliz em 1 único byte (`fp8`).

---

## Fase 16: O Arquiteto de Sistema — Síntese Bruta Final
- A bancada traz 5 orbes brutos (`RAW`) de naturezas completamente diferentes: `12`, `-40.000`, `0.25`, `0.00008` e `3.1415926`. Todas as 6 Estações de Tipagem estão ativas e a Mochila tem **13 bytes**. É o desafio definitivo de declaração de variáveis. O estudante precisa encontrar a estação exata para cada um dos 5 números brutos sem errar o orçamento de 13 bytes da memória RAM. O `12` entra na estação `short int` (**2 bytes**). O `-40.000` passa do limite inferior de 16 bits (`-32.768`) e é bloqueado no `short`, exigindo a estação `int` (**4 bytes**). O `0.25` é uma potência de 2 exata e vai para a estação `fp8` (**1 byte**). O `0.00008` sofre *Underflow* no `fp8` e entra na estação `fp16` (**2 bytes**). Por fim, `3.1415926` tem 7 dígitos decimais que perdem precisão no `fp16`, entrando na estação `float` (**4 bytes**). A alocação final na mochila bate `2B + 4B + 1B + 2B + 4B = 13 bytes exatos`.

- **Configurações da Fase:**
  - **Modalidade:** `RAW_MOCHILA`
  - **Mochila:** 13 bytes *(13 slots de 1 byte cada)*.
  - **Ferramentas:** Todas as Estações de Tipagem (`short int`, `int`, `fp8`, `fp16`, `float`, `double`).
  - **Insumo Inicial (`RAW`):** `"12"` ; `"-40000"` ; `"0.25"` ; `"0.00008"` ; `"3.1415926"`
  - **Mediação:** Fechar a atividade mostrando que o aluno acabou de usar 5 tipos diferentes da computação com desperdício zero de memória RAM, sabendo justificar matematicamente o porquê de cada escolha.