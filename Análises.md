## 1. Terminologia

* Tabela: tabela nativa ou visão no BigQuery
  * Tabela BD+ (dados tratados disponíveis [aqui](https://basedosdados.org/dataset?order_by=score))
  * Tabela derivada
* Pergunta: pergunta no Metabase (lendo direto uma tabela ou nativa/point and click)
* Análise: tabela derivada ou pergunta no Metabase

## 2. Objetivos

* Ter sistema de gestão de análises escalável e de fácil uso (para analistas e clientes).
  * Ferramentas utilizadas: BD+, BigQuery, Metabase
  * Informações devem ser facilmente buscáveis, compreensíveis, editáveis
  * Nunca pode acontecer:
    * Uma edição quebrar análises e painéis downstream.
    * "Não entendo essas 200 tabelas e perguntas aqui, logo prefiro criar uma nova do zero."

* Informações que qualquer analista deveria acessar rapidamente
  * Metadados da análise
  * Usos downstream da análise (Metabase, tabelas)

## 3. Regras

* Definição/escopo de uma tabela: unidade de observação + tema (e.g. educação, economia)
* Só criar uma análise nova caso já não exista uma de mesma definição
* Experimentação e tabelas temporárias devem ser feitas em "ambiente de desenvolvimento"
* Mudanças em perguntas já usadas em paineis devem ser feitas (o máximo possível) direto na pergunta e depois levadas para o painel.
* Sempre usar condições `WHERE` durante o desenvolvimento para minimizar custos.

## 4. Fluxo de trabalho

1. Definir tabela ou pergunta
2. Listar usos downstream
3. Editar análise
    * Em projetos para clientes, fazer em `basedosdados-projetos.<organização-cliente>_<projeto>.<análise>`
    * Em análises internas, fazer em `basedosdados-perguntas.tabelas.<projeto>_<análise>`
4. Se necessário, materializar tabela no projeto do cliente em `<projeto-do-cliente>.tabelas.<análise>`.
5. Se necessário, ajustar usos downstream para não quebrarem.
6. Atualizar metadados de acordo

## 5. Nomeação de tabelas

* Usar `<tema>_<subtema>_<nível da observação>`.
* Caso tenha mais de um campo para nível de observação ordenar por ordem alfabética
  * Exemplos
    * `economia_inflacao_ano_municipio`
    * `educacao_aprendizagem_ano_uf`
    * `sobrevida_financeira_bd_mes`
* O nível de observação deve ser colocado na seguinte ordem:
    1. Unidade temporal
    2. Demais variáveis em ordem alfabética
    3. Unidade espacial
    * Exemplos
        * `alfabetizacao_avaliacao_fluencia_ano_momento_rede_uf`
        * `alfabetizacao_avaliacao_fluencia_ano_momento_perfil_rede_municipio`
        * `alfabetizacao_avaliacao_fluencia_ano_momento_perfil_programa_municipio`

* Para intervalos de algum ponto até hoje, usar o quantidade + unidade. E adicionar o sufixo `_<quantidade>_<unidade>` ao nome. (ver [documentação da SMTR-Rio](https://github.com/RJ-SMTR/maestro/wiki/Ontologia-de-nomea%C3%A7%C3%A3o-Datasets-e-Tabelas#2-tabelas-com-filtros-temporais-devem-ter-o-filtro-no-nome))
  * `<quantidade>` é um inteiro
  * `<unidade>` é uma entidade temporal:
    * minutos
    * horas
    * dias
    * meses
    * anos
  * Exemplos de sufixo:
    * `registros_tratada_7_dias`
    * `registros_tratada_12_horas`
    * `registros_tratada_15_minutos`
* Tabelas auxiliares
    * TO DO

## 6. Nomeação de perguntas

* Ter pastas e subpastas no Metabase com nomes iguais ao projeto (interno, cliente, etc).

TO DO

## Schema de metadados (em desenvolvimento)

### Entidades

* table
  * project_id
  * dataset_id
  * table_id
  * query
  * description
  * observation_level
  * spatial_coverage
  * temporal_coverage
  * upstream_table_ids
  * organization (virtual)
  * group (virtual)

* question
  * question_id
  * title
  * description
  * is_point_click
  * url
  * organization

* dashboard
  * dashboard_id
  * title
  * description
  * url
  * organization

### Tabelas relacionais

* table_id -> question_id
* question_id -> dashboard_id

## Manual de estilo para SQL

* Seguir [manual de estilo](https://basedosdados.github.io/mais/style_data/) de dados da BD como um todo.
* Seguir práticas de otimização de queries. Fontes: [aqui](https://blog.devart.com/how-to-optimize-sql-query.html), [aqui](https://www.analyticsvidhya.com/blog/2021/10/a-detailed-guide-on-sql-query-optimization/#:~:text=SQL%20Query%20optimization%20is%20defined,integral%20part%20of%20any%20application.).
* Programação em blocos: usar espaços e linhas novas para criar blocos mais visuais.

## FAQ

* Quando adicionar colunas novas vs criar uma tabela nova?
  * Só criar tabela nova quando fugir do nível da observação ou do tema.

