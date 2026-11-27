# Tipos de Dados e Orbes

Todo o desafio do **Code Orbs** gira em torno do equilíbrio (*trade-off*) entre economizar espaço na [[Mochila|Mecanicas-e-Ferramentas]] e preservar a fidelidade matemática dos valores. A unidade base de referência do jogo é uma palavra de **4 bytes** (1 *slot* padrão).

## Tabela de Famílias e Pesos Físicos

| Família | Tipo | Cor do Orbe | Peso em Memória | Ocupação no Slot | Comportamento no Jogo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Inteiros** | `short int` | Azul-claro | 2 bytes | 1/2 slot | Inteiro em complemento de 2 (faixa de `-32.768` a `32.767`). |
| **Inteiros** | `int` | Azul | 4 bytes | 1 slot | Inteiro padrão de 32 bits em complemento de 2. |
| **Ponto Flutuante** | `float` | Vermelho | 4 bytes | 1 slot | Precisão simples IEEE 754 (23 bits de mantissa; perde resolução acima de $2^{24}$). |
| **Precisão Dupla** | `double` | Rosa | 8 bytes | 2 slots | Precisão dupla IEEE 754; alta fidelidade ao custo de esgotar rapidamente a RAM. |
| **Meia Precisão** | `FP16` | Amarelo | 2 bytes | 1/2 slot | 5 bits de expoente e 10 de mantissa (teto em `65.504`); muito usado em IA e gráficos. |
| **Baixa Precisão** | `FP8` | Branco | 1 byte | 1/4 slot | Compactação extrema (4 bits de expoente e 3 de mantissa); sujeito a arredondamentos fortes e *underflow*. |
| **Estado Bruto** | `RAW` | Cinza | 0 bytes (não alocado) | — | Valor literal ainda sem tipo atribuído, usado nas fases de inferência e híbridas. |

## Fenômenos de Hardware Simulados

Durante o uso do Conversor e da Calculadora, o motor matemático do jogo reproduz fenômenos reais de baixo nível:

* **Overflow (Estouro de Capacidade):** Nos inteiros, ultrapassar o limite de bits provoca *wrap-around* em complemento de dois (invadindo o bit de sinal, como `38.000` virando `-27.536` em `short int`). No ponto flutuante, exceder o expoente máximo gera Infinito (`Inf`).
* **Underflow:** Em formatos compactos como `FP8`, valores muito próximos de zero (como `0.00008`) não conseguem ser representados pelos bits de expoente disponíveis e colapsam para `0.0` (*flush-to-zero*).
* **Truncamento:** Descarte forçado da parte fracionária ao converter um ponto flutuante com casas decimais ativas (ex: `4.5`) para um tipo inteiro (`4`).
* **Perda e Absorção de Mantissa:** Limitação da norma IEEE 754 em `float` (32 bits), onde inteiros ímpares acima de $2^{24}$ (`16.777.219.0`) são arredondados para o par mais próximo (`16.777.220.0`) e somas díspares (`16.777.216.0 + 1.0`) absorvem a unidade menor.

## Ver também
* [[Mecânicas e Ferramentas|Mecanicas-e-Ferramentas]]
* [[Catálogo de Fases|Catalogo-de-Fases]]
