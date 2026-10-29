Ensinar tipos de dados em disciplinas introdutórias de programação quase sempre esbarra no mesmo problema: o aluno decora que precisa escrever `int` ou `float` antes do nome da variável para o compilador não reclamar, mas não faz ideia do que acontece fisicamente dentro da memória. Sem enxergar a máquina por dentro, conceitos como estouro de capacidade (*overflow*), perda de precisão decimal ou o motivo de existirem tantos tipos diferentes para guardar números parecem regras arbitrárias.

Este plano de aula foi construído para ajudar o professor a usar as [[14 Fases do Code Orbs|3‐Plano-de-aula-para-o-Code-Obs]] como um laboratório de experimentação guiada. Em vez de jogar todas as regras na cabeça do estudante de uma só vez, a jornada pedagógica do jogo é dividida nas três modalidades de fases apresentadas na [[Visão Geral|1‐Visão-Geral-do-Projeto]]: **Fases de Tipagem**, **Fases de Mochila** e **Fases Híbridas**.

---

## Lendo o Mapa Conceitual do Jogo em Sala

Antes de iniciar a prática, o professor pode apresentar o **Mapa Conceitual** do projeto para mostrar aos alunos como os três núcleos de cores da interface se conectam:

* **Os Orbes e sua Identidade (Núcleo Laranja):** No centro de tudo está o **Orbe**, que possui um **valor** e um **tipo de dado**. Esse tipo é representado por uma **Cor** e define o **tamanho em slots** que o dado vai ocupar. Os números inteiros vestem tons frios — **Azul** para `Int` e **Azul-claro** para `short int` —, enquanto a família de ponto flutuante usa **Vermelho** para `float`, **Rosa** para `Double`, **Amarelo** para `FP16` e **Branco** para `FP8`.
* **A Mochila e o Hardware (Núcleo Azul):** A **Mochila** representa a **Memória** física do computador, que é composta por uma sequência de **Bytes** e dividida em **Slots**. Dependendo do tipo de dado escolhido, um Orbe pode ocupar desde **1/4 de slot** (1 Byte, como o `FP8`) e **1/2 de slot** (2 Bytes, como `short int` e `FP16`), até **1 Slot** inteiro (4 Bytes, como `Int` e `float`) ou **2 Slots** (8 Bytes, no caso do pesado `Double`).
* **A Bancada e as Ferramentas (Núcleo Verde):** A **Bancada** reúne três ferramentas para manipular os Orbes: o **Inspecionador** (que inspeciona os **Bytes** internos e permite a **manipulação de mantissa**), o **Conversor** (que altera o **tipo de dado** e o **valor**, podendo causar **erro de precisão**) e a **Calculadora** (que combina Orbes e também pode alterar seu **tipo de dado** e **valor**).

---

## 1ª Etapa da Aula: Fases de Tipagem

### Como funciona no ambiente
Nas fases da modalidade [[Tipagem|3‐Plano-de-aula-para-o-Code-Obs#parte-1-fases-de-tipagem]], a Mochila e a pressão por economizar bytes ainda não entram em cena. O aluno recebe na bancada 6 orbes (`5`, `-18`, `5.0`, `0.25`, `0.0` e `10.5`) e precisa arrastá-los para as caixas coletoras corretas.

### Quais conceitos numéricos explorar
1. **A diferença física entre `5` e `5.0` e o peso do `0.0` ([[Fase 1: Ponto de Partida Inicial|3‐Plano-de-aula-para-o-Code-Obs#fase-1-ponto-de-partida-inicial]]):** Na matemática escolar, $5 = 5,0$. Na computação, o ponto decimal muda toda a engenharia binária do número. Ao tentar colocar `5.0` ou `0.0` na caixa de inteiros e ver o orbe acusar falha de conversão, o aluno percebe que números inteiros (`5`, `-18`) e números de ponto flutuante (`5.0`, `0.25`, `10.5`, `0.0`) possuem estruturas internas distintas — e que até o valor nulo (`0.0`) ocupa espaço físico e exige tipo.
2. **As famílias de tipos numéricos ([[Fase 2: Tipos de Dados|3‐Plano-de-aula-para-o-Code-Obs#fase-2-tipos-de-dados]]):** Quando o jogo apresenta 6 caixas diferentes (`short int`, `int`, `fp8`, `fp16`, `float` e `double`) com limite de apenas 1 orbe por caixa, os mesmos 6 números obrigam o aluno a distribuir os 2 inteiros e os 4 decimais entre todas as variantes, preparando o terreno para a pergunta central da aula: *"Se todas essas caixas guardam números, qual é a diferença prática entre elas?"*.

---

## 2ª Etapa da Aula: Fases de Mochila

### Como funciona no ambiente
Nas fases da modalidade [[Mochila|3‐Plano-de-aula-para-o-Code-Obs#parte-2-fases-de-mochila]], os orbes já chegam na bancada coloridos e tipados, mas a soma dos seus tamanhos ultrapassa o limite de bytes da **Mochila (RAM)**. O estudante passa a usar o **Inspecionador**, o **Conversor** e a **Calculadora** para transformar os dados.

### Quais conceitos numéricos explorar
* **Bits Ociosos e *Downcasting* ([[Fase 3: Está Apertado|3‐Plano-de-aula-para-o-Code-Obs#fase-3-esta-apertado]]):** Colocando o `5 (int, 4B)` e o `8.5 (double, 8B)` no Inspecionador, o professor mostra dezenas de bits zerados desperdiçando memória. O aluno aprende a usar o Conversor para reduzir tipos (*downcasting*) sem cortar a parte decimal do `8.5`.
* **Limites Binários e *Overflow* Estático vs. Aritmético ([[Fase 4: Agora Explodiu|3‐Plano-de-aula-para-o-Code-Obs#fase-4-agora-explodiu]] e [[Fase 6: A Soma Explosiva|3‐Plano-de-aula-para-o-Code-Obs#fase-6-a-soma-explosiva-overflow-aritmetico]]):** Na [[Fase 4|3‐Plano-de-aula-para-o-Code-Obs#fase-4-agora-explodiu]], ao tentar espremer `50.000` em um `short int` (2 bytes), o aluno descobre que 16 bits com sinal só vão até `32.767`, provocando um **Overflow**. Já na [[Fase 6|3‐Plano-de-aula-para-o-Code-Obs#fase-6-a-soma-explosiva-overflow-aritmetico]], `20.000` e `18.000` cabem em `short int` separados, mas explodem quando somados na Calculadora (`38.000`), exigindo promoção preventiva (*upcasting*) para `int` (4B) antes da conta.
* **Promoção Automática e Truncamento ([[Fase 5: Conversão pela Adição|3‐Plano-de-aula-para-o-Code-Obs#fase-5-conversao-pela-adicao]] e [[Fase 7: O Corte Seco|3‐Plano-de-aula-para-o-Code-Obs#fase-7-o-corte-seco]]):** Na [[Fase 5|3‐Plano-de-aula-para-o-Code-Obs#fase-5-conversao-pela-adicao]], com o Conversor desligado, o aluno experimenta como a Calculadora promove tipos diferentes quando eles são somados. Na [[Fase 7|3‐Plano-de-aula-para-o-Code-Obs#fase-7-o-corte-seco]], aprende a diferença entre **truncar** uma fração ativa (`4.5` virando `4` com perda de precisão) e somar `4.5 + 3.5` na Calculadora para obter um inteiro exato (`8.0`) antes de converter para `short int`.
* **Norma IEEE 754, Quantização e *Underflow* ([[Fases 8 a 12|3‐Plano-de-aula-para-o-Code-Obs#fase-8-a-ilusao-do-float]]):**
  * Na [[Fase 8: A Ilusão do Float|3‐Plano-de-aula-para-o-Code-Obs#fase-8-a-ilusao-do-float]], o aluno descobre que os 23 bits de mantissa do `float` esgotam sua precisão acima de $2^{24}$, arredondando `16.777.219.0` para `16.777.220.0`.
  * Na [[Fase 9: Espremendo a Mantissa|3‐Plano-de-aula-para-o-Code-Obs#fase-9-espremendo-a-mantissa-meia-precisao--fp16]], conhece o `fp16` (2 bytes): vê que Pi e Euler sofrem um arredondamento mínimo aceitável nas últimas casas decimais, mas `500.000.0` estoura para **Infinito (`Inf`)** por passar do teto de `65.504`.
  * Na [[Fase 10: O Abismo do Underflow|3‐Plano-de-aula-para-o-Code-Obs#fase-10-o-abismo-do-underflow]], vê o orbe `0.00008` colapsar para `0.0` (**Underflow**) ao ser espremido em 1 byte (`fp8`).
  * Nas [[Fase 11: Quantização em Lote|3‐Plano-de-aula-para-o-Code-Obs#fase-11-quantizacao-em-lote]] e [[Fase 12: O Mestre dos Dados|3‐Plano-de-aula-para-o-Code-Obs#fase-12-o-mestre-dos-dados]], combina tudo para evitar *Overflow*, *Underflow* e a **Absorção de Mantissa** (`16.777.216.0 + 1.0` em `float`).

---

## 3ª Etapa da Aula: Fases Híbridas (Declaração do Zero + Alocação na RAM)

### Como funciona no ambiente
Nas fases da modalidade [[Híbrida|3‐Plano-de-aula-para-o-Code-Obs#parte-3-fases-hibridas]], os orbes nascem na bancada em estado bruto (`RAW`, cinzas e sem tipo), mas precisam ser guardados dentro de uma Mochila com limite rígido de bytes. O aluno deve passar cada orbe por uma **Estação de Tipagem** e alocá-lo na Mochila.

### Quais conceitos numéricos explorar
Esta etapa simula o exato momento em que o programador declara o tipo de uma variável no código:
* Na [[Fase 13: Primeira Declaração|3‐Plano-de-aula-para-o-Code-Obs#fase-13-primeira-declaracao]], diante de `15`, `-300`, `4.5` e `0.5` para uma mochila de 10 bytes, o estudante percebe que declarar tudo como `int` (4B) e `float` (4B) consome 16 bytes e trava o sistema, aprendendo a dimensionar inteiros pequenos em `short int` (2B) e frações simples em `fp16` (2B).
* Na [[Fase 14: O Arquiteto de Sistema|3‐Plano-de-aula-para-o-Code-Obs#fase-14-o-arquiteto-de-sistema]], o aluno realiza a triagem completa de 5 números brutos (`12`, `-40.000`, `0.25`, `0.00008` e `3.1415926`) em 13 bytes, justificando matematicamente o uso de `short int`, `int`, `fp8`, `fp16` e `float` na mesma arquitetura.

---
## Sugestão de Divisão de Tempo em Sala (Aula de 100 minutos)

| Bloco da Aula | Tempo | Fases Aplicadas | Foco da Mediação do Professor |
| :--- | :--- | :--- | :--- |
| **1. Quebra-Gelo: O Que é um Tipo?** | 15 min | [Fase 1](Catalogo-de-Fases#fase-1-ponto-de-partida-inicial) e [Fase 2](Catalogo-de-Fases#fase-2-tipos-de-dados) | Discutir por que `5 != 5.0` no computador e por que o zero (`0.0`) ocupa memória física. |
| **2. O Aperto da Memória e Overflow** | 25 min | [Fase 3](Catalogo-de-Fases#fase-3-esta-apertado), [Fase 4](Catalogo-de-Fases#fase-4-agora-explodiu) e [Fase 6](Catalogo-de-Fases#fase-6-a-soma-explosiva-overflow-aritmetico) | Mostrar bits zeros ociosos no Inspecionador e explicar o teto de `32.767` em 16 bits (`short int`). |
| **3. Aritmética e Transformação** | 20 min | [Fase 5](Catalogo-de-Fases#fase-5-conversao-pela-adicao) e [Fase 7](Catalogo-de-Fases#fase-7-o-corte-seco) | Explicar promoção automática na Calculadora e a diferença entre truncar e somar frações. |
| **4. Segredos do Ponto Flutuante** | 25 min | [Fase 8](Catalogo-de-Fases#fase-8-a-ilusao-do-float) a [Fase 12](Catalogo-de-Fases#fase-12-o-mestre-dos-dados) | Demonstrar Sinal/Expoente/Mantissa, limite de $2^{24}$ no `float` e *Underflow* em `fp8`. |
| **5. Síntese: Declarando Variáveis** | 15 min | [Fase 13](Catalogo-de-Fases#fase-13-primeira-declaracao) e [Fase 14](Catalogo-de-Fases#fase-14-o-arquiteto-de-sistema) | Conectar a escolha das Estações de Tipagem com a declaração real de variáveis em C / Python. |