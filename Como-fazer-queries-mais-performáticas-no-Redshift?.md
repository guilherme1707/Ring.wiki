
Quando escrevemos uma query sempre esperamos que o resultado da consulta seja retornado rapidamente (igual Fiat Uno turbinado com escada), mas para isso é necessário entrar em detalhes mais técnicos e entender o que o Redshift está fazendo para obter o resultado desejado para então tentar reduzir o esforço feito pelo banco dando manutenção da sua query.

## Não me dou bem com coisas técnicas =/
Sem pânico, nesse artigo vou tentar simplificar algumas coisas para facilitar o entendimento sem perder o rendimento. Quando trabalhamos diretamente com banco de dados deixamos de ser simples usuários e passamos a ter um grande poder nas mãos (nem preciso citar a referência, né), então é necessário conhecer um pouco da parte técnica e boas práticas para não prejudicar o banco de dados, nem outros usuário e nem a própria experiência.
Antes de dizer como saber a maneira que sua query vai performar será necessário entender alguns conceitos, são eles:
- Redshift
- DistKey e SortKey
- Explain

Então chega de enrolação "e la vamos nóóóss!"
> huum, Acho que vou usar novamente uma referência desse desenho para explicar algumas coisas no decorrer desse artigo.

### Redshift - Overview
O Redshift é um banco de dados analítico baseado em PostgreSQL arquitetado para ser um Cluster. Abaixo uma ilustração de como é um Cluster Redshift (um Cluster nada mais é do que um conjunto de máquinas que trabalham juntas para um propósito em comum).

```
                 |-----|
                 |     | --> Nó líder
                 |_____|
                    |
                    |
   |-----------|-----------|------------|
   |           |           |            |
|-----|     |-----|     |-----|      |-----| --> Nós de
|     |     |     |     |     |      |     |    computação
|_____|     |_____|     |_____|      |_____|
```

O nó lider é responsável por receber as consultas enviadas pelos usuários e distribuir as tarefas pra os nós de computação, e também é responsável por receber os resultados obtidos de cada nó de computação e enviar de volta para o usuário.


Os nós de computação são responsáveis por armazenar, ler e escrever os dados nas tabelas, além de guardar cópias de dados de outros nós de computação para garantir a disponibilidade de dados caso algum nó venha a falhar.


Por se tratar de banco de dados analíticos, o ideal é que sua consulta retorne dados de visão macro, ou seja, dados simplificados em agrupamentos é bem melhor que grandes listagens. Um banco de dados possui uma variedade de funções para facilitar e otimizar o trabalho de extrair base e agrupar em tabelas dinâmicas no excel, por exemplo. Esse é o primeiro passo para performar suas consultas.

> Ah, eu não tenho dificudades em agrupar os dados para obter a visão que eu preciso usando SQL, mas as vezes eu preciso olhar alguns casos no detalhe, então vou continuar extraindo grandes bases de dados!

Bom, se você busca usar melhor o potencial do Redshift você deve ser como ele, analítico! Saiba quando é neceśsario um acompanhamento mais próximo do dado, entenda os outliers e os casos que causam tal necessidade, dessa forma você pode ter uma visão geral e uma base contendo apenas aquilo que é mais importante ter atenção.


Contudo, você pode continuar extraindo grandes listagens de dados, para melhorar o desempenho do DB nós iremos apenas tirar o acesso do seu usário kkkkk brincadeira...(ou não).

### Ordenando e Distribuindo os Dados
#####  5 pra você, 1...2...3...4...5 pra mim!

Agora que sabemos como a arquitetura do Redshift funciona precisamos enteder como os dados são distribuídos e armazenados dentro do cluster. Isso é definido na criação da tabela através do DistStyle e SortKey:

```sql
CREATE TABLE schema_name.table_name (
	campo1 BIGINT encode az64,
	campo2 VARCHAR encode zstd,
	campo3 TIMESTAMP encode az64
) DISTKEY(campo1)
SORTKEY(campo3)
;
```
Para distribuir os dados no cluster podemos definir um estido de distribuição que a tabela deve usar. As escolhas possíveis são:

- DistStyle All
- DistStyle Even
- DistStyle Key

#### DistStyle o que?

O estilo de distribuição dos dados influencia na performance das consultas que contém join, pois existem situações onde o dado de uma tabela está em um nó e o dado necessário para fazer join com a outra tabela está em outro nó, então o Redshift precisa de mais tempo para encontrar os dados e quando isso acontece não é bom.

> Ai, já começou a ficar complicado! eu não vou conseguir lembrar disso depois

Calma, você vai ver que não é tão complicado quanto parece.

### DistStyle All
Quando definimos o estilo de destribuição de dados de uma tabela como DistStyle All estamos dizendo que todo registro inserido será guardado em **TODOS** os nós do Cluster, esse estilo é recomendado para tabelas com até 5 milhões de registros. Esse tipo de distribuição performa bem no join entre tabelas, como os dados já estão em todos os nós o Redshift não precisa perder tempo buscando os dados em outras partes do Cluster

### DistStyle Even
Esse estilo distribui os dados pelo cluster aleatóriamente de forma homogênea para equilibrar o espaço de armazenamento. Esse estilo costuma ser usada quando não temos um critério bom de distribuição e/ou outras tabelas usadas no join tenham a distribuição DistStyle All.
> Vamos ver sobre essa questão mais pra frente

### DistStyle Key
Quando escolhemos esse estilo de distribuição precisamos definir uma campo **chave** da tabela para ser usado como base na distribuição dos dados. Vamos supor que você queira criar uma tabela de itens e nela você vai ter o número do pedido de venda de cada item e decide fazer a distribuição do armazenamento de dados tendo como base esse número de pedido de venda, então os dados serão distribuídos entre todos os nós mas de forma que todos os registros contendo o mesmo número de pedido de venda estejam dentro do mesmo nó.


Vamos lá, preciso ir um pouco mais a fundo nesse estilo de distribuição e dar uma exagerada no texto...


Fazer a distribuição dos dados da tabela com base em um campo é muito bom para performar joins quando temos uma chave bem definida para as tabelas. Imagine que temos varias tabelas de assuntos diferentes, uma de itens, uma de pedidos e uma de status de pedido, imagine também que todas essas tabelas possuem o campo do número do pedido de venda e estão distribuídas com base no mesmo, então quando você tiver que fazer `JOIN` entre essas tabelas a performance vai ser boa pois todos os dados já vão estar dentro do mesmo nó e o Redshift não vai perder tempo procurando os dados em outros nós para fazer as junções.


É muito importante ter uma chave de distribuição bem definida e adotar como chave de negócio para ser padrão na maioria das tabelas, seja uma fato ou uma tabela temporária de um script.


Devemos também tomar cuidado na escolha da chave de distribuição, é importante escolher um campo em que a quantidade distinta de valores seja pelo menos igual a <qtd_de_nós> x 4. Dando um exemplo bem tosco, imagine que você tenha um Cluster com 4 nós e defina como chave de distribuição de uma tabela um campo que é uma flag, contendo valores apenas 1 e 0 e 80% dos valores são 1s. A distribuição dos dados no Redshift vai ser feito da mesma forma que a raposa Fink fez a distribuição de comida entre ele o Pica-Pau.

<p align="center">
     <img src="https://i.ytimg.com/vi/chtrSvqnxH0/hqdefault.jpg" />
</p>

Então no Cluster com 4 nós os dados serão armazenados apenas em 2, e quando uma query for executada vai ser exigido mais de um nó e menos do outro. E bom, não é isso que queremos, queremos que todos os nós do Cluster sejam usados.

Resumo da ópera...
- **DistStyle All:** Copia a tabela em todos os nós do Cluster
- **DistStyle Even:** Faz distribuição aleatória
- **DistStyle Key:** Distribui com base em um campo chave

> Quando não passamos um estilo de distribuição para a tabela o Redshift se encarrega de escolher um

Já o uso do Sortkey diz o seguinte: "Redshift, guarde os dados ordenado por esse campo".


O Sortkey é bom para performar joins (quando a chave de junção faz parte da SortKey), e muito bom para performar filtros. Quando os dados são armazenados de forma ordenada, fica mais fácil para o Redshift encontrar os dados quando filtrado pela chave definida para ordenação.


Podemos definir mais de uma chave de ordenação, quando fazemos isso o ideal é que as chaves para ordenação passadas sejam listadas do campo com mais variação de valores para o campo com menos variação de valores, por exemplo ordenar por data_hora e país.


Por último mas não menos importante: **Não** aplique funções/transformações para filtrar uma coluna se ela fizer parte do SortKey pois anula a funcionalidade do campo e o Redshift vai ter mais trabalho para filtrar os dados. Se sua chave de ordenação é um campo do tipo `TIMESTAMP` e você resolve aplicar uma função como o `TO_CHAR` para facilitar o filtro sua SortKey não serviu de nada.

------

Você pode encontrar informações do DistStyle e Sortkey de uma tabela na tabela de sistema `svv_table_info` ou em alguma view personalizada dentro do seu Redshift.

```sql
select
*
from svv_table_info
where 1=1
and "schema" = '${SCHEMA_NAME}'
and "table" = '${TABLE_NAME}'
;

select
*
from "admin".v_generate_tbl_ddl
where 1=1
and schemaname = '${TABLE_SCHEMA}'
and tablename = '${TABLE_NAME}'
;
```



### Plano de Execução

> Poxa! ainda tem mais coisa?!

Pensou que era só adicionar um comando mágico na query e rodar?

> Quando eu vou aprender a analisar a performance da minha query?

Calma que você vai aprender agora, jovem padawan! Mas antes, ta na hora da revisão!


Bom, já temos uma visão geral de como funciona a arquitetura do Redshift e como os dados são distribuidos no Cluster, e quando executamos uma query, entre tantas coisas que o Redshift faz por baixo dos panos para conseguir devolver o resultado esperado, uma delas é criar um [plano de execução]([https://docs.aws.amazon.com/redshift/latest/dg/c-the-query-plan.html](https://docs.aws.amazon.com/redshift/latest/dg/c-the-query-plan.html)).

> Assim como criamos planos para execução de projetos coorporativos ou planos para metas em nossa vida pessoal o Redshift também cria um plano para mapear quais caminhos seguir para atingir o desejado

Quando o Redshift cria um plano de execução ele decide varias coisas como por exemplo qual algoritmo de `JOIN` vai atender melhor o desejado pela consulta. Mas isso não é nenhuma surpresa, como já vimos na parte sobre distribuição de dados, o Redshift não é preguiçoso e é capaz de fazer a mesma coisa de diferentes formas pra conseguir atender a demanda, porém nem sempre os caminhos escolhidos são os mais eficientes apesar de serem os possíveis, por isso é importante ajudarmos o Redshift escolher os melhores caminhos sempre que possível.
> Uma mão lava a outra ;)

<p align="center">
     <img src="https://static.ricmais.com.br/uploads/2020/05/terry-crews-lavar-as-maos-safehandschallenge.jpg" />
</p>


### EXPLAIN - Analisando a Consulta
Um comando que todo banco de dados geralmente tem é o  [EXPLAIN]([https://docs.aws.amazon.com/redshift/latest/dg/r_EXPLAIN.html](https://docs.aws.amazon.com/redshift/latest/dg/r_EXPLAIN.html)), esse comando retorna de forma bem resumida o plano de execução criado pelo banco de dados. Para nossos testes e exemplos vamos criar 3 tabelas temporárias como mostrado abaixo.
> **IMPORTANTE: ** Ter uma Sortkey definida para as tabelas temporárias não é uma boa prática, afinal quando criamos tabelas temporárias ja filtramos apenas os dados necessários para o processo.
> O uso da SortKey é apenas para tabelas persistidas no banco de dados que vão ser alimentadas e consultadas com frequência, como tabelas fato. Se você estiver usando SortKey em uma tabela temporária você pode estar fazendo algo errado :)
```sql
create table #orders
distkey(order_number)
as
	 select
	 sale_order_store_number 			as order_number
	 , src_fk_sale_order_store 			as id_orders
	 , sale_order_store_date 			as order_date
	 , src_sale_payment_method_name 	as payment_method
	 from integration_layer.int_sale_order_store
	 where 1=1
	 and fk_company = 1
	 and sale_order_store_date between '2020-01-01 00:00:00' and '2020-02-28 23:59:59'
;


create table #items
distkey(order_number)
as
	 select
	 src_fk_sale_order_store_item 	as id_items
	 , src_fk_sale_order_store 		as fk_orders
	 , sale_order_store_number 		as order_number
	 , sale_order_store_date 		as order_date
	 , sku_simple_store 			as id_product
	 from integration_layer.int_sale_order_store_item
	 where 1=1
	 and fk_company = 1
	 and sale_order_store_date between '2020-01-01 00:00:00' and '2020-02-28 23:59:59'	 
;


create table #item_status
distkey(order_number)
as
	 select
	 src_fk_sale_order_store_item as fk_items
	 , src_fk_sale_order_store as fk_orders
	 , sale_order_store_number as order_number
	 , sale_order_store_date as order_date
	 , is_paid
	 , is_canceled
	 , is_invalidated
	 from integration_layer.int_sale_order_item_status_br
	 where 1=1
	 and fk_company = 1
	 and sale_order_store_date between '2020-01-01 00:00:00' and '2020-02-28 23:59:59'	 
;
```

Para sabermos o plano de execução criado pelo banco de dados precisamos apenas adicionar o comando `explain` no começo da query que queremos analisar. Isso não faz com que a query seja executada, apenas retorna um sumário do plano de execução. Vamos fazer um exemplo para a seguinte query:

```sql
explain
select
date(o.order_date) as order_date_day
, count(i.id_items) as item_qty
from #orders as o
inner join #items as i on i.fk_orders = o.id_orders
inner join #item_status as s on s.fk_items = i.id_items
where 1=1
and s.is_paid = 1
group by 1
;
```
então temos a seguinte saída (não se preocupe com esse monte de texto sem sentido agora, ok?):

```
XN HashAggregate  (cost=723178117299.24..723178125110.21 rows=1562193 width=16)
  ->  XN Hash Join DS_DIST_BOTH  (cost=92449.59..723178100608.90 rows=3338068 width=16)
        Outer Dist Key: "outer".fk_orders
        Inner Dist Key: o.id_orders
        Hash Cond: ("outer".fk_orders = "inner".id_orders)
        ->  XN Hash Join DS_DIST_BOTH  (cost=67863.87..414839551203.57 rows=3172116 width=16)
              Outer Dist Key: i.id_items
              Inner Dist Key: s.fk_items
              Hash Cond: ("outer".id_items = "inner".fk_items)
              ->  XN Seq Scan on "#items" i  (cost=0.00..47927.34 rows=4792734 width=16)
              ->  XN Hash  (cost=59909.18..59909.18 rows=3181879 width=8)
                    ->  XN Seq Scan on "#item_status" s  (cost=0.00..59909.18 rows=3181879 width=8)
                          Filter: (is_paid = 1)
        ->  XN Hash  (cost=19668.57..19668.57 rows=1966857 width=16)
              ->  XN Seq Scan on "#orders" o  (cost=0.00..19668.57 rows=1966857 width=16)
```
> Ferrou! Se eu tiver que entender tudo isso pra saber o que minha query ta fazendo e como melhorar ela, vou ficar aqui até semana que vem e depois não vou conseguir lembrar de nada :(

Realmente, é um pouco assustador quando vemos isso que o Redshift nos mostra. O Redshift é muito bom no que ele faz mas não tem muita habilidade para lidar com nós usuários, quando ele tenta nos explicar algo a sensação que temos é basicamente essa:


<p align="center">
     <img src="https://www.euriodetudo.com.br/wp-content/uploads/2019/09/meme-nazare.jpg" />
</p>

> E agora? quem poderá nos defender?

Eu vou tentar explicar de forma simples o que está acontecendo nesse plano de execução, explicar as possibilidades e assim você vai saber exatamente o que procurar quando executar um `explain`.


No começo da segunda linha temos o seguinte texto: `XN Hash Join DS_DIST_BOTH`

Apenas para curiosidade `Hash Join` representa um dos algoritmos de `join` escolhido para juntar duas tabelas.

O que mais interessa para a gente no explain são as linhas contendo informações sobre os `JOIN's`. Essas linhas são fáceis de econtrar pois sempre vão possuir a palavra `join` em seu texto (simple né). Depois de encontrar essa linha, a palavra que vai importar mais é a plavra escrita toda em maiúscula com separações feitas por underline. No exemplo dado seria `DS_DIST_BOTH`.

## JOIN ofensor

> Ainda isso vai ser extender mais? Consegue ser mais direto?

Bom, sendo direto, quando for olhar o que está acontecendo no join entre tabelas busque sempre obter o texto contendo `_NONE`, isso quer dizer oq os dados necessários pra o `join` estão no mesmo nó e o Redshift não precisou buscar em outro lugar.

Fuja de consultas onde o explain retorna os seguintes atributos: `DS_BCAST_INNER`, `DS_DIST_ALL_INNER`, `DS_DIST_BOTH`.

> Fui direto, mas não serviu de muita coisa saber disso né?

Daqui em diante eu vou explicando o que significa cada um desses atributos que aparecem no explain e em que situações eles aparecem.

Lembra quando eu falei lá atrás que dependendo de como as tabelas estão distribuidas no Cluster as vezes o Redshift precisa buscar os dados em outros nós pra conseguir fazer um `join`corretamente? Na verdade o que realmente acontece é que quando os dados para o join não estão dentro do mesmo nó, o Redshift temporariamente redistribui os dados da tabela dentro do Cluster para tornar  a junção possível, e aquele texto no explain com tudo em maiúsculo com separações feitas por underline que eu disse que era importante (tipo `DS_DIST_BOTH`) diz como essa redistribuição de dados está sendo feita. Já adiantando, não é muito bom quando o Redshift precisa fazer redistribuição.

A seguir vou explicar o que é cada um dos atributos para identificar o tipo de movimentação de dados que está sendo feita no Redshift em cada `JOIN`. Não precisa se apegar a essas descrições, isso é apenas para mostrar as diferentes maneiras que o Redshift consegue fazer a movimentação dos dados e fazer o join entre tabelas.

#### DS_DIST_BOTH
começando pelo já visto `DS_DIST_BOTH`. Esse tipo de redistribuição é muito ruim, isso quer dizer que ambas as tabelas no `JOIN` são redistribuidas para que a junção seja possível. As tabelas são basicamente recriadas com um tipo diferente de redistribuição, de forma que as chaves de join das duas tabelas fiquem dentro do mesmo nó.

#### DS_DIST_ALL_INNER
Nesse tipo de redistribuição a tabela interna na junção é redistribuida para um único nó pois a tabela externa usa o estilo de distribuição DistStyle All, o que não bom pois não usufrui da execução paralela usando todos os nós.
> Qual é a tabela interna e external? Mais tarde eu explico, apenas saiba que a tabela externa NÃO se refere a tabela external no Spectrum, mas sim a tabela externa no join

#### DS_BCAST_INNER
Uma cópia de toda tabela interna é transmitida para todos os nós de computação.

#### DS_DIST_INNER
Esse atributo indica que a tabela interna está sendo redistribuida no Cluster. Indica que a tabela externa já está adequadamente distribuida pela chave de join (lembra do DistStyle Key), então a tabela interna é redistribuida para que as chaves de join se encontrem no mesmo nó.


#### DS_DIST_OUTER
Semelhante ao atributo anterior, a tabela externa é redistribuida pois a tabela interna já está distribuida pela chave de join.

#### DS_DIST_NONE
Indica que as duas tabelas no join já estão adequadamente distribuidas pela chave de join, e nenhuma redistribuição é necessária (isso é bom).

#### DS_DIST_ALL_NONE
Nenhuma redistribuição necessária pois a tabela interna usa DistStyle All. Então os dados necessários para o join com a tabela interna já estão em todos os nós, não importando o tipo de distribuição da tabela externa.

No final as coisas se resumem naquela regra que eu descrevi no começo dessa seção, busque os atributos com `_NONE` e fuja de redistribuições.

### Tabela Interna e Tabela Externa

Dando uma olhada naquela saída do explain, logo abaixo da linha que mostra o tipo de redistribuição feita pelo Redshift também é mostrado as chaves de join usados para as duas tabelas representadas dessa formas: `("outer".fk_orders = "inner".id_orders)`. É possível ver a chave de join para a tabela externa (outer) e a tabela interna (inner), com isso sabemos que a tabela externa é a `#items` e a tabela interna é a `#orders`. Mas isso não é padrão, a tabela interna poderia ser a `#items`, quando o Redshift cria o plano de execução, em alguns casos ele pode mudar a order das tabelas no `FROM` para melhorar a consulta, então um `LEFT JOIN` pode se tornar um `RIGHT JOIN` para atender a nova ordem de tabelas no `FROM`. Inclusive a ordem dos `JOIN's` mostrado no explain podem mudar.

## Estamos quase terminando - Uffa

> Legal, entendi que nem sempre vai dar pra fugir da redistribuição de dados mas o mais ideal é chegar no DIST_NONE, mas...
> as tabelas temporárias foram criadas com a mesma chave de distribuição, e quando foi feito o join entre elas o explain mostrou DS_DIST_BOTH (indicando redistribuição). Por qual motivo isso aconteceu já que dados para o join estão dentro do mesmo nó de computação?

Bom, embora os dados para o join entre as 3 tabelas estão no mesmo nó, precisamos mostrar isso para o Redshift, afinal ele não sabe que a chave de distribuição de cada tem relação com as outras. Então se usarmos aquela mesma query de antes e fizermos uma pequena alteração, relacionando a chave de distribuição no join como mostrado abaixo:

```sql
explain
select
date(o.order_date) as order_date_day
, count(i.id_items) as item_qty
from #orders as o
inner join #items as i on i.fk_orders = o.id_orders and i.order_number = o.order_number
inner join #item_status as s on s.fk_items = i.id_items and s.order_number = i.order_number
where 1=1
and s.is_paid = 1
group by 1
;
```

Vamos ver que dessa forma não foi necessário nenhuma redistribuição de dados para nenhuma das tabelas (note também, que em relação ao resultado do primeiro explain mostrado, a ordem dos join's estão diferentes):

```
XN HashAggregate  (cost=529809.55..529857.73 rows=9637 width=16)
  ->  XN Hash Join DS_DIST_NONE  (cost=390281.11..529761.36 rows=9637 width=16)
        Hash Cond: (("outer".fk_items = "inner".id_items) AND ("outer".order_number = "inner".order_number))
        ->  XN Seq Scan on "#item_status" s  (cost=0.00..59909.18 rows=3181879 width=16)
              Filter: (is_paid = 1)
        ->  XN Hash  (cost=388957.94..388957.94 rows=264635 width=32)
              ->  XN Hash Join DS_DIST_NONE  (cost=29502.85..388957.94 rows=264635 width=32)
                    Hash Cond: (("outer".order_number = "inner".order_number) AND ("outer".fk_orders = "inner".id_orders))
                    ->  XN Seq Scan on "#items" i  (cost=0.00..47927.34 rows=4792734 width=24)
                    ->  XN Hash  (cost=19668.57..19668.57 rows=1966857 width=24)
                          ->  XN Seq Scan on "#orders" o  (cost=0.00..19668.57 rows=1966857 width=24)
```
E reforçando, depdendendo da situação se alguma das tabelas no join tivesse o estilo de distribuição DistStyle All não precisariamos nos preocupar com redistribuição ou chave de join, afinal os dados daquela tabela já estariam em todos os nós.
Então veja, vou recriar a tabela `#orders` com DistStyle all:
```sql
drop table if exists #orders;
create table #orders
diststyle all
as
	 select
	 sale_order_store_number 			as order_number
	 , src_fk_sale_order_store 			as id_orders
	 , sale_order_store_date 			as order_date
	 , src_sale_payment_method_name 	as payment_method
	 from integration_layer.int_sale_order_store
	 where 1=1
	 and fk_company = 1
	 and sale_order_store_date between '2020-01-01 00:00:00' and '2020-02-28 23:59:59'
;
```
Agora vamos executar o `explain` em uma query com join entre as 3 tabelas mas sem usar a chave de distribuição definas na `#items` e mantendo o uso na `#item_status`, afinal apenas a `#item` conecta diretamente com a `#orders`.
```sql
explain
select
date(o.order_date) as order_date_day
, count(i.id_items) as item_qty
from #orders as o
inner join #items as i on i.fk_orders = o.id_orders
inner join #item_status as s on s.fk_items = i.id_items and s.order_number = i.order_number
where 1=1
and s.is_paid = 1
group by 1
;
```
A o resultado de saída é o seguinte:
```
XN HashAggregate  (cost=564494.82..565409.22 rows=182880 width=16)
  ->  XN Hash Join DS_DIST_ALL_NONE  (cost=100336.56..563580.42 rows=182880 width=16)
        Hash Cond: ("outer".fk_orders = "inner".id_orders)
        ->  XN Hash Join DS_DIST_NONE  (cost=75750.85..531060.60 rows=173788 width=16)
              Hash Cond: (("outer".id_items = "inner".fk_items) AND ("outer".order_number = "inner".order_number))
              ->  XN Seq Scan on "#items" i  (cost=0.00..47927.34 rows=4792734 width=24)
              ->  XN Hash  (cost=59909.18..59909.18 rows=3168335 width=16)
                    ->  XN Seq Scan on "#item_status" s  (cost=0.00..59909.18 rows=3168335 width=16)
                          Filter: (is_paid = 1)
        ->  XN Hash  (cost=19668.57..19668.57 rows=1966857 width=16)
              ->  XN Seq Scan on "#orders" o  (cost=0.00..19668.57 rows=1966857 width=16)
```

Veja que no primeiro join não deu redistribuição, retornou `DS_DIST_ALL_NONE`, O Redshift definiu como tabela interna a `#orders` que possui distribuição do tipo DistStyle All. No segundo join também não houve redistribuição pois as tabelas são conectadas pela chave de distribuição. Mas se por algum motivo o Redshift não conseguisse colocar a tabela `#orders` como tabela interna ele faria redistribuição de dados do tipo `DS_DIST_ALL_INNER`.

## Conclusão
Existem vários outros detalhes técnicos que acontecem quando o Redshift planeja a execução da query e redistribui os dados da tabela pelo Cluster, mas o foco desse artigo é mostar como é importante conhecer a estrutura das tabelas e como o Redshift trabalha para alcançar os resultados desejados. O trabalho com qualquer banco de dados vai além de apenas escrever uma query e colocar em produção, uma implementação não se limita a isso e é importante entender como cada tecnologia funciona. Quando desenvolvo algo busco sempre seguir 4 passos fundamenteis:

1. Desenvolver a implementação desejada (nesse ponto ainda não me preocupo tanto com performance e boas práticas)
2. Validar a implementação desenvolvida. Exemplos:
	- Identificar a existência de produto cartesiano nos joins e duplicidades
	- Testar o comportamento dos valores dentro de dimensões diferentes
	- Comparar os números da implementação contra implementações mais simples. As vezes o número desejado é fácil de obter mas o aumento na complexidade das queries para adicionar novos campos e visões pode acabar distorcendo os números.
3. Ajustes para melhorar a performance das consultas no script
	- Identificar redistribuição de dados
	- Identificar a possibilidade de filtros usando a SortKey
	- Identificar a possibilidade de resolver 2 ou mais consultas em apenas uma
4. Validar novamente a implementação após as modificações

As implementações sempre precisam de revisão e manutenção, por isso não podemos ter o hábito de concluir uma implementação no segundo passo.