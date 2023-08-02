# Onboarding específico de Dados

## Time:

- [Gustavo Alcantara](https://github.com/gustavoalcantara): BD Core + Formação
- [Arthur Gusmão](https://github.com/arthurfg): BD Core + Parlametria
- [Gabrielle Carvalho](https://github.com/gabrielle-carv): Projeto República
- [Ingrid de Sales Rabelo](https://github.com/IngridSRabelo): Projeto Lemann
- [Lucas Moreira](https://github.com/lucasnascm) : Projeto Lemann
- [Laura Amaral](https://github.com/laura-l-amaral) : Gestão da área

## Reuniões:

- Reunião semanal: Toda segunda-feira, 17 horas. Tem o objetivo ser uma integração com os voluntários e trazer discussões mais amplas da área.
- Check-ins: acontecem uma vez por semana, de forma individual com cada analista.
- Daily's: Reuniões de 15 min que acontecem de terça a sexta às 10h para atualizar o status do trabalho.

- Reunião Geral: Reunião geral da BD, acontece uma vez por mês com todas as áreas.

## Credenciais necessárias:

Para colocar a mão na massa algumas credenciais são necessárias, são elas:

* E-mail Institucional.
* Acesso ao Github.
* Acesso ao Metabase.
* Acesso ao Drive.
* Acesso ao Sudo (Discord).
* Acesso aos projetos no BigQuery: `basedosdados-dev`, `basedosdados-projetos`, `basedosdados-perguntas`.
* Usuários criados no CKAN em `prod` e `staging`, ambos [admin](https://github.com/basedosdados/website#4-como-adicionarpromover-usu%C3%A1rios-a-sysadmin-no-ckan). Pedir para pessoas com acesso à máquina de `prod` e `staging` tornar os usuários admin.

## Principais ambientes:

### Github:

- Repositório [/mais](https://github.com/basedosdados/mais) : aqui é onde fica nossa pasta [/bases](https://github.com/basedosdados/mais/tree/master/bases). É para essa pasta que mandamos os novos conjuntos de dados e através dela que atualizamos os conjuntos que já existem. 

- Repositório [/analises](https://github.com/basedosdados/analises): onde mora todos os códigos e links que utilizamos para fazer visualizações e análises de modo geral.

- Repositório [/pipelines](https://github.com/basedosdados/pipelines): é por esse repositório que atualizamos os conjuntos de dados que precisam de atualização diária, mensal, trimestral e etc.

- Repositório [/queries](https://github.com/basedosdados/queries): é por esse repositório que fazemos os modelos com DBT.

- Project de [/Dados](https://github.com/orgs/basedosdados/projects/5): esse projeto é o nosso principal gerenciador de tarefas, nos ajuda a acompanhar e organizar melhor nossas issues, PRs, testes, novos projetos e etc.

### Drive:

A pasta [Dados](https://drive.google.com/drive/u/0/folders/1GuijGBtDSt1ia42p_LeKc8u1c0mb-AsF), além das tabelas templates que ficam na subpasta `/Conjuntos`, também funciona como gerenciador de arquivos.

### API da BD:

- Nossa [API](https://basedosdados.org/openapi) é muito importante para acessar as informações do CKAN (banco de dados que alimenta o site) pelo time de analistas e de engenheiros de dados.

## Atividades dos analistas de dados
### Ingestão de dados
- Montar uma tabela de arquitetura 
- Fazer códigos de tratamento em python
- Preencher e corrigir metadados de tabela e conjuntos
- Incluir uma nova base no site (Tocar o processo de subida do dado no BQ, publicar a tabela, abrir PR, corrigir o PR)
- Construir pipelines

### Manutenção de metadados no website
- Usar API para fazer consultas a metadados
- Incluir novos conjuntos de dados
- Fazer correção de metadados do site

### Análise de dados 
- Montar painéis no metabase
- Fazer consultas SQL
- Fazer visualizações de dados

### Comunidade
- Apoiar voluntários no processo de subir bases 
- Apoiar a comunidade solucionando dúvidas

### Habilidades extras bacanas de ter
- Web scraping
- Técnicas em estatística avançada para projetos e clientes (projeções, clusterização, etc)
- Fazer pedido LAI 

## Fluxo de processos com clientes
![fluxo-de-trabalho](https://user-images.githubusercontent.com/100051996/196168759-7cdb1e64-9049-4f26-84d4-7716bea0c4e4.png)

## Como fazer code review

A revisão de bases antes da aprovação é uma das atividades mais simples e importantes no fluxo de dados. Hoje ela é dividida em alguns passos.

**Passo 1. Tabela de Arquitetura**:

É pela tabela de arquitetura que **começamos o processo de limpeza** da base e é por lá também que **começamos o processo de correção**. 
Para corrigir a tabela de arquitetura devemos checar se ela seguiu todos os passos conforme nosso [Manual de Estilo](https://basedosdados.github.io/mais/style_data/)

Alguns erros comuns para ficar atento:
* `name` com abreviações. Nosso padrão prevê que o nome seja o mais intuitivo, claro e extenso possível.
* `biqquery_type` escrito com maiúsculas, o correto é tudo em minúsculo.
* `description` com abreviações pouco claras. Sempre que possível escreva siglas por extenso no campo de descrição para que os usuários não precisem buscar para descobrir o que a coluna representa.
* `covered_by_dictionary` é apenas `yes` quando os valores da coluna estarão mapeadas dentro do dicionário da tabela. Colunas que possuem diretório são preenchidas como `no`.
* `directory_column` deve ser sempre preenchido para variáveis como `ano`, `mes`, `id_municipio` e `sigla_uf`.
* `measurement_unit` deve ser preenchida para maioria das colunas que são do tipo `float64` ou `int64`.


**Passo 2. BigQuery**:

Depois de estar tudo certo na tabela de arquitetura, passamos para o BigQuery. Muitas vezes o nome, ordem, tipo, unidade de medida etc, podem estar corretos na arquitetura, mas por algum motivo os dados não subiram no BigQuery ou faltou o famigerado e esquecido `table publish`, entre outras questões que só podemos conferir via BigQuery.

**Passo 3. Pull Request**:

A correção de PR's se dá em 3 tipos de arquivos `table_config`, `dataset_config` e `publish.sql`

* `dataset_config`: 
     * Todos os campos do `dataset_config.yaml` devem estar preenchidos com exceção do `metadata_modified`, que é vazio quando a base é nova no datalake. 
     * Se a base já estiver em produção, o `metadata_modified` deve ser igual ao registrado no banco de **produção** (importante prestar atenção aqui já que esse campo tem valores diferentes para staging e produção). 
     * O nome do conjunto deve estar padronizado de acordo com o nosso [Manual de estilo](https://basedosdados.github.io/mais/style_data/) 
     * A descrição deve estar clara para um usuário leigo.
     * A organização do dataset já deve existir na nossa [lista de organizações](https://basedosdados.org/api/3/action/organization_list)

* `table_config`: 
     * O campo `spacial_coverage` deve estar no formato padronizado.
     * O campo `observation_level` deve estar no formato padronizado.
     * Quase todos os campos devem estar preenchidos. Os campos não obrigatórios são: 
          - `partner_organization`
          - `raw_files_url`
          - `auxiliary_files_url`
          - `architecture_url`
     * Se tratando de **metadados de colunas** os campos que podem ficar vazios quando necessário são: `directory_column`, `measurement_unit` e `observations`.
     * Se a base já estiver em produção, o `metadata_modified` deve ser igual ao registrado no banco de **produção** (importante prestar atenção aqui já que esse campo tem valores diferentes para staging e produção). 
     * Caso a base esteja sendo criada pela primeira vez o `metadata_modified` deve estar vazio.

* `publish.sql`:
     * Verifique se os tipos estão corretos.
     * Verifique se o número e nome das colunas estão iguais no table_config

## Dicas gerais (melhorar depois)

* Arquivo `.toml` configurado apontando para o CKAN de `staging`.
* Indexar um conjunto e recursos no mecanismo de busca.
* Subir, editar, ou atualizar uma tabela BD+.
* Criar ou editar uma query no BigQuery, em `basedosdados-projetos` ou `basedosdados-perguntas`.
* Criar ou editar uma análise no Metabase.

## Links importantes

- [Manual de estilo](https://basedosdados.github.io/mais/style_data/)

Toda documentação de como nomear e organizar nossos metadados.

- [Colaboração de dados](https://basedosdados.github.io/mais/colab_data/)

Toda documentação referente a colaboração interna e externa. De como
estruturar e subir dados na BD.

- [Infraestrutura](https://basedosdados.github.io/mais/colab_infrastructure/):

Toda documentação de infraestrutura, sobretudo pacotes e pipelines.

## Para adicionar depois:
* Explicar melhor o que é o ambiente de staging e prod. Responsável - [Mauricio](https://github.com/mfagundes).
* Subir metadados para o site 
. Responsável -  [Mauricio](https://github.com/mfagundes).
* Diferença entre table create e metadata create. Responsável - [Crislane](https://github.com/crislanealves).

***
