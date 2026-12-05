# Guia Docente

Este guia apresenta os fundamentos pedagógicos e as orientações de mediação para professores utilizarem o **Code Orbs** como laboratório de experimentação guiada em disciplinas introdutórias de programação e no ensino básico. Para a condução prática em sala, consulte o [[Plano de Aula|Plano-de-Aula]].

## Fundamentação Pedagógica

O desenho instrucional do **Code Orbs** articula três referenciais complementares para ensinar tipos de dados e representação em memória sem sobrecarregar o iniciante com sintaxe textual prematura:

### 1. Aprendizagem Experiencial (David Kolb)
Em vez de apresentar tabelas de bytes e regras de conversão apenas de forma expositiva, o jogo conduz o estudante pelos quatro estágios do ciclo experiencial de **Kolb**:
* **Experiência Concreta:** O aluno manipula diretamente os [[Orbes|Tipos-de-Dados-e-Orbes]], arrasta-os para caixas, testa o *Conversor* e combina valores na *Calculadora*.
* **Observação Reflexiva:** O ambiente devolve pistas visuais imediatas — falta de espaço na [[Mochila|Mecanicas-e-Ferramentas]], selos de degradação no orbe e a decomposição bit a bit no *Inspecionador Binário* (expondo por que `50.000` estoura em 16 bits ou por que `0.00008` colapsa para `0.0` em `FP8`).
* **Conceituação Abstrata:** A partir do fenômeno observado, o docente formaliza os conceitos subjacentes (complemento de dois, sinal/expoente/mantissa na norma IEEE 754, promoção implícita e declaração de tipos).
* **Experimentação Ativa:** Nas etapas seguintes e nas fases híbridas finais, o estudante aplica os critérios recém-construídos para tomar decisões autônomas sob orçamentos de memória cada vez mais restritos.

### 2. Pensamento Computacional (Jeannette Wing)
O jogo exercita pilares centrais do **Pensamento Computacional** antes mesmo de o aluno escrever código em C ou Python:
* **Abstração:** Isola temporariamente estruturas de controle (`if`, `while`), funções e ponteiros para focar exclusivamente na relação entre **valor**, **tipo**, **precisão** e **custo físico em bytes**.
* **Decomposição:** Diante de um conjunto de dados que excede a capacidade da Mochila, o estudante aprende a decompor o problema item a item — avaliando para cada número seu intervalo de grandeza, presença de fração e tolerância a erro.
* **Reconhecimento de Padrões e Generalização:** Ao repetir comparações entre tipos inteiros e ponto flutuante (Fases 1 a 12), o aluno consolida heurísticas de escolha que culminam na triagem livre de valores brutos (`RAW`) nas fases híbridas.

### 3. Gamificação e *Scaffolding* Pedagógico (Deterding et al.; Vygotsky)
A progressão das [[14 fases|Catalogo-de-Fases]] combina elementos lúdicos significativos (*meaningful gamification*) com retirada gradual de apoios (*scaffolding*):
* **Restrição como motor cognitivo:** A capacidade limitada da Mochila (inspirada no Problema da Mochila) torna o uso eficiente de memória uma condição concreta de vitória, e não apenas uma recomendação teórica.
* **Avaliação em três estrelas:** Separa *completar o objetivo* (1ª estrela), *eficiência de movimentos* (2ª estrela) e *fidelidade matemática sem degradações indesejadas* (3ª estrela), incentivando o refinamento da solução além do mínimo aceitável.
* **Retirada progressiva de andaimes:** Nas fases iniciais, o Conversor e o Inspecionador guiam a descoberta; em fases intermediárias e avançadas, ferramentas são restringidas (como desligar o Conversor na Fase 5 ou limitar usos da Calculadora) para estimular raciocínio prévio. Caso necessário, o professor pode ajustar esse *scaffolding* no [[Módulo de Autoria|Modulo-de-Autoria]].

## Mediação Docente e Uso Pedagógico do Erro

* **O erro como instrumento de descoberta:** *Overflow*, *underflow* e truncamento não devem ser tratados apenas como "erro de fase", mas como resultados físicos reprodutíveis. Sempre que um aviso surgir, incentive o estudante a abrir o **Inspecionador Binário** para observar quais bits mudaram (como a invasão do bit de sinal em inteiros ou os hexágonos de expoente todos em `1` gerando `Inf`).
* **Ponte para a programação textual:** Ao concluir a sequência, utilize o **Transpilador Python/NumPy** (`code_orbs_fases.py`) para mostrar que cada arraste e conversão feitos visualmente correspondem a instruções reais com `np.int16`, `np.int32`, `np.float16`, `np.float32` e `np.float64`.

## Ver também
* [[Plano de Aula|Plano-de-Aula]]
* [[Catálogo de Fases|Catalogo-de-Fases]]
* [[Mecânicas e Ferramentas|Mecanicas-e-Ferramentas]]
* [[Módulo de Autoria|Modulo-de-Autoria]]
