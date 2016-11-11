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
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/mockup/home.png)

As demais telas podem ser visualizadas [aqui](https://github.com/annavicente/trab01/tree/desenvolvimento/Imagens/mockup/img).

# **Modelo Conceitual**

    Notação Entidade Relacionamento
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/modelos/conceitual.jpg)

    Notação UML (Caso esteja fazendo a disciplina de análise)

###Validação do Modelo Conceitual
    [Grupo01]: Brendon
    [Grupo02]: Edson

###Decisões de Projeto

    a) Usamos o esquema de herança suportada pelo postgres.
    b) Optamos por todos os campos serem simples, pois não havia a necessidade de existirem outros tipos.

###Descrição dos Dados

    RESEARCHER: Tabela que contém os dados do pesquisador.
        name: campo que armazena o nome do pesquisador.
        purpose: campo que contém o motivo pelo qual o pesquisador deseja os dados.
        country: campo que armazena o país de onde o pesquisador está acessando a base.
        state: campo que armazena o estado de onde o pesquisador está acessando a base.
        institution: instituição na qual pertence o pesquisador.
        email: campo que armazena o endereço eletrônico do pesquisador.
        id_reasearcher: campo que armazena o identificador do pesquisador.
    
    CONTACT: Tabela que contém os dados de contato do pesquisador.
        contactid: campo que armazena o identificador do contato.
        descrição: campo que armazena a informação do contato.

    TYPE: Tabela que contém o mapeamento dos tipos de contato.
        typeid: campo que armazena o identificador do tipo de contato.
        descrição: campo que armazena o nome do tipo de contato.

    MASTER: Tabela que contém os atributos em comum entre todas as entidades.
        uniprotkb_A: código identificador do gene na base de dados do uniprotkb para o interactor A.
        uniprotkb_B: código identificador do gene na base de dados do uniprotkb para o interactor B.
        gene_symbol_A: nome do gene do interactor A.
        gene_symbol_B: nome do gene do interactor B.

    HPRD: Tabela que contém as informações da base de dados do HPRD.
        hprd_id_A: código identificador do gene na base de dados do HPRD para o interactor A.
        hprd_id_B: código identificador do gene na base de dados do HPRD para o interactor B.
        nucleotide_accession: código identificador do transcrito presente na interação.
        entrezgene_id: código identificador do gene na base de dados do Entrez Gene.
        swissprot_id: código identificador do gene na base de dados do swissprot que utiliza o mesmo código do uniprotkb.
        main_name: nome principal dos genes.
    
    BIOGRID: Tabela que contém as informações da base de dados do BioGrid.
        biogrid_id_A: código identificador do gene na base de dados do BioGrid para o interactor A.
        biogrid_id_B: código identificador do gene na base de dados do BioGrid para o interactor B.
        entrezgene_A: código identificador do gene na base de dados do Entrez Gene para o interactor A.
        entrezgene_B: código identificador do gene na base de dados do Entrez Gene para o interactor B.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.
        publication_1st_author: campo que armazena o nome do autor que fez a primeira publicação relacionada à uma dada interação.
        publication_identifiers: código no pubmed da publicação citada acima.
        interaction_type: campo que armazena o nome do tipo da interação realizada.
        taxid_interactor_A: código da espécie na qual foi retirado o gene A e feita a interação.
        taxid_interactor_B: código da espécie na qual foi retirado o gene B e feita a interação.
        source_database: fonte de onde os dados foram retirados.

    INTACT: Tabela que contém as informações da base de dados do IntAct.
        intact_id_A: código identificador do gene na base de dados do IntAct para o interactor A.
        intact_id_B: código identificador do gene na base de dados do IntAct para o interactor B.
        taxid_interactor_A: código da espécie na qual foi retirado o gene A e feita a interação.
        taxid_interactor_B: código da espécie na qual foi retirado o gene B e feita a interação.
        publication_1st_author: campo que armazena o nome do autor que fez a primeira publicação relacionada à uma dada interação.
        publication_identifiers: código no pubmed da publicação citada acima.
        source_database: fonte de onde os dados foram retirados.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.
        confidence_values: valores exclusivos da base relacionadas ao mi-score.

    MINT: Tabela que contém as informações da base de dados do MINT.
        mint_id_A: código identificador do gene na base de dados do MINT para o interactor A (idenficador não oficial - gerado pelos desenvolvedores )
        mint_id_B: código identificador do gene na base de dados do MINT para o interactor B (idenficador não oficial - gerado pelos desenvolvedores )
        taxid_interactor_A: código da espécie na qual foi retirado o gene A e feita a interação.
        taxid_interactor_B: código da espécie na qual foi retirado o gene B e feita a interação.
        interaction_type: campo que armazena o nome do tipo da interação realizada.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.  
        interaction_identifier: código identificador do tipo de interação.
        curation_deph: campo que armazena o nome do campo responsável pela curácia dos dados.      


# **Modelo Lógico**
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/modelos/modelo_log_final.jpg)

# **Modelo Físico**

    CREATE TABLE CONTACT (
    contactid INTEGER PRIMARY KEY,
    typeid INTEGER,
    description VARCHAR(200))

    CREATE TABLE RESEARCHER_CONTACT (
    id_researcher INTEGER,
    contactid INTEGER,
    FOREIGN KEY(contactid) REFERENCES CONTACT (contactid))

    CREATE TABLE TYPE (
    typeid INTEGER PRIMARY KEY,
    description VARCHAR(200))

    CREATE TABLE RESEACHER (
    id_researcher INTEGER PRIMARY KEY,
    name VARCHAR(200),
    purpose VARCHAR(200),
    country VARCHAR(100),
    institution VARCHAR(200),
    state VARCHAR(100),
    e-mail VARCHAR(200))

    CREATE TABLE INTACT (
    intactid_A INTEGER PRIMARY KEY,
    intactid_B INTEGER,
    interaction_detection_method VARCHAR(30),
    publication_first_author VARCHAR(30),
    publication_year INTEGER,
    publication_identifier INTEGER,
    taxid_interactor_A INTEGER,
    taxid_interactor_B INTEGER,
    interaction_identifier VARCHAR(30),
    confidence_value INTEGER,
    uniprotkbid_A VARCHAR(10))

    CREATE TABLE SEARCH (
    id_researcher INTEGER,
    uniprotkbid_A VARCHAR(10),
    FOREIGN KEY(id_researcher) REFERENCES RESEACHER (id_researcher))

    CREATE TABLE MASTER (
    gene_symbol_A VARCHAR(30),
    gene_symbol_B VARCHAR(30),
    uniprotkbid_A VARCHAR(50) PRIMARY KEY,
    uniprotkbid_B VARCHAR(50))

    CREATE TABLE MINT (
    mintid_A VARCHAR(10) PRIMARY KEY,
    mintid_B VARCHAR(10),
    interaction_detection_method VARCHAR(10),
    publication_first_author VARCHAR(30),
    publication_year INTEGER,
    taxid_interactor_A INTEGER,
    taxid_interactor_B INTEGER,
    intact_miscore INTEGER,
    uniprotkbid_A VARCHAR(10),
    FOREIGN KEY(uniprotkbid_A) REFERENCES MASTER (uniprotkbid_A))

    CREATE TABLE BIOGRID (
    biogridid_A INTEGER PRIMARY KEY,
    biogridid_B VARCHAR(10),
    entrezgeneid_A INTEGER,
    entrezgeneid_B INTEGER,
    interaction_detection_method VARCHAR(30),
    publication_first_author VARCHAR(30),
    publication_year INTEGER,
    publication_identifier INTEGER,
    taxid_interactor_A INTEGER,
    taxid_interactor_B INTEGER,
    uniprotkbid_A VARCHAR(10),
    interaction_identifier INTEGER,
    FOREIGN KEY(uniprotkbid_A) REFERENCES MASTER (uniprotkbid_A))

    CREATE TABLE HPRD (
    hprdid_A INTEGER PRIMARY KEY,
    hprdid_B INTEGER,
    entrezgeneid INTEGER,
    nucleotide_acession VARCHAR(30),
    omimid INTEGER,
    swissprotid VARCHAR(30),
    main_name VARCHAR(100),
    protein_accession VARCHAR(10),
    uniprotkbid_A VARCHAR(10),
    FOREIGN KEY(uniprotkbid_A) REFERENCES MASTER (uniprotkbid_A))

    ALTER TABLE CONTACT ADD FOREIGN KEY(typeid) REFERENCES TYPE (typeid)
    ALTER TABLE RESEARCHER_CONTACT ADD FOREIGN KEY(id_researcher) REFERENCES RESEACHER (id_researcher)
    ALTER TABLE INTACT ADD FOREIGN KEY(uniprotkbid_A) REFERENCES MASTER (uniprotkbid_A)
    ALTER TABLE SEARCH ADD FOREIGN KEY(uniprotkbid_A) REFERENCES MASTER (uniprotkbid_A)


# **Insert aplicado nas tabelas do banco de dados**
### Detalhamento das informações
    <JENNIFER>

### Inclusão do script para criação de tabela e inserção dos dados
    O script pode ser encontrado [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/sql/script.sql)



# **Tabelas e principais consultas**
### Consultas das tabelas com todos os dados inseridos (todas)


