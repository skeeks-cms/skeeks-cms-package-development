# GROUP BY on every supported database

Packages run on client sites with MariaDB and with MySQL 8, whose default
`sql_mode` includes `ONLY_FULL_GROUP_BY`. MariaDB does not enable it by default,
so a query that works on the local MariaDB stand can fail with error 1055.

- Group by the primary key when the select list holds the columns of the row
  (`table.*`). Grouping by another column fails even if it is unique only
  together with the site.
- Select only columns determined by the group: `addSelect()` on an empty
  select of a joined ActiveQuery also adds `table.*`; use `select()`.
- With such a narrow select, read plain rows (`createCommand()->queryAll()`):
  loading the relations of `joinWith()` needs the primary key of the model.
- A column that may differ inside the group belongs in the group key.
  Otherwise MariaDB silently returns one arbitrary value: an element used in two
  properties was listed in the filter of only one.
- A total (`SUM`, `COUNT`) without `GROUP BY` must not select `id` next to it:
  MySQL 8 answers with error 1140.
- A column of a table joined by the group key (`tree.name` for `tree_id`) also
  goes into `groupBy()`: the dependency is not recognised through a left join.
- `HAVING` on a value of one row (`realPrice`) needs that row in the group. To
  list parents by a price filter, group by parent and product, then take
  `DISTINCT` parents; grouping by the parent alone checks one arbitrary product.
- End an `ORDER BY` on a non-unique column with the primary key: the order of
  equal rows is not guaranteed.

Verified in `CmsEavQueryFilterHandler` (`cms-eav-query-filter-handler`),
`ShopDataFiltersHandler` (`cms-shop`) and `CollectionsByProducts`
(`theme-unify-shop`). The storefront loads the filter form by a
separate pjax request (`PjaxLazyLoad`), so a catalog page answering 200 does not
prove that its filters work: request the form too.
