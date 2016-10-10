# **Componentes**
Ana Rúbia & Jennifer


# **Introdução e Motivação**
   Na área de ciências biológicas são usadas quatro principais bases de dados de interação proteína-proteína: Mint, IntAct, HPRD e BioGrid. No entanto,  há uma grande dificuldade para fazer a  equivalência entre os identificadores das proteínas entre essas bases. Com o intuito de auxiliar os biólogos no processo de análise das proteínas , propomos um sistema que realize a integração semântica dos identificadores fornecidos por cada base, para apresentando como entrada as bases de dados obter-se como resultado uma única base integrada na qual as proteínas são mapeadas por um único identificador, dando aos biólogos uma gama maior de objetos a serem analisados podendo gerar melhores ou até mesmo novos resultados na pesquisa.

# **Mini-mundo**
   É desejado um sistema que faça a integração das quatro bases mais usadas de interação proteína-proteína, são elas: Mint, HRPD, IntAct e Biogrid.
  
   Do HPRD deseja-se saber: o identificador do próprio  HPRD, da base de dados do  entrezgene, do  OMIM e do swissprot - que usa o uniprotkb - e o nome principal dos genes.

   Do BioGrid deseja-se saber: o identificador do próprio BioGrid, da base de dados do  entrezgene e a correspondência desse identificador na base de dados uniprotkb; a espécie da qual foi retirada o gene (taxonomia), a fonte de dados, o tipo de interação aplicada aos genes, o método de detecção da interação, os identificadores das interações, o primeiro autor a publicar algo relacionado àquela interação e o identificador da publicação.

Do MINT deseja-se saber: o identificador na base de dados uniprotkb, o tipo de interação aplicada aos genes,o identificador da interação, o método de detecção da interação, a espécie da qual foi retirada o gene (taxonomia) e o departamento que fez a curácia dos dados nesse banco.

Da base de dados do IntAct, deseja-se saber: o identificador do próprio IntAct, e a correspondência desse identificador na base de dados uniprotkb, a fonte de dados, o método de detecção da interação, os valores confidenciais de mi-score dessa base, o  primeiro autor a publicar algo relacionado àquela interação e o identificador da publicação.

Das tabelas é desejável que o usuário possa fazer o download  completo e que ele também possa escolher os atributos que desejar, além de poder apenas consultar por um dado identificador no próprio sistema, sem necessidade de download.

Do usuário deseja-se saber: o motivo do download ou seja, para que ele vai usar a tabela, qual área de estudo ele pertence, qual região ele reside. Da região deseja-se saber: país e o estado.

 

# **Rascunhos Básicos da Interface (Mockups)**
neste ponto a codificação não e necessária, somente as ideias de telas devem ser criadas, o princípio aqui é pensar na criação da interface para identificar possíveis informações a serem armazenadas ou descartadas 

Sugestão: https://balsamiq.com/products/mockups/

# **Modelo Conceitual**

    Notação Entidade Relacionamento

    Notação UML (Caso esteja fazendo a disciplina de análise)

###Validação do Modelo Conceitual
    [Grupo01]: Brendon
    [Grupo02]: Edson

###Decisões de Projeto

    [atributo]: [descrição da decisão]

    EXEMPLO:
    a) Campo endereço: em nosso projeto optamos por um campo multivalorado e composto, pois a empresa 
    pode possuir para cada departamento mais de uma localização... 
    b) justifique!

###Descrição dos Dados

    [objeto]: [descrição do objeto]

    EXEMPLO:
    CLIENTE: Tabela que armazena as informações relativas ao cliente
    CPF: campo que armazena o número de Cadastro de Pessoa Física para cada cliente da empresa.


