# Introdução

Nesse artigo será dado um _overview_ das tecnologias usadas na 4Soft, o porquê do uso de tais tecnologias, além de mostrar sua relação com o processo de desenvolvimento utilizado pela empresa.

# Tecnologias utilizadas

## Ruby

Primeiramente, ruby. Por que ruby? Porque ruby é fácil, elegante, e simplifica a criação de software, aumentando a produtividade. É a tecnologia principal usada pela 4Soft. Ruby possui uma curva de aprendizado que pode ser um pouco grande para programadores que vieram de linguagens mais restritas como C++ ou Java, mas que quando dominada, pode facilitar muito no desenvolvimento. Conceitos específicos da linguagem serão detalhados em artigos futuros.

## Rails

O framework web utilizado na 4Soft. Segue o padrão MVC, que se adapta muito bem à internet. Escrito em ruby, fornece toda a estrutura básica para se desenvolver um servidor web de forma bem rápida. Possui um gerenciador de pacotes (ou gems) que é muito simples de se usar. Open-source, seu repositório, aqui mesmo no github  [https://github.com/rails/rails](https://github.com/rails/rails), é um dos mais populares da plataforma. Além disso, possui um ORM muito simples de ser usado. Outra ferramenta muito poderosa do rails são os generators, que podem gerar toda a estrutura pronta pra determinados casos de uso (CRUDs especialmente). Detalhes em artigos futuros.

## Rspec/Cabypara

Rspec é o framework utilizado para testes. Possui uma DSL muito clara, fácil de entender, e que se encaixa no modelo de desenvolvimento usando BDD. Além disso, possui uma opção de formatação de saída para os testes muito interessante, que pode ajudar na documentação do sistema. Cabypara é o framework usado para testes como de integração, já que através dele é possível simular preenchimento de caixas de textos, seleção de um valor numa lista, cliques em botões numa página de forma automática.

## Git

Tecnologia usada para versionamento de código. Escrita pelo criador do linux, possui performance superior a de suas concorrentes, e é relativamente simples começar a versionar código usando ela. Dominá-la já é outra história, já que é uma ferramenta bem completa nessa área.

## PostgreSQL

Banco de dados relacional muito maduro já, ou seja, possui várias funções, mais do que seus concorrentes (vide [http://en.wikipedia.org/wiki/Comparison_of_relational_database_management_systems](http://en.wikipedia.org/wiki/Comparison_of_relational_database_management_systems)). Além do mais, possui integração direta com nossa tecnologia de hospedagem de releases, explicada abaixo.

## Heroku

Nossa plataforma de hospedagem de releases, como já dito acima. É hospedada na nuvem, e serve muito bem para exibir versões de sistemas para nossos clientes. Aceita deploy via git, o que facilita muito o trabalho do desenvolvedor, pois o deploy é só uma questão de push pra outro repositório (o do heroku). Além de tudo, é grátis.

# Conclusão

Esta é uma visão geral das tecnologias usadas na 4Soft. Se você não entendeu algum dos termos utilizados, não se preocupe, cada tecnologia será explicada em detalhes nos outros artigos. Os artigos estarão separados por tecnologia, mas conterão também a teoria necessária por trás das ferramentas, caso necessário.
