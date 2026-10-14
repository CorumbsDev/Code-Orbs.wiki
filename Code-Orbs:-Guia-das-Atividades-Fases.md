# Base Pedagógica
O Code Orbs foi idealizado para ser uma ferramenta prática de apoio ao ensino de programação básica, atuando na visualização de conceitos abstratos, como o funcionamento da memória e as propriedades dos tipos de dados computacionais.

Em sala de aula, recomenda-se a utilização deste jogo após a introdução teórica dos conceitos pelo professor. Em vez de substituir a explicação expositiva, o Code Orbs atua como uma representação metafórica dos fundamentos de variáveis, tipos de dados e alocação. O design do jogo foi estruturado de forma gradual para acomodar a heterogeneidade das turmas e evitar a sobrecarga cognitiva, mantendo o rigor técnico exigido no ensino superior.

---
## Tipos de Fases e Progressão
O jogo possui tres tipos de atividades/fases focadas na evoluçao gradual do entendimento do aluno

1. **Tipagem**: Foco na capacidade de reconhecer e classificar valores brutos em seus tipos de dados apropriados.

2. **Mochila**: Foco na experimentação espacial e no gerenciamento físico da memória

3. **Mochila + Tipagem**: Desafio final de otimização de memória aliado à manipulação matemática, exigindo que o aluno categorize e resolva problemas análogos ao clássico Problema da Mochila (Knapsack Problem).

---
# Detalhamento das Fases

## Nível 1: Tipagem 

O objetivo primário desta fase é focar puramente nas diferenças entre os tipos de dados e os valores numéricos apropriados para cada um, sem introduzir restrições rigorosas de espaço físico.
### Visão do Estudante:
* **Objetivo:** O aluno receberá valores brutos (números puros) em sua bancada. A missão é analisá-los e arrastá-los para a caixa de classificação correta (ex: Inteiros ou Decimais), demonstrando a capacidade de associar conceitos matemáticos a categorias computacionais.

* **Desafio:** A Mochila não é utilizada nesta etapa. O foco é testar e reafirmar os conceitos básicos previamente apresentados em sala, consolidando a capacidade de relacionar os valores numéricos com suas tipagens adequadas.

### Visão do Professor (Configuração)

* **Texto Tutorial:** Definição de títulos introdutórios (ex: "O Mundo dos Orbes") e inclusão de um texto descritivo formulado pelo professor para guiar o foco do aluno.


* **Layout da Fase:** Seleção das caixas de tipos de dados que serão exigidas e da quantidade de espaços (slots) necessários na bancada.


* **Tamanho do Slot:** Configure como **4 bytes por slot**, trazendo a ideia computacional de uma "palavra" (word), simplificando a visualização inicial.


* **Insumos:** Inserção de valores brutos iniciais variados diretamente na bancada (ex: 5, -10, 3.14).


* **Critério de Estrelas:** Limitação do número máximo de movimentos para forçar o planejamento lógico antes da ação física, impulsionando a gamificação e a busca pela execução perfeita.


---

## Fase: Mochila 
Esta fase introduz a representação do "peso" da informação, simulando o comportamento da memória do computador. O aluno descobre na prática que variáveis ocupam espaços físicos reais e limitados.

### Visão do Estudante:

* **Objetivo:** A mochila possui um limite restrito de armazenamento. O aluno receberá Orbes coloridos já tipados (com pesos físicos predefinidos) e precisará organizá-los em seu interior sem ultrapassar a capacidade máxima, podendo experimentar diferentes arranjos lógicos para o mesmo problema.

* **Desafio:** Perceber visualmente que tipos distintos exigem espaços diferentes, sendo necessário calcular mentalmente os arranjos possíveis para alocar todos os valores solicitados.

* **Consequências:** Forçar um orbe em um espaço menor que o seu peso resultará em falha física no encaixe. Caso o aluno tome ações que resultem em perda de precisão do valor original, será punido com a dedução de estrelas.


### Visão do Professor (Como Configurar)

* **Layout da Fase:** Definição de um limite rígido e exato para a capacidade total da mochila (ex: 12 slots).

* **Tamanho do Slot:** Escolha da métrica de visualização entre **1 byte por slot** (permitindo uma análise granular e exata do preenchimento da memória) ou **4 bytes por slot** (representação focada no conceito de "palavra", sendo necessário orientar o aluno sobre essa abstração em sala de aula).

* **Critério de Estrelas:** AA avaliação da melhor solução baseia-se no preenchimento otimizado dos slots (sem deixar lacunas desnecessárias) aliado ao menor número de movimentos possíveis.



---

## Fase: Mochila + Tipagem (Híbrida)

Representa o desafio cognitivo mais complexo do Code Orbs, unindo a categorização à resolução estruturada do Knapsack Problem. O aluno precisa gerenciar simultaneamente a conversão de dados, cálculos matemáticos e a otimização de arquitetura.

### Visão do Estudante:

* **Objetivo:** Com um espaço crítico na mochila, o aluno recebe dados numéricos amplos e decimais. É necessário diferenciá-los, experimentar tipagens adequadas e organizar a compressão da informação para que caiba no hardware restrito.


* **Ferramentas Avançadas:** Uso do Conversor para transmutar valores originais para formatos computacionais mais leves (Short, FP8, FP16, Float) e da Calculadora para manipulações aritméticas na bancada.


* **Riscos e Consequências:** Comprimir grandes números em tipos de baixa capacidade causará falhas severas como **Overflow** ou **Underflow**. Alterações errôneas nas proporções binárias resultarão em erros de precisão e manipulação da **mantissa**, impactando negativamente na recompensa de desempenho.



### Visão do Professor (Como Configurar)

* **Ferramentas:** O docente possui liberdade para selecionar quais ferramentas de apoio estarão disponíveis: Conversores específicos de dados, o Inspecionador Binário e a Calculadora. Essa modularidade permite que o professor ajuste o nível de profundidade mecânica exigido do aluno.

* **Insumos:** Fornecimento de dados numéricos em estado puramente bruto na bancada (ex: 100000, 2.5).


* **Critério de Estrelas:** A pontuação máxima avalia a capacidade do aluno de guardar as informações consumindo o menor consumo de bytes possível (ex: identificando que um valor bruto pode ser alocado de forma segura como FP8) sem provocar erros estruturais como o overflow.