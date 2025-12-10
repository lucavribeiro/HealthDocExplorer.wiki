O HealthDocExplorer tem como objetivo permitir a um usuário realizar buscas semânticas sobre uma base de dados composta por metadados de documentos públicos relacionados à área da saúde. O projeto permite que um usuário faça uma busca por palavra-chave ou por um PDF, do qual são extraídas palavras-chave, e a partir destes termos, são buscadas na base as informações de outros PDFs que tenham associadas palavras-chave similares. Esses metadados incluem informações como tópicos, palavras-chave, links de acesso aos documentos e quantidade de páginas. O público-alvo do projeto são pesquisadores e profissionais da área da saúde, que podem se beneficiar de uma forma mais eficiente e inteligente de localizar documentos relevantes.


# Função principal do Projeto
- Ferramenta de busca e exploração semântica sobre uma base de dados composta por metadados de documentos públicos em PDF relacionados à área da saúde, organizada em um banco de dados em grafo.

# Principais Funcionalidades
- Busca semântica por palavra-chave, permitindo localizar documentos cujas palavras-chave associadas sejam semanticamente semelhantes ao termo consultado.
- Busca por documento (PDF), em que o usuário fornece um arquivo e o sistema extrai automaticamente palavras-chave para encontrar outros documentos semanticamente relacionados.

# Usuários-alvo

- Pesquisadores da área da saúde

- Profissionais da saúde interessados em localizar documentos técnicos, relatórios e publicações públicas relevantes

- Estudantes de graduação e pós-graduação em áreas da saúde, ciência de dados aplicada à saúde e informática biomédica

- Demais usuários interessados em exploração semântica de documentos técnicos na área da saúde

# Natureza do programa
- MVP (Produto Mínimo Viável) com funcionalidades iniciais de objetivo implementadas
- Prova de conceito em desenvolvimento de integração de tecnologias de Grafo e buscas semânticas

# Ressalvas
Este projeto apresenta oportunidades de expansões e de melhorias.

Como oportunidades de melhoria destacam-se:
- Desenvolvimento mais robusto do Front-End do projeto, incluindo uma disponibilização mais direta dos tópicos presentes na base ou um subgrafo que ilustre o resultado retornado pelas buscas
- Extração mais eficiente de Tópicos, utilizando ferramentas como Scikit-learn e Bertopic

Como expansões destacam-se:
- Adicionar mais link de fontes e mais tópicos para poder associar, desenvolvendo uma base mais robusta
- Usar informações de outros domínios, não necessariamente da área da saúde, bastando fornecer os tópicos e links apropriados

Além disso, o projeto foi desenvolvido fazendo uso de uma instância gratuita do Neo4j. Uma instância profissional poderia liberar melhor capacidade de armazenamento e funcionalidades disponibilizadas somente com recursos premium, como funções de Graph Data Science que permitiriam aprimorar o projeto.
