# Sobre

## Pessoal

- Gustavo: BD Core
- Ingrid: Projeto Lemann
- Lucas: Projeto Lemann

## Rotinas

- Terça 18h - Reunião semanal- [Pauta e Notas](https://docs.google.com/document/d/1V3iE_L7WscUCsIj-PGGz2Zz7ydmCVoE6DEHHQlVEe-k/edit#)
- Segunda, Quarta e Quinta - Daily (Reuniões mais curtas para acompanhar o andamento de atividade e tirar bloqueios)

## Links importantes

- [Documentação de colaboração](https://basedosdados.github.io/mais/colab_data/)
- [Página open API da BD](https://basedosdados.org/openapi)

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

## O que é o ambiente staging e o ambiente prod?


## Dicas gerais de como corrigir PR
A correção de PR's se dá em 2 tipos de arquivos `table_config` e `dataset_config`

* dataset_config: 
     ** Todos os campos do `dataset_config` estão preenchidos?
     ** Nome do Conjunto está padronizado no formato: Nome Extenso(Sigla)?
     ** A descrição deve estar clara para um usuário leigo
     ** Verifique se spacial_coverage está preenchido corretamente. 
          Exemplo:
          > spatial_coverage:
          >    - sa.br

* table_config: 
* Verifique se os tipos do bigquery estão coerentes