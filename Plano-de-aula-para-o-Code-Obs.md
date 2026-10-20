# Plano de Aula: Transição do Conceito Teórico para a Prática de Tipagem

## Informações Gerais
*   **Tema:** Introdução aos Tipos Primitivos de Dados e Categorização Numérica .
*   **Objetivo Pedagógico Central:** Realizar o salto cognitivo entre a matemática abstrata e a necessidade computacional de categorização de memória, garantindo a consolidação inicial da arquitetura de dados sem o peso da sintaxe.


---

# 🔮 Code Orbs — Documento de Level Design (Fases 1 a 12)

Este documento detalha a progressão pedagógica e mecânica das 12 fases do **Code Orbs**, conectando limites físicos de memória RAM, representação binária e tipagem de dados.

### Pesos Físicos de Referência (Arquitetura do Jogo)
* **FP8:** `1 byte` (Extrema compactação, sofre *underflow* e perda severa de precisão)
* **Short Int / FP16:** `2 bytes`
* **Int / Float (IEEE 754 precisão simples):** `4 bytes`
* **Double (IEEE 754 precisão dupla):** `8 bytes`

---

## Fase 1: Ponto de Partida Inicial / Tipagem
- **Bancada:**
  - **INT ORBS (Azuis):** `5` ; `-18`
  - **FLOAT ORBS (Vermelhos):** `5.0` ; `0.25` ; `0.0`
- **Objetivo:** Desconstruir o conceito puramente matemático de número inteiro e a sua aparente equivalência com valores de ponto flutuante (vírgula flutuante). Explicar que, no meio computacional, mesmo que `5` e `5.0` possuam o mesmo valor matemático, a sua representação física na máquina precisa ser diferente. O professor deve deixar em aberto o "porquê" dessa necessidade neste primeiro momento, além de demonstrar que o zero (`0.0`) possui peso computacional e tipagem.
- **Visão do Aluno:** O aluno verá a bancada à direita com os 5 orbes, destacando-se um orbe vermelho de valor `5.0` e um azul de valor `5`. Os demais orbes serão `-18` (para representar inteiros negativos), `0.25` (decimal clássico) e `0.0` (mostrando que o nulo também tem peso e estrutura). À esquerda, verá caixas coletoras nas quais poderá selecionar o tipo (`int` ou `float`) para alocar os orbes correspondentes.
- **Visão do Professor:**
  - **Mochila:** — *(Inativa; uso de Caixas Coletoras de Tipagem)*
  - **Ferramentas:** Seletor de Tipo nas Caixas e Inspecionador Básico.
  - **Insumo Inicial:** `5` ; `5.0` ; `-18` ; `0.25` ; `0.0`
  - **Mediação:** Ressaltar a diferença estrutural de `5.0` para `5` e mostrar que `0.0` não apenas ocupa espaço real para representar um valor nulo, como também exige um tipo específico.

---

## Fase 2: Tipos de Dados
- **Bancada:**
  - **INT ORBS:** `5` ; `-18`
  - **FLOAT ORBS:** `5.0` ; `0.25` ; `0.0`
- **Objetivo:** Apresentar a diversidade de subtipos numéricos utilizando os mesmos valores da Fase 1, mas impondo a restrição de **apenas 1 orbe por tipo de dado**. Como existem 3 valores de ponto flutuante, o aluno será forçado a explorar tipos diversos (`double`, `float` e `fp16` ou `fp8`), e para os 2 inteiros utilizará `int` e `short int`. O objetivo é introduzir de forma provocativa a existência de diferentes "tamanhos de fôrma" para a mesma família numérica.
- **Visão do Aluno:** O layout é semelhante ao da Fase 1, porém cada caixa/gaveta trava após receber 1 orbe daquele tipo específico. Mesmo que o aluno ainda não domine como cada variante funciona internamente, ele aprenderá por tentativa e erro a distribuir os 3 decimais entre `double`, `float` e `fp16`/`fp8`, e os 2 inteiros entre `int` e `short int`, apoiado por uma breve introdução do professor.
- **Visão do Professor:**
  - **Mochila:** Limite rígido de 1 orbe por tipo de dado.
  - **Ferramentas:** Caixas de Tipagem Expandida (`short int`, `int`, `fp8`/`fp16`, `float`, `double`).
  - **Insumo Inicial:** `5` ; `5.0` ; `-18` ; `0.25` ; `0.0` *(Igual à Fase 1)*
  - **Mediação:** Fazer uma apresentação rápida e provocativa sobre cada tipo de dado, questionando os alunos sobre o motivo de a computação precisar de tantas variações para guardar números.

---

## Fase 3: Está Apertado
- **Bancada:**
  - **SHORT ORB:** `10` *(2 bytes)*
  - **INT ORB:** `5` *(4 bytes)*
  - **DOUBLE ORB:** `8.5` *(8 bytes)*
- **Objetivo:** Apresentar a **Mochila (Memória RAM)** e materializar o peso computacional (em bytes) de cada tipo de dado. O aluno iniciará com orbes que, somados (14 bytes), ultrapassam a capacidade física da mochila (8 bytes), evidenciando que a memória é finita. Introduz o **Conversor (Type Casting)** e a mecânica de estrelas: converter um número causando perda de precisão (ex: transformar `8.5` em inteiro, perdendo o `.5`) penaliza o jogador com a perda de uma estrela. O professor pode abordar como alguns sistemas toleram perda de precisão e outros exigem exatidão total.
- **Visão do Aluno:** A bancada à direita agora entrega os 3 orbes já tipados (simulando o recebimento de pacotes de rede ou parâmetros de funções): `10 (short)`, `5 (int)` e `8.5 (double)`. À esquerda, as caixas dão lugar à Mochila com 8 slots de 1 byte, onde inicialmente só caberia o `double` sozinho (8 bytes) ou a dupla `int` + `short` (6 bytes). Caso o aluno utilize o Conversor para transformar o `double (8.5)` em `float` (4 bytes) e o `int (5)` em `short` (2 bytes) — ou `fp16` —, conseguirá alocar todos os 3 orbes na mochila (2B + 2B + 4B = 8B) sem perder precisão.
- **Visão do Professor:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador e Conversor (`short int`, `int`, `float`, `double`).
  - **Insumo Inicial:** `10 (short)` ; `5 (int)` ; `8.5 (double)`
  - **Mediação:** Deixar os alunos experimentarem o bloqueio físico da mochila e retomar os conceitos de conversão e precisão sob a ótica do peso em bytes. Usar o Inspecionador para mostrar os bits zeros "inúteis" (ociosos) dentro do `int (5)` e do `double (8.5)`.

---

## Fase 4: Problemas do Short / Agora Explodiu
- **Bancada:**
  - **INT ORBS:** `15.000` *(4 bytes)* ; `32.000` *(4 bytes)* ; `50.000` *(4 bytes)*
- **Objetivo:** Apresentar o limite máximo de representação de um tipo numérico e o fenômeno de **Overflow (estouro de capacidade)** ao tentar inserir um valor maior do que o tipo suporta (`32.767` para `short int` com sinal). Demonstrar que otimizar espaço na memória é desejável, mas esbarra em limites matemáticos rígidos de bits.
- **Visão do Aluno:** Incentivado pela fase anterior a economizar espaço reduzindo tudo para `short int` (2 bytes), o aluno tentará converter os três orbes `int` (total de 12 bytes) para `short` a fim de encaixá-los nos 8 bytes da mochila. Porém, ao converter o orbe de `50.000` para `short`, o orbe "explode" visualmente (sofre *overflow*, invertendo o bit de sinal e virando `-15.536`). O aluno percebe que apenas `15.000` e `32.000` podem ser reduzidos para `short` (2B + 2B = 4B), enquanto `50.000` deve permanecer como `int` (4B), completando os 8 bytes.
- **Visão do Professor:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador e Conversor (`short int`, `int`).
  - **Insumo Inicial:** `15.000 (int)` ; `32.000 (int)` ; `50.000 (int)`
  - **Mediação:** Provocar o aluno a tentar economizar espaço em todos os orbes para que ele testemunhe o estouro acontecer e use o Inspecionador para ver o bit de sinal sendo invadido pelo número `50.000`.

---

## Fase 5: Conversão pela Adição
- **Bancada:**
  - **SHORT ORB:** `100` *(2 bytes)*
  - **FLOAT ORB:** `0.25` *(4 bytes)*
  - **DOUBLE ORB:** `10.5` *(8 bytes)*
- **Objetivo:** Apresentar a propriedade de **transformação e promoção de tipos por meio de operações aritméticas**, punindo jogadores que tentam resolver na base do "chute". Demonstrar como a mistura de tipos diferentes na **Calculadora** altera o tipo (e o tamanho em bytes) do orbe resultante, podendo gerar perda de espaço na memória ou perda de precisão.
- **Visão do Aluno:** O aluno perde o acesso ao Conversor e passa a contar apenas com a **Calculadora**. Na bancada estão `100 (short)`, `0.25 (float)` e `10.5 (double)` (somando 14 bytes para uma mochila de 8 bytes). O aluno precisa fundir orbes pela adição para que caibam na mochila, observando a ordem e a dominância dos tipos:
  - Se misturar qualquer orbe promovendo para `double`, o resultado consumirá os 8 bytes inteiros da mochila, deixando o terceiro orbe de fora (perda de espaço).
  - Se forçar o resultado de um decimal para dentro de um `short int`, perderá as casas `.25` ou `.5` (perda de precisão/estrelas).
  - Ao somar corretamente convertendo o `double (10.5)` na estrutura do `float (0.25)` para gerar `10.75 (float, 4B)` — ou somando `100 + 0.25` em `float (4B)` —, o aluno aprende como a ULA transforma tipos durante o cálculo.
- **Visão do Professor:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada)*.
  - **Ferramentas:** Calculadora e Inspecionador *(Conversor desativado)*.
  - **Insumo Inicial:** `100 (short int)` ; `0.25 (float)` ; `10.5 (double)`
  - **Mediação:** Mostrar na prática o comportamento da soma entre tipos diferentes (coerção/promoção de tipos), destacando como a escolha do tipo resultante impacta diretamente a precisão ou o consumo da mochila.

---

## Fase 6: A Soma Explosiva (Overflow Aritmético)
- **Bancada:**
  - **SHORT ORBS:** `20.000` *(2 bytes)* ; `18.000` *(2 bytes)* ; `5.000` *(2 bytes)*
- **Objetivo:** Consolidar que dois dados perfeitamente válidos dentro de seus tipos originais podem gerar um **Overflow em tempo de execução** ao serem somados na Calculadora. Exigir que o aluno planeje o tamanho do dado *antes* da operação aritmética (*Upcasting* preventivo).
- **Visão do Aluno:** O aluno vê três orbes `short int` pequenos na bancada (`20.000`, `18.000` e `5.000`) e uma mochila de 6 bytes que exige guardar o orbe `5.000` e a soma dos outros dois (`38.000`). Como `20.000` e `18.000` cabem folgados em `short int`, o aluno tentará somá-los diretamente na Calculadora. O resultado explode em um orbe corrompido (`-27.536`), pois `38.000` passa do limite de `32.767` do `short`. Ele deverá usar o Conversor para promover os operandos para `int` (4 bytes) antes de somar, alocando o resultado `38.000 (int, 4B)` + `5.000 (short, 2B)` nos 6 bytes da mochila.
- **Visão do Professor:**
  - **Mochila:** 6 bytes *(6 slots de 1 byte cada)*.
  - **Ferramentas:** Calculadora, Inspecionador e Conversor (`short int`, `int`).
  - **Insumo Inicial:** `20.000 (short int)` ; `18.000 (short int)` ; `5.000 (short int)`
  - **Mediação:** Questionar por que a Calculadora quebrou o número se `20.000` e `18.000` funcionavam perfeitamente antes da soma, levando o aluno a prever o tamanho do resultado antes de executar a conta.

---

## Fase 7: O Corte Seco (Truncamento vs. Soma Exata)
- **Bancada:**
  - **FLOAT ORBS:** `4.5` *(4 bytes)* ; `3.5` *(4 bytes)*
  - **DOUBLE ORB:** `2.25` *(8 bytes)*
- **Objetivo:** Ensinar o fenômeno do **Truncamento** (corte abrupto da parte fracionária ao converter ponto flutuante para inteiro) e incentivar o uso combinado da Calculadora com o Conversor para eliminar casas decimais de forma limpa antes de compactar o tipo.
- **Visão do Aluno:** A mochila possui apenas 6 bytes e exige que a soma de `4.5 + 3.5` e o valor `2.25` sejam guardados sem perda de precisão. Se o aluno tentar converter `4.5` ou `3.5` diretamente para `short int` (2 bytes) para economizar espaço, a parte `.5` é decepada (virando `4` e `3`) e ele perde estrelas por truncamento. O aluno deve primeiro somar `4.5 + 3.5` na Calculadora para obter `8.0 (float, 4B)`. Como a parte decimal agora é `.0`, ele pode converter `8.0` para `8 (short int, 2B)` sem perder nenhum valor matemático, e reduzir o `2.25 (double, 8B)` para `float (4B)`, fechando os 6 bytes (2B + 4B).
- **Visão do Professor:**
  - **Mochila:** 6 bytes *(6 slots de 1 byte cada)*.
  - **Ferramentas:** Calculadora, Inspecionador e Conversor (`short int`, `int`, `float`, `double`).
  - **Insumo Inicial:** `4.5 (float)` ; `3.5 (float)` ; `2.25 (double)`
  - **Mediação:** Mostrar a diferença entre truncar um número que ainda possui fração ativa (`4.5` -> `4`) e converter um ponto flutuante cuja operação resultou em um inteiro exato (`8.0` -> `8`).

---

## Fase 8: A Ilusão do Float (IEEE 754: Float vs. Double)
- **Bancada:**
  - **DOUBLE ORBS:** `16.777.219.0` *(8 bytes)* ; `1.024.5` *(8 bytes)*
- **Objetivo:** Introduzir a anatomia da norma **IEEE 754 (Sinal, Expoente e Mantissa)** e desmistificar o tipo `float` (4 bytes), demonstrando que, apesar de alcançar valores gigantescos pelo Expoente, sua Mantissa de 23 bits só garante cerca de 7 dígitos decimais de precisão exata.
- **Visão do Aluno:** O aluno recebe dois orbes `double` (16 bytes no total) e uma mochila de 12 bytes que não tolera desvios de valor. Para caber na mochila, apenas um dos dois orbes precisará ser reduzido para `float` (4 bytes). Se o aluno converter `16.777.219.0` para `float`, verá o valor mudar sozinho na bancada para `16.777.220.0` (pois acima de $2^{24}$ o `float` não consegue representar números ímpares por falta de bits na mantissa!). Usando o Inspecionador IEEE 754, ele percebe que `16.777.219.0` precisa continuar como `double` (8 bytes), enquanto `1.024.5` possui mantissa curta e pode virar `float` (4 bytes) sem perder precisão.
- **Visão do Professor:**
  - **Mochila:** 12 bytes *(12 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador IEEE 754 *(exibe Sinal, Expoente e Mantissa)* e Conversor (`float`, `double`).
  - **Insumo Inicial:** `16.777.219.0 (double)` ; `1.024.5 (double)`
  - **Mediação:** Abrir o Inspecionador com os alunos e perguntar por que o `float` consegue guardar bilhões, mas erra por 1 unidade ao tentar guardar `16.777.219.0`, apontando para o esgotamento dos 23 bits da mantissa.

---

## Fase 9: Espremendo a Mantissa (Meia Precisão / FP16)
- **Bancada:**
  - **FLOAT ORBS:** `3.1415926` *(4 bytes)* ; `2.7182818` *(4 bytes)* ; `500.000.0` *(4 bytes)*
- **Objetivo:** Introduzir o tipo **FP16 (2 bytes)** e o *trade-off* real da computação gráfica e de sensores: aceitar uma perda controlada de precisão nas últimas casas decimais da mantissa para economizar metade da memória RAM, respeitando o teto de expoente do `fp16` (`65.504`).
- **Visão do Aluno:** A bancada traz 3 orbes `float` (totalizando 12 bytes) e uma mochila de 8 bytes que aceita uma pequena margem de arredondamento (até `0.1%` de desvio), mas proíbe estouros. O Conversor `fp16` (2 bytes) é liberado. Se o aluno tentar converter `500.000.0` para `fp16`, o orbe estoura em **Infinito (`Inf`)**, pois o expoente de 5 bits do `fp16` só vai até `65.504`. Já ao converter `3.1415926` e `2.7182818` para `fp16`, os valores são levemente arredondados para `3.140625` e `2.71875` (corte para 10 bits de mantissa), mantendo a essência do número e encaixando tudo na mochila: `2B (fp16) + 2B (fp16) + 4B (float) = 8 bytes`.
- **Visão do Professor:**
  - **Mochila:** 8 bytes *(8 slots de 1 byte cada, com tolerância de arredondamento de 0.1%)*.
  - **Ferramentas:** Inspecionador IEEE 754 e Conversor (`fp16`, `float`).
  - **Insumo Inicial:** `3.1415926 (float)` ; `2.7182818 (float)` ; `500.000.0 (float)`
  - **Mediação:** Contrastar o que aconteceu na Mantissa de Pi/Euler (arredondamento aceitável nas últimas casas) com o que aconteceu no Expoente de `500.000.0` (estouro para Infinito).

---

## Fase 10: O Abismo do Underflow (O Perigo do FP8)
- **Bancada:**
  - **FP16 ORBS:** `1.5` *(2 bytes)* ; `2.25` *(2 bytes)* ; `0.5` *(2 bytes)* ; `0.00008` *(2 bytes)*
- **Objetivo:** Apresentar o **FP8 (1 byte)** e o fenômeno de **Underflow (subfluxo aritmético)** — quando um número fracionário é tão próximo de zero que o expoente mínimo do tipo de dado não consegue representá-lo, colapsando o valor para zero absoluto (`0.0`).
- **Visão do Aluno:** O aluno recebe 4 orbes `fp16` (8 bytes totais) e uma mochila minúscula de **5 bytes**. O Conversor `fp8` (1 byte) está ativo. Se o aluno converter todos indiscriminadamente para `fp8`, verá que o orbe `0.00008` apaga seu brilho e vira `0.0` (*Underflow*), fazendo a fase falhar por destruição total da grandeza do dado. Ele deve converter apenas `1.5`, `2.25` e `0.5` para `fp8` (1 byte cada, sem perda por serem potências de 2 exatas) e manter `0.00008` protegido em `fp16` (2 bytes), fechando os 5 bytes.
- **Visão do Professor:**
  - **Mochila:** 5 bytes *(5 slots de 1 byte cada; proibido zerar orbes)*.
  - **Ferramentas:** Inspecionador IEEE 754 e Conversor (`fp8`, `fp16`).
  - **Insumo Inicial:** `1.5 (fp16)` ; `2.25 (fp16)` ; `0.5 (fp16)` ; `0.00008 (fp16)`
  - **Mediação:** Comparar o *Overflow* (quando o número é grande demais e explode) com o *Underflow* (quando a fração é pequena demais para os poucos bits de um `fp8` e colapsa para `0.0`).

---

## Fase 11: Quantização em Lote (O Dilema da Memória)
- **Bancada:**
  - **FLOAT ORBS:** `1.25` *(4B)* ; `3.5` *(4B)* ; `3.33333` *(4B)* ; `120.0` *(4B)* ; `1000.0` *(4B)*
- **Objetivo:** Simular o trabalho de otimização extrema de memória (como na quantização de modelos de IA), exigindo que o aluno classifique um lote de 5 dados e escolha entre `fp8`, `fp16` e `short int` para reduzir 20 bytes para apenas 7 bytes sem estourar o limite de erro.
- **Visão do Aluno:** Há 5 orbes `float` na bancada (20 bytes) e uma mochila de apenas **7 bytes**. O aluno precisa inspecionar a natureza binária de cada número:
  - Se colocar `3.33333` em `fp8` (1B), os 3 bits de mantissa distorcem o valor para `3.5` (perda severa de estrelas). Logo, `3.33333` exige `fp16` (2B).
  - Se colocar `1000.0` em `fp8` (1B), dá *Overflow* (limite do `fp8` é `448`). Como não tem fração, `1000.0` vai para `short int` ou `fp16` (2B).
  - Já `1.25`, `3.5` e `120.0` possuem representação binária curta e exata na faixa do `fp8`, podendo ocupar 1 byte cada (`1B + 1B + 1B + 2B + 2B = 7 bytes`).
- **Visão do Professor:**
  - **Mochila:** 7 bytes *(7 slots de 1 byte cada)*.
  - **Ferramentas:** Inspecionador e Conversor (`fp8`, `fp16`, `short int`, `float`).
  - **Insumo Inicial:** `1.25 (float)` ; `3.5 (float)` ; `3.33333 (float)` ; `120.0 (float)` ; `1000.0 (float)`
  - **Mediação:** Instigar o aluno a observar no Inspecionador por que `3.5` e `1.25` não sofrem nenhum arredondamento em 1 byte (`fp8`), enquanto `3.33333` (dízima binária) exige os bits extras do `fp16`.

---

## Fase 12: O Mestre dos Dados (Desafio Híbrido Final)
- **Bancada:**
  - **SHORT ORBS:** `30.000` *(2 bytes)* ; `10.000` *(2 bytes)*
  - **FLOAT ORBS:** `16.777.216.0` *(4 bytes)* ; `1.0` *(4 bytes)*
  - **DOUBLE ORBS:** `0.0005` *(8 bytes)* ; `1.5` *(8 bytes)*
- **Objetivo:** Integrar todo o arsenal do jogo (Calculadora, Inspecionador e todos os Conversores) em um desafio final de **desperdício zero de RAM**. O aluno deve evitar *Overflow* de inteiros, *Absorção de Mantissa* em ponto flutuante e *Underflow* simultaneamente.
- **Visão do Aluno:** A mochila tem **15 bytes** e exige 4 resultados finais na entrega:
  1. **A soma de `30.000 + 10.000`:** Somar direto em `short` causa *Overflow* (`-25.536`). É preciso converter para `int` (4B) e somar na Calculadora -> `40.000 (int, 4 bytes)`.
  2. **A soma de `16.777.216.0 + 1.0`:** Somar direto em `float` resulta em `16.777.216.0` (o `+ 1.0` é engolido por falta de bits na mantissa do `float`!). É preciso promover ambos para `double` (8B) antes de somar -> `16.777.217.0 (double, 8 bytes)`.
  3. **Preservar `0.0005`:** Reduzir de `double` (8B) para `fp8` (1B) causa *Underflow* (`0.0`). Deve ser convertido para `fp16` -> `0.0005 (fp16, 2 bytes)`.
  4. **Preservar `1.5`:** Por ser potência de 2 exata, pode descer de `double` (8B) direto para `fp8` -> `1.5 (fp8, 1 byte)`.
  - **Encaixe Final:** `4B (int) + 8B (double) + 2B (fp16) + 1B (fp8) = 15 bytes exatos`.
- **Visão do Professor:**
  - **Mochila:** 15 bytes *(15 slots de 1 byte cada)*.
  - **Ferramentas:** Arsenal Completo *(Calculadora, Inspecionador IEEE 754 e Conversores `fp8`, `fp16`, `short int`, `int`, `float`, `double`)*.
  - **Insumo Inicial:** `30.000 (short)` ; `10.000 (short)` ; `16.777.216.0 (float)` ; `1.0 (float)` ; `0.0005 (double)` ; `1.5 (double)`
  - **Mediação:** Observar a reação do aluno quando `16.777.216.0 + 1.0` resultar em `16.777.216.0` na Calculadora e questionar o que faltou na mantissa do `float` para enxergar aquela 1 unidade adicionada.

---

## 📊 Resumo Geral das Fases (Tabela de Referência Rápida)

| Fase | Nome da Fase | Mochila / Limite | Ferramentas Ativas | Insumos na Bancada | Conceito Central |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Ponto de Partida Inicial / Tipagem | Caixas (`int` / `float`) | Caixas e Inspecionador | `5`, `-18`, `5.0`, `0.25`, `0.0` | Diferença entre `5` e `5.0` e peso do `0.0` |
| **2** | Tipos de Dados | 1 orbe por tipo | Caixas Expandidas | `5`, `-18`, `5.0`, `0.25`, `0.0` | Variedade de tipos (`short`, `int`, `fp8/16`, `float`, `double`) |
| **3** | Está Apertado | 8 bytes (1B/slot) | Inspecionador + Conversor | `10 (short)`, `5 (int)`, `8.5 (double)` | Limite de RAM, peso em bytes e conversão sem perda |
| **4** | Problemas do Short / Agora Explodiu | 8 bytes (1B/slot) | Inspecionador + Conversor | `15k (int)`, `32k (int)`, `50k (int)` | Limite de `short int` (`32.767`) e *Overflow* estático |
| **5** | Conversão pela Adição | 8 bytes (1B/slot) | Calculadora + Inspecionador | `100 (short)`, `0.25 (float)`, `10.5 (double)` | Promoção/transformação de tipos pela soma |
| **6** | A Soma Explosiva | 6 bytes (1B/slot) | Calc + Inspec + Conversor | `20k (short)`, `18k (short)`, `5k (short)` | *Overflow* aritmético na soma e *Upcasting* prévio |
| **7** | O Corte Seco | 6 bytes (1B/slot) | Calc + Inspec + Conversor | `4.5 (float)`, `3.5 (float)`, `2.25 (double)` | Truncamento de frações vs. soma inteira exata (`8.0`) |
| **8** | A Ilusão do Float | 12 bytes (1B/slot) | Inspec IEEE 754 + Conversor | `16.777.219.0 (double)`, `1.024.5 (double)` | Limite dos 23 bits de Mantissa do `float` |
| **9** | Espremendo a Mantissa | 8 bytes (1B/slot) | Inspec IEEE 754 + Conversor | `3.1415926 (float)`, `2.7182818 (float)`, `500k (float)` | Arredondamento em `fp16` e estouro para `Inf` |
| **10** | O Abismo do Underflow | 5 bytes (1B/slot) | Inspec IEEE 754 + Conversor | `1.5 (fp16)`, `2.25 (fp16)`, `0.5 (fp16)`, `0.00008 (fp16)` | *Underflow* para `0.0` ao comprimir em `fp8` (1B) |
| **11** | Quantização em Lote | 7 bytes (1B/slot) | Inspec + Conversores | `1.25`, `3.5`, `3.33333`, `120.0`, `1000.0` (todos `float`) | Quantização multicritério (`fp8`, `fp16` e `short`) |
| **12** | O Mestre dos Dados | 15 bytes (1B/slot) | Arsenal Completo | `30k`, `10k`, `16.777.216.0`, `1.0`, `0.0005`, `1.5` | Desafio final: *Overflow*, Absorção de Mantissa e *Underflow* |