# Introdução

Se leu os artigos em ordem até aqui, já deve ter imaginado a importância de se fazer testes. Realmente, é importante. Antes de tudo, lembre-se:

"Testing can show the presence of errors, but not their absence.
E. W. Dijkstra"

Neste artigo vamos descrever como testamos.

# Testes: Um pouco de teoria

## TDD

TDD significa _Test Driven Development_, ou Desenvolvimento orientado a testes. Como o nome sugere, o sistema é baseado nos testes especificados para o mesmo. Indo direto ao ponto, suponha que seja proposto o desenvolvimento de um programa que leia um vetor de inteiros e imprima sua soma. A primeira coisa a ser feita é escrever um teste que expresse esse comportamento.

O que precisa ser feito no teste para que este possa detectar alguma falha no meu algoritmo:
`inicialize um vetor qualquer

Quotes retirados de [http://www.defprogramming.com/](http://www.defprogramming.com/)
`