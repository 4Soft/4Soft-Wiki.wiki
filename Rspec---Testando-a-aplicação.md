# Introdução

Se leu os artigos em ordem até aqui, já deve ter imaginado a importância de se fazer testes. Realmente, é importante. Antes de tudo, lembre-se:

> Testing can show the presence of errors, but not their absence.
>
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

Agora é preciso escrever uma classe de teste que exercite o programa em busca de possíveis bugs que possam ser encontrados, ou mesmo inseridos ao longo do desenvolvimento.

```ruby
require 'vector_summer'

describe VectorSummer, "#sum_vector" do
  it "returns correct sum for vector 1..7" do
    vec_sum = VectorSummer.new
    result = vec_sum.sum_vector(1, 2, 3, 4, 5, 6, 7)
    result.should == 28
  end
end
```

Pegamos um exemplo para o nosso sistema, que consiste em somar a sequência de 1 até 7 e ver se o resultado realmente é 28 (explicações sobre Rspec mais a frente neste artigo). Se rodarmos esse teste, veremos que ele não vai passar. Precisamos definir uma classe VectorSummer, com um método sum_vector, que receba um vetor, e retorne sua soma corretamente. Opa! O que acabamos de fazer, apenas olhando pra esse teste? Definimos uma classe do nosso sistema, um método dessa classe, e a assinatura do mesmo. Ou seja, no teste, o desenvolvedor define como espera que usará as classes testadas, e depois implementa elas do jeito que especificou no teste.

>You may not write more production code than is sufficient to pass the currently failing test.

```ruby
class VectorSummer
  def sum_vector(v)
    28 #hue
  end
end
```

Nosso teste passa! Mas não faz o que foi especificado, mas como já passamos o teste, seguimos em frente. Vamos adicionar mais um caso de teste:

```ruby
require 'vector_summer'

describe VectorSummer, "#sum_vector" do
  ...

  it "returns correct sum for vector 1..8" do
    vec_sum = VectorSummer.new
    result = vec_sum.sum_vector(1, 2, 3, 4, 5, 6, 7, 8)
    result.should == 36
  end
end
```

Agora o nosso teste falha, vamos deixar de zuera e implementar direito.

```ruby
class VectorSummer
  def sum_vector(v)
    v.sum
  end
end
```

Agora o nosso teste passa. Podemos seguir em frente desenvolvendo outros testes e outras classes. A vantagem de se usar TDD é que os testes já estão feitos. Show!

Quotes retirados de [http://www.defprogramming.com/](http://www.defprogramming.com/)