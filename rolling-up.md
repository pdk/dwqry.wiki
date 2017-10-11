
> Aggregate fact tables are simple numeric rollups of atomic fact table data built
> solely to accelerate query performance. These aggregate fact tables should be
> available to the BI layer at the same time as the atomic fact tables so that BI
> tools smoothly choose the appropriate aggregate level at query time. ... **A
> properly designed set of aggregates should behave like database indexes, which
> accelerate query performance but are not encountered directly by the BI
> applications or business users.** -- [Aggregate Fact Tables or Cubes, Kimball Group](http://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/aggregate-fact-table-cube/)



```sql
create table invoice_item_fact_date_rollup (
    date_dim_id bigint not null references date_dim,
    item_count integer not null,
    sale_amount numeric not null,
    shipping_weight numeric not null,
    constraint invoice_item_fact_date_rollup_unq unique (
        date_dim_id
    )
);

insert into invoice_item_fact_date_rollup (
    date_dim_id,
    item_count,
    sale_amount,
    shipping_weight
)
select
    date_dim_id,
    sum(item_count) as item_count,
    sum(sale_amount) as sale_amount,
    sum(shipping_weight) as shipping_weight
from invoice_item_fact
group by
    date_dim_id
;

create table invoice_item_fact_geo_rollup (
    date_dim_id bigint not null references date_dim,
    account_geo_dim_id bigint not null references account_geo_dim,
    item_count integer not null,
    sale_amount numeric not null,
    shipping_weight numeric not null,
    constraint invoice_item_fact_geo_rollup_unq unique (
        date_dim_id,
        account_geo_dim_id
    )
);

insert into invoice_item_fact_geo_rollup (
    date_dim_id,
    account_geo_dim_id,
    item_count,
    sale_amount,
    shipping_weight
)
select
    date_dim_id,
    account_geo_dim_id,
    sum(item_count) as item_count,
    sum(sale_amount) as sale_amount,
    sum(shipping_weight) as shipping_weight
from invoice_item_fact
group by
    date_dim_id,
    account_geo_dim_id
;

create table invoice_item_fact_salesperson_rollup (
    date_dim_id bigint not null references date_dim,
    account_dim_id bigint not null references account_dim,
    salesperson_dim_id bigint not null references salesperson_dim,
    item_count integer not null,
    sale_amount numeric not null,
    shipping_weight numeric not null,
    constraint invoice_item_fact_salesperson_rollup_unq unique (
        date_dim_id,
        account_dim_id,
        salesperson_dim_id
    )
);

insert into invoice_item_fact_salesperson_rollup (
    date_dim_id,
    account_dim_id,
    salesperson_dim_id,
    item_count,
    sale_amount,
    shipping_weight
)
select
    date_dim_id,
    account_dim_id,
    salesperson_dim_id,
    sum(item_count) as item_count,
    sum(sale_amount) as sale_amount,
    sum(shipping_weight) as shipping_weight
from invoice_item_fact
group by
    date_dim_id,
    account_dim_id,
    salesperson_dim_id
;

create table invoice_item_fact_account_rollup (
    date_dim_id bigint not null references date_dim,
    account_dim_id bigint not null references account_dim,
    account_geo_dim_id bigint not null references account_geo_dim,
    item_count integer not null,
    sale_amount numeric not null,
    shipping_weight numeric not null,
    constraint invoice_item_fact_account_rollup_unq unique (
        date_dim_id,
        account_dim_id,
        account_geo_dim_id
    )
);

insert into invoice_item_fact_account_rollup (
    date_dim_id,
    account_dim_id,
    account_geo_dim_id,
    item_count,
    sale_amount,
    shipping_weight
)
select
    date_dim_id,
    account_dim_id,
    account_geo_dim_id,
    sum(item_count) as item_count,
    sum(sale_amount) as sale_amount,
    sum(shipping_weight) as shipping_weight
from invoice_item_fact
group by
    date_dim_id,
    account_dim_id,
    account_geo_dim_id
;


select 'invoice_item_fact_full_cube' as table_name, count(*) as row_count from invoice_item_fact_full_cube union all
select 'invoice_item_fact' as table_name, count(*) as row_count from invoice_item_fact union all
select 'invoice_item_fact_account_rollup' as table_name, count(*) as row_count from invoice_item_fact_account_rollup union all
select 'invoice_item_fact_date_rollup' as table_name, count(*) as row_count from invoice_item_fact_date_rollup union all
select 'invoice_item_fact_geo_rollup' as table_name, count(*) as row_count from invoice_item_fact_geo_rollup union all
select 'invoice_item_fact_salesperson_rollup' as table_name, count(*) as row_count from invoice_item_fact_salesperson_rollup
order by 2 asc
;
```


|              table_name              | row_count
| ------------------------------------ | ----------
| invoice_item_fact_date_rollup        |        79
| invoice_item_fact_account_rollup     |       214
| invoice_item_fact_geo_rollup         |       214
| invoice_item_fact_salesperson_rollup |       214
| invoice_item_fact_full_cube          |      1518
| invoice_item_fact                    |      1518
