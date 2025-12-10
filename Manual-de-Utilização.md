# Instalação e execução da aplicação:
1. Pré-Requisitos:
- Python 3.11 ou superior
- Instância em Neo4j Aura
  
2. Criar ambiente vritual e instalar as dependências
  ```
  python -m venv venv

  venv\Scripts\activate # Windows
  source venv/bin/activate # Linux

  pip install -r requirements.txt
  ```

3. Adicionar variáveis de ambiente no arquivo .env:
```
NEO4J_URI
NEO4J_USERNAME
NEO4J_PASSWORD
```
Essas 3 variáveis são encontradas ao criar uma instância no Neo4j Aura

4. Rodar a aplicação:
```
streamlit run app.py
```

# Uso da busca por palavra-chave

A funcionalidade de busca por palavra-chave permite ao usuário localizar documentos públicos cujos metadados estejam semanticamente relacionados ao termo informado.

1. Selecionar o tipo de busca

Na interface principal da aplicação, selecione a opção “Busca por Palavra-Chave”.

2. Inserir a palavra-chave

Digite no campo de texto uma palavra ou termo relacionado ao tema de interesse (por exemplo: brain, public health, epidemiology).

3. Executar a busca

Após inserir o termo desejado, pressione a tecla Enter ou clique no botão de busca disponível na interface.

4. Visualizar os resultados

O sistema processará a consulta e exibirá os resultados em formato de tabela. Para cada documento retornado, são apresentados os seguintes metadados:

- Palavra-chave armazenada no sistema com maior similaridade semântica ao termo buscado

- Tópico associado ao documento

- Fonte pública (URL) para acesso ao documento

- Número de páginas do documento

# Uso da busca por documento 

A funcionalidade de busca por documento permite identificar documentos semanticamente semelhantes a um arquivo PDF fornecido pelo usuário.

1. Selecionar o tipo de busca

Na interface principal, selecione a opção “Upload de PDF”.

2. Enviar o arquivo

Utilize o seletor de arquivos para enviar um documento em formato PDF que esteja relacionado ao tema de interesse.

3. Executar a análise

Após o envio do arquivo, o sistema extrai automaticamente o texto e as palavras-chave do documento e realiza a busca semântica na base de dados.

4. Visualizar os resultados

Os resultados da busca são apresentados em formato de tabela, contendo:

- Palavra-chave armazenada no sistema com maior similaridade semântica ao termo buscado

- Tópico associado ao documento

- Fonte pública (URL) para acesso ao documento

- Número de páginas do documento

Além disso, o sistema exibe informações adicionais sobre o documento enviado, como as palavras-chave extraídas e o número de páginas.

