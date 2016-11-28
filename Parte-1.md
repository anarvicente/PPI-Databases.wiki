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
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/modelos/conceitual_final.jpg)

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
        description: campo que armazena a informação do contato.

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
        protein_accession_A: identifica o registro de sequência da proteína A.
        protein_accession_B: identifica o registro de sequência da proteína B.

    
    BIOGRID: Tabela que contém as informações da base de dados do BioGrid.
        biogrid_id_A: código identificador do gene na base de dados do BioGrid para o interactor A.
        biogrid_id_B: código identificador do gene na base de dados do BioGrid para o interactor B.
        entrezgene_A: código identificador do gene na base de dados do Entrez Gene para o interactor A.
        entrezgene_B: código identificador do gene na base de dados do Entrez Gene para o interactor B.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.
        publication_1st_author: campo que armazena o nome do autor que fez a primeira publicação relacionada à uma dada interação.
        publication_identifiers: código no pubmed da publicação citada acima.
        publication_year: campo que informa o ano de publicação do estudo 
        interaction_type: campo que armazena o nome do tipo da interação realizada.
        taxid_interactor_A: código da espécie na qual foi retirado o gene A e feita a interação.
        taxid_interactor_B: código da espécie na qual foi retirado o gene B e feita a interação.
        source_database: fonte de onde os dados foram retirados.

    INTACT: Tabela que contém as informações da base de dados do IntAct.
        intact_id_A: código identificador do gene na base de dados do IntAct para o interactor A.
        taxid_interactor_A: código da espécie na qual foi retirado o gene A e feita a interação.
        taxid_interactor_B: código da espécie na qual foi retirado o gene B e feita a interação.
        publication_1st_author: campo que armazena o nome do autor que fez a primeira publicação relacionada à uma dada interação.
        publication_identifier: código no pubmed da publicação citada acima.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.
        interaction_identifier: identificador do tipo de interação.
   

    MINT: Tabela que contém as informações da base de dados do MINT.
        mint_id_A: código identificador do gene na base de dados do MINT para o interactor A (identificador não oficial - gerado pelos desenvolvedores )
        taxid_interactor_A: código da espécie na qual foi retirado o gene A e feita a interação.
        taxid_interactor_B: código da espécie na qual foi retirado o gene B e feita a interação.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.  
        intact_miscore: pontuação baseada na anotação de cada instância de interação binária.

# **Modelo Lógico**
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/modelos/modelo_log_final.jpg)


# **Modelo Físico**

    CREATE TABLE CONTACT (
    contactid SERIAL PRIMARY KEY,
    typeid INTEGER,
    description VARCHAR(200));

    CREATE TABLE RESEARCHER_CONTACT (
    id_researcher INTEGER,
    contactid INTEGER,
    FOREIGN KEY(contactid) REFERENCES CONTACT (contactid));

    CREATE TABLE TYPE (
    typeid SERIAL PRIMARY KEY,
    description VARCHAR(200));

    CREATE TABLE RESEARCHER (
    id_researcher SERIAL PRIMARY KEY,
    name VARCHAR(200),
    purpose VARCHAR(200),
    country VARCHAR(100),
    institution VARCHAR(200),
    state VARCHAR(100),
    email VARCHAR(200));

    CREATE TABLE INTACT (
    intactid_A SERIAL PRIMARY KEY,
    interaction_detection_method VARCHAR(30),
    publication_first_author VARCHAR(30),
    publication_year INTEGER,
    publication_identifier INTEGER,
    taxid_interactor_A INTEGER,
    taxid_interactor_B INTEGER,
    interaction_identifier VARCHAR(30),
    confidence_value FLOAT
    )INHERITS (MASTER);

    CREATE TABLE SEARCH (
    id_researcher INTEGER,
    uniprotkbid_A VARCHAR(10),
    FOREIGN KEY(id_researcher) REFERENCES RESEACHER (id_researcher));

    CREATE TABLE MASTER (
    gene_symbol_A VARCHAR(30),
    gene_symbol_B VARCHAR(30),
    uniprotkbid_A VARCHAR(50) PRIMARY KEY,
    uniprotkbid_B VARCHAR(50));

    CREATE TABLE MINT (
    mintid_A SERIAL PRIMARY KEY,
    interaction_detection_method VARCHAR(10),
    publication_first_author VARCHAR(30),
    publication_year INTEGER,
    taxid_interactor_A INTEGER,
    taxid_interactor_B INTEGER,
    intact_miscore FLOAT
    )INHERITS (MASTER);

    CREATE TABLE BIOGRID (
    biogridid_A INTEGER PRIMARY KEY,
    biogridid_B INTEGER,
    entrezgeneid_A INTEGER,
    entrezgeneid_B INTEGER,
    interaction_detection_method VARCHAR(30),
    publication_first_author VARCHAR(30),
    publication_year INTEGER,
    publication_identifier INTEGER,
    taxid_interactor_A INTEGER,
    taxid_interactor_B INTEGER,
    interaction_identifier INTEGER
    )INHERITS (MASTER);


    CREATE TABLE HPRD (
    HPRDid_A INT,
    protein_accession_A VARCHAR(100),
    HPRDid_B INT,
    protein_accession_B VARCHAR(100),
    PRIMARY KEY (HPRDid_A)
    ) INHERITS (MASTER);

    ALTER TABLE CONTACT ADD FOREIGN KEY(typeid) REFERENCES TYPE (typeid);
    ALTER TABLE RESEARCHER_CONTACT ADD FOREIGN KEY(id_researcher) REFERENCES RESEACHER (id_researcher);



# **Insert aplicado nas tabelas do banco de dados**
### Detalhamento das informações

a) https://thebiogrid.org/download.php – documento BIOGRID-ALL – dados da base biogrid;<br>
http://hprd.org/download – dados da base HPRD;<br>
http://mint.bio.uniroma2.it/download.html – download all data – dados da base Mint<br>
http://www.ebi.ac.uk/intact/downloads;jsessionid=5A7B2B983E059A00EDB68376C907CD66 opção intacti.zip – dados da base IntAct<br>

b) código de expressões regulares [aqui](https://github.com/annavicente/trab01/tree/desenvolvimento/codigos).<br>

c) Informações sobre as bases:<br>
		http://mint.bio.uniroma2.it/ - base de dados Mint<br> 
		http://www.ebi.ac.uk/intact/ - Base de dados IntAct<br>
		http://hprd.org/ - Base de dados HPRD<br>
		https://thebiogrid.org/ - Base de dados Biogrid<br>
	
Sobre a integração das bases:<br>
uniprotkb - http://www.uniprot.org/<br> 

### Inclusão do script para criação de tabela e inserção dos dados

O script pode ser encontrado [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/sql/script.sql).



# **Tabelas e principais consultas**
### Consultas das tabelas com todos os dados inseridos (Todas)

![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-BIOGRID.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-HPRD.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-INTACT.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-MINT.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-MASTER.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-CONTACT.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-RESEARCHER.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-RESEARCHER_CONTACT.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-SEARCH.png)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-1-TYPE.png)

### Consultas das tabelas com filtros WHERE (Mínimo 3)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-2-where.png)
### Consultas que usam operadores lógicos, aritméticos e campos renomeados (Mínimo 2)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-3-operadores-logicos.png)
### Consultas que usam operadores like (Mínimo 3)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/9-4-operador-like.png)
### Atualização e exclusão de dados (Mínimo 6)

### Consultas com junção e ordenação (Todas junções)

### Consultas com GROUP BY (Mínimo 5)

### Consultas com LEFT e RIGHT JOIN (Mínimo 4)

### Consultas com SELF JOIN e VIEW (Todas possíveis)

### Subconsultas (Mínimo 3)

# **Atualização da documentação dos slides para apresentação final (Mínimo 6 e Máximo 10)**

# **Dificuldades encontradas pelo grupo**

(1) Informações difíceis de entender por conter termos e significados específicos de uma área na qual não pertencemos;<br>
(2) Informações fragmentadas e em outro idioma;<br>
(3) Dificuldade em projetar o modelo conceitual; <br>
(4) Aprender expressões regulares;<br>
(5)