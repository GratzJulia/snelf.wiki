<h1 align="center">
 Manual de Uso do Snelf
</h1>

<h4 align="center">SNELF - Uma ferramenta para identificação de disparidades em compras públicas</h4>

## Home
Leva o usuário para a funcionalidade principal do sistema, que é a busca no banco de dados. O botão desta tela Home é equivalente à aba "Buscar Produtos" do menu no canto superior à esquerda.

## Buscar Produto / Buscar Produtos
Esta busca de produtos no banco de dados pode ser realizada pela descrição do produto (selecionando a combo com a opção 'Produto' e escrevendo um texto qualquer) ou pelo número CLEAN (selecionando a combo com a opção 'CLEAN' e escrevendo o número clean). **OBS: o número CLEAN sempre possui 13 dígitos e não é necessário diferenciar letras maiúsculas de letras minúsculas ao pesquisar por texto.**

Ao clicar no botão "Buscar", um ícone aparecerá na tela enquanto a tabela de resultados está sendo preparada, por favor aguardar. No caso de não aparecer a tabela de resultados e nem o ícone, não foram encontrados resultados para a pesquisa.

Após aparecer a tabela com os resultados, ela estará paginada e é possível escolher a quantidade de linhas por página, é possível ordenar as linhas ao clicar na setinha pra cima e para baixo que está presente no header de cada uma das colunas e também é possível selecionar linhas específicas ou selecionar todas as linhas de uma vez. Este resultado presente na tabela pode ser exportado em formato PDF ou EXCEL ao clicar nos botões de download. Logo ao lado da aba 'Lista de Compras', há outras 2 abas onde é possível ver a Média, Moda e Mediana dos resultados encontrados (Dados da Variável Preço) e o gráfico da disparidade dos preços (Gráfico Plot de Preço).

## Importar Base de Dados de Transações
Esta é a primeira tela utilizada ao se usar o Snelf pela primeira vez. Nela é importado um arquivo .csv pelo botão 'Upload csv', que preenche o banco de dados com aquela instância. Ao clicar no botão "Importar", um ícone aparecerá na tela enquanto os dados são inseridos. Esse processo demora de 5 a 10 minutos dependendo do tamanho do arquivo e do ambiente utilizado, favor esperar a mensagem de sucesso ou erro aparecer na barra superior da tela. Após a primeira importação realizada com sucesso, já é possível realiar a busca de produtos na tela de busca.

## Treinamento do Modelo
Depois da importação da base de dados ter finalizado com sucesso, pode ser iniciado o treinamento do modelo, que é realizado de forma assíncrona. Esta tela se encontra no Menu na aba "Atualizar Treinamento do Modelo". Nela, o status do treinamento é mostrado em uma caixinha que se atualiza de 10 em 10 segundos. 

Sobre esse monitoramento de status:
- atualmente só há 2 status: STOPPED e RUNNING.
- a data e hora apresentada é a data e hora em que aquele status foi finalizado.
- após a data e hora, a descrição contém o nome da última etapa de treinamento que iniciou ou que finalizou.

Sendo assim, há 3 botões nesta tela:
1. "Treinar Modelo": inicia o treinamento da etapa zero, independente do status atual ou se há um outro treinamento rodando ou não.

2. "Parar Treinamento": pausa o treinamento que está rodando independente da etapa em que estiver. O treinamento ficará aguardando na etapa pausada mesmo que o sistema seja desligado. Não clicar neste botão se não houver treinamento RUNNING!

3. "Retomar Treinamento": re-inicia a etapa do treinamento que está pausada no momento e caso não haja nenhum treinamento ocorrendo, se comporta como o primeiro botão e inicia um treinamento da etapa zero.

Para todos esses botões, mensagens de confirmação devem aparecer.
