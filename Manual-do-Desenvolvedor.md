**FrontEnd** 

A aplicação SNELF é composta por um frontend feito em ReactJS, um backend feito em python, o módulo FastText, que é subido como um container no docker, e um banco de dados no PostgreSQL.  

No frontend  estão implementadas as seguintes funcionalidades a serem detalhadas: 

Em ‘Home.js’ temos implementada a página principal do frontend conforme Figura 1, possui um método que renderiza uma div que que exibe o título da aplicação e seu propósito. Junto com isso, temos um botão de ‘buscar produto’ que nos leva à tela de realização de buscas, que é renderizada no componente ‘Busca.js’, na qual temos dois endpoints: ‘CONSULTA_PRODUTO_ENDPOINT’  e ‘CONSULTA_CLEAN_ENDPOINT’. O primeiro endpoint permite a consulta por um nome de produto, o segundo permite a consulta pelo código CLEAN. Podemos ver trechos de código desse arquivo nas figuras 3 e 4.  Na figura 4 é feita a consulta, conforme a opção escolhida, ‘Produto’ ou ‘Clean’. Dependendo da mesma, serão retornados dados de um endpoint específico. Contudo, em ambos os endpoints temos dados de medicamentos, a diferença é o critério de busca.  O componente “Resultado” retorna a lista de resultados., este componente é chamado em ‘Busca.js’ e pode ser visto na raiz do projeto frontend.  

 

No componente ‘Resultado’, temos implementações das estatísticas calculadas sobre a variável Preço, como média, moda e mediana, além da exibição de um gráfico de boxplot que permite a visualização de ocorrências de preços outliers(cujo comportamento foge à distribuição padrão) 

A implementação da navegação para as demais funcionalidades pode ser vista na pasta “navbar”, que contém os arquivos “Navbar.js”, “BotaoMenu.js” e o arquivo de estilização “Navbar.css”. O primeiro contém o componente “BotaoMenu”, que por sua vez, renderiza as opções de navegação. Cada opção de navegação é um link, conforme pode ser visto em “component={Link}”, que leva a um path especificado no arquivo ‘index.js’. Por exemplo, o botão correspondente a “Importar Base de Transações” possui o path expresso como ‘to={/importacaoTransacao}’, que leva à página onde a mesma é realizada, e os botões “Atualizar treinamento do modelo”, “Buscar Produtos”, “Sobre o projeto” funcionam de modo análogo. A busca leva à mesma página de busca citada anteriormente, o botão “Sobre o projeto” leva à página renderizada por “Sobre.js”, na qual vemos alguns componentes do material-UI e entre eles uma breve descrição do projeto.   

O botão “Importar base de transações” leva ao path ‘/importacaoTransacao’ cujo elemento relacionado é o componente “ImportacaoTransacao”, que renderiza o componente ‘ImportacaoTransacaoForm”, onde está implementada a submissão do arquivo csv com os registros de medicamentos, o método assíncrono ‘handleChange’ deste componente recebe o evento de submissão de arquivo, disparado pelo botão de upload e reconhece o arquivo recebido. O método ‘handleSubmit’, por sua vez, é disparado pelo botão de importação do arquivo ‘.csv’ e realiza um ‘fetch’ com o endpoint “IMPORTACAO_ENDPOINT”. Depois dessa operação, ele captura o status da requisição. Se for 200, significa que a requisição foi bem sucedida e o .csv foi importado com sucesso, senão será exibida uma mensagem de erro.  

 

O botão “Atualizar treinamento do modelo” leva ao path “treinamentoModelo” que chama o componente "TreinamentoModelo”, que renderiza a página do treinamento, na qual podemos ver alguns componentes “Grid” e “Box” que mostram algumas mensagens, além dos botões por meio dos quais são feitos o treinamento, a pausa do treinamento e a retomada do mesmo.  Os botões “treinar modelo” e “retomar treinamento” disparam a função assíncrona “handleSubmit” que realiza um fetch com o endpoint indicado por “TREINAMENTO_ENDPOINT_TREINO”, a requisição é do tipo “POST”. Em seguida, vem a obtenção da resposta, que contém o status da requisição. Se o status for 200, o Treino foi iniciado com sucesso, e será mostrada a mensagem, dentro de um componente “Alert”: “Treinamento iniciado com sucesso”. Caso contrário será exibido outro componente “Alert”, informando a ocorrência de um erro no treinamento e exibe o código do erro. 

O botão de parar o treinamento leva à uma função assíncrona “pararTreinoSubmit”, cuja estrutura é muito parecida com a função “handleSubmit”, ela realiza uma requisição ao endpoint “TREINAMENTO_ENDPOINT_PARAR_TREINO”, o método é do tipo “POST”. Após o fetch o método captura a resposta da requisição, se o status for 200, o treino é parado, é exibida uma mensagem dentro de um componente “Alert”, informando que o treino foi  parado. Caso contrário, será exibido outro alert informando que ocorreu um erro, e será exibido o código do mesmo.  

Na página do treinamento podemos ainda conferir o status do pipeline de aprendizado de máquina realizado na aplicação. No último componente “Box”, que contém uma variável chamada “statusList”, podemos visualizar as mensagens que mostram em qual etapa está o treinamento. Isso é feito através desta variável, que é atualizada conforme o estado da aplicação muda. Isso  é indicado por “const [statusList, setStatusList] = useState([])”. Por fim, as funções “getStatus()” e “useEffect()” atuam em conjunto, esta última indica o intervalo em que devem ser feitas as requisições, no caso podemos ver a estrutura dele na Figura 5. A função “getStatus()” deve ser chamada a cada 5 segundos, a “getStatus” consulta o endpoint “TREINAMENTO_ENDPOINT_STATUS”, e atualiza a variável “statusList” utilizando como auxiliar “prevList”, conforme podemos ver na Figura 6, na qual “statusList” vai armazenando dinamicamente o status atual e os status anteriores, que permite o usuário verificar o estado atual e o que já aconteceu, em tempo real, por fim, na Figura 7 podemos ver a implementação da exibição do status atualizado.  

**BackEnd** 

O backend “começa” a partir do “main.py”, que contém os endpoints, que estão relacionados aos seus respectivos métodos que disparam as ações solicitadas.  

O endppoint “/importarTransacoes” recebe uma requisição do tipo “POST”, chama o método assíncrono “importarTransacoes”, que recebe o arquivo csv. Após receber o arquivo, o banco de dados é populado com os dados dos medicamentos. Isso é para tornar possível a busca e outras operações que utilizem banco de dados. Em caso de sucesso, é mostrada a mensagem de “status: Arquivo importado com sucesso”, em caso de erro é mostrado o erro 422, em caso de envio de um arquivo com formato não suportado.  

Em ‘/consultarGrupo’ temos a implementação da pesquisa pelo nome do produto, através do método “get_transactions_from_product”, que recebe a busca como parâmetro e retorna a lista dos medicamentos similares ao pesquisado. Em caso de erro, a exceção será capturada e será lançado um HTTPException. 

O endpoint “/consultarClean” recebe a pesquisa pelo código CLEAN, ou um pedaço deste. Vários medicamentos podem possuir o mesmo código, este método também retorna a lista dos medicamentos similares seja por princípio ativo ou código CLEAN. Caso ocorra algum erro, o método captura a Exceção, e lança um HTTPException, com status_code 422, e detail = “Consulta não pôde ser realizada”.  

O endpoint “/treinar-modelo-de-verdade" é responsável por desencadar o treinamento do modelo.  Para não haver problemas para encontrar o módulo atual no python, é feita a seguinte linha de código: “localDir = os.path.dirname(os.path.abspath(__file__))”, logo após é chamado o método que inicia o treinamento. O treinamento pode ser feito de duas formas, iniciando do zero(ou mesmo reiniciando) e ele pode ser continuado a partir de uma etapa na qual parou anteriormente. O controle disso é feito utilizando-se o booleano ‘forceRestart’, caso seja True, o treino pode ser reiniciado ou ser iniciado do zero. Se for False, o treino continua a partir da etapa em que parou. 

O endpoint “/parar-treinamento” chama o método pararTreinamento. “/obter-status-treinamento", por sua vez, chama o método “obterStatusTreinamento”. Em todos estes endpoints é feito tratamento de exceção. Se ocorrer algum erro, ele é capturado e lançado com as informações de status_code e seus detalhes. 

Todos os métodos referentes ao treinamento estão organizados em uma classe Singleton: 

**PararTreinamento**: chama o método ‘PararInstanciasTreinamentoThread’, que verifica através de um loop while se o array “instancias_ativas” contém instâncias de Threads(ou treinos) em execução. Quando não existem mais instâncias ativas, isto é, quando o array estiver vazio, o método não irá mais entrar no loop e vai setar a propriedade running da Classe ControleDeTreinamento como false. 

Em seguida é chamado o método “pararTreinamentoModelo” que para o container ativo do fasttext no docker, através da linha com o código: subprocess.Popen(['docker', 'stop', 'treinador'], stdout=f, stderr=f). 

**IniciarTreinamento**: recebe como parâmetro a variável de controle forceRestart, que pode vir verdadeira ou falsa, inicia o treinamento instanciando uma thread, após isso realiza o comando start().  

Uma vez dado o start, a variável de controle “running” da classe ControleDeTreinamento é definida como True, e o método “run” do arquivo init_pre_processamento é disparado, após este é disparado o método “run” do arquivo “treinar_modelo”, uma vez que a variável “running” seja verdadeira. Novamente, esse processo é feito dentro de um bloco try-except, caso haja alguma exceção a mesma é tratada e lançada para o usuário, se isso ocorrer, é instanciado um objeto Treinamento  e o mesmo é parado por meio do comando “treinamento.pararTreinamento()”. 

EstaEmTreinamento: Verifica se existe treinamento em execução. Retorna o tamanho do array instancias_ativas, isto é, se tiver algo no array significa que existe um treinamento em andamento. 

A classe ControleDeTreinamento é uma classe singleton utilizada para realizar o controle do treinamento, através da variável “running”. Ela pode ser setada como verdadeira ou falsa em diferentes lugares para se indicar quando o treinamento estará ativo ou não.  

No arquivo “Treinamento.py”, temos os métodos de obtenção do status do pipeline, a seguir: 

**ObterStatusPreProcessamento** – Este método verifica a última mensagem escrita em “log.txt”, referente ao status do pré-processamento. Até o presente momento, exibir o status do pré-processamento é uma limitação, porque ele ocorre tão rápido que não dá tempo de exibi-lo na tela. Não conseguimos implementar de forma a armazená-lo fixo em uma div no frontend e exibir uma outra div quando a mensagem muda. Essa é uma boa ideia para os próximos alunos que forem mexer neste projeto. Por fim, em “obterStatusTreinamentoModelo” é feito o mesmo processo, porém pegamos a última mensagem escrita no arquivo “model.log”, referente ao status do treinamento em si.  

 

 

Arquivos controlados pela Thread 

**Init_pre_processamento**:  Este arquivo contém todos os passos do pipeline de aprendizado de máquina controlados pela variável “running” contida na classe “ControledeTreinamento”, e esse controle é feito com a ajuda da verificação da última mensagem escrita no arquivo de log, conforme podemos ver na Figura 8. Por exemplo, se tiver sido escrito no log que a etapa oversampling finalizou ou que inicializou o “train_test_split”, significa que estas etapas foram feitas, e portanto pode ser executado o “train_test_split”. Essa verificação permite que possamos continuar a partir da etapa em que o treino foi interrompido.  

Em **“init_data_augmentation”** a estrutura é similar a “init_pre_processamento”, com a diferença de que é feita a verificação das etapas do aumento de dados, que são feitas sobre os arquivos de dados de “anvisa_produto”, “anvisa_pa”  e “medicamentos”  

**Treinar_modelo**: O método “run” deste arquivo desencadeia o treinamento. Antes de ser iniciado um treinamento, é parado qualquer treinamento porventura existente, por meio do método “pararTreinamentoModelo”, após isso é enviado um comando ao docker para iniciar o container do fasttext. Em seguida, o bloco de código “while” monitora a execução do treinamento, através das linhas:  

saida, erro = processo.communicate() 

saida_string = saida.decode('utf-8') 

Nas quais, as variáveis recebem dados do processo de treinamento em execução no docker. Por fim, a arquitetura da aplicação é expressa na Figura 1. 

**Figuras**
<br>
Figura 1 - Arquitetura da aplicação. Fonte: Elaboração própria.
<br>
![Figura 1](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura1.png)
<br>
<br>
Figura 2 – Arquitetura da aplicação. Fonte: Elaboração própria. 
<br>
![Figura 2](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura2.png)
<br>
<br>
Figura 3 – Busca.js - parte da renderização da Tela. Fonte: elaboração própria.
<br>
![Figura 3](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura3.png)
<br>
<br>
Figura 4 – Ação onClick do botão de busca que realiza o retorno dos resultados a partir do endpoint especificado. Fonte: Elaboração própria. 
<br>
![Figura 4](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura4.png)
<br>
<br>
Figura 5 – Chamada ao endpoint de status. Fonte: Elaboração própria.
<br>
![Figura 5](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura5.png)
<br>
<br>
Figura 6 - Obtenção do status do treinamento 
<br>
![Figura 6](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura6.png)
<br>
<br>
Figura 7 - Exibição do status atualizado
<br>
![Figura 7](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura7.png)
<br>
<br>
Figura 8 – Exemplo de etapa do pipeline no controle de treinamento 
<br>
![Figura 8](https://github.com/GratzJulia/snelf/blob/main/prints_snelf_manual_dev/Figura8.png)



 

