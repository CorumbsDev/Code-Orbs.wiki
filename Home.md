# Code Orbs

**Code Orbs** é um jogo educativo (*serious game*) de quebra-cabeça voltado ao ensino de **tipos de dados** e **representação física em memória** para estudantes do ensino básico e de períodos iniciais de Computação. Desenvolvido como Trabalho de Conclusão de Curso em Ciência da Computação na **UTFPR (Câmpus Campo Mourão)**, o projeto transforma o gerenciamento de memória em uma experiência tátil e visual antes de introduzir a sintaxe rígida de linguagens textuais.

| Ficha Técnica | Detalhes |
| :--- | :--- |
| **Autores** | Luiz Felipe Corumba Silva, Thaynoanhit Aguiar Barbosa Oliveira dos Santos |
| **Orientação** | Prof. Marco Aurélio Graciotto Silva (DACOM / UTFPR-CM) |
| **Motor** | Godot Engine 4.4 (GDScript, `gl_compatibility`) |
| **Plataformas** | Web (HTML5/WebAssembly via itch.io) e Desktop (Windows/Linux) |
| **Campanha Base** | 14 fases progressivas (3 modalidades) |
| **Recursos Pedagógicos** | Transpilador Python/NumPy, Módulo de Autoria (CSV e QR Code `COB1:`) |

## Motivação

No ensino introdutório de programação, as ferramentas tradicionais costumam cair em dois extremos:
* **Linguagens em blocos** (como o *Scratch*): evitam erros de sintaxe ao ensinar fluxo de controle (`if`/`else` e laços), mas ocultam o hardware, a tipagem forte e o espaço real que os dados ocupam na memória.
* **Programação textual direta** (como C): exige que o iniciante domine simultaneamente lógica, arquitetura de memória e regras gramaticais da linguagem.

O **Code Orbs** atua no meio desse caminho: isola laços de repetição, condicionais e ponteiros para focar exclusivamente em fazer o estudante enxergar e manipular fisicamente como os tipos numéricos se comportam dentro da memória RAM.

## Estrutura do Projeto

* **[[Mecânicas e Ferramentas|Mecanicas-e-Ferramentas]]**: Metáfora e Mapa Conceitual (*Orbes*, *Mochila* e *Bancada*), ferramentas de manipulação (*Conversor*, *Calculadora* e *Inspecionador Binário*) e transpilador para Python/NumPy.
* **[[Tipos de Dados e Orbes|Tipos-de-Dados-e-Orbes]]**: Pesos em bytes, codificação em complemento de dois, norma IEEE 754 e fenômenos de baixo nível (*Overflow*, *Underflow*, *Truncamento* e *Quantização*).
* **[[Catálogo de Fases|Catalogo-de-Fases]]**: Detalhamento completo das 14 fases da campanha base divididas em *Tipagem*, *Mochila* e *Híbrida*.
* **[[Módulo de Autoria|Modulo-de-Autoria]]**: Editor docente para criar e adaptar fases sem programar, com compartilhamento via CSV e Código QR.
* **[[Guia Docente|Guia-Docente]]**: Fundamentação pedagógica (*Kolb*, *Wing*, *Deterding et al.* e *scaffolding*) e orientações de mediação em sala.
* **[[Plano de Aula|Plano-de-Aula]]**: Roteiro prático de 100 minutos com contextualização para a turma e condução dos 5 blocos de fases.
