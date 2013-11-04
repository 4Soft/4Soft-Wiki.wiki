**Aviso: este artigo aborda a visão de iterações apresentada no artigo [Processo de Desenvolvimento: Visão Macro de Iterações](https://github.com/4Soft/4Soft-Wiki/wiki/Processo-de-Desenvolvimento:-Vis%C3%A3o-macro-de-Itera%C3%A7%C3%B5es. ). Recomenda-se a leitura prévia do mesmo!**

# Introdução

Como prometido, eis um artigo detalhado a etapa de programação das iterações do desenvolvimento de uma aplicação. Se você está começando agora na 4Soft, provavelmente irá se deparar com essa etapa de forma via tarefas delegadas pelos seus "coaches". Fique tranquilo, com o passar do tempo você não precisará mais de um orientador e terá maior autonomia, seguindo as etapas descritas nesse artigo por conta própria!

# Etapa 1: verificando o terreno

Rode os testes da aplicação (como rodar testes estarão em outro artigo). Verifique se tudo está ok. Se algum teste não passa, informe o responsável pela implementação do mesmo (isso fica fácil de ser consultado no issue tracker, por exemplo), pois deveria estar passando. Verifique se eventuais falhas não interferem na tarefa que você vai desempenhar e tenha noção delas. 
Rode a aplicação e veja o que mudou em relação a última iteração. 

É importante de se ter uma boa noção de como está a aplicação antes de implementar novas funcionalidades, pois pode evitar retrabalho (talvez alguma classe auxiliar tenha sido criada para propiciar o funcionamento de outra atividade). Com o mesmo intuito também olhe os models, controllers e views e veja se não há nada de novo.

**Ter domínio da aplicação é primordial antes de se começar a trabalhar na mesma.**

# Etapa 2: testes testes testes

Nessa etapa, você pode se deparar com duas situações:

### 1. O que você precisa implementar já possui testes
Nesse caso, sua tarefa era alguma correção de bug ou modificação em algo já existente. Assim você deve atualizar os testes já existentes para que venham a passar na nova versão do código.

### 2. O que você precisa implementar não possui testes
Você está implementando uma feature ou algo completamente novo. Nesse caso, você deve pensar com cuidado quais os testes que devem ser feitos e implementá-los. Não parta pro código antes de terminar os testes. Só em raras exceções!

TODAS as recomendações e instruções de como elaborar testes se encontram no nosso artigo de Testes.

# Etapa 3: fazer os testes passarem

Implemente o que seus testes avaliam. A cada menor mudança no código, rode tanto os seus testes quanto os que podem envolver indiretamente aquilo que você está trabalhando. Esta etapa só termina quando esses testes passarem! 

# Etapa 4: vendo se todos os testes passam

Rode todos os testes já presentes na aplicação. Todos devem passar, tendo em vista que, se estão na versão atual do código, é por que as features que descrevem passavam. Se houver algo de errado, verifique se a origem do erro é do seu código!

# Etapa 4: refatorando

Seu código funciona, mas será que é poderia ser melhor? Verifique se não há nenhum trecho de código estranho, custoso ou gambiarrento. No começo, pergunte a opinião de membros mais experientes. Eles certamente conseguirão te indicar se uma consulta no banco de dados poderia ter sido feita de outra forma, entre outras refatorações. Lembrando: seu código pode ter mudado, mas os testes ainda devem passar!

# Etapa 6: enviando seu código para o repositório

Pronto! O que tinha que ser feito, foi feito e testado! Agora é só enviar para o repositório seguindo as regras de commit da 4Soft.

# Conclusão

Agora você já está apto a participar do desenvolvimento de alguma aplicação para a 4Soft! Caso encontre alguma situação que fuja do descrito neste guia, entre em contato com algum membro mais experiente. Ele certamente irá lhe auxiliar com sua dúvida.