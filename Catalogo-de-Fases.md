# Catálogo de Fases

Esta página documenta as **14 fases** da campanha base do **Code Orbs**, organizadas entre as modalidades *Tipagem*, *Mochila* e *Híbrida*. Consulte [[Tipos de Dados e Orbes|Tipos-de-Dados-e-Orbes]] para a tabela de pesos em bytes.

## Tabela Resumo da Campanha

| Fase | Nome da Fase | Modalidade | Limite / Mochila | Insumos na Bancada | Ferramentas Ativas |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | Ponto de Partida Inicial | Tipagem | 2 ints e 4 floats | `5`, `-18`, `5.0`, `0.25`, `0.0`, `10.5` | Caixas (`int`/`float`) + Inspecionador |
| **2** | Tipos de Dados | Tipagem | 1 orbe por tipo | `5`, `-18`, `5.0`, `0.25`, `0.0`, `10.5` | 6 Caixas (`short`, `int`, `float`, `double`, `FP16`, `FP8`) |
| **3** | Está Apertado | Mochila | 8 bytes | `10` (short), `5` (int), `8.5` (double) | Inspecionador + Conversor (`short`, `int`, `float`, `double`) |
| **4** | Agora Explodiu | Mochila | 8 bytes | `15.000` (int), `32.000` (int), `50.000` (int) | Inspecionador + Conversor (`short`, `int`) |
| **5** | Conversão pela Adição | Mochila | 8 bytes | `100` (short), `0.25` (float), `10.5` (double/float) | Calculadora (1 uso) + Inspecionador |
| **6** | A Soma Explosiva | Mochila | 6 bytes | `20.000` (short), `18.000` (short), `5.000` (short) | Calculadora + Inspecionador + Conversor (`short`, `int`) |
| **7** | O Corte Seco | Mochila | 6 bytes | `4.5` (float), `3.5` (float), `2.25` (double) | Calculadora + Inspecionador + Conversor |
| **8** | A Ilusão do Float | Mochila | 12 bytes | `16.777.219.0` (double), `1.024.5` (double) | Inspecionador + Conversor (`float`, `double`) |
| **9** | Espremendo a Mantissa | Mochila | 8 bytes | `3.1415926` (float), `2.7182818` (float), `500.000.0` (float) | Inspecionador + Conversor (`FP16`, `float`) |
| **10** | O Abismo do Underflow | Mochila | 5 bytes | `1.5`, `2.25`, `0.5`, `0.00008` (todos `FP16`) | Inspecionador + Conversor (`FP8`, `FP16`) |
| **11** | Quantização em Lote | Mochila | 7 bytes | `1.25`, `3.5`, `3.33333`, `120.0`, `1000.0` (todos `float`) | Inspecionador + Conversor (`FP8`, `FP16`, `short`, `float`) |
| **12** | O Mestre dos Dados | Mochila | 15 bytes | `30k` (short), `10k` (short), `16.777.216.0` (float), `1.0` (float), `0.0005` (double), `1.5` (double) | Arsenal Completo |
| **13** | Primeira Declaração | Híbrida | 10 bytes | `15`, `-300`, `4.5`, `0.5` (`RAW`) | Estações (`short`, `int`, `FP16`, `float`, `double`) |
| **14** | O Arquiteto de Sistema | Híbrida | 13 bytes | `12`, `-40.000`, `0.25`, `0.00008`, `3.1415926` (`RAW`) | Todas as 6 Estações de Tipagem |

---

## Parte 1: Fases de Tipagem

### Fase 1: Ponto de Partida Inicial
O aluno vê 6 orbes na bancada (`5`, `-18`, `5.0`, `0.25`, `0.0` e `10.5`) e duas caixas coletoras à esquerda: `Int` (2 espaços) e `Float` (4 espaços). Tentar colocar `5.0` ou `0.0` na caixa `Int` sinaliza falha de conversão, evidenciando que a parte decimal altera a estrutura binária e que até `0.0` ocupa espaço e exige tipo.
* **Modalidade:** `TYPE_BOX` | **Limite:** 2 Int e 4 Float
* **Mediação:** Ressaltar a diferença estrutural entre `5` e `5.0` e o peso físico do `0.0`.

### Fase 2: Tipos de Dados
Com os mesmos 6 valores da Fase 1, a tela apresenta 6 caixas distintas (`short int`, `int`, `FP8`, `FP16`, `float`, `double`) com limite de 1 orbe por caixa, obrigando o estudante a explorar todas as famílias numéricas e observar suas proporções visuais nos *slots*.
* **Modalidade:** `TYPE_BOX` | **Limite:** 1 orbe por tipo
* **Mediação:** Provocar a turma sobre o motivo de a computação manter tantas variações para armazenar números.

---

## Parte 2: Fases de Mochila

### Fase 3: Está Apertado
Na mochila de 8 bytes, os insumos iniciais (`10` short, `5` int e `8.5` double) somam 14 bytes e não cabem juntos. O aluno usa o Inspecionador para visualizar bits zerados ociosos e o Conversor para fazer *downcasting* seguro de `5` (`int` -> `short`) e `8.5` (`double` -> `float`), sem truncar a parte decimal.
* **Mochila:** 8 bytes | **Solução ótima (3 estrelas):** `10_s, 5_s, 8.5_f`

### Fase 4: Agora Explodiu
Três orbes `int` (`15.000`, `32.000` e `50.000`) somam 12 bytes para uma mochila de 8 bytes. Ao tentar reduzir `50.000` para `short int`, ocorre *Overflow* por exceder o limite de 16 bits (`32.767`), ensinando que apenas `15.000` e `32.000` podem ser comprimidos.
* **Mochila:** 8 bytes | **Solução ótima (3 estrelas):** `15000_s, 32000_s, 50000_i`

### Fase 5: Conversão pela Adição
Com o Conversor desligado e apenas 1 uso da Calculadora, o estudante soma tipos distintos (`100` short, `0.25` float e `10.5` double/float) para descobrir na prática a promoção implícita de tipos e encaixar o resultado no espaço da mochila.
* **Mochila:** 8 bytes (ou 10 bytes com `double`) | **Solução ótima:** `100.25_f, 10.5_f` (8B) ou `100_s, 10.75_d` (10B)

### Fase 6: A Soma Explosiva (Overflow Aritmético)
Somar `20.000` e `18.000` diretamente como `short int` estoura o limite de 2 bytes (`38.000 > 32.767`). O estudante precisa promover preventivamente para `int` (*upcasting*) antes de usar a Calculadora, encaixando `38.000` (`int`, 4B) + `5.000` (`short`, 2B) = 6 bytes.
* **Mochila:** 6 bytes | **Solução ótima (3 estrelas):** `38000_i, 5000_s`

### Fase 7: O Corte Seco
Converter `4.5` ou `3.5` diretamente para `short int` causa truncamento e perda de precisão. Somando ambos primeiro na Calculadora obtém-se `8.0` (inteiro exato), permitindo a conversão limpa para `short int` (2B) somada ao `2.25` em `float` (4B).
* **Mochila:** 6 bytes | **Solução ótima (3 estrelas):** `8_s, 2.25_f`

### Fase 8: A Ilusão do Float
Dois `double` (`16.777.219.0` e `1.024.5`) somam 16 bytes para 12 bytes disponíveis. Converter `16.777.219.0` para `float` provoca perda de precisão na mantissa (virando `16.777.220.0`), demonstrando o limite dos 23 bits acima de $2^{24}$. Logo, apenas `1.024.5` deve descer para `float`.
* **Mochila:** 12 bytes | **Solução ótima (3 estrelas):** `16777219.0_d, 1024.5_f`

### Fase 9: Espremendo a Mantissa (FP16)
Três `float` (`3.1415926`, `2.7182818` e `500.000.0`) precisam caber em 8 bytes. `500.000.0` estoura para `Inf` em `FP16` (teto de `65.504`), enquanto $\pi$ e $e$ sofrem arredondamento aceitável dentro da tolerância da fase (0,1%).
* **Mochila:** 8 bytes | **Solução ótima (3 estrelas):** `3.1415926_fp16, 2.7182818_fp16, 500000.0_f`

### Fase 10: O Abismo do Underflow
Quatro orbes `FP16` (`1.5`, `2.25`, `0.5` e `0.00008`) somam 8 bytes para 5 bytes de RAM. Converter `0.00008` para `FP8` (1B) causa *Underflow* (`0.0`), exigindo mantê-lo em `FP16` (2B) e comprimir os outros três para `FP8`.
* **Mochila:** 5 bytes | **Solução ótima (3 estrelas):** `1.5_fp8, 2.25_fp8, 0.5_fp8, 0.00008_fp16`

### Fase 11: Quantização em Lote
Cinco `float` (20 bytes) devem ser comprimidos em 7 bytes. `1.25`, `3.5` e `120.0` têm representação exata em `FP8` (1B cada); `3.33333` exige `FP16` (2B) para não deformar em `3.5`; e `1000.0` (que estouraria o teto `448` do `FP8`) encaixa em `short int` ou `FP16` (2B).
* **Mochila:** 7 bytes | **Solução ótima (3 estrelas):** `1.25_fp8, 3.5_fp8, 3.33333_fp16, 120.0_fp8, 1000.0_s`

### Fase 12: O Mestre dos Dados
Desafio síntese com todas as ferramentas ativas. Requer promover `30.000 + 10.000` para `int` (4B, evitando *overflow*), promover `16.777.216.0 + 1.0` para `double` (8B, evitando absorção de mantissa), reduzir `0.0005` para `FP16` (2B, evitando *underflow*) e `1.5` para `FP8` (1B), fechando 15 bytes exatos.
* **Mochila:** 15 bytes | **Metas obrigatórias:** `40000, 16777217, 0.0005, 1.5`

---

## Parte 3: Fases Híbridas

### Fase 13: Primeira Declaração
Quatro valores brutos (`15`, `-300`, `4.5` e `0.5`) precisam ser tipados nas Estações e alocados em 10 bytes. Declarar tudo como `int` e `float` consome 16 bytes e trava a mochila, levando o estudante a escolher `short int` (2B) para os inteiros e combinar `float` (4B) e `FP16` (2B) para os decimais.
* **Modalidade:** `RAW_MOCHILA` | **Mochila:** 10 bytes | **Solução ótima:** `15_s, -300_s, 4.5_f, 0.5_fp16`

### Fase 14: O Arquiteto de Sistema
Triagem definitiva de 5 valores brutos (`12`, `-40.000`, `0.25`, `0.00008` e `3.1415926`) em 13 bytes usando 5 tipos distintos sem desperdício: `12` (`short int`, 2B), `-40.000` (`int`, 4B), `0.25` (`FP8`, 1B), `0.00008` (`FP16`, 2B) e `3.1415926` (`float`, 4B).
* **Modalidade:** `RAW_MOCHILA` | **Mochila:** 13 bytes | **Solução ótima:** `12_s, -40000_i, 0.25_fp8, 0.00008_fp16, 3.1415926_f`

## Ver também
* [[Guia Docente|Guia-Docente]]
* [[Plano de Aula|Plano-de-Aula]]
* [[Módulo de Autoria|Modulo-de-Autoria]]
