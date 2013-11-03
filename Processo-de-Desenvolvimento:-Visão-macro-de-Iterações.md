# Introdução

Este artigo tem por objetivo estudar e especificar brevemente como ocorrem os ciclos de iteração do processo de desenvolvimento adotado pela empresa.

##  O contato com o problema

Todas as aplicações desenvolvidas pela empresa visam solucionar algum tipo de problema enfrentado pelos nossos clientes, seja a otimização de um fluxo de trabalho ou um melhor aproveitamento de dados coletados. Grande ou pequeno, é praticamente certo que todo problema pode ser fracionado em problemas menores e menores até que deixem de ser problemas e passem ser simplesmente **ações** ou **funcionalidades** (ou __features__), e é nesse nível que atingimos antes de partir para um código que, ao fim de ciclos e mais ciclos de desenvolvimento, resultará na solução dos problemas iniciais. Técnicas de como fazer esta "quebra" são assunto para um outro artigo.

**(um leve parêntese sobre um assunto que será melhor discutido futuramente em outro artigo)**
#### As primeiras features

A obtenção das primeiras features do sistema nunca é precisa. O cliente ainda não sabe bem o que quer e nem o desenvolvedor possui domínio suficiente da situação para tal. Porém, é possível ter noção de um escopo de projeto e, com um pouco de intuição, percepção do que é mais e menos relevante para o cliente. A escolha das features para as primeiras iterações (detalhes em um tópico por vir) devem conter funcionalidades que sejam uma base do que há por vir (do ponto de vista de implementação) ao mesmo tempo que mostrem ao cliente algo de novo em relação a situação o qual está habituado. Em cada feature, deve-se focar em profundidade (ou seja, implementá-la como se já fosse para uma versão final) e se adquirir cada vez mais domínio do problema.

**(fim do leve parêntese)**

# Iterações

Baseado no processo de SCRUM, nós, da 4Soft, adotamos um processo em iterações. Uma iteração dura no máximo três semanas (terminando sempre com uma avaliação do cliente sobre o que foi desenvolvido até então) e é ciclo completo de desenvolvimento onde, por padrão, ocorrem as seguintes etapas, nessa ordem:

## 1. Levantamento de Requisitos (Features)

Nessa etapa, devem ocorrer e se solucionar os seguintes questionamentos:
* Que funcionalidades vão ser apresentadas para o cliente na próxima reunião? 

* O que isso tem de novo em relação ao que já foi apresentado? 

* As mudanças sugeridas no ciclo anterior já foram acatadas?

## 2. Definição da data de entrega da nova versão (fim da iteração)

Deve-se ter noção de que até esta data todos os requisitos selecionados para esta iteração devem ser feitos.

Isso é feito criando um milestone ao qual todas as issues referentes a requisitos daquela iteração sejam endereçadas.

## 3. Pontuação dos Requisitos

A pontuação dos requisitos é dada de acordo com sua dificuldade. Depois de pontuados, deve-se fazer uma análise para averiguar se existe mesmo condições da equipe, dado o desempenho nas iterações anteriores bem como a disponibilidade tempo para a iteração atual (semana de provas, por exemplo), realizar por completo os requisitos levantados. Em caso negativo, não há problema em adiar requisitos menos prioritários para iterações futuras.

## 4. Criação das Issues para os requisitos

**IMPORTANTÍSSIMO: Todo requisito ou feature deve estar no issue tracker do GitHub do projeto, devidamente categorizados conforme o [guia de bom uso das ferramentas de auxílio ao desenvolvimento.](https://github.com/4Soft/4Soft-Wiki/wiki/Processo-de-Desenvolvimento:-Fazendo-bom-uso-das-Ferramentas)** 

Esta etapa pode ser realizada simultaneamente com as primeiras.

## 5. Atribuição de tarefas

Os membros da equipe decidem entre si quem será responsável por cada tarefa. Vincula-se cada tarefa (na forma de issue) a um desenvolvedor. É interessante que a soma das pontuações das tarefas vinculadas a cada desenvolvedor seja aproximadamente a mesma. Cada um será responsável por terminar suas tarefas (ou seja, fechar suas issues) até o fim do milestone (iteração) corrente.

## 6. Programar

A partir desta etapa assume-se que todos os desenvolvedores já sabem o que deve ser feito naquela iteração. A próxima etapa é botar as mãos na massa. 

**Implementar a solução não é o suficiente: ela deve estar devidamente testada de acordo com o nosso guia de testes.**

Maiores detalhes sobre as práticas de programação usadas na 4Soft estão em outro artigo.

## 7. Avaliação do Resultado

Dadas que as issues foram resolvidas, avalia-se se o resultado foi o esperado. Em caso negativo, o aprimoramento do mesmo passa a ser prioridade na iteração seguinte.

## 8. Apresentação dos resultados para o cliente. 

A nova versão do software é apresentada ao cliente. Deve-se anotar todo o feedback passado pelo mesmo o mais rápido possível. 

Seu registro é feito no issue tracker, mesmo que superficialmente. 

Cada registro é refinado no começo da iteração seguinte.

As interações da empresa com o cliente são um assunto para outro artigo.

# Conclusão

Tendo em mente uma noção de como funciona o macro do nosso processo de desenvolvimento, podemos partir para uma análise mais detalhada da etapa #6, de forma a educar nossos desenvolvedores a respeito das nossas práticas de desenvolvimento de software.