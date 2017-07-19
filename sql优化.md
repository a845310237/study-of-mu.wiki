###like模糊查询的使用,避免%%.例如原句为

`select * from t where name like '%de%'`

优化为:

`select * from t where name >= 'de' and name < 'df'`

###不要使用count(id) ,而应该是count(*)