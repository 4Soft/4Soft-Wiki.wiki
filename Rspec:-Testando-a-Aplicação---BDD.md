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