# Introdução

Este artigo tem por objetivo estudar e especificar brevemente o Processo de Desenvolvimento adotado pela empresa, bem como a justificativa para as medidas do mesmo.

# Parte 1: O contato com o problema

Todas as aplicações desenvolvidas pela empresa visam solucionar algum tipo de problema enfrentado pelos nossos clientes, seja a otimização de um fluxo de trabalho ou um melhor aproveitamento de dados coletados. Grande ou pequeno, é praticamente certo que todo problema pode ser fracionado em problemas menores e menores até que deixem de ser problemas e passem ser simplesmente **ações** ou **funcionalidades** (ou __features__), e é nesse nível que atingimos antes de partir para um código que, ao fim de ciclos e mais ciclos de desenvolvimento, resultará na solução dos problemas iniciais. Técnicas de como fazer esta "quebra" são assunto para um outro artigo.

(um leve parêntese sobre um assunto que será melhor discutido futuramente em outro artigo)
# Parte 1.1: As primeiras features

A obtenção das primeiras features do sistema nunca é precisa. O cliente ainda não sabe bem o que quer e nem o desenvolvedor possui domínio suficiente da situação para tal. Porém, é possível ter noção de um escopo de projeto e, com um pouco de intuição, percepção do que é mais e menos relevante para o cliente. A escolha das features para as primeiras iterações (detalhes em um tópico por vir) devem conter funcionalidades que sejam uma base do que há por vir (do ponto de vista de implementação) ao mesmo tempo que mostrem ao cliente algo de novo em relação a situação o qual está habituado. Em cada feature, deve-se focar em profundidade (ou seja, implementá-la como se já fosse para uma versão final).

(fim do leve parêntese)

# Parte 2: Iterações

Baseado no processo de SCRUM, nós, da 4Soft, adotamos um processo em iterações. Uma iteração dura no máximo três semanas e é ciclo completo de desenvolvimento onde, por padrão, ocorrem as seguintes etapas, nessa ordem:

## 1. Levantamento de Requisitos (Features)

Nessa etapa, devem ocorrer e se solucionar os seguintes questionamentos:
> Que funcionalidades vão ser apresentadas para o cliente na próxima reunião? 

> O que isso tem de novo em relação ao que já foi apresentado? 

> As mudanças sugeridas no ciclo anterior já foram acatadas?

## 2. Pontuação dos Requisitos

A pontuação dos requisitos é dada de acordo com sua dificuldade. Depois de pontuados, deve-se fazer uma análise para averiguar se existe mesmo condições da equipe, dado o desempenho nas iterações anteriores bem como a disponibilidade tempo para a iteração atual (semana de provas, por exemplo), realizar por completo os requisitos levantados. Em caso negativo, não há problema em adiar requisitos menos prioritários para iterações futuras.

## 3. Criação das Issues para os requisitos