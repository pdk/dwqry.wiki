## an example star schema

In order to talk about some basic principles of data warehouse design, let's 
look at an example star schema.

```
                                    +----------------+
                                    | Invoice Dim    |
    +----------------------+        +----------------+          +-------------------------------+
    | Date Dim             |        | invoice_number |          | Account Dim                   |
    +----------------------+        |                |          +-------------------------------+
    | date_value,          |        +--------+-------+          | account_id                    |
    | month_number         |                 |                  | account_name                  |
    | month_name           |                 |                  | account_phone                 |
    | is_week_day          |                 |             +----+ account_email                 |
    | is_holiday           +----+  +---------+---------+   |    | account_last_year_total_sales |
    | is_last_day_of_month |    |  | Invoice Item Fact |   |    |                               |
    |                      |    |  +-------------------+   |    +-------------------------------+
    +----------------------+    +--+ item_count        +---+
                                   | sale_amount       |
                               +---+ shipping_weight   +---+
                               |   |                   |   |     +------------------------+
+--------------------------+   |   +---------+---------+   |     | Account Geo Dim        |
| Product Dim              |   |             |             +-----+                        |
+--------------------------+   |             |                   | account_sales_region   |
| product_id               |   |             |                   | account_country        |
| product_name             +---+  +----------+-------------+     | account_state_pro^ince |
| product_retail_price     |      | Salesperson Dim        |     | account_city           |
| product_shipping_weight  |      +------------------------+     |                        |
|                          |      | salesperson_id         |     +------------------------+
+--------------------------+      | salesperson_first_name |
                                  | salesperson_last_name  |
                                  | salesperson_email      |
                                  | salesperson_job_title  |
                                  |                        |
                                  +------------------------+
```


```sql
create table date_dim (
    date_dim_id bigserial not null primary key,
    date_value date not null,
    month_number numeric(2) not null,
    month_name text not null,
    is_week_day boolean not null,
    is_holiday boolean not null,
    is_last_day_of_month boolean not null
);

create table invoice_dim (
    invoice_dim_id bigserial not null primary key,
    invoice_number numeric not null default 0,
    constraint invoice_dim_unq unique (
        invoice_number
    )
);

create table product_dim (
    product_dim_id bigserial not null primary key,
    product_id text not null default 'N/A' ,
    product_name text not null default 'N/A',
    product_retail_price numeric not null default 0.00,
    product_shipping_weight numeric not null default 0.00,
    constraint product_dim_unq unique (
        product_id,
        product_name,
        product_retail_price,
        product_shipping_weight
    )
);

create table account_dim (
    account_dim_id bigserial not null primary key,
    account_id text not null default 'N/A',
    account_name text not null default 'N/A',
    account_phone text not null default 'N/A',
    account_email text not null default 'N/A',
    account_last_year_total_sales numeric not null default 0,
    constraint account_dim_unq unique (
        account_id,
        account_name,
        account_phone,
        account_email,
        account_last_year_total_sales
    )
);

create table account_geo_dim (
    account_geo_dim_id bigserial not null primary key,
    account_sales_region text not null default 'N/A',
    account_country text not null default 'N/A',
    account_state_province text not null default 'N/A',
    account_city text not null default 'N/A',
    constraint account_geo_dim_unq unique (
        account_geo_dim_id,
        account_sales_region,
        account_country,
        account_state_province,
        account_city
    )
);

create table salesperson_dim (
    salesperson_dim_id bigserial not null primary key,
    salesperson_id text not null default 'N/A',
    salesperson_first_name text not null default 'N/A',
    salesperson_last_name text not null default 'N/A',
    salesperson_email text not null default 'N/A',
    salesperson_job_title text not null default 'N/A',
    constraint salesperson_dim_unq unique (
        salesperson_id,
        salesperson_first_name,
        salesperson_last_name,
        salesperson_email,
        salesperson_job_title
    )
);

create table invoice_item_fact (
    date_dim_id bigint not null references date_dim,
    invoice_dim_id bigint not null references invoice_dim,
    account_dim_id bigint not null references account_dim,
    account_geo_dim_id bigint not null references account_geo_dim,
    product_dim_id bigint not null references product_dim,
    salesperson_dim_id bigint not null references salesperson_dim,
    item_count integer null,
    sale_amount numeric null,
    shipping_weight numeric null,
    constraint invoice_item_fact_unq unique (
        date_dim_id,
        invoice_dim_id,
        account_dim_id,
        account_geo_dim_id,
        product_dim_id,
        salesperson_dim_id
    )
);
```
