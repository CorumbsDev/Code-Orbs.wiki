# Base Pedagógica
O **Code Orbs** foi mentalizado para ser uma ferramenta pratica de apoio de ensino de programação basica, atuando como vizualização de conceitos abstratos como a memoria e os tipos de dados.

Em sala de aula, recomenda-se o uso deste jogo após uma introdução teorica dos conceitos pelo professor. em vez de subtituir a explicação, code orbs é uma representaçao metaforica dos fundamentos das variaveis, tipos de dados e alocação de memoria. O desing do jogo foi feito para ser gradual, visando a grande diferença entre salas de aula, e evitar qualquer tipo de sobrecarga cognitiva, mas mantendo o rigor técnico do ensino superior

## Tipos de Fases
O jogo possui tres tipos de atividades/fases focadas na evoluçao gradual do entendimento do aluno

1. **Tipagem**:Foco maior em reconhecer e classificar os valores em seus apropiados tipos de dados

2. **Mochila**: Foco em experimentar o gerenciamento da memoria

3 **Mochila + Tipagem**: Um desafio hibrido e final de otimizar o uso de memoria da mochila com possibilidade de manipulação matematica, onde o aluno devera se capaz de categoriar e resolver problemas analogos ao classico problema de knapsack

Uma explicação mais detalhada de cada fase:

## Fase: Tipagem
O Objetivo na fase de tipagem, é puramente focar nas diferenças dos tipos de dados e os valores apropiados
### visao do estudante
* **Objetivo:** Você receberá valores brutos (números puros) na sua bancada. Sua missão é analisá-los e arrastá-los para a caixa de classificação correta (Inteiros ou Decimais).


* **Ferramentas:** O jogador tem acesso ao "Inspecionador" para analisar o interior do Orbe.


* **Desafio:** A Mochila não é usada aqui. O foco é otimizar seus movimentos mentais e evitar tentativas cegas.



### Visão do Professor (Como Configurar)

* **Texto Tutorial:** Sugere-se títulos introdutórios (ex: "O Mundo dos Orbes") para guiar o aluno a focar apenas em classificar os valores corretamente.


* **Layout da Fase:** Desative a Mochila (0 slots) e disponibilize slots apenas na Bancada.


* **Tamanho do Slot:** Configure como **4 bytes por slot**, trazendo a ideia computacional de uma "palavra" (word), simplificando a visualização inicial.


* **Insumos:** Insira valores brutos iniciais variados na bancada (ex: `5`, `-10`, `3.14`).


* **Critério de Estrelas:** Limite o número máximo de movimentos para forçar o raciocínio lógico antes da ação.



---

## Fase: Mochila (Gerenciamento de Espaço)

Esta fase tangibiliza o "peso" da informação. O aluno descobre que variáveis físicas ocupam espaços reais e limitados na memória.

### Visão do Estudante (Como Jogar)

* **Objetivo:** A mochila (que simula a Memória RAM) possui um tamanho restrito. Você receberá Orbes coloridos já tipados (com peso físico definido) e precisará organizá-los lá dentro sem ultrapassar o limite.


* **Desafio:** Perceber visualmente que tipos diferentes ocupam espaços diferentes (ex: um Orbe *Double* rosa ocupa muito mais espaço que um *Short Int* azul).


* **Consequências:** Se você tentar forçar um orbe em um espaço menor que o seu peso, ele não caberá.



### Visão do Professor (Como Configurar)

* **Texto Tutorial:** Títulos como "Limite de Bagagem" são ideais. Use o corpo do texto para explicar que a memória não é infinita.


* **Layout da Fase:** Ative a Mochila estipulando seu limite rígido (ex: 12 slots).


* **Tamanho do Slot:** Configure como **1 byte por slot**. Isso permite uma visualização granular e exata do preenchimento da memória.


* **Insumos:** Disponibilize Orbes **já tipados** na bancada (ex: 1 *Double* de 8 bytes e 1 *Int* de 4 bytes).


* **Critério de Estrelas:** A melhor solução se baseia no preenchimento perfeito dos slots sem deixar lacunas desnecessárias.



---

## Fase: Mochila + Tipagem (Híbrida)

O auge do aprendizado. O aluno precisa lidar simultaneamente com a conversão de dados, otimização de espaço e cálculos precisos.

### Visão do Estudante (Como Jogar)

* **Objetivo:** Você receberá dados brutos grandes e decimais, mas o espaço na mochila será crítico. É preciso transformar a informação para guardá-la.


* **Ferramentas Avançadas:** Utilize o **Conversor** para alterar os valores originais para formatos mais leves (*Short*, *FP8*, *FP16*, *Float*) e a **Calculadora** para operações aritméticas.


* **Riscos:** Ao comprimir números grandes para tipos pequenos demais, você causará um **Overflow** (Estouro de limite) ou **Underflow**. Ao alterar bits e proporções, sofrerá com erros de precisão na manipulação da **mantissa**.



### Visão do Professor (Como Configurar)

* **Texto Tutorial:** Foque em temas de otimização de sistemas ("A Arte de Comprimir", "Mestre dos Dados"). Alerte o aluno sobre os riscos de precisão.


* **Ferramentas:** Libere o uso dos conversores (Float, Double, Short, FP8, FP16), além da ferramenta de inspecionar/customizar orbes e da Calculadora.


* **Tamanho do Slot:** Pode variar. Para testes de compressão extrema, use 1 byte por slot. Para operações complexas agregadas, volte para 4 bytes (1 palavra).


* **Insumos:** Forneça apenas valores soltos e brutos (ex: `100000`, `2.5`).


* **Critério de Estrelas:** A melhor solução avaliará a capacidade do aluno de guardar os dados com o menor consumo de bytes possível (ex: convertendo um número bruto viável em *FP8*) sem causar erros de *overflow*.