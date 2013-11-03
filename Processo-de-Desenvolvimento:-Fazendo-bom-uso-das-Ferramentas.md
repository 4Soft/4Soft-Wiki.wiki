**Aviso: este artigo aborda ferramentas discutidas no artigo [Processo de Desenvolvimento: Introdução e Ferramentas](https://github.com/4Soft/4Soft-Wiki/wiki/Processo-de-Desenvolvimento:-Introdu%C3%A7%C3%A3o-e-Ferramentas). Recomenda-se a leitura prévia do mesmo!**

# Introdução

Este artigo se propõe a descrever como nossa empresa faz uso das ferramentas de issue tracking do github aliado a ferramenta de visualização de issues waffle.io para estabelecer e gerenciar atividades do nosso fluxo de desenvolvimento. 

# Usando GitHub para documentação de features

Assumindo que suas user stories já estão elaboradas e validadas, o próximo passo é deixá-las visíveis para posterior consulta (tanto por por membros de seu time quanto para terceiros futuramente). Apesar de serem textos curtos, não se recomenda que as histórias fiquem apenas na cabeça de alguns membros do time.
Para documentar as mesmas, criamos issues com o título sendo o nome da feature e com a descrição sendo as sessões da história.
Segue um exemplo:

![Exemplo de Issue com User Story](http://i.imgur.com/pBtUtE1.png)

Observe que a issue também foi marcada com uma label de feature. Esta label não vem por padrão no GitHub, tendo sida criada por nós em cada projeto. Observe também que os textos padrão da história (como um, eu quero, para), foram deixados em negrito para melhor visualização.

Esse padrão deve ser seguido a risca para todas as user stories!

# Usando labels para categorização de issues

Labels são um ótimo indicativo visual sobre do que se trata a issue, muitas vezes facilitando a busca do desenvolvedor por determinado tipo de problema que deve ser resolvido. Eis uma lista de labels usada atualmente pela 4Soft:

* **feature**: usada em issues que descrevem uma user story ou feature do sistema (que não necessariamente possui uma história. Exemplo desse caso: "notificações automática", "Envio de e-mail de validação", entre outras). Não vem por padrão no issue tracker do GitHub.
* **bug**: usada para reportar erros de **qualquer tipo**, não necessariamente algo que esteja fazendo o sistema "crashear". Vem por padrão no issue tracker do GitHub.
* **documentation**: aplicada em issues que documentam o projeto de alguma forma. Seja uma informação de regra de negócio recém obtida, até, principalmente, especificação de entidades e seus atributos (como realizar essa parte da documentação será abordada posteriormente nesse mesmo artigo). Não vem por padrão no issue tracker do GitHub.
* **front-end**: Atividades relacionadas geralmente às views da aplicação ou até mesmo elaboração de mockups ou definição de layouts. Não vem por padrão no issue tracker do GitHub.
* **test**: aplicada em issues relacionadas a testes automatizados de qualquer tipo (seja de elaboração ou reportagem da necessidade dos mesmos). Não vem por padrão no issue tracker do GitHub.
* **duplicate**: usada para informar que uma issue foi escrita duas vezes. Nesse caso, usa-se esta label em uma das duas e fecha-se a mesma. Vem por padrão no issue tracker do GitHub.
* **low priority** e **high priority**: reportam issues que podem ser feitas mais posteriormente (low priority) ou imediatamente (high priority). Não vem por padrão no issue tracker do GitHub.

**Além disso, são criadas labels com os números de 1 a 5 indicando a quantidade de pontos (demanda de trabalho) daquela issue.**

Nada impede que outras labels sejam criadas dada uma necessidade específica de cada projeto. Caso o uso de novas labels se façam frequentes, lembre-se de incluí-las nesse artigo!

# Usando Milestones

O usos deste recurso pela 4Soft não variam muito de sua proposta. É criado um milestone para cada sprint(ciclo de desenvolvimento) dentro do projeto e são estabelecidas que issues devem ser fechadas até o prazo do mesmo. Se porventura alguma issue do milestone não for fechada no prazo, ela deve ir para o próximo milestone e categorizada como high priority (tendo que ser resolvida antes de qualquer outra issue do sprint seguinte).

**Reforça-se que cada desenvolvedor deve fechar todas as issues antes do fim de cada sprint. Caso não acredite que seja capaz de cumprir com o prazo, o desenvolvedor deve notificar aos outros membros da equipe o quanto antes.**

# Usando Waffle.io para gerenciar fluxo de trabalho

Como já mencionado no [primeiro artigo](https://github.com/4Soft/4Soft-Wiki/wiki/Processo-de-Desenvolvimento:-Introdu%C3%A7%C3%A3o-e-Ferramentas#waffleio), o esquema de colunas do waffle deve ser seguido a risca. Uma vez que um desenvolvedor começou a trabalhar com uma issue (estando ele vinculado a ela ou não), o mesmo deve move-la para a coluna in-progress. Uma vez terminada (e testada), a issue deve ser movida para a coluna done, seja manualmente ou via commit (como já citado no [nesse trecho](https://github.com/4Soft/4Soft-Wiki/wiki/Processo-de-Desenvolvimento:-Introdu%C3%A7%C3%A3o-e-Ferramentas#github) do primeiro artigo).
Isso serve para que outros membros da equipe saibam que issues estão sendo trabalhadas por alguém, bem como uma melhor estimativa do que precisa ser feito.
Segue um exemplo de bom uso da ferramenta:
![Waffle example](http://i.imgur.com/Qv2CsRh.png)
Use e abuse do campo de filtro que a ferramenta oferece. Podem ser filtradas issues por textos e labels.

Devem ser criadas colunas específicas para as labels documentation e bug, de forma a reforçar a presença dos mesmos, bem como facilitar seu acesso.

# Conclusão

Agora que você já sabe como usar o melhor de cada uma das ferramentas que auxiliam nosso processo, vem a parte mais importante: como proceder com o código.

Esse é o assunto do próximo artigo!