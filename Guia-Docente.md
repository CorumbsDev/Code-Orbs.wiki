# Guia Docente e Plano de Aula

Este guia apoia professores na utilização das [[14 fases do Code Orbs|Catalogo-de-Fases]] como um laboratório de experimentação guiada em disciplinas introdutórias de programação e ensino básico.

## Fundamentação Pedagógica

O modelo de aprendizagem do jogo combina três pilares teóricos:
1. **Aprendizagem Experiencial (Kolb):** O estudante constrói o conhecimento por tentativa e erro controlado, testando conversões e observando o efeito físico imediato na memória.
2. **Pensamento Computacional (Wing):** Emprega *abstração* (isolando a sintaxe da linguagem nas fases iniciais) e *decomposição* (analisando tamanho em bytes e estrutura de bits antes de alocar).
3. **Gamificação (Deterding et al.):** Utiliza restrição de recursos, sistema de estrelas, conquistas pedagógicas e retorno visual imediato para engajar na resolução de problemas.

## Lendo o Mapa Conceitual em Sala

Antes de iniciar as fases, recomenda-se apresentar o **Mapa Conceitual** do jogo explicando os três núcleos de cores:
* **Núcleo Laranja (Orbes e Identidade):** Cada orbe tem valor, tipo e cor (tons frios para inteiros — Azul `int`, Azul-claro `short int`; e Vermelho `float`, Rosa `double`, Amarelo `FP16` e Branco `FP8` para ponto flutuante).
* **Núcleo Azul (Mochila e Hardware):** Representa a memória física em bytes dividida em *slots* (de 1/4 de slot no `FP8` até 2 slots no `double`).
* **Núcleo Verde (Bancada e Ferramentas):** Reúne o Inspecionador, o Conversor e a Calculadora para transformar dados e revelar erros de precisão.

## Roteiro de Aula Sugerido (100 minutos)

| Bloco da Aula | Tempo | Fases Aplicadas | Foco da Mediação do Professor |
| :--- | :--- | :--- | :--- |
| **1. Quebra-Gelo: O que é um Tipo?** | 15 min | [[Fase 1 e Fase 2|Catalogo-de-Fases#parte-1-fases-de-tipagem]] | Discutir por que `5 != 5.0` no computador e por que `0.0` ocupa memória física e exige tipo. |
| **2. O Aperto da Memória e Overflow** | 25 min | [[Fases 3, 4 e 6|Catalogo-de-Fases#parte-2-fases-de-mochila]] | Mostrar bits zerados ociosos no Inspecionador e explicar o teto de `32.767` em 16 bits (`short int`). |
| **3. Aritmética e Transformação** | 20 min | [[Fases 5 e 7|Catalogo-de-Fases#parte-2-fases-de-mochila]] | Explicar promoção implícita na Calculadora e a diferença entre truncar frações ativas e somar decimais antes da conversão. |
| **4. Segredos do Ponto Flutuante** | 25 min | [[Fases 8 a 12|Catalogo-de-Fases#parte-2-fases-de-mochila]] | Demonstrar Sinal/Expoente/Mantissa, o limite de $2^{24}$ no `float` e *Underflow* em `FP8`. |
| **5. Síntese: Declarando Tipos** | 15 min | [[Fases 13 e 14|Catalogo-de-Fases#parte-3-fases-hibridas]] | Conectar a escolha das Estações de Tipagem com a declaração real de tipos em C e Python/NumPy. |

## Ver também
* [[Catálogo de Fases|Catalogo-de-Fases]]
* [[Módulo de Autoria|Modulo-de-Autoria]]
