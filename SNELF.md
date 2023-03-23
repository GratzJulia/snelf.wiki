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
##### 8.4 Acessar o site
    Acessar localhost:3001, de modo a acessar a página inicial do Snelf

### Acesso ao sistema
Caso seja seu primeiro acesso ao sistema, seguir todos os passos desta seção.
##### Inserir arquivo CSV no sistema
- Acessar a opção "Importar Base de Transações"
- Clicar no botão "UPLOAD CSV"
- O arquivo exemplo que deverá ser importado está na pasta snelf/produtos_farmaceuticos.csv
- Após feito o upload, clicar no botão "IMPORTAR"

### Funcionalidades do Sistema








## Development

This project uses [GitFlow](http://danielkummer.github.io/git-flow-cheatsheet/) workflow and extension:

- Start your new feature: Create a new branch based on develop named ``feature/<feature name>``
- Developing your feature: Commit your code following semantic commit messages
- Finish your feature: Open a Pull request from your feature branch to develop

This project also uses [Semantic Commit Messages](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716):

See how a minor change to your commit message style can make you a better programmer.

Format: `<type>(<scope>): <subject>`

`<scope>` is optional

### Example

```
feat: add hat wobble
^--^  ^------------^
|     |
|     +-> Summary in present tense.
|
+-------> Type: chore, docs, feat, fix, refactor, style, or test.
```

More Examples:

- `feat`: (new feature for the user, not a new feature for build script)
- `fix`: (bug fix for the user, not a fix to a build script)
- `docs`: (changes to the documentation)
- `style`: (formatting, missing semi colons, etc; no production code change)
- `refactor`: (refactoring production code, eg. renaming a variable)
- `test`: (adding missing tests, refactoring tests; no production code change)
- `chore`: (updating grunt tasks etc; no production code change)

References:

- https://www.conventionalcommits.org/
- https://seesparkbox.com/foundry/semantic_commit_messages
- http://karma-runner.github.io/1.0/dev/git-commit-msg.html

## Credits

Thanks for the open source projects bellow:

- [Docker](https://github.com/docker)
- [NodeJS](https://github.com/nodejs)
- [Python](https://github.com/python)








