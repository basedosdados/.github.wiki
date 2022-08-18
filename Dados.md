# Sobre

## Pessoal

- Gustavo: BD Core
- Ingrid: Projeto Lemann
- Lucas: Projeto Lemann

## Rotinas

- Reunião semanal toda terça, 18h - [Pauta e Notas](https://docs.google.com/document/d/1V3iE_L7WscUCsIj-PGGz2Zz7ydmCVoE6DEHHQlVEe-k/edit#)

## Links importantes

- [Documentação de colaboração](https://basedosdados.github.io/mais/colab_data/)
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

## Para adicionar depois:
* Explicar melhor o que é o ambiente de staging e prod.
* Explicar o que é particionamento: 
     * Adicionar melhores práticas e exemplos
     * Linkar documentação oficial do BQ. 
* Subir metadados para o site.
* Dicas gerais de como corrigir PR.