# Plano de Aula: Transição do Conceito Teórico para a Prática de Tipagem

## Informações Gerais
*   **Tema:** Introdução aos Tipos Primitivos de Dados e Categorização Numérica .
*   **Objetivo Pedagógico Central:** Realizar o salto cognitivo entre a matemática abstrata e a necessidade computacional de categorização de memória, garantindo a consolidação inicial da arquitetura de dados sem o peso da sintaxe.


---

## Fase 1

### Passo 1: A Exposição Teórica 
A aula não começa no jogo. O professor introduz o tema de maneira expositiva, demonstrando a diferença fundamental entre como normalmente enxergamos um número e como a máquina precisa "guardá-lo".

*   **Diferença computacional:** Mostrar para a turma os números `5` e `5.0`. O professor deve explicar que, na matemática, não há distinção real, mas para a arquitetura de um computador, eles possuem "formatos" (tipos) diferentes que determinam seu processamento e espaço fisíco que sera ocupará.
*   **"Caixa" correta:** Usar analogias visuais. Um número inteiro "quebrado" (decimal) não pode ser armazenado dentro de uma caixa projetada exclusivamente para inteiros.
*   **Transição:** Apresentar o *Code Orbs*. Explicar aos alunos que eles não precisarão escrever linhas de código agora, mas assumirão o papel do processador para categorizar informações em estado bruto.

### Passo 2: Configuração e Instruções para a Ferramenta 
O professor orienta os alunos a acessarem o Code Orbs e explica os parâmetros do desafio.

*   **Contextualização Textual:** O professor define o texto introdutório da fase, instruindo o aluno a observar a bancada e as caixas receptoras.
*   **Restrição e Simplificação:** O professor deixa claro que o objetivo é que os alunos observem os dados (Orbes) isoladamente antes de pensarem no peso ou limites do hardware, e em qual tipos devem ser colocados.
*   **Uso de Ferramentas:** Orientar os alunos a utilizarem o *Inspecionador de Orbes*. Eles devem verificar os valores iniciais (ex: `5`, `3.14`, `-10`, `0.99`) e tomar a decisão independentemente.

### Passo 3: Interação Prática e Descoberta Guiada (Code Orbs)
Os alunos executam o jogo de forma autônoma, e tentarao passar da primeira fase.

*   **Desafio Simples:** Os estudantes devem visualizar o Orbe bruto e tomar a decisão arquitetural: *Este valor é um Inteiro ou um Decimal?* Em seguida, devem arrastá-lo para a caixa correspondente, para ser introduzida na interface.
*   **Gamificação:** Como a recompensa de estrelas restringe o número máximo de movimentos a apenas 4 passos para a solução ideal, os alunos são forçados a não agir por "tentativa e erro" cega, mas sim planejar logicamente qual valor se alinha a qual tipo antes da ação física de *drag and drop*.
*   **Apoio:** O professor atua como um facilitador, circulando pelo laboratório e observando os alunos, em vez de assumir o centro da sala. Dúvidas devem ser direcionadas ao questionamentos
*   **Ajuda Continua:** O professor devera fazer esses acompanhamentos ao longo das fases para evitar que alguns alunos fiquem com duvidas ou para tras

## Fase 2

**Objetivo Pedagógico Central:** Levar o aluno a compreender que diferentes tipos de dados numéricos (`Short`, `Double`) não diferem apenas na capacidade de armazenar ou não casas decimais, mas possuem limites estritos de valores e consumos físicos de memória ditados pela arquitetura da máquina. O foco é introduzir a experimentação com a possibilidade da perca de precisão.

### Passo 4: Interação Prática e Descoberta Guiada
Após a primeira experiência do aluno com as mecânicas do jogo e o conceito visual básico de tipos. O aluno precisa categorizar valores e lidar com restrições e conversões mais reais.

*   **O Desafio:** Nesta fase, os estudantes encontram valores brutos mais desafiadores na bancada e percebem que a Mochila (representando a memória) reduziu seu tamanho crítico.
*   **Apresentação do 'Short' e do 'Double':** O professor introduz a ideia de limites. Se o aluno tentar colocar um valor bruto gigantesco ou excessivamente detalhado na mochila pequena, o jogo sinalizará falha, perca de precisão, ou incapacidade de armazenar tal valor. Aqui entram as ferramentas: o jogo disponibiliza conversores para `Short` e `Double`. 
*   **O Raciocínio de Otimização:** O estudante visualiza que um número como `10` cabe perfeitamente em um tipo `Short` (ocupando apenas 2 bytes), economizando o espaço necessário para alocar outros orbes na mochila. Se o aluno usar conversores para transformá-los em tipos desnecessariamente grandes (como `Double`), a mochila não comportará todos os orbes, o que afetera nas estrelas recebidas.
*   **Apoio e Mediação:** O professor sera um guia e ajudara com duvidas e poderá clarificar como: *"Por que transformar o valor 10 em um Double se a mochila não tem espaço e o valor não tem casas decimais?"*

---