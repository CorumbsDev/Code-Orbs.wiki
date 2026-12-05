# Plano de Aula

Este roteiro sugere uma aplicação prática das [[14 fases do Code Orbs|Catalogo-de-Fases]] em uma sessão de **100 minutos** (duas aulas seguidas), conectando o que o professor apresenta para a turma com a experimentação dos estudantes no jogo. Para os referenciais teóricos que embasam a proposta, consulte o [[Guia Docente|Guia-Docente]].

## Apresentação Inicial à Turma (Contextualização)

Antes de liberar os computadores ou o link da versão Web, vale dedicar de **3 a 5 minutos** para situar a turma no propósito da atividade:
* **O problema real por trás do jogo:** Explicar que, no computador, números não são ideias abstratas — cada valor ocupa um espaço físico limitado na memória RAM, e escolher o tipo errado faz o dado não caber ou perder informação.
* **Como ler a tela:** Apresentar brevemente os três elementos de [[Mecânicas e Ferramentas|Mecanicas-e-Ferramentas]] (*Orbes* como valores tipados, *Mochila* como o limite de bytes da RAM e *Bancada* com o Conversor, a Calculadora e o Inspecionador Binário).
* **Combinado da aula:** Orientar os estudantes a não apenas "tentar passar de fase", mas abrir o **Inspecionador Binário** sempre que aparecer um alerta de *Overflow*, *Underflow* ou *Aproximação*, pois essas descobertas serão discutidas em grupo ao final de cada bloco.

## Visão Geral do Roteiro (100 minutos)

| Bloco da Aula | Tempo | Fases Aplicadas | Foco da Mediação do Professor |
| :--- | :---: | :--- | :--- |
| **1. Quebra-Gelo: O que é um Tipo?** | 15 min | [Fases 1 e 2](Catalogo-de-Fases#parte-1-fases-de-tipagem) | Discutir por que `5 != 5.0` no computador e por que `0.0` ocupa memória física e exige tipo. |
| **2. O Aperto da Memória e Overflow** | 25 min | [Fases 3, 4 e 6](Catalogo-de-Fases#parte-2-fases-de-mochila) | Mostrar bits zerados ociosos no Inspecionador e explicar o teto de `32.767` em 16 bits (`short int`). |
| **3. Aritmética e Transformação** | 20 min | [Fases 5 e 7](Catalogo-de-Fases#parte-2-fases-de-mochila) | Explicar promoção implícita na Calculadora e a diferença entre truncar frações e somar decimais antes da conversão. |
| **4. Segredos do Ponto Flutuante** | 25 min | [Fases 8 a 12](Catalogo-de-Fases#parte-2-fases-de-mochila) | Demonstrar Sinal/Expoente/Mantissa, o limite de $2^{24}$ no `float` e *Underflow* em `FP8`. |
| **5. Síntese: Declarando Tipos** | 15 min | [Fases 13 e 14](Catalogo-de-Fases#parte-3-fases-híbridas) | Conectar a escolha das Estações de Tipagem com a declaração real de tipos em C e Python/NumPy. |

## Condução Detalhada por Bloco

### Bloco 1 — Quebra-Gelo: O que é um Tipo? (15 min)
* **O que apresentar à turma:** Abrir perguntando se "`5` e `5.0` são a mesma coisa para um computador" e se "o número `0.0` ocupa espaço na memória". Contextualizar que as duas primeiras fases servem para quebrar o hábito puramente matemático e mostrar que a forma de escrita do dado define sua estrutura interna.
* **Nas fases ([Fases 1 e 2](Catalogo-de-Fases#parte-1-fases-de-tipagem)):** Os alunos classificam valores brutos (`RAW`) em caixas `Int`/`Float` (Fase 1) e depois experimentam todas as 6 famílias de tipos observando a largura proporcional de cada *slot* (Fase 2).
* **Fechamento rápido:** Projetar ou comentar por que `5.0` e `0.0` são rejeitados na caixa `Int` e como `FP8` (1 byte) e `double` (8 bytes) ocupam espaços visuais opostos.

### Bloco 2 — O Aperto da Memória e Overflow (25 min)
* **O que apresentar à turma:** Introduzir o conceito de orçamento rígido de memória: "agora os orbes já chegam tipados, mas todos juntos não cabem na Mochila — será preciso comprimir sem quebrar os números". Alertar que reduzir demais um inteiro tem um limite físico.
* **Nas fases ([Fases 3, 4 e 6](Catalogo-de-Fases#parte-2-fases-de-mochila)):** Na Fase 3, descobrem que reduzir `double` para `float` e `int` pequeno para `short` economiza bytes sem perda; na Fase 4, esbarram no *Overflow* de `50.000` em `short int`; na Fase 6, vivenciam o *Overflow* aritmético (`20.000 + 18.000 = 38.000`), precisando promover (*upcasting*) para `int` antes de somar.
* **Fechamento rápido:** Abrir o Inspecionador em um inteiro estourado para mostrar o bit de sinal invadido e fixar a faixa do `short int` (`-32.768` a `32.767`).

### Bloco 3 — Aritmética e Transformação (20 min)
* **O que apresentar à turma:** Explicar que operações matemáticas em programação também gerenciam tipos automaticamente e que a ordem das operações muda o resultado: "somar antes de converter pode salvar uma fração que seria cortada".
* **Nas fases ([Fases 5 e 7](Catalogo-de-Fases#parte-2-fases-de-mochila)):** Sem o Conversor na Fase 5, os estudantes usam a Calculadora para perceber a promoção implícita de tipos (`short + float -> float`). Na Fase 7, veem o truncamento ao converter `4.5` direto para `short` e descobrem que somar `4.5 + 3.5 = 8.0` permite converter depois sem perda.
* **Fechamento rápido:** Diferenciar *promoção implícita* (feita pela operação) de *casting explícito* (com risco de truncamento).

### Bloco 4 — Segredos do Ponto Flutuante (25 min)
* **O que apresentar à turma:** Mostrar que números reais em computação são aproximações finitas (Sinal, Expoente e Mantissa). Contextualizar os formatos compactos (`FP16` e `FP8`) usados hoje em Inteligência Artificial e computação gráfica para economizar memória, destacando que menos bits de expoente ou mantissa cobram um preço.
* **Nas fases ([Fases 8 a 12](Catalogo-de-Fases#parte-2-fases-de-mochila)):** Na Fase 8, observam o `float` arredondar `16.777.219.0` para `16.777.220.0` (limite de $2^{24}$); na Fase 9, veem `500.000` virar `Inf` em `FP16`; na Fase 10, presenciam `0.00008` colapsar para `0.0` (*Underflow*) em `FP8`; nas Fases 11 e 12, consolidam precisão, quantização em lote e absorção de mantissa (`16.777.216.0 + 1.0`).
* **Fechamento rápido:** Comparar no Inspecionador os triângulos dourados (mantissa) e hexágonos verdes (expoente), relacionando precisão ao tamanho da mantissa e alcance ao tamanho do expoente.

### Bloco 5 — Síntese: Declarando Tipos (15 min)
* **O que apresentar à turma:** Explicar que, ao programar de verdade, ninguém entrega os tipos prontos: o desenvolvedor é quem declara cada variável. Propor as duas últimas fases como um desafio de arquitetura de dados e encerrar conectando as ações visuais ao código Python/NumPy gerado pelo jogo.
* **Nas fases ([Fases 13 e 14](Catalogo-de-Fases#parte-3-fases-híbridas)):** Os alunos recebem apenas valores brutos (`RAW`) e precisam decidir o tipo ideal de cada um nas Estações de Tipagem para encaixar na Mochila sem desperdiçar bytes nem degradar os dados.
* **Fechamento final da aula:** Ao finalizar a Fase 14, orientar a turma a abrir o console **Ver Código (Python / NumPy)** na tela de conclusão (ou baixar `code_orbs_fases.py`), comentando como `short int`, `int`, `FP16`, `float` e `double` aparecem no código como `np.int16`, `np.int32`, `np.float16`, `np.float32` e `np.float64`.

## Ver também
* [[Guia Docente|Guia-Docente]]
* [[Catálogo de Fases|Catalogo-de-Fases]]
* [[Módulo de Autoria|Modulo-de-Autoria]]
