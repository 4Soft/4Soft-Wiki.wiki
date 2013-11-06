# Continuação do artigo de testes

## BDD

BDD significa Desenvolvimento Orientado a Comportamento. Usamos em combinação com TDD no nosso processo de desenvolvimento. Vamos direto a prática pra exemplificar melhor.

## Testes unitários: TDD e BDD

Usaremos as técnicas vistas para especificar e testar uma classe. Usaremos um exemplo com rails para isso. Suponha que estamos desenvolvendo uma agenda telefônica, e temos uma classe Contato, que será responsável por salvar os contatos. Um contato tem vários telefones, vários emails e um nome. Vamos escrever os testes dessa classe baseados no comportamento descrito acima, usando a gem shoulda para nos ajudar.

```ruby
describe Contact do

  it { should have_many :emails }
  it { should have_many :phones }
  it { should validate_presence_of(:name) }

  it { should have_a_valid_factory }
end
```

Temos um teste agora, que descreve como será o comportamento da nossa classe. A gem shoulda adiciona alguns matchers ao rspec. Matchers são os métodos usados para os testes pelo rspec. Para uma lista de matchers do shoulda, basta procurar um _cheat sheet_ na internet.

Ok, agora, para fazer o teste passar, temos que ter uma classe Contact, que tenha muitos emails, muitos telefones, e um atributo nome obrigatório. Mas, e esse should have_a_valid_factory? Bem, esse teste não é bem do model, é um método mais pra saber se a factory do model está consistente. O que é uma factory?

## Factories e FactoryGirl

Factories são objetos criados pelo simples propósito de testar. Por exemplo, uma factory válida para a classe Contact:

```ruby
FactoryGirl.define do
  factory :contact do
    name "Contato Exemplo"
  end
end
```

Basicamente, você define um objeto, seus atributos, e pode usá-los em seus testes. Como por exemplo, o nome do contato criado foi setado como "Contato Exemplo". Além do mais, toda essa parte de criação fica abstraída, de forma que é possível inicializar objetos com atributos seguindo uma certa sequência, definir tipos daquele determinado objeto (por exemplo, um usuário que é admin).

Continuando o processo de criação do Contato, vamos criar o model que passe nesse teste.

```ruby
class Contact < ActiveRecord::Base
  has_many :emails
  has_many :phones

  validates_presence_of :name
end
```

Para que o teste passe, o relacionamento has_many deve estar devidamente construído, inclusive com a chave estrangeira no lugar certo.

# Conclusão

A teoria dos testes é essa, o resto é específico demais e é recomendada a lida dos readmes nos repositórios dos projetos citados aqui, pois eles explicam em detalhes o funcionamento das mesmas. Bons testes!
