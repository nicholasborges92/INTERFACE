# INTERFACE
Este repositório reúne o código-fonte da interface local desenvolvida como demonstrador de apoio à organização de quantitativos, mapeamentos de serviços, registros de custos e sugestões de classificação.

Interface local de apoio à organização de quantitativos e custos

Este repositório reúne o código-fonte da interface local desenvolvida como demonstrador de apoio à organização de quantitativos, mapeamentos de serviços, registros de custos e sugestões de classificação. A interface foi utilizada no estudo de caso de terraplenagem rodoviária descrito no artigo indicado ao final deste arquivo.

A ferramenta organiza informações para análise e pode apresentar sugestões de serviços e valores preliminares. As sugestões precisam ser conferidas por responsável técnico antes de qualquer uso em orçamento ou contratação.

Funcionalidades

•Organiza dados de quantitativos associados ao estudo.

•Apoia a consulta de mapeamentos entre itens e serviços.

•Apresenta registros de custo e resultados preliminares de classificação.

•Exibe uma estimativa preliminar de custo direto, sem substituir a análise técnica.

A versão demonstrada no estudo era local e não consultava em tempo real as bases oficiais de custos. A atualização dos dados e a conferência das composições, unidades, quantidades e condições de aplicação são responsabilidades dos usuários.

Conteúdo do repositório

• styles.css — estilos.
• app.js — lógica da aplicação e dados incorporados no HTML original.
•index.html — estrutura da interface
•README.md — descrição e instruções do projeto.

Limitações

A interface é um demonstrador local para consulta de dados e organização preliminar de quantitativos e custos de terraplenagem. As sugestões de composição e os valores apresentados dependem dos dados, mapeamentos e critérios incorporados à aplicação. Eles não substituem a análise técnica nem constituem validação independente de quantitativos, composições, preços ou orçamento.

A demonstração foi feita em um estudo de caso. A aplicação em outros projetos, regiões, bases de custos ou versões de software não foi validada. Confira as unidades, os critérios de medição, as condições de execução e a compatibilidade dos preços antes de utilizar os resultados.

A recomendação opcional por IA depende de um serviço de backend que responda a `POST /api/recommend`. Esse serviço não está incluído neste repositório. Sem ele, a recomendação por IA não estará disponível; os recursos locais da interface podem ser usados separadamente.

## Licença

Este repositório ainda não possui uma licença de uso definida. O acesso público ao código não deve ser interpretado como autorização para reutilizá-lo, modificá-lo ou redistribuí-lo.

Repositório relacionado

O grafo Dynamo utilizado para extrair quantitativos do modelo Civil 3D está disponível em: 

https://github.com/nicholasborges92/GRAFO_DYNAMO.

