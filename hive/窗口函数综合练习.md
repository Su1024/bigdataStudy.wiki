### 窗口函数综合练习
#### 1.需求

##### 1.1 数据

```
pk,2021-09-01,500,10.10.10.9   
xingxing,2021-09-02,3500,10.10.10.10
pk,2021-02-03,46,10.10.10.9
xingxing,2021-09-04,578,10.10.10.10
pk,2021-09-05,345,10.10.10.9
pk,2021-04-06,235,10.10.10.9
xingxing,2021-09-07,78,10.10.10.10
pk,2021-09-08,55,10.10.10.9
zhangsan,2021-04-08,783,10.10.10.11
zhangsan,2021-04-09,123,10.10.10.11
lisi,2021-05-10,150,10.10.10.12
zhangsan,2021-04-11,456,10.10.10.11
lisi,2021-06-12,234,10.10.10.12
zhangsan,2021-04-13,99,10.10.10.11
```

##### 1.2 求出以下指标
```
用户购买明细及上次的购买时间
用户购买明细及下次的购买时间
用户购买明细及本月第一次购买的时间
用户购买明细及本月最后一次购买的时间
用户购买明细及每月总额
用户购买明细及金额按日期累加
用户购买明细及最近三次的总额
查询前30%时间的订单信息

```


#### 2.实现

##### 2.1 建表 导数据

```sql
create table order_new
(name string,
time string,
amount int,
ip string)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ',';

load data local inpath '/Users/sugm/dev/data/order_new.txt' overwrite  into table ruozedata.order_new;

```

##### 2.2 计算指标



##### 2.2.1 用户购买明细及上次的购买时间


```sql

select name,time,amount,
lag(time, 1, '1970-01-01 00:00:00') over(partition by name order by time) pre1
 from order_new
 order by name,time;
```

```
lisi            2021-05-10      150     1970-01-01 00:00:00
lisi            2021-06-12      234     2021-05-10
pk              2021-02-03      46      1970-01-01 00:00:00
pk              2021-04-06      235     2021-02-03
pk              2021-09-01      500     2021-04-06
pk              2021-09-05      345     2021-09-01
pk              2021-09-08      55      2021-09-05
xingxing        2021-09-02      3500    1970-01-01 00:00:00
xingxing        2021-09-04      578     2021-09-02
xingxing        2021-09-07      78      2021-09-04
zhangsan        2021-04-08      783     1970-01-01 00:00:00
zhangsan        2021-04-09      123     2021-04-08
zhangsan        2021-04-11      456     2021-04-09
zhangsan        2021-04-13      99      2021-04-11
```

##### 2.2.2 用户购买明细及下次的购买时间

```sql

select name,time,amount,
LEAD(time, 1, '1970-01-01 00:00:00') over(partition by name order by time) pre1
 from order_new
 order by name,time

```

```
lisi            2021-05-10      150     2021-06-12
lisi            2021-06-12      234     1970-01-01 00:00:00
pk              2021-02-03      46      2021-04-06
pk              2021-04-06      235     2021-09-01
pk              2021-09-01      500     2021-09-05
pk              2021-09-05      345     2021-09-08
pk              2021-09-08      55      1970-01-01 00:00:00
xingxing        2021-09-02      3500    2021-09-04
xingxing        2021-09-04      578     2021-09-07
xingxing        2021-09-07      78      1970-01-01 00:00:00
zhangsan        2021-04-08      783     2021-04-09
zhangsan        2021-04-09      123     2021-04-11
zhangsan        2021-04-11      456     2021-04-13
zhangsan        2021-04-13      99      1970-01-01 00:00:00
```

##### 2.2.3 用户购买明细及本月第一次购买的时间

```sql


select name,time,amount,
first_value(time) over(partition by name,date_format(time,'yyyy-MM') order by time) pre1
 from order_new
 order by name,time;

```

```
lisi            2021-05-10      150     2021-05-10
lisi            2021-06-12      234     2021-06-12
pk              2021-02-03      46      2021-02-03
pk              2021-04-06      235     2021-04-06
pk              2021-09-01      500     2021-09-01
pk              2021-09-05      345     2021-09-01
pk              2021-09-08      55      2021-09-01
xingxing        2021-09-02      3500    2021-09-02
xingxing        2021-09-04      578     2021-09-02
xingxing        2021-09-07      78      2021-09-02
zhangsan        2021-04-08      783     2021-04-08
zhangsan        2021-04-09      123     2021-04-08
zhangsan        2021-04-11      456     2021-04-08
zhangsan        2021-04-13      99      2021-04-08
```



##### 2.2.4 用户购买明细及本月最后一次购买的时间

```sql
select name,time,amount,
first_value(time) over(partition by name,date_format(time,'yyyy-MM') order by time desc) pre1
 from order_new
 order by name,time;
```

```
lisi		2021-05-10	150		2021-05-10
lisi		2021-06-12	234		2021-06-12
pk			2021-02-03	46		2021-02-03
pk			2021-04-06	235		2021-04-06
pk			2021-09-01	500		2021-09-08
pk			2021-09-05	345		2021-09-08
pk			2021-09-08	55		2021-09-08
xingxing	2021-09-02	3500	2021-09-07
xingxing	2021-09-04	578		2021-09-07
xingxing	2021-09-07	78		2021-09-07
zhangsan	2021-04-08	783		2021-04-13
zhangsan	2021-04-09	123		2021-04-13
zhangsan	2021-04-11	456		2021-04-13
zhangsan	2021-04-13	99		2021-04-13
```



##### 2.2.5 用户购买明细及每月总额

```sql
select name,time,amount,
sum(amount) over(partition by name,date_format(time,'yyyy-MM')) pre1
 from order_new
 order by name,time;
```


```
lisi            2021-05-10      150     150.0
lisi            2021-06-12      234     234.0
pk              2021-02-03      46      46.0
pk              2021-04-06      235     235.0
pk              2021-09-01      500     900.0
pk              2021-09-05      345     900.0
pk              2021-09-08      55      900.0
xingxing        2021-09-02      3500    4156.0
xingxing        2021-09-04      578     4156.0
xingxing        2021-09-07      78      4156.0
zhangsan        2021-04-08      783     1461.0
zhangsan        2021-04-09      123     1461.0
zhangsan        2021-04-11      456     1461.0
zhangsan        2021-04-13      99      1461.0
```

##### 2.2.6  用户购买明细及金额按日期累加


```sql
select name,time,amount,
sum(amount) over(partition by name order by time) pre1
 from order_new
 order by name,time;
```

```
lisi            2021-05-10      150     150.0
lisi            2021-06-12      234     384.0
pk              2021-02-03      46      46.0
pk              2021-04-06      235     281.0
pk              2021-09-01      500     781.0
pk              2021-09-05      345     1126.0
pk              2021-09-08      55      1181.0
xingxing        2021-09-02      3500    3500.0
xingxing        2021-09-04      578     4078.0
xingxing        2021-09-07      78      4156.0
zhangsan        2021-04-08      783     783.0
zhangsan        2021-04-09      123     906.0
zhangsan        2021-04-11      456     1362.0
zhangsan        2021-04-13      99      1461.0
```

##### 2.2.6 用户购买明细及最近三次的总额


```sql
select name,time,amount,
sum(amount) over(partition by name order by time ROWS BETWEEN 2 PRECEDING AND CURRENT ROW) pre1
 from order_new
 order by name,time;
```

```
lisi            2021-05-10      150     150.0
lisi            2021-06-12      234     384.0
pk              2021-02-03      46      46.0
pk              2021-04-06      235     281.0
pk              2021-09-01      500     781.0
pk              2021-09-05      345     1080.0
pk              2021-09-08      55      900.0
xingxing        2021-09-02      3500    3500.0
xingxing        2021-09-04      578     4078.0
xingxing        2021-09-07      78      4156.0
zhangsan        2021-04-08      783     783.0
zhangsan        2021-04-09      123     906.0
zhangsan        2021-04-11      456     1362.0
zhangsan        2021-04-13      99      678.0
```

##### 2.2.7  查询前30%时间的订单信息

```sql
select name,time,amount,
round(PERCENT_RANK() over(order by time desc),2) rn1 from order_new
order by rn1 desc;
```


```
pk			2021-02-03	46		1.0
pk			2021-04-06	235		0.92
zhangsan	2021-04-08	783		0.85
zhangsan	2021-04-09	123		0.77
zhangsan	2021-04-11	456		0.69
zhangsan	2021-04-13	99		0.62
lisi		2021-05-10	150		0.54
lisi		2021-06-12	234		0.46
pk			2021-09-01	500		0.38
xingxing	2021-09-02	3500	0.31
xingxing	2021-09-04	578		0.23
pk			2021-09-05	345		0.15
xingxing	2021-09-07	78		0.08
pk			2021-09-08	55		0.0
```

```sql
select * from (select name,time,amount,
round(PERCENT_RANK() over(order by time desc),2) rn1 from order_new) t
where t.rn1 >= 0.3
order by rn1 desc;
```

```
pk			2021-02-03	46		1.0
pk			2021-04-06	235		0.92
zhangsan	2021-04-08	783		0.85
zhangsan	2021-04-09	123		0.77
zhangsan	2021-04-11	456		0.69
zhangsan	2021-04-13	99		0.62
lisi		2021-05-10	150		0.54
lisi		2021-06-12	234		0.46
pk			2021-09-01	500		0.38
xingxing	2021-09-02	3500	0.31

```