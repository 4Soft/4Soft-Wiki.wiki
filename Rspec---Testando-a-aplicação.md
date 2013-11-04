# Introdução

Se leu os artigos em ordem até aqui, já deve ter imaginado a importância de se fazer testes. Realmente, é importante. Antes de tudo, lembre-se:

> Testing can show the presence of errors, but not their absence.
> E. W. Dijkstra

Neste artigo vamos descrever como testamos.

# Testes: Um pouco de teoria

## TDD

> The Three Laws of TDD:
>   1. You may not write production code until you have written a failing unit test.
>   2. You may not write more of a unit test than is sufficient to fail, and not compiling is failing.
>   3. You may not write more production code than is sufficient to pass the currently failing test.
>
> Robert C. Martin

TDD significa _Test Driven Development_, ou Desenvolvimento orientado a testes. Como o nome sugere, o sistema é baseado nos testes especificados para o mesmo. Indo direto ao ponto, suponha que seja proposto o desenvolvimento de um programa que leia um vetor de inteiros e imprima sua soma. A primeira coisa a ser feita é escrever um teste que expresse esse comportamento.

Agora é preciso escrever uma classe de teste que exercite meu programa em busca de possíveis bugs que possam ser encontrados, ou mesmo inseridos ao longo do desenvolvimento.

```ruby
require 'vector_summer'

describe VectorSummer, "#sum_vectors" do
  it "returns correct sum for other vectors" do
    vec_sum = VectorSummer.new
    result = vec_sum.sum_vectors([1, 2, 3, 4, 5, 6, 7])
    result.should == 28
  end
end
```

Quotes retirados de [http://www.defprogramming.com/](http://www.defprogramming.com/)