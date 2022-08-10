# Sobre

## Pessoal

- Pessoa 1: horizontal Dados, vertical BD Core
- Pessoa 2: horizontal Dados, vertical projeto Lemann

## Rotinas

- Reunião semanal toda terça, 18h - [Pauta e Notas]()

## Links importantes

- Documentação de colaboração
- etc

# Onboarding específico de Dados

## Geral

* Ter credenciais necessárias
    * BigQuery: `basedosdados-dev`, `basedosdados-projetos`, `basedosdados-perguntas`
    * Usuários criados no CKAN em `prod` e `staging`, ambos [admin](https://github.com/basedosdados/website#4-como-adicionarpromover-usu%C3%A1rios-a-sysadmin-no-ckan). Pedir para pessoas com acesso à máquina de `prod` e `staging` tornar os usuários admin.
    * Arquivo `.toml` configurado apontando para o CKAN de `staging`.
* Ler [documentação de colaboração de dados](https://basedosdados.github.io/mais/colab_data/).
* Indexar um conjunto e recursos no mecanismo de busca.
* Subir, editar, ou atualizar uma tabela BD+.
* Criar ou editar uma query no BigQuery, em `basedosdados-projetos` ou `basedosdados-perguntas`.
* Criar ou editar uma análise no Metabase.

## Extra para engenheiros de dados

* Se familiarizar com as tecnologias: Prefect, dbt, etc.
* Se familiarizar com o repositório [pipelines](https://github.com/basedosdados/pipelines).