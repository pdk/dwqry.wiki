### Things to note

1. Dimension rows are distinct on all their attributes
2. Fact table rows are distinct on their dimension keys (1)
3. No `null` attributes (2)
4. Fact rows with missing dimensions are not allowed (FKs and not null)

(1) mostly  
(2) Null measures are acceptable.

### so what?

> dimensional designers must resist the normalization urges caused by years of
> operational database designs and instead denormalize the many-to-one ﬁxed depth
> hierarchies into separate attributes on a ﬂattened dimension row. Dimension
> denormalization supports dimensional modeling’s twin objectives of simplicity
> and speed. [Denormalized Flattened Dimensions](http://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/denormalized-flattened-dimension/)

#### 1. This is **not** an entity-relation model

The actual tables in the model may or may not correspond to "objects" in the source domain.
Which dimensions are created, and which attributes go into which dimensions is mostly 
determined by convenience.

#### 2. A star schema is a flavor of a Dimensional Model

A model with N attributes has N dimensions. Each attribute column in the model is a
dimension in the model, and the values of those attributes are the offsets in the 
dimensional space, where the measures are found.

Every row of a full join of a properly constructed star schema is distinct 
on the set of all attributes.

#### 3. A star schema is just one way to store a Dimensional Model

A full join of the star schema stored as a single table is logically equivilent 
to a star schema. 

Column-oriented databases optimize a dimensional model by 
optimizing storage of distinct columns automatically, so that optimizing with
an actual star schema is unnecessary.

Redshift, Greenplumn, Vertica are examples.

### creating a full cube 

```sql
create table invoice_item_fact_full_cube
as
select
    date_dim.date_value,
    date_dim.month_number,
    date_dim.month_name,
    date_dim.is_week_day,
    date_dim.is_holiday,
    date_dim.is_last_day_of_month,
    account_dim.account_id,
    account_dim.account_name,
    account_dim.account_phone,
    account_dim.account_email,
    account_dim.account_last_year_total_sales,
    account_geo_dim.account_geo_dim_id,
    account_geo_dim.account_sales_region,
    account_geo_dim.account_country,
    account_geo_dim.account_state_province,
    account_geo_dim.account_city,
    invoice_dim.invoice_number,
    product_dim.product_id,
    product_dim.product_name,
    product_dim.product_retail_price,
    product_dim.product_shipping_weight,
    salesperson_dim.salesperson_id,
    salesperson_dim.salesperson_first_name,
    salesperson_dim.salesperson_last_name,
    salesperson_dim.salesperson_email,
    salesperson_dim.salesperson_job_title,
    invoice_item_fact.item_count,
    invoice_item_fact.sale_amount,
    invoice_item_fact.shipping_weight
from invoice_item_fact
inner join account_dim
on account_dim.account_dim_id = invoice_item_fact.account_dim_id
inner join account_geo_dim
on account_geo_dim.account_geo_dim_id = invoice_item_fact.account_geo_dim_id
inner join date_dim
on date_dim.date_dim_id = invoice_item_fact.date_dim_id
inner join invoice_dim
on invoice_dim.invoice_dim_id = invoice_item_fact.invoice_dim_id
inner join product_dim
on product_dim.product_dim_id = invoice_item_fact.product_dim_id
inner join salesperson_dim
on salesperson_dim.salesperson_dim_id = invoice_item_fact.salesperson_dim_id;

create unique index invoice_item_fact_full_cube_unq on invoice_item_fact_full_cube (
    date_value,
    month_number,
    month_name,
    is_week_day,
    is_holiday,
    is_last_day_of_month,
    account_id,
    account_name,
    account_phone,
    account_email,
    account_last_year_total_sales,
    account_geo_dim_id,
    account_sales_region,
    account_country,
    account_state_province,
    account_city,
    invoice_number,
    product_id,
    product_name,
    product_retail_price,
    product_shipping_weight,
    salesperson_id,
    salesperson_first_name,
    salesperson_last_name,
    salesperson_email,
    salesperson_job_title
);
```