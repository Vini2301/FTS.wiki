# Incremental Strategy for Applying Mutation Operators Emphasizing Faults Diicult to be Detected by Automated Static Analyser
Vinícius Barcelos Silva, Cláudio Antonio Araujo, Edmundo Sérgio Spoto, and Auri M R Vincenzi. 2017. Incremental Strategy for Applying Mutation Operators Emphasizing Faults Dicult to be Detected by Automated Static Analyser. In Proceedings of SBES’17, Fortaleza, CE, Brazil, September 20–22, 2017, 10 pages. DOI: 10.1145/3131151.3131169

## 1. Fichamento de Conteúdo
O artigo busca se aprofundar sobre o tema de teste de mutação, suas vantagens, desvantagens. O objetivo do estudo é replicar o Artigo de Araujo et al. [2, 3] e definir uma estratégia incrementar de aplicação dos operadores de mutação para C, com base nas informações de análise estática, também estender o artigo para a realização de um estudo experimental que compara a efetividade da estratégia incremental com as outras estratégias. Foi criada uma estratégia incremental com base em análise estática e foram utilizadas as ferramentas _Splint_ e _Proteum/IM_ como analisador estático e ferramenta de mutação. Além disso foi criada uma avaliação de estratégia incremental que compara a estratégia incremental criada com os conjuntos de operadores de mutação especiais definidos para a linguagem C. Os testes estatísticos realizados mostram que não diferença entre STAT e os conjuntos essenciais E5 e E27 do ponto de vista de escore de mutação e reduções de custo em termos do número de mutantes gerados e equivalentes.

## 2. Fichamento Bibliográfico
Teste de mutação é um método que avalia a qualidade de conjuntos de teste ou critérios de teste.

_FindBugs_ é uma ferramenta de análise estática.

_Buffer_ é a memória física temporária que armazena os dados que estão sendo transportados para outros lugares. 

## 3. Fichamento de Citações
" A alta taxa de avisos falsos positivos relatados por ferramentas de análise estática é apontada como sua principal desvantagem, ou seja, avisos relatados que não correspondem a defeitos reais, mas que vão demandar tempo de investigação por parte da equipe para sua análise [10, 11, 20]."

"A análise dinâmica requer a execução do código, podendo assim ter um custo mais elevado do que a análise estática de acordo com as técnicas e critérios de testes adotados."

"Já a análise estática realizada por analisadores estáticos automatizados costuma ser de menor custo pois não exige execução do código e a análise é realizada com base em regras e na representação abstrata do comportamento do código do produto [17]."