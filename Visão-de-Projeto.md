Essa seção inclui alguns cenários que ilustram o funcionamento do projeto desenvolvido.

# Cenários Positivos

## Cenário Positivo 1 

Arquimedes é um pesquisador da área de neurociência que está conduzindo um estudo sobre o funcionamento do cérebro humano. Para apoiar sua pesquisa, ele acessa o sistema HealthDocExplorer com o objetivo de localizar publicações, artigos e pesquisas públicas relacionadas a esse tema.

Ao acessar o sistema, ele seleciona a opção de "Keyword" para poder fazer uma busca por palavras-chave e encontrar metadados de documentos que estejam associados. O pesquisador digita "_brain_" no campo de busca, pressiona a tecla _Enter_. A partir disso, o sistema consulta a base de dados e retorna os resultados dos documentos relevantes para a busca no formato de tabela, contendo:
- A fonte para o documento ser encontrado publicamente
- O número de páginas em PDF
- O tópico associado ao documento
- A palavra-chave associada similar à buscada

A partir dessas informações, Arquimedes consegue avaliar quais documentos possuem tópicos e palavras-chave relevantes para sua pesquisa, podendo acessá-los diretamente por meio da url da fonte pública disponibilizada pelo sistema.

## Cenário Positivo 2

Parmênides é um estudante de Ciência de Dados que está desenvolvendo um projeto acadêmico na área da saúde. Para aprimorar seu trabalho com pesquisas e referências, ele deseja localizar documentos públicos semanticamente semelhantes a um PDF sobre saúde pública que já possui.

Para isso, Parmênides acessa o sistema **HealthDocExplorer** e seleciona a opção "Upload PDF". Em seguida, ele fornece o arquivo desejado ao sistema. O **HealthDocExplorer** realiza automaticamente a extração de texto e palavras-chave do documento enviado e utiliza essas informações para executar uma busca semântica na base de dados e retorna retorna as palavras-chave extraídas e também os resultados da busca pelos documentos relevantes para a busca no formato de tabela, contendo:
- A fonte para o documento ser encontrado publicamente
- O número de páginas em PDF
- O tópico associado ao documento
- A palavra-chave associada similar à buscada

Dessa forma, Parmênides consegue identificar rapidamente documentos relevantes e relacionados ao seu tema de estudo, facilitando a ampliação das referências utilizadas em seu projeto acadêmico.

# Cenários Negativos

## Cenário Negativo 1 

Heráclito é um estudante de astronomia que conheceu o projeto **HealthDocExplorer** e desejou testá-lo. O estudante decidiu fazer uma busca por palavra-chave pelo termo "spaceship" e, então, seleciona a opção de "Keyword", digita o termo e pressiona a tecla _Enter_. O sistema faz uma busca pelas palavras-chave similares, porém, como não há documentos na base com esse domínio, nenhum termo foi similar para ser retornado e o sistema exibe a mensagem "No results to display".

## Cenário Negativo 2 

Tales é um doutor em infecções regionais e possui um documento PDF com relatos sobre algumas doenças. Ele deseja encontrar fontes públicas que possam ter relatos similares e utiliza o projeto **HealthDocExplorer**. Ele, então, seleciona a opção "Upload PDF", porém se engana e sobe um outro documento, sobre o mercado financeiro. O sistema extrai as palavras-chave do documento fornecido e faz uma busca pelas palavras-chave similares na base,, porém, como não hpa documento com esse domínio, nenhum termo foi similar para ser retornado e o sistema exibe as palavras-chave extraídas e a mensagem "No results found for the uploaded document".
