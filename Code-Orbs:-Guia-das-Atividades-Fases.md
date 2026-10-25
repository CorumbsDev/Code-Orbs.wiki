# Plano de Aula 

O **Code Orbs** incentiva o modelo de sala de aula invertida, transformando a tela em um laboratório de experimentação guiada, junto do professor. Em vez de jogar todas as regras na cabeça do estudante de uma só vez, a pedagógia do jogo é dividida em **três tipologias de fases** que aumentam gradualmente a exigência cognitiva: **Fases de Tipagem**, **Fases de Mochila** e **Fases Híbridas**[cite].

---

##  Mapa Conceitual do Jogo

Antes de entrar nas três modalidades de fase, o **Mapa Conceitual**:

* **Os Orbes (Núcleo Laranja):** No centro de tudo está o **Orbe**, que possui um **valor** e um **tipo de dado**. Esse tipo é representado por uma **Cor** e define o **tamanho em slots** que o dado vai ocupar. Os números inteiros vestem tons frios, **Azul** para `Int` e **Azul-claro** para `short int` , enquanto a família de ponto flutuante usa **Vermelho** para `float`, **Rosa** para `Double`, **Amarelo** para `FP16` e **Laranja** para `FP8`.
* **A Mochila (Núcleo Azul):** A **Mochila** representa a **Memória** física do computador, que é composta por uma sequência de **Bytes** e dividida em **Slots**, que podem ter 1 byte por slot ou 4, caso queira algo mais preciso ou mais facil de olhar. Dependendo do tipo de dado escolhido, um Orbe pode ocupar desde **1 de slot** (1 Byte, como o `FP8`) e **2 de slot** (2 Bytes, como `short int` e `FP16`), até **4 Slot** inteiro (4 Bytes, como `Int` e `float`) ou **8 Slots** (8 Bytes, no caso do custoso `Double`).
* **A Bancada (Núcleo Verde):** A **Bancada** reúne três ferramentas para manipular os Orbes: o **Inspecionador**, que inspeciona os **Bytes** e o padrão do valor, o **Conversor**, que altera o **tipo de dado** e possivelmente o **valor**, podendo causar **erro de precisão** e a **Calculadora** ,que combina Orbes e também pode alterar seu **tipo de dado** e **valor**.

Cada uma das três modalidades de fase isola ou combina pedaços específicos desse mapa para ensinar os conceitos dos números sem sobrecarregar o aluno.

---

## 1ª Fase de Tipagem

### Como funciona no jogo
Nas fases do tipo **Tipagem**, a **Mochila** e a pressão por economizar bytes ainda não entram em cena. O aluno recebe na bancada **Orbes brutos**, que são esferas sem cor e sem tipo definido contendo apenas o número escrito. O objetivo é analisar a natureza daquele valor e arrastá-lo para a caixa coletora do tipo adequado.

### Quais conceitos numéricos explorar na aula
Esta modalidade foca na ligação `Orbe` $\rightarrow$ `valor` $\rightarrow$ `tipo de dado` do Mapa Conceitual e serve para quebrar dois vícios que o aluno traz da matemática escolar:
1. **A diferença física entre valores inteiros e de ponto flutuante:** Na aula de matemática, $5 = 5,0$. Na computação, o simples ponto decimal muda toda a engenharia binária do número. Nas **[[Fases 1 e 2|Fases-1-a-12#fase-1-ponto-de-partida-inicial--tipagem]]**, ao tentar colocar o Orbe `5.0` na caixa de inteiros, o valor ira mudar e o aluno perdera o ponto flutuante, o professro deve auxilar o aluno a compreende que números inteiros (`5`, `-18`) contam unidades discretas em complemento de 2, enquanto números com ponto (`5.0`, `0.25`) exigem uma estrutura fracionária de ponto flutuante.
2. **O peso computacional do Zero (`0.0`) e a variedade de fôrmas:** Para o iniciante, o zero significa "nada". Ao precisar classificar e guardar o Orbe `0.0` na **[[Fase 1|Fases-1-a-12#fase-1-ponto-de-partida-inicial--tipagem]]**, o estudante percebe que representar o nulo exige bits físicos e tipagem. Já na **[[Fase 2|Fases-1-a-12#fase-2-tipos-de-dados]]**, quando cada caixa passa a aceitar apenas 1 Orbe, o aluno descobre que "inteiro" e "decimal" não são tipos únicos, mas famílias inteiras de recipientes (`short int`, `int`, `fp8`, `fp16`, `float` e `double`).

---

## 2ª Fase de Mochila (*Knapsack*)

### Como funciona no jogo
Nas fases do tipo **Mochila**, os Orbes já chegam na bancada **coloridos e tipados** simulando dados que o programa já recebeu de uma função ou pacote de rede, mas a soma dos seus tamanhos pode ultrapassa o limite de bytes da **Mochila**. Aqui o aluno ganha acesso às ferramentas da **Bancada** essas sendo: **Inspecionador**, **Conversor** e **Calculadora** e teria que transformar os Orbes para que todos caibam na memória sem destruir a informação.

### Quais conceitos numéricos explorar na aula
Esta modalidade ativa os ramos `Mochila` (Azul) e `Bancada` (Verde) do Mapa Conceitual e permite ao professor trabalhar quatro fenômenos centrais da arquitetura de computadores ao longo das **[[Fases 3 a 12|Fases-1-a-12#fase-3-esta-apertado]]**:

* **Bits Ociosos e *Downcasting* ([[Fase 3|Fases-1-a-12#fase-3-esta-apertado]]):** Não é dificil dos alunos acreditarem, por causa da matematematica, que o número `5` ocuparia menos espaço na RAM do que o número `50.000` dentro de um `int`. Colocando o Orbe `5 (int, 4 bytes)` e o `8.5 (double, 8 bytes)` no **Inspecionador**, o professor mostra dezenas de bits zerados que estão desperdiçando espaço físico na Mochila. O aluno usa o **Conversor** para reduzir os tipos, *downcasting*, para `short` (2B) e `float` (4B), aprendendo que quem dita o consumo de memória é o tipo escolhido, e não o valor isolado.
* **Limites Binários e *Overflow* Estático vs. Aritmético ([[Fase 4|Fases-1-a-12#fase-4-problemas-do-short--agora-explodiu]] e [[Fase 6|Fases-1-a-12#fase-6-a-soma-explosiva-overflow-aritmetico]]):** Se tipos menores economizam RAM, por que não usamos `short int` (2 bytes) para tudo? Na Fase 4, ao tentar espremer o `int` `50.000` em um `short`, o valor estoura o limite de 16 bits (`32.767`) e sofre **Overflow**. Já na Fase 6, o professor mostra o *Overflow* em tempo de execução: `20.000` e `18.000` cabem perfeitamente em `short int` separados, mas explodem quando somados na **Calculadora** (`38.000`), ensinando o aluno a promover os tipos para `int` *antes* de calcular, dando uma noção do uso dos tipos de dados.
* **Promoção de Tipos e Truncamento ([[Fase 5|Fases-1-a-12#fase-5-conversao-pela-adicao]] e [[Fase 7|Fases-1-a-12#fase-7-o-corte-seco-truncamento-vs-soma-exata]]):** Na Fase 5, sem o Conversor, o aluno descobre como a própria Calculadora transforma tipos por dominância (`double > float > int > short`)[cite: 3, 5]. Na Fase 7, aprende a diferença entre **truncar** a frio (`4.5` virando `4` ao ser forçado em `short`, causando **erro de precisão**) e somar duas frações (`4.5 + 3.5 = 8.0`) para só depois converter para inteiro sem perda.
* **Anatomia IEEE 754, Quantização e *Underflow* ([[Fases 8 a 12|Fases-1-a-12#fase-8-a-ilusao-do-float-ieee-754-float-vs-double]]):** Usando o **Inspecionador**, o professor explora o equilíbrio entre **Expoente** (alcance) e **Mantissa** (precisão). O aluno vê o `float` arredondar números ímpares acima de $2^{24}$ (`16.777.219.0` virando `16.777.220.0` na Fase 8 e engolindo o `+ 1.0` na Fase 12), vê o `FP16` (2 bytes) economizar metade da memória com leve arredondamento em Pi/Euler mas estourar em Infinito acima de `65.504` (Fase 9), e testemunha o **Underflow** no `FP8` (1 byte), quando um número muito pequeno (`0.00008`) colapsa para `0.0` por falta de expoente negativo (Fase 10).

---

## 3ª Fases Híbridas

### Como funciona no jogo
As fases **Híbridas** funcionam como a síntese cognitiva de tudo o que o aluno aprendeu nas duas modalidades anteriores. Aqui, a tela junta os dois mundos: os Orbes nascem na bancada em **estado bruto (sem tipo e sem cor)**, mas o destino final não são caixas já com tipo, e sim uma **Mochila com limite rígido de bytes**.

Para guardar um Orbe na Mochila, o estudante precisa primeiro passá-lo por uma **Estação de Tipagem** para "declarar" qual será o seu tipo (`short`, `int`, `fp8`, `fp16`, `float` ou `double`) e, logo em seguida, encaixá-lo nos slots da Mochila.

### Quais conceitos numéricos explorar na aula
Esta modalidade simula exatamente o momento em que um programador vai declarar variáveis no código em uma linguagem como C ou configurar tipos em arrays do NumPy:
1. **Dimensionamento Preventivo:** Nas fases de Mochila comuns, o aluno enxerga o desperdício porque o Orbe já vem grande e colorido; nas fases Híbridas, o Orbe é uma incógnita cinza. Se o aluno declarar um número pequeno como `int` ou um decimal simples como `double` por preguiça de analisar o valor, a Mochila enche antes da metade da fase.
2. **Triagem Simultânea de Escala e Precisão:** Diante de um conjunto de números brutos como `12`, `45.000`, `1.5`, `0.0002` e `16.777.219.0`, o estudante precisa aplicar todo o Mapa Conceitual de cabeça antes de tocar nas estações de tipagem: distinguir inteiros de decimais, checar se o inteiro passa de `32.767` (`short` vs. `int`), verificar se a fração é uma potência de 2 simples que cabe em 1 byte (`FP8`), se corre risco de *Underflow* exigindo `FP16` ou se tem dígitos demais exigindo os 52 bits de mantissa de um `Double`.

---

## Quadro Comparativo das Modalidades para o Planejamento do Professor

| Modalidade de Fase | Estado Inicial dos Orbes | Destino Final | Foco Pedagógico Principal | Quando usar na disciplina |
| :--- | :--- | :--- | :--- | :--- |
| **1. Tipagem (`TYPE_BOX`)** | Brutos (`RAW`, sem cor/peso) | Caixas de Tipo | Inferência básica: diferenciar inteiros de ponto flutuante (`5` vs `5.0`), entender negativos e o peso do zero (`0.0`). | Primeiros 15 minutos da aula introdutória de variáveis e tipos. |
| **2. Mochila (`MOCHILA`)** | Já tipados e coloridos | Mochila limitada em Bytes | Experimentar limites de hardware com o Conversor, Calculadora e Inspecionador (*Overflow*, *Underflow*, Truncamento e Mantissa). | Desenvolvimento central da aula para construir o modelo mental da RAM. |
| **3. Híbrida (`RAW_MOCHILA`)** | Brutos (`RAW`, sem cor/peso) | Estação de Tipagem $\rightarrow$ Mochila em Bytes | Síntese e autonomia: obrigar o aluno a dimensionar e declarar o tipo exato de cada dado do zero para caber na memória. | Fechamento do módulo ou avaliação prática antes de escrever código em C / Python. |