# **Componentes**
Ana Rúbia & Jennifer

# **Introdução e Motivação**
   Na área de ciências biológicas são usadas quatro principais bases de dados de interação proteína-proteína: Mint, IntAct, HPRD e BioGrid. No entanto,  há uma grande dificuldade para fazer a  equivalência entre os identificadores das proteínas entre essas bases. Com o intuito de auxiliar os biólogos no processo de análise das proteínas , propomos um sistema que realize a integração semântica dos identificadores fornecidos por cada base, para apresentando como entrada as bases de dados obter-se como resultado uma única base integrada na qual as proteínas são mapeadas por um único identificador, dando aos biólogos uma gama maior de objetos a serem analisados podendo gerar melhores ou até mesmo novos resultados na pesquisa.

# **Mini-mundo**
   É desejado um sistema que faça a integração das quatro bases mais usadas de interação proteína-proteína, são elas: Mint, HRPD, IntAct e Biogrid.
  
   Do HPRD deseja-se saber: o identificador do próprio  HPRD, da base de dados do  entrezgene, do  OMIM e do swissprot - que usa o uniprotkb - e o nome principal dos genes.

   Do BioGrid deseja-se saber: o identificador do próprio BioGrid e a correspondência desse identificador na base de dados uniprotkb; o tipo de interação aplicada aos genes, o método de detecção da interação, os identificadores das interações, o primeiro autor a publicar algo relacionado àquela interação, o ano da publicação e o identificador da publicação.

Do MINT deseja-se saber: o identificador na base de dados uniprotkb, o tipo de interação aplicada aos genes,o identificador da interação, o método de detecção da interação, o primeiro autor a publicar algo relacionado àquela interação, o ano da publicação e o identificador da publicação.

Da base de dados do IntAct, deseja-se saber: o identificador na base de dados uniprotkb, o método de detecção da interação,o tipo de interação aplicada aos genes,o identificador da interação, o primeiro autor a publicar algo relacionado àquela interação, o ano da publicação e o identificador da publicação.

Das tabelas é desejável que o usuário possa fazer o download  completo e que ele também possa escolher os atributos que desejar, além de poder apenas consultar por um dado identificador no próprio sistema, sem necessidade de download.

Do usuário deseja-se saber: o motivo do download ou seja, para que ele vai usar a tabela, qual instituição ele pertence, qual região ele reside. Da região deseja-se saber: país e o estado.

 

# **Rascunhos Básicos da Interface (Mockups)**
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/mockup/home.png)

As demais telas podem ser visualizadas [aqui](https://github.com/annavicente/trab01/tree/desenvolvimento/Imagens/mockup/img).

# **Modelo Conceitual**

    Notação Entidade Relacionamento
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/modelos/conceitual_final.jpg)

    Notação UML (Caso esteja fazendo a disciplina de análise)
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/modelos/2016-11-29.png)

###Validação do Modelo Conceitual
    [Grupo01]: Brendon
    [Grupo02]: Edson

###Decisões de Projeto

    a) Usamos o esquema de herança suportada pelo postgres.
    b) Optamos por todos os campos serem simples, pois não havia a necessidade de existirem outros tipos.
    c) Utilizamos códigos para identificar cada interação das bases.

###Descrição dos Dados

    RESEARCHER: Tabela que contém os dados do pesquisador.
        name: campo que armazena o nome do pesquisador.
        purpose: campo que contém o motivo pelo qual o pesquisador deseja os dados.
        country: campo que armazena o país de onde o pesquisador está acessando a base.
        state: campo que armazena o estado de onde o pesquisador está acessando a base.
        institution: instituição na qual pertence o pesquisador.
        email: campo que armazena o endereço eletrônico do pesquisador.
        cod_researcher: campo que armazena o identificador do pesquisador.

    
    CONTACT: Tabela que contém os dados de contato do pesquisador.
        cod_contact: campo que armazena o identificador do contato.
        description: campo que armazena a informação do contato.


    TYPE: Tabela que contém o mapeamento dos tipos de contato.
        cod_type: campo que armazena o identificador do tipo de contato.
        descrição: campo que armazena o nome do tipo de contato.


    MASTER: Tabela que contém os atributos em comum entre todas as entidades.
        uniprotkb_A: código identificador do gene na base de dados do uniprotkb para o interactor A.
        uniprotkb_B: código identificador do gene na base de dados do uniprotkb para o interactor B.
        gene_symbol_A: nome do gene do interactor A.
        gene_symbol_B: nome do gene do interactor B.


    HPRD: Tabela que contém as informações da base de dados do HPRD.
        cod: código identificador da interação entre os genes na base de dados HPRD.
        hprd_A: código identificador do gene na base de dados do HPRD para o interactor A.
        hprd_B: código identificador do gene na base de dados do HPRD para o interactor B.
        protein_accession_A: identifica o registro de sequência da proteína A.
        protein_accession_B: identifica o registro de sequência da proteína B.

    
    BIOGRID: Tabela que contém as informações da base de dados do BioGrid.
        biogrid_A: código identificador do gene na base de dados do BioGrid para o interactor A.
        biogrid_B: código identificador do gene na base de dados do BioGrid para o interactor B.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.
        publication_first_author: campo que armazena o nome do autor que fez a primeira publicação relacionada à uma dada interação.
        publication_identifier: código no pubmed da publicação citada acima.
        publication_year: campo que informa o ano de publicação do estudo 
        interaction_type: campo que armazena o nome do tipo da interação realizada.


    INTACT: Tabela que contém as informações da base de dados do IntAct.
        cod: código identificador da interação entre os genes na base de dados intAct.
        publication_first_author: campo que armazena o nome do autor que fez a primeira publicação relacionada à uma dada interação.
        publication_identifier: código no pubmed da publicação citada acima.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.
        interaction_identifier: identificador do tipo de interação.
   

    MINT: Tabela que contém as informações da base de dados do MINT.
        cod: código identificador da interação entre os genes na base de dados MINT.
        interaction_detection_method: campo que armazena o nome do método de detecção da interação.  
        publication_first_author: campo que armazena o nome do autor que fez a primeira publicação relacionada à uma dada interação.
        publication_identifier: código no pubmed da publicação citada acima.
        interaction_identifier: identificador do tipo de interação.
       

# **Modelo Lógico**
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/modelos/modelo_log_final.jpg)


# **Modelo Físico**

    CREATE TABLE MASTER(
    uniprotkb_B varchar(100),
    uniprotkb_A varchar(100),
    gene_symbol_A varchar(100),
    gene_symbol_B varchar(100),
    PRIMARY KEY (uniprotkb_A)
    );

    CREATE TABLE HPRD (
    HPRD_A INT,
    protein_accession_A VARCHAR(100),
    HPRD_B INT,
    protein_accession_B VARCHAR(100),
    cod SERIAL,
    PRIMARY KEY(cod)
    ) INHERITS (MASTER);

    CREATE TABLE BioGrid(
    biogrid_A INT,
    biogrid_B INT,
    interaction_detection_method VARCHAR(50),
    publication_first_author VARCHAR(100),
    publication_year INT,
    interaction_type VARCHAR(50),
    publication_identifier INT,	
    interaction_identifier INT,
    cod SERIAL,
    PRIMARY KEY (cod)
    )INHERITS (MASTER);

    CREATE TABLE MINT(
    interaction_detection_method VARCHAR(50),
    publication_first_author VARCHAR(100),
    publication_year INT,
    interaction_type VARCHAR(50),
    publication_identifier INT,
    interaction_identifier VARCHAR(50),
    cod SERIAL,
    PRIMARY KEY (cod)
    )INHERITS (MASTER);

    CREATE TABLE INTACT(
    interaction_detection_method VARCHAR(50),
    publication_first_author VARCHAR(100),
    publication_year INT,
    interaction_type VARCHAR(50),
    publication_identifier INT,
    interaction_identifier VARCHAR(50),
    cod SERIAL,
    PRIMARY KEY(cod)
    )INHERITS (MASTER);

    CREATE TABLE RESEARCHER (
    cod INT,
    name VARCHAR(200),
    purpose VARCHAR(200),
    country VARCHAR(100),
    institution VARCHAR(200),
    state VARCHAR(100),
    email VARCHAR(200),
    PRIMARY KEY(cod));

    CREATE TABLE TYPE (
    cod INT PRIMARY KEY,
    description VARCHAR(200));

    CREATE TABLE CONTACT (
    cod INT PRIMARY KEY,
    cod_type INTEGER,
    description VARCHAR(200));

    CREATE TABLE SEARCH (
    cod_researcher INTEGER,
    uniprotkb_a VARCHAR(10),
    FOREIGN KEY(cod_researcher) REFERENCES RESEARCHER (cod));


    CREATE TABLE RESEARCHER_CONTACT (
    cod_researcher INTEGER,
    cod_contact INTEGER,
    FOREIGN KEY(cod_contact) REFERENCES CONTACT (cod));

    ALTER TABLE CONTACT ADD FOREIGN KEY(cod_type) REFERENCES TYPE (cod);
    ALTER TABLE RESEARCHER_CONTACT ADD FOREIGN KEY(cod_researcher) REFERENCES RESEACHER (cod);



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

O script utilizando samples pode ser encontrado [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/sql/script.sql). <br>
As transformações utilizando pentaho data integration para inserção de todos os dados podem ser encontradas [aqui](https://github.com/annavicente/trab01/tree/desenvolvimento/popular-banco).



# **Tabelas e principais consultas**
### Consultas das tabelas com todos os dados inseridos (Todas)
    SELECT * FROM biogrid;
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/biogrid-select.png)
As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#consultas-das-tabelas-com-todos-os-dados-inseridos-todas).


### Consultas das tabelas com filtros WHERE (Mínimo 3)
    SELECT gene_symbol_a, gene_symbol_b FROM biogrid WHERE gene_symbol_a = 'MAP2K4';
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/biogrid-where.png)
<br>As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#consultas-das-tabelas-com-filtros-where-mínimo-3-).
### Consultas que usam operadores lógicos, aritméticos e campos renomeados (Mínimo 2)
    SELECT gene_symbol_a AS "gene A", gene_symbol_b AS "gene B" FROM biogrid WHERE gene_symbol_a LIKE'A%' AND gene_symbol_b LIKE'A%';
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/like-biogrid.png)
<br>As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#consultas-que-usam-operadores-lógicos-aritméticos-e-campos-renomeados-mínimo-2).

### Consultas que usam operadores like (Mínimo 3)
    SELECT gene_symbol_a, gene_symbol_b FROM biogrid WHERE gene_symbol_a LIKE'A%';
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/like-biogrid.png)
<br>As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#consultas-que-usam-operadores-like-mínimo-3).

### Atualização e exclusão de dados (Mínimo 6)
    UPDATE biogrid SET gene_symbol_a = 'Breast Cancer' WHERE gene_symbol_a = 'BRCA1';
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/biogrid-update.png)
As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#atualização-e-exclusão-de-dados-mínimo-6).

### Consultas com junção e ordenação (Todas junções)
    SELECT master.gene_symbol_a AS mA, master.gene_symbol_b AS mB,
    mint.gene_symbol_a AS miA, mint.gene_symbol_b AS miB, intact.gene_symbol_a AS
    intA, intact.gene_symbol_b AS intB, biogrid.gene_symbol_a AS bioA, biogrid.gene_symbol_b AS bioB,
    hprd.gene_symbol_a AS hA, hprd.gene_symbol_b AS hB 
    FROM master
    LEFT JOIN mint ON(master.uniprotkb_a = mint.uniprotkb_a)
    LEFT JOIN biogrid ON(master.uniprotkb_a = biogrid.uniprotkb_a)
    LEFT JOIN HPRD ON(master.uniprotkb_a = HPRD.uniprotkb_a)
    LEFT JOIN intact ON(master.uniprotkb_a = intact.uniprotkb_a)
    ORDER BY master.gene_symbol_a LIMIT 10;
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/all-join.png)
As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#consultas-com-junção-e-ordenação-todas-junções).

### Consultas com GROUP BY (Mínimo 5)
    SELECT gene_symbol_a,COUNT(gene_symbol_b) AS qtd FROM biogrid
    GROUP BY gene_symbol_a;
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/groupby-biogrid.png)
<br>As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#consultas-com-group-by-mínimo-5).

### Consultas com LEFT e RIGHT JOIN (Mínimo 4)

### Consultas com SELF JOIN e VIEW (Todas possíveis)

### Subconsultas (Mínimo 3)
    SELECT publication_first_author, publication_year FROM biogrid
    WHERE publication_year IN (SELECT publication_year FROM biogrid WHERE publication_year>1900 AND publication_year<2002) LIMIT 100;
![](https://github.com/annavicente/trab01/blob/desenvolvimento/Imagens/consultas/biogrid-sub.png)
<br>As demais consultas podem ser encontradas [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/consultas.md#subconsultas-mínimo-3).


Todos os códigos sql das consultas pode ser obtido [aqui](https://github.com/annavicente/trab01/blob/desenvolvimento/sql/consultas.sql).

# **Atualização da documentação dos slides para apresentação final (Mínimo 6 e Máximo 10)**
A apresentação pode ser encontrada [aqui](https://docs.google.com/presentation/d/11dxCGkd4yuUv0QEYa70foIImJjnR_ad-SBlTIXdIL9A/edit?usp=sharing).<br>
# **Dificuldades encontradas pelo grupo**

(1) Informações difíceis de entender por conter termos e significados específicos de uma área na qual não pertencemos;<br>
(2) Informações fragmentadas e em outro idioma;<br>
(3) Dificuldade em projetar o modelo conceitual; <br>
(4) Aprender expressões regulares;<br>