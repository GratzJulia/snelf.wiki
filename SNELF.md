<h1 align="center">
 SNELF
</h1>

<h4 align="center">SNELF - Uma ferramenta para identificação de disparidades em compras públicas</h4>

<p align="center">
  <a href="#about">Sobre</a> •
  <a href="#usage">Uso</a> •
  <a href="#development">Desenvlviemnto</a> •
  <a href="#credits">Créditos</a>
</p>

## Sobre

O sistema consiste nisso aqui e aquilo outro 

O sistema está dividido como explicado abaixo:

1. Backend (Python)
   
2. Frontend (NodeJS)
## Uso
:warning: Recomenda-se utilizar o Ubuntu para a correta execução das dependências do projeto :warning:

### Configuração de ambiente
#### 1. Clonar o projeto em uma pasta de distribuição Linux
#### 2. Instalar o docker
    Acessar https://docs.docker.com/engine/install/ubuntu/ e seguir o passo-a-passo
#### 3. Instalar o docker-compose
    Acessar https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04 e seguir o passo-a-passo
#### 4. Acessar a pasta snelf, após a clonagem do projeto
    Digitar o comando 'cd snelf' e apertar a tecla Enter
#### 5. Realizar o build do projeto, a partir do docker-compose.yml
    sudo docker-compose build
#### 6. Subir o projeto
    sudo docker-compose up
#### 7. Iniciar o projeto
    sudo docker-compose start
#### 8. Configurar conexão com o postgres (interface PGADMIN)
##### 8.2 Criar uma nova conexão no BD, com os seguintes dados:
    **Host:** localhost
    **Database:** testejp
    **Port:** 5432
    **Username:** testejp
    **Password:** testejp

##### 8.3 Criar arquivo .env
    - Criar arquivo .env, na pasta snelf-frontend
    - Criar a seguinte variável de ambiente: WDS_SOCKET_PORT=3001
##### 8.4 Acessar localhost:3001, de modo a acessar a página inicial do Snelf

### Acesso ao sistema
Caso seja seu primeiro acesso ao sistema, seguir todos os passos desta seção.
##### Inserir arquivo CSV no sistema
- Acessar a opção "Importar Base de Transações"
- Clicar no botão "UPLOAD CSV"
- O arquivo exemplo que deverá ser importado está na pasta snelf/produtos_farmaceuticos.csv
- Após feito o upload, clicar no botão "IMPORTAR"

### Funcionalidades do Sistema
##### 9.2 Treinar o modelo, para clusterização de classes de medicamentos
- Após realizada a importação do csv, acessar a opção "Atualizar Treinamento do Modelo"
- Clicar no botão "TREINAR MODELO"

##### 9.3 Pesquisar transações
- Acessar a opção "Buscar Produtos"
- Selecionar o modo de busca (Produto ou CLEAN)
- Inserir o nome do produto ou clean (as buscas podem conter strings parciais)
- O usuário pode baixar os resultados como PDF ou Excel, visualizar transações passadas para os medicamentos, as principais estatísticas das transações retornadas e um gráfico box-plot considerando os preços praticados para as transações retornadas


#### Parar o docker compose:
Para parar o container, basta rodar o comando 'sudo docker-compose stop'

## Processo de desenvolvimento
Estamos uilizando a funcionalidade de Projects do GitHub ([Link](https://github.com/users/GratzJulia/projects/1)) para a realização da gestão do quadro Kanban/Scrum

Referências:


## Creditos
Agradecimentos aos projetos abaixo:

- [Docker](https://github.com/docker)
- [ReactJS](https://react.dev/)
- [Python](https://github.com/python)








