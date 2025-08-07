# Guia Definitivo de Git e GitHub

## Criando um Repositorio

- 1º Passo - Instalar o Git (Software de Versionamento Local)

- 2º Passo - Configurar o Git -
    - git config --global user.name "UserName"
    - git config --global user.email "meu@email.com"

- 3º Passo - Iniciar meu Versionamento dentro da Pasta do Projeto
    - git init (comando deve ser executado dentro da pasta do Projeto a ser versionado)

- 4º Passo - Criar um Repositório Online (GitHub)
    - criar na página do GitHub

- 5º Passo - Linkar Meu Repositorio Local com Meu Repositorio Online (Git <-> GitHub)
    - git remote add origin https://link.domeu.repositorio.git
    - git remote get-url origin (retorna o link do repositório online)
    - git remote set-url origin +link (modifica o link do repositorio online)

- 6º Passo - adicionar Arquivos ao Versionamento 
    - git add +nomeDoArquivo
    - git add . (adicionar todos os arquivos da pasta de projeto)

- 7º Passo - Criar o Commit (Responsavel pelo Versionamento Local)
    - git commit -m "Seu Comentário para o Versionamento"

- 8º Passo - Sincronização com o GitHub (Mandar Para Nuvem)
    - git push -u origin main

- 9º Passo - Clonando um Repositório do GitHub
    - git clone +LinkdoRepositorioOnline

- 10º Passo - Atualizar Arquivos Locais com os da Nuvem
    - git pull origin main

## Criando um Versionamento Colaborativo