# Módulo de Autoria (Criador de Fases)

Um desafio recorrente em jogos educativos é a rigidez da curva de dificuldade: muitas vezes o professor precisa adaptar os desafios ao ritmo da turma ou à ementa específica da disciplina. Para solucionar isso, o **Code Orbs** inclui um **Módulo de Autoria** integrado e dedicado ao docente.

## Parâmetros Configuráveis

Sem alterar uma única linha de código-fonte, o professor pode criar sequências completas do zero ou adaptar fases existentes configurando:

* **Modalidade da Fase:** Escolha entre Tipagem Direta (`TYPE_BOX`), Mochila (`MOCHILA`) ou Híbrida (`RAW_MOCHILA`).
* **Dimensionamento da Memória:** Capacidade total em bytes, organização de *slots* e dimensões da grade da Mochila.
* **Insumos Iniciais:** Seleção exata dos valores numéricos (tipados ou `RAW`) e dos tipos disponíveis na bancada (incluindo bits de expoente e mantissa para `FP8`/`FP16` quando aplicável).
* **Restrição de Ferramentas (*Scaffolding*):** Habilitar ou desabilitar individualmente o Conversor, o Inspecionador Binário e a Calculadora (inclusive limitando o número de usos), permitindo retirar apoios gradualmente conforme a turma ganha autonomia.
* **Contexto e Avaliação:** Edição do título, texto tutorial/enunciado exibido ao estudante e critérios de vitória e estrelas.

## Compartilhamento e Interoperabilidade

Para distribuir trilhas customizadas em sala de aula sem depender de servidores externos ou bancos de dados em nuvem, o editor oferece dois formatos de troca rápida:

* **Exportação/Importação via CSV:** Gera uma representação textual estruturada que pode ser copiada, salva ou editada em planilhas.
* **Código QR (`COB1:`):** Codifica a sequência customizada em um QR Code na tela do professor, permitindo que os alunos carreguem o desafio imediatamente via navegador ou dispositivo móvel.

> **Nota técnica:** A serialização via CSV e QR Code é projetada para ser enxuta e pode omitir metadados avançados (como regras específicas de estrelas ou listas muito extensas). Para fases altamente curadas, recomenda-se salvar a sequência no formato nativo de recursos do editor (`.tres`).

## Ver também
* [[Guia Docente e Plano de Aula|Guia-Docente]]
* [[Catálogo de Fases|Catalogo-de-Fases]]
