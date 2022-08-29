# Onboarding específico de Dados

## Time:

- [Gustavo Alcantara](https://github.com/gustavoalcantara): BD Core
- [Ingrid de Sales Rabelo](https://github.com/IngridSRabelo): Projeto Lemann
- [Lucas Moreira](https://github.com/lucasnascm) : Projeto Lemann
- [Laura Amaral](https://github.com/laura-l-amaral) : Gestão da área

## Reuniões:

- Reunião semanal: Toda terça-feira, 18 horas. Tem o objetivo fazer informes e definir metas semanais. Ata disponível [aqui](https://docs.google.com/document/d/1V3iE_L7WscUCsIj-PGGz2Zz7ydmCVoE6DEHHQlVEe-k/edit#).

- Daily: Segunda, Quarta e Quinta. Reuniões mais curtas para acompanhar o andamento de atividade e tirar bloqueios.

- Check-ins: acontecem uma vez por semana, de forma individual, de acordo com a disponibilidade do analista.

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

- Nossa [API](https://basedosdados.org/openapi) deve ser ponto focal para time de analistas e de engenheiros de dados.

## Como fazer code review

A revisão de bases antes da aprovação é uma das atividades mais simples e importantes no fluxo de dados. Hoje ela é dividida em alguns passos.

**Passo 1. Tabela de Arquitetura**:

É pela tabela de arquitetura que **começamos o processo de limpeza** da base e é por lá também que **começamos o processo de correção**. Fazemos isso basicamente por 2 principais motivos:

1. Tentamos o máximo possível fazer com que os dados limpos estejam exatamente iguais ao formato encontrado no BigQuery e para isso acontecer a arquitetura já precisa estar no formato correto.

2. Algumas tabelas podem demorar mais de 4 horas para rodar ou ter mais de 100 colunas (ou os dois), entre outras coisas. 

**Passo 2. BigQuery**:

Depois de estar tudo certo na tabela de arquitetura, passamos para o BigQuery. Muitas vezes o nome, ordem, tipo, unidade de medida etc, podem estar corretos na arquitetura, mas por algum motivo os dados não subiram no BigQuery ou faltou o famigerado e esquecido `table publish`, entre outras questões que só podemos conferir via BigQuery.

**Passo 3. Pull Request**:

A correção de PR's se dá em 2 tipos de arquivos `table_config` e `dataset_config`

* `dataset_config`: 
     * Verificar se todos os campos do `dataset_config.yaml` estão preenchidos, nenhum dos campos desse arquivo podem ficar vazios. A única exceção é o `metadata_modified`, que é vazio quando a base é nova no datalake. 
     * Verificar se o nome do conjunto está padronizado de acordo com o nosso [Manual de estilo](https://basedosdados.github.io/mais/style_data/) ? 
     * Verificar se a descrição está clara para um usuário leigo.


* `table_config`: 
     * Verifique se spacial_coverage está preenchido corretamente.
     * Quase todos os campos são de preenchimento obrigatório. 
     * Se tratando de **metadados de colunas** os campos que podem ficar vazios quando necessário são: `directory_column`, `measurement_unit` e `observations`. 

* `publish.sql`:
     * Verifique se os tipos estão corretos.
## Particionamento de tabelas

### **O que é particionamento e qual seu objetivo ?**

De forma resumida, particionar uma tabela é dividi-la em vários blocos/partes. O objetivo central é diminuir os custos financeiros e aumentar a performance, visto que, quanto maior o volume de dados, consequentemente será maior o custo de armazenamento e consulta. 

A redução de custos e o aumento de performance acontece, principalmente, porque a partição permite a reorganização do conjunto de dados em pequenos **blocos agrupados**. Na prática, realizando o particionamento, é possível evitar que uma consulta percorra toda a tabela só para trazer um pequeno recorte de dados.   

Um exemplo prático da nossa querida RAIS:

- Sem utilizar filtro de partição:

Para esse caso o Bigquery varreu todas (*) as colunas e linhas do conjunto. Vale salientar que esse custo ainda não é tão grande, visto que a base já foi particionada. Caso esse conjunto não tivesse passado pelo processo de particionamento, essa consulta custaria muito mais dinheiro e tempo, já que se trata de um volume considerável de dados. 

![image](https://user-images.githubusercontent.com/58278652/185815101-68ed5797-fff8-4968-84e2-e6a47bba58d0.png)

- Com filtro de partição: 

Aqui, filtramos pelas colunas particionadas `ano` e `sigla_uf`. Dessa forma, o Bigquery só **consulta** e **retorna** os valores da pasta **ano** e da subpasta **sigla_uf**. 

![image](https://user-images.githubusercontent.com/58278652/185815135-fb012a2c-535b-457e-af2a-7984961168b3.png)

### **Quando particionar uma tabela?**

A primeira pergunta que surge quando se trata de particionamento é: _a partir de qual quantidade de linhas uma tabela deve ser particionada?_ A documentação do [GCP ](https://cloud.google.com/bigquery/docs/partitioned-tables?hl=pt-br) não define uma quantidade _x_ ou _y_  de linhas que deve ser particionada. O ideal é que todas as tabelas sejam particionadas, com poucas exceções. Por exemplo, tabelas com até 1.000 linhas, que não receberão mais ingestão de dados, não tem um custo de armazenamento e processamento altos e, portanto, não há necessidade de serem particionadas.

### **Como particionar uma tabela?**

Se os dados estão guardados localmente, é necessário:

1. Criar as pastas particionadas na sua pasta de `/output`, na linguagem que você estiver utilizando.

Exemplo de uma tabela particionada por `ano` e `mes`, utilizando `python`:

```python
for ano in [*range(2005, 2020)]:
  for mes in [*range(1, 13)]:
    particao = output + f'table_id/ano={ano}/mes={mes}'
    if not os.path.exists(particao):
      os.makedirs(particao)
```
2. Salvar os arquivos particionados.

```python
for ano in [*range(2005, 2020)]:
  for mes in [*range(1, 13)]:
    df_particao = df[df['ano'] == ano].copy() # O .copy não é necessário é apenas uma boa prática
    df_particao = df_particao[df_particao['mes'] == mes]
    df_particao.drop(['ano', 'mes'], axis=1, inplace=True) # É preciso excluir as colunas utilizadas para partição 
    particao = output + f'table_id/ano={ano}/mes={mes}/tabela.csv'
    df_particao.to_csv(particao, index=False, encoding='utf-8', na_rep='')
```

Exemplos de tabelas particionadas em `R`:

- [PNADC](https://github.com/basedosdados/mais/blob/master/bases/br_ibge_pnadc/code/microdados.R)
- [PAM](https://github.com/basedosdados/mais/blob/master/bases/br_ibge_pam/code/permanentes_usando_api.R)

Exemplo de como particionar uma tabela em `SQL`:

```sql
CREATE TABLE `dataset_id.table_id` as (
    ano  INT64,
    mes  INT64,
    col1 STRING,
    col1 STRING 
) PARTITION BY ano, mes
OPTIONS (Description='Descrição da tabela') 
``` 

### **Regras importantes de particionamento.**

- Os tipos de colunas que o BigQuery aceita como partição são:

  * **Coluna de unidade de tempo**: as tabelas são particionadas com base em uma coluna de `TIMESTAMP`, `DATE` ou `DATETIME`.
  * **Tempo de processamento**: as tabelas são particionadas com base no carimbo de `data/hora` quando o BigQuery processa os dados.
  * **Intervalo de números inteiros**: as tabelas são particionadas com base em uma coluna de números inteiros.

- Os tipos de colunas que o BigQuery **não** aceita como partição são: `BOOL`, `FLOAT64`, `BYTES`, etc.

- O BigQuery aceita no máximo 4.000 partições por tabela.

- Aqui na BD as tabelas geralmente são particionadas por: `ano`, `mes`, `trimestre` e `sigla_uf`.

## Dicas gerais (melhorar depois)

* Arquivo `.toml` configurado apontando para o CKAN de `staging`.
* Indexar um conjunto e recursos no mecanismo de busca.
* Subir, editar, ou atualizar uma tabela BD+.
* Criar ou editar uma query no BigQuery, em `basedosdados-projetos` ou `basedosdados-perguntas`.
* Criar ou editar uma análise no Metabase.

## Extra para engenheiros de dados

* Se familiarizar com as tecnologias: Prefect, dbt, etc.
* Se familiarizar com o repositório [pipelines](https://github.com/basedosdados/pipelines).

## Para adicionar depois:
* Explicar melhor o que é o ambiente de staging e prod. Responsável - [Mauricio](https://github.com/mfagundes).
* Subir metadados para o site 
. Responsável -  [Mauricio](https://github.com/mfagundes).
* Diferença entre table create e metadata create. Responsável - [Crislane](https://github.com/crislanealves).

## Links importantes

- [Colaboração de dados](https://basedosdados.github.io/mais/colab_data/)

Toda documentação referente a colaboração interna e externa. De como
estruturar e subir dados na BD.

- [Infraestrutura](https://basedosdados.github.io/mais/colab_infrastructure/):

Toda documentação de infraestrutura, sobretudo pacotes e pipelines.
