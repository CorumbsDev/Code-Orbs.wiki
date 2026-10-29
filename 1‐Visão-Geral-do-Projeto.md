O **Code Orbs** é um jogo educativo desenvolvido na Godot Engine com integração em Python, criado como Trabalho de Conclusão de Curso em Ciência da Computação na UTFPR (Câmpus Campo Mourão) por Luiz Felipe Corumba Silva, Thaynoanhit Aguiar Barbosa Oliveira dos Santos e pelo professor Marco Aurélio Graciotto Silva. A ideia nasceu de um problema muito comum para quem dá aula ou começa a estudar programação: a dificuldade de manter o foco dos alunos com métodos tradicionais e o choque que acontece quando o estudante sai da lógica básica e dá de cara com a sintaxe rígida de linguagens como C.

Quando olhamos para as ferramentas usadas hoje em disciplinas introdutórias de computação, quase tudo cai em dois extremos. De um lado, plataformas em blocos como o Scratch são ótimas para ensinar fluxo de controle (`if/else`, laços de repetição) sem erros de digitação, mas escondem completamente o hardware, a tipagem forte e o espaço que as variáveis ocupam na memória. Do outro lado, colocar o calouro para programar direto em texto exige que ele entenda lógica, arquitetura de memória e regras gramaticais da linguagem ao mesmo tempo.

O Code Orbs entra exatamente no meio desse caminho. Nós deixamos de lado os laços de repetição, condicionais e ponteiros para focar em uma única coisa: fazer o aluno enxergar e manipular fisicamente como os dados e os tipos de variáveis funcionam dentro da memória do computador antes de se preocupar com código escrito.

---

## A Metáfora do Jogo: Bancada, Orbes e Mochila

Em vez de apresentar tipos de dados apenas como palavras reservadas na tela, o jogo transforma o gerenciamento de memória em algo tátil e visual. Toda a partida acontece em uma tela dividida em três elementos que conversam entre si: os **Orbes**, a **Bancada** e a **Mochila**.

Os **Orbes** são esferas coloridas que dão corpo aos valores. Cada cor representa um tipo de dado diferente, e esse tipo define o "peso" físico daquele orbe, ou seja, quantos espaços ele vai ocupar quando for guardado, representando quantos bytes consome na memória. Já a **Mochila** faz o papel da memória RAM do computador. Ela é uma grade com um limite rígido de espaços (*slots* de bytes), o que obriga o jogador a pensar bem antes de sair guardando qualquer coisa: se você tentar colocar dados pesados demais ali dentro, o espaço simplesmente acaba e sobram orbes na bancada.

Para resolver esse aperto, o jogador usa a **Bancada**, que é a mesa de trabalho onde ficam três ferramentas principais. A primeira é o **Conversor**, que permite mudar o tipo de um orbe para encolher ou aumentar seu tamanho em bytes, assumindo o risco de perder casas decimais ou estourar o limite do número. A segunda é a **Calculadora**, usada para somar ou subtrair orbes e ver na prática como o computador decide o tipo do resultado, contando com usos limitados para proporcionar um nível de desafio maior. Por fim, temos o **Inspecionador Binário**, uma espécie de raio-X que abre o orbe e mostra os bits lá dentro.

---

## Os Tipos de Dados e os Limites da Máquina

Todo o desafio do jogo gira em torno do equilíbrio entre economizar espaço na Mochila e manter a precisão matemática do número. Ao manipular os diferentes tipos de orbes, o estudante acaba esbarrando nos mesmos problemas físicos que um processador enfrenta no mundo real:

| Família de Orbes | Tipos Disponíveis | Espaço na Mochila | O que acontece na prática durante o jogo |
| :--- | :--- | :--- | :--- |
| **Inteiros** | `short int` e `int` | 2 Bytes e 4 Bytes | Guardam números inteiros usando complemento de 2. Se o valor ultrapassar os bits disponíveis, ocorre **Overflow**. |
| **Ponto Flutuante Padrão** | `float` | 4 Bytes | Guarda números de ponto flutuante seguindo o padrão IEEE 754 de precisão simples. |
| **Precisão Dupla** | `double` | 8 Bytes | Assim como o `float`, guarda números de ponto flutuante, mas segue o padrão IEEE 754 de precisão dupla. Armazena números maiores com alta fidelidade, porém ocupa o dobro do espaço. |
| **Meia e Baixa Precisão** | `FP16` e `FP8` | 2 Bytes e 1 Byte | Formatos muito usados hoje em Inteligência Artificial e placas de vídeo. Economizam muito espaço na Mochila, mas forçam o aluno a lidar com arredondamentos fortes e *Underflow*, além de permitirem personalizar a proporção de bits. |

---

## Base Pedagógica e Progressão das Fases

A base pedagógica do Code Orbs junta três ideias: o aprendizado pela experiência prática de **Kolb** (ao aprender errando, testando conversões e vendo o orbe estourar), o pensamento computacional de **Wing** (em decompor o problema e abstrair a sintaxe no começo) e a gamificação de **Deterding** (dando retorno visual imediato e limitando recursos para criar um bom quebra-cabeça).

Para o aluno não se sentir perdido, o jogo segue uma [[trilha linear de fases|3-Plano-de-aula-para-o-Code-Obs]] que vai subindo o nível aos poucos — possuindo uma sequência base completa que também pode ser modificada pelo professor:
* No começo, os desafios são de **Alocação Direta**, usando as [[Fases de Tipagem (Fases 1 e 2)|2-Code-Orbs:-Guia-das-Atividades-Fases#parte-1-fases-de-tipagem]]: o jogador recebe orbes "brutos" (apenas o valor, sem tipo definido) e precisa descobrir em qual caixa de tipagem eles devem entrar.
* Depois, entram os desafios de **Otimização de Memória**, usando as [[Fases de Mochila (Fases 3 a 12)|3-Code-Orbs:-Guia-das-Atividades-Fases#parte-2-fases-de-mochila]]: inspiradas no clássico Problema da Mochila (*Knapsack Problem*), o aluno recebe orbes já tipados e precisa analisar os bits, calcular e converter tipos para fazer tudo caber na RAM sem corromper os dados.
* Por último, vêm os **Desafios Híbridos**, usando as [[Fases Híbridas (Fases 13 e 14)|3-Code-Orbs:-Guia-das-Atividades-Fases#parte-3-fases-hibridas]]: elas misturam os dois modos anteriores, exigindo que o aluno defina o tipo de cada orbe bruto do zero enquanto gerencia o espaço da mochila no limite.

Para entender como aplicar esses conceitos em sala de aula, consulte também o nosso [[Guia das Atividades|2‐Code-Orbs:-Guia-das-Atividades-Fases]].

---

## O Criador de Fases

Um dos desafios encontrados em jogos educativos é a curva rígida de dificuldade: muitas vezes o professor passa a atividade, mas não consegue ajustar o nível caso a turma tenha mais dificuldade ou caso a ementa da disciplina seja diferente. Para resolver isso, o Code Orbs possui um **Módulo de Autoria** exclusivo para o professor.

Nesse editor integrado, o professor é capaz de adaptar o *level design* para a sua aula sem precisar mexer em nenhuma linha de código do projeto. Ele pode criar sequências inteiras do zero, escrever o texto de contextualização ou enunciado que aparece no início da fase, definir quantos bytes e slots a Mochila terá e escolher exatamente quais orbes e números vão aparecer na bancada.

Além disso, o professor pode ligar ou desligar ferramentas específicas em cada fase — por exemplo, travar o Conversor para obrigar a turma a resolver um problema usando apenas a Calculadora com 1 único uso (como na [[Fase 5|3-Plano-de-aula-para-o-Code-Obs#fase-5-conversao-pela-adicao]]), ou liberar o Inspecionador quando quiser explicar bits de expoente e mantissa (como nas [[Fases 8 a 11|3-Plano-de-aula-para-o-Code-Obs#fase-8-a-ilusao-do-float]]). Isso permite criar uma escada pedagógica customizável sob medida, retirando as "rodinhas de apoio" conforme a turma ganha confiança.