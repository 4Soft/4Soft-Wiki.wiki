# Introdução

Na 4Soft, possuímos um ambiente de trabalho altamente descentralizado devido aos poucos horários para reuniões entre seus membros. Tendo isso em mente, foi elaborado um processo próprio para o desenvolvimento de nossas aplicações e que tenta de melhor maneira se acomodar a nossa situação.

# Como funciona?

Segue uma lista de ferramentas de auxílio ao nosos processo de desenvolvimento bem como se proceder em seu uso.
 
## As ferramentas

### GitHub
Além de funcionar como nosso repositório de código devido a alta confiabilidade e precisão, usamos uma funcionalidade pouco conhecida de seus usuários-médios: Issue Tracker.

**O que é um Issue Tracker?**

Um issue tracker funciona como um fórum interno de cada projeto. Nele, podem ser feitas postagens que atendem diversas necessidades específicas, além de ser bastante flexível a diferentes usos. Possui suporte a labels (e filtragens pelas mesmas), usadas para categorizar issues.

**O que são Issues?**

Uma issue é uma "postagem" contida no issue tracker. Possui um autor, título, número, descrição (com suporte a imagens, trechos de código, referências a outras issues em forma de link, linguagem de marcação, etc...) e pode ser atribuída a um dos desenvolvedores daquele repositório (como uma forma de dizer: "ei, você cuida disso aqui!"). Issues podem ser usadas como uma forma de delegação de tarefas, informar bugs ou até mesmo como documentação (na 4Soft, inclusive, usamos issues pra tudo isso!). 
Labels são utilizadas como um indicativo visual do que se trata a issue. Podem ser usadas labels para categorizar issues como bugs, funcionalidades do sistema, documentação ou até mesmo dúvidas enfrentadas pelos desenvolvedores.
Uma coisa que diferencia uma issue de uma simples postagem em algum fórum é o fato de que elas podem ser referenciadas em commits feitos ao repositório. Essas referências servem para você dizer que há algo naquele commit que influencia a issue em questão. Segue um exemplo de referência de uma issue em um commit:

`git commit -m "Resolving bug #16"`

Onde #16 é uma issue cadastrada naquele repositório.
Issues possuem dois estados: aberta e fechada! Uma issue "aberta" é aquela que ainda está em andamento ou não foi resolvida. Uma issue fechada significa que a atividade que ela descreve já foi realizada! Pode ser uma tarefa feita ou o conserto de um bug. Existem duas formas de fechar um commit: indo na página dela no repositório e clicando em "Close" ou via uma mensagem de commit!
Por exemplo, suponha que exista uma issue de número #10 e que informa que uma determinada classe de Student deve ser criada. O usuário que ficar responsável por ela, após implementá-la e testá-la, pode fazer o seguinte commit:

`git commit -m "Implementing and testing Student class. Closes #10"`

As palavras chave:
* close
* closes
* closed
* fix
* fixes
* fixed
* resolve
* resolves
* resolved

ao lado de números de issue fecham as mesmas quando pushadas para o repositório.
Por fim, issues podem ser vinculadas a milestones para organização de prazos!

**O que são Milestones?**

Um milestone, como a tradução sugere, são "marcos" do projeto: eventos com uma data, título e descrição que podem funcionar, por exemplo, para definir prazos de entrega de funcionalidades. Issues podem ser vinculadas a milestones de forma a indicar que as mesmas devem ser fechadas até o prazo estabelecido. 
Milestones possuem um indicativo visual do progresso das issues nele contidas.
Um exemplo de uso de milestone na própria 4Soft é a definição de entrega de versões do projeto para avaliação do cliente. Vinculam-se as issues referentes as funcionalidades esperadas pelo cliente naquela data e temos noção do que deve ser feito até lá.

Apesar de altamente intuitivo, o issue tracker do GitHub ainda é passível de melhorias. Uma boa parte dessas vem da ferramenta descrita a seguir: Waffle.io.

###[Waffle.io](https://waffle.io/)
Visando uma melhor organização visual das issues presentes nos nossos projetos, usamos a ferramenta waffle.io! A explicação de como implantar o mesmo eu um repositório encontra-se na sua página inicial.

**O que ele tem de mais?**

Colunas! Na época em que este guia foi escrito, o issue tracker apenas listava todas as issues do repositório, sendo possível uma filtragem apenas por milestones e labels. O Waffle permite que as issues de determinado repositório sejam expostas na forma de colunas que na maioria dos casos (como na 4Soft) são usadas para uma visualização rápida de que issues ainda estão no backlog (devem ser feitas, mas ainda não foram bem planejadas ou dependem de tarefas não concluídas), ready (prontas, ou seja, já se tem tudo necessário para que sejam implementadas e já foram bem planejadas), in-progress (alguém está trabalhando para resolve-la) ou done (feitas e fechadas).
Além disso, colunas podem ser criadas baseadas em labels, fazendo com que seu uso se torne bem flexível.

**E como fica o GitHub nessa história?**

Na dele! Tudo feito via Waffle se reflete no issue tracker do GitHub e vice e versa!

**Mas então dá pra usar o Waffle sozinho e deixar o GitHub de lado?**

Não no momento! Ele não suporta a visualização de comentários presentes nas issues! Esses comentários são em certas situações importantes para se definir os rumos de alguma feature ou sugestões de como resolver algum bug. Além disso, ele não possui nenhum indicativo referente aos milestones cadastrados.

# Considerações finais

Ferramentas sozinhas não fazem um projeto sair da cabeça de nenhum desenvolvedor. Resta aprender como usá-las de forma extrair o máximo do seu potencial, bem como de educação durante o desenvolvimento de suas atividades do dia-a-dia de desenvolvedor.

É sobre estes assuntos que os próximos artigos tratam.