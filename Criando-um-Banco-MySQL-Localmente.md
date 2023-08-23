## Passo 1: Verificando Containers em Execução

Antes de prosseguir, certifique-se de que o Docker/docker-compose estejam instalados e executando em seu sistema. Você pode verificar se existem containers em execução usando o seguinte comando no terminal:

`docker container ps`

Isso listará os containers em execução junto com detalhes como nomes, IDs, portas mapeadas e muito mais.

## Passo 2: Acessando o Shell do Container MySQL

`docker exec -it nome_do_container mysql -u root -p`

Isso iniciará uma sessão interativa no shell do container MySQL e solicitará a senha do usuário root, que é "genius".

## Passo 3: Criando um Banco de Dados

Após entrar no shell do container MySQL, você pode executar comandos SQL para administrar o banco de dados. Para criar um novo banco de dados, execute o seguinte comando dentro do shell do container:

CREATE DATABASE condo_genius;


