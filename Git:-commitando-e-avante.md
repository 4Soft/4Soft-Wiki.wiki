# Git: comitando e avante

### Introdução

Git é a ferramenta de controle de versionamento que usamos na 4Soft. É extremamente útil e muito importante que seja de domínio de todos os integrantes. Aprender a usar o Git não é difícil, mas se você não dominar direito, vai atrapalhar o andamento dos projetos, ao invés de ajudar.

### O que é um commit?
Todo

### Iniciando um novo repositório git

Para criar uma nova instância de repositório git é fácil, basta rodar `git init`. Este comando gera todos os arquivos necessários para você começar uma aplicação utilizando o git. Estes arquivos ficam no diretório oculto .git.

### Adicionando arquivos ao stage

Anter de fazermos um commit em um ou mais arquivo, nós precisamos adiciona-los a etapa de Stage. Nesta etapa ficam todos os arquivos que pretendemos comitar. Para adicionar arquivos ao stage, basta usarmos o comando:

`git add <nome_do_arquivo>, <nome_do_arquivo_2>`

Para adicionar todos os arquivos alterados e incluídos no repositório local:

`git add .`

Para adicionar todos os arquivos alterados, incluídos e removidos do repositório local, basta adicionarmos a opção:

`git add . -u`

> **ATENÇÃO**

> O comando `git add .` e `git add . -u` devem ser usados com cautela. Estes comandos adicionam todos os arquivos modificados, incluídos e removidos do seu repositório local ao stage. É importante que façamos commits de contexto específico, portanto só use quando tiver certeza que só alterou arquivos que estão dentro do contexto do commit.

Existe também uma maneira interativa de se adicionar arquivos ao stage:

`git add -i`

Esta opção exibe uma interface na qual podemos adicionar, atualizar, remover e verificar arquivos para adiciona-los ao stage de forma interativa.

### COMITANDO O STAGE

