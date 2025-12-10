# Estrutura
``` 
├── data
│   ├── links.txt
│   └── topics.json
│
├── notebooks
│   ├── get_pdfs.ipynb
│   ├── neo4j_load.ipynb
│   └── pdf_analysis.ipynb
|
├── utils
│   ├── display_utils.py
│   ├── document_utils.py
│   └── neo4j_utils.py
│
├── .env
├── .gitignore
├── app.py
├── README.md
├── requirements.txt
└── search.py
```

Na pasta data, encontram-se os seguintes arquivos:
- links.txt: um arquivo em que cada linha é o link para permitir que seja feito o download de pdfs para serem carregados.
- topics.json: um arquivo que contém alguns tópicos e algumas palavras associadas ao mesmo para poder assoicar ao PDF.

Esses arquivos permitem expandir ou adaptar facilmente a base de dados, possibilitando o uso do sistema em outros domínios além da área da saúde, bastando ajustar os links e os tópicos conforme o novo contexto.

Na pasta notebooks, temos os arquivos jupyter para fazer gerar uma base de dados em Neo4j:
- get_pdfs.ipynb: arquivo responsável por fazer um Web Scrapping e salvar os documentos PDFs localmente. Esse arquivo gera um outro arquivo (.json) em que são armazenados a fonte e o path do PDF.
- pdf_analysis.ipynb: arquivo responsável por fazer a análise dos PDFs, associando cada um a um tópico e a palavras-chave, fazendo uso do arquivo de output do notebook anterior. Esse arquivo gera um outro (.json) em que são armazenados a fonte, o tópico, as palavras-chave e o número de páginas do documento.
- neo4j_load.ipynb: arquivo responsável por fazer o carregamento dos metadados do PDF em um base de Grafo Neo4j.

Na pasta utils, estão presentes arquivos com funções auxiliares:
- display_utils.py: arquivo com funções para fazer o display e formatação de resultados em Streamlit.
- document_utils.py: arquivo com funções para fazer análises de texto.
- neo4j_utils: arquivo com funções para executar queries e averiguar conexões com o banco Neo4j.

Os demais arquivos:
- app.py: arquivo principal pelo controle da aplicação.
- search.py: arquivo com as funções de busca em Neo4j, tanto a busca por palavra-chave quanto a busca por documento similares.
- .env: arquivo com variáveis de ambiente de conexão com o Neo4j.
- requirements.txt: arquivo com dependências do projeto.

# Pipeline de Carregamento dos Dados
O pipeline a seguir ilustra o formato para poder carregar os dados na base em Neo4j e permitir as consultas em cypher para realizar as buscas semânticas:
<img width="840" height="498" alt="image" src="https://github.com/user-attachments/assets/e4487220-7bc4-4b22-861e-4bdf43fc3148" />


# Base de Dados
A base de Grafos em Neo4j permite navegar por nós através de relacionamentos fazendo buscas com a linguagem Cypher.

## Nós

### Document
São os nós referentes aos metadados dos documentos encontrados. Esses nós possuem duas propriedades:
- source: link da página em que se encontra o documento
- num_pages: número de páginas em PDF

### Keyword
São os nós referentes às palavras-chave dos documentos, as quais auxiliam nas buscas. Possuem duas propriedades:
- name: termo em linguagem natural
- embedding: representação vetorial do termo para permitir buscas semânticas

### Topic
São os nós referentes aos tópicos dos documentos. São os tópicos presentes no arquivo topics.json. Possuem uma propriedade:
- name: nome do tópico

## Relacionamentos

### HAS_ASSOCIATED_TOPIC
Representa o relacionamento entre um nó de Document com um nó de Topic


### HAS_KEYWORD
Representa o relacionamento entre um nó de Document com um nó de Keyword

A imagem a seguir ilustra a modelagem que armazena as informações na base:
<img width="1001" height="414" alt="visualisation" src="https://github.com/user-attachments/assets/2fb9a3c4-142a-4866-85c0-7c2929ab5b15" />
