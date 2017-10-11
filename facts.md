## Kinds of Measures

Numeric measures in a fact table fall into three categories:

1. Additive measures can be summed across any of the dimensions associated with the fact table. 
2. Semi-additive measures can be summed across some dimensions, but not all.
3. Some measures are completely non-additive, such as ratios.

### Dealing with non-additive facts

> A good approach for non-additive facts is, where possible, to store the fully
> additive components of the non-additive measure and sum these components  into
> the ﬁnal answer set before calculating the ﬁnal non-additive fact.



```sql
select
    *,
    sale_amount / shipping_weight as sale_per_weight
from (
    select
        account_sales_region,
        sum(item_count) as item_count,
        sum(sale_amount) as sale_amount,
        sum(shipping_weight) as shipping_weight
    from invoice_item_fact_geo_rollup
    inner join account_geo_dim
    on account_geo_dim.account_geo_dim_id = invoice_item_fact_geo_rollup.account_geo_dim_id
    group by
        account_sales_region
) x
order by sale_per_weight
```

| account_sales_region | item_count | sale_amount | shipping_weight |  sale_per_weight
| -------------------- | ---------- | ----------- | --------------- | -------------------
| North America        |         75 |     2896.61 |          2176.7 | 1.3307345982450498
| N/A                  |       1802 |    71434.04 |         44574.2 | 1.6025871468248449
| Europe               |       3981 |   161940.35 |         97689.6 | 1.6577030717701782
| Asia & Pacific       |       6271 |   274631.59 |        156865.2 | 1.7507489870283530
| CIS                  |        635 |    24634.82 |         13607.9 | 1.8103322334820215
| Africa               |       1223 |    53316.95 |         28959.6 | 1.8410803326012790
| Arab States          |        508 |    24840.95 |         13178.6 | 1.8849460488974550
| South/Latin America  |       1727 |    77992.52 |         40057.1 | 1.9470336095224068
