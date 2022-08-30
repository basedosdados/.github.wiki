## O que é o BD Core?

É a Base dos Dados enquanto plataforma para usuários.

## Componentes

|                      | Mecanismo de busca | Data lake              | Pacotes     | Documentação | Espaço de Usuário | 
| -------------------- | ------------------ | ------------           | ----------- | ------------ | ----------- |
| Engenharia de Dados                | Manter metadados   | Subir e manter tabelas |             | Manual de estilo + Como subir dados      |             |
| Back-end             | Manter schema de metadados (lidar com CKAN/Solr) |   | Manter e aprimorar pacotes  | Como colaborar + Documentar pacotes  | Manter back-end da plataforma
| Infraestrutura           | Manter infra (CKAN, AWS->k8s) | Manter infra do cluster (prefect, dbt, k8s) | Manter e aprimorar pacotes | Como colaborar + Como testar + Documentar | Manter a infra necessária |
| Front-end            | Lógica e disposição de metadados e filtros |              |             | _Como colaborar_ | UX |


## Rituais

* Reunião semanal terças-feiras às 19h no Discord.

## Responsáveis

- Dados: @lauris, @gus, @mauricio
- Back-end: hoje ninguém alocado apenas para isso, está com @lucas -> ideia: @mauricio
- Infra: @gui
- Front-end: @lessa, @nay

## Como gerenciar?

* Atribuir essas células a pessoas do vertical de BD Core no [organograma geral](https://github.com/basedosdados/.github/wiki#organograma).
* Idealmente, para cada horizontal, ter pessoas dedicadas exclusivamente à BD Core.