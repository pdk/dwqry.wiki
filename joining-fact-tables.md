

> It is often convenient to combine facts from multiple processes together into a
> single consolidated fact table if they can be expressed at the same grain. ...
> Consolidated fact tables add burden to the ETL processing, but ease the analytic
> burden on the BI applications. They should be considered for cross-process
> metrics that are frequently analyzed together. [Consolidated Fact Table](http://www.kimballgroup.com/data-warehouse-business-intelligence-resources/kimball-techniques/dimensional-modeling-techniques/consolidated-fact-table/)


#### 1. joining fact tables must be done at matching granularity

#### 2. a full outer join (or equivilent) is required


## example: ARPA

> Current CMRR (Home Currency) / Active Subscriber Count

```
+------------------------------------+             +-----------------------------------+
| CMRR Fact                          |             | Monthly Active Users Fact         |
+------------------------------------+             +-----------------------------------+
| date_dim_id                        |             | month_dim_id                      |
| month_dim_id                       |             | subscription_owner_account_dim_id |
| product_rateplan_dim_id            |             | active_users                      |
| subscsription_owner_account_dim_id |             +-----------------------------------+
| invoice_owner_account_dim_id       |             
| order_dim_id                       |
| cmrr                               |
+------------------------------------+
```

| date_dim_id | month_dim_id | product_rate_plan_dim_id | subscription_owner_account_dim_id | invoice_owner_account_dim_id | order_dim_id |  cmrr
| ----------- | ------------ | ------------------------ | --------------------------------- | ---------------------------- | ------------ | --------
| 2017-01-31  | 2017-01      | 1001                     | 2002                              | 2002                         | 1234         | 1000.00
| 2017-01-31  | 2017-01      | 1002                     | 2002                              | 2002                         | 1234         | 2000.00
| 2017-01-31  | 2017-01      | 1001                     | 2004                              | 2004                         | 1234         |  500.00
| 2017-01-31  | 2017-01      | 1002                     | 2004                              | 2004                         | 1234         | 1000.00

| month_dim_id | subscription_owner_account_dim_id | active_users
| ------------ | --------------------------------- | -------------
| 2017-01      | 2002                              |           13
| 2017-01      | 2005                              |           10


```sql
select month_dim_id, sum(cmrr) from cmrr_fact group by month_dim_id;
```

| month_dim_id |   sum
| ------------ | --------
| 2017-01      | 4500.00

```sql
select month_dim_id, sum(active_users) from monthly_active_users_fact group by month_dim_id;
```

| month_dim_id | sum
| ------------ | ----
| 2017-01      |  23

ARPA for the month is 4500 / 23 = 195.65.

```sql
select
    *,
    cmrr / active_users as arpa
from (
    select
        f1.month_dim_id,
        f1.subscription_owner_account_dim_id,
        sum(cmrr) as cmrr,
        sum(active_users) as active_users
    from cmrr_fact f1
    inner join monthly_active_users_fact f2
    on f1.month_dim_id = f2.month_dim_id
    and f1.subscription_owner_account_dim_id = f2.subscription_owner_account_dim_id
    group by
        f1.month_dim_id,
        f1.subscription_owner_account_dim_id
) x
```

| month_dim_id | subscription_owner_account_dim_id |  cmrr   | active_users |         arpa
| ------------ | --------------------------------- | ------- | ------------ | ---------------------
| 2017-01      | 2002                              | 3000.00 |           26 | 115.3846153846153846


```sql
select
    *,
    cmrr / active_users as arpa
from (
    select
        f1.month_dim_id,
        f1.subscription_owner_account_dim_id,
        sum(cmrr) as cmrr,
        sum(active_users) as active_users
    from cmrr_fact f1
    left outer join monthly_active_users_fact f2
    on f1.month_dim_id = f2.month_dim_id
    and f1.subscription_owner_account_dim_id = f2.subscription_owner_account_dim_id
    group by
        f1.month_dim_id,
        f1.subscription_owner_account_dim_id
) x
```

| month_dim_id | subscription_owner_account_dim_id |  cmrr   | active_users |         arpa
| ------------ | --------------------------------- | ------- | ------------ | ---------------------
| 2017-01      | 2002                              | 3000.00 |           26 | 115.3846153846153846
| 2017-01      | 2004                              | 1500.00 |              | 

```sql
with f1 as (
    select
        month_dim_id,
        subscription_owner_account_dim_id,
        sum(cmrr) as cmrr
    from cmrr_fact
    group by
        month_dim_id,
        subscription_owner_account_dim_id    
), f2 as (
    select
        month_dim_id,
        subscription_owner_account_dim_id,
        sum(active_users) as active_users
    from monthly_active_users_fact
    group by 
        month_dim_id,
        subscription_owner_account_dim_id
)
select
    coalesce(f1.month_dim_id, f2.month_dim_id) as month_dim_id,
    coalesce(f1.subscription_owner_account_dim_id, f2.subscription_owner_account_dim_id) as subscription_owner_account_dim_id,
    coalesce(f1.cmrr, 0) as cmrr,
    coalesce(f2.active_users, 0) as active_users,
    case when coalesce(f2.active_users, 0) = 0 then 0
    else coalesce(f1.cmrr, 0) / f2.active_users
    end as arpa
from f1
full outer join f2
on f1.month_dim_id = f2.month_dim_id
and f1.subscription_owner_account_dim_id = f2.subscription_owner_account_dim_id
```

| month_dim_id | subscription_owner_account_dim_id |  cmrr   | active_users |          arpa
| ------------ | --------------------------------- | ------- | ------------ | -----------------------
| 2017-01      | 2002                              | 3000.00 |           13 |   230.7692307692307692
| 2017-01      | 2004                              | 1500.00 |            0 |                      0
| 2017-01      | 2005                              |       0 |           10 | 0.00000000000000000000