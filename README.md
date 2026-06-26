# TSP Genetic Algorithm

Este repositório contém uma implementação de um Algoritmo Genético em Java para resolver o clássico Problema do Caixeiro Viajante (TSP - Traveling Salesperson Problem). O objetivo do programa é encontrar a rota mais curta possível que visite um conjunto de cidades exatas uma vez e retorne ao ponto de partida.

## Características do Projeto
- **Linguagem:** Java
- **Abordagem:** Algoritmo Genético
- **Representação do Cromossomo:** Permutação de cidades (evitando visitas repetidas à mesma cidade)
- **Base de Dados:** Coordenadas cartesianas reais das capitais brasileiras (arquivo `cidades.csv`)

## Estrutura do Algoritmo
O algoritmo implementa as seguintes etapas biológicas e evolutivas:
1. **População Inicial:** Criação de soluções aleatórias (diferentes percursos possíveis).
2. **Avaliação (Fitness):** Cálculo da aptidão de cada indivíduo com base no inverso da distância total da rota. Quanto menor a distância, maior o fitness.
3. **Seleção:** Método da **Roleta Virtual**, favorecendo as rotas de menor distância para a reprodução.
4. **Cruzamento (Crossover):** Operador **PMX** (Partially-Mapped Crossover), específico para preservar permutações válidas sem duplicar cidades.
5. **Mutação:** Troca aleatória (*Swap*) de posição entre duas cidades dentro do cromossomo, baseada em uma probabilidade pré-definida.
6. **Substituição:** Substituição do estado estacionário, onde os novos filhos substituem sempre os indivíduos com o pior fitness.

## Como Executar

Para compilar e executar o projeto, você precisará ter o [Java JDK](https://www.oracle.com/java/technologies/downloads/) instalado na sua máquina.

1. Navegue até o diretório do projeto via terminal.
2. Compile os arquivos Java:
   ```bash
   javac AGtsp.java Cidade.java
   ```
3. Execute a classe principal:
   ```bash
   java AGtsp
   ```

A saída exibirá a melhor rota encontrada (sequência de cidades) e a respectiva distância total do percurso.
