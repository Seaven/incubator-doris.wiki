[TOC]
 
# 需求

 * 指标列否需要支持Array？支持的数据模型？
 * Array数据的展现形式？
 * Array列支持的select子句(JOIN, GROUP, ORDER, DISTINCT)？
 * Array支持的操作函数？
 * 临时创建Array语法？
 * 导入格式，array数据如何表示？

# 参考思路
调研文档：
[https://github.com/Seaven/incubator-doris/wiki/Array](https://github.com/Seaven/incubator-doris/wiki/Array)

## DDL

在Create table时，都需要使用Array&lt;Type&gt;表示数据类型
```
CREATE TABLE complex_types_top_level
(
  id BIGINT,
  a1 ARRAY<INT>,
  a2 ARRAY<STRING>，
  ......
)
```
在查询中，Clickhouse还支持使用`[xxx, xxx, ...]`方式创建临时Array，而且不需要传递具体数据类型，可以自动检测，Presto支持使用语法`Array[xxx, xxx, ....]`，同样不需要传递数据类型

```
// Clickhouse
SELECT array(1, 2) AS x, toTypeName(x)

+--------+--------------+
│ [1,2] │ Array(UInt8) │
+--------+--------------+
// Clickhouse
SELECT [1, 2] AS x, toTypeName(x)

+--------+--------------+
│ [1,2] │ Array(UInt8)│
+--------+--------------+

// Presto
SELECT numbers, animals, n, a
FROM (
  VALUES
    (ARRAY[2, 5], ARRAY['dog', 'cat', 'bird']),
    (ARRAY[7, 8, 9], ARRAY['cow', 'pig'])
) AS x (numbers, animals)
CROSS JOIN UNNEST(numbers, animals) AS t (n, a);
```


## 查询结果
当前调研的数据库在select查询Array时，主要的展现形式有2种：
 
 * Clickhouse、Presto，druid：展示Array数据结构，包括数据，select时没有打平数据
 * Impala：不能Array数据结构，只能打平Array数据

### Clickhouse、Presto
```
// QUERY:
SELECT * FROM arrays_test

// RESULT:
+----------+----------+
│ Hello   │ [1,2]   │
│ World   │ [3,4,5] │
│ Goodbye │ []      │
+----------+----------+
```

### Impala
Impala在select时需要指定ITEM或者POS，所以展示出来并没有相应的Array结构，而是将Array的数据打平成多行展示

```
// DDL
CREATE TABLE complex_array (country STRING, city ARRAY <STRING>) STORED AS PARQUET;

// QUERY
SELECT country, city.item FROM complex_array, complex_array.city;

// RESULT
+---------+-------------+
| country | item        |
+---------+-------------+
| Canada  | Toronto     |
| France  | Paris       |
| France  | Nice        |
| France  | Marseilles  |
| France  | Cannes      |
| Greece  | Athens      |
| Greece  | Piraeus     |
+---------+-------------+
```

>  推荐Clickhouse、Presto的方式

## SELECT语法
### 逻辑子句（=, in, or, and, is null, not）

* Clickhouse，Presto没有明确指出可以直接使用array列进行逻辑运算，都是通过使用Array相关的函数做逻辑判断
* Druid定义了一系列规则，支持直接在Array列上直接处理逻辑子句
* Impala需要在查询时指明是item或pos，也支持用item和pos做逻辑计算，等同于单值列

> Doris在调用形式上和Clickhouse较为接近，比较推荐第一种方式

### Join子句
支持Join的方式：

* Clickhouse需要使用Array Join语法打平Array数据，也支持使用ArrayMap函数打平数据
* Presto需要使用UNNEST函数打平Array数据
* Impala由于在查询时已经打平数据，支持直接join
* Druid没有明确表示支持join array

### Group By

* Clickhouse不支持array列Group By
* Druid支持array列group by，先将数据打平再做聚合
* impala支持，操作等同于单值列
* presto未明确是否支持Array列

### ORDER BY

* Clickhouse支持使用表达式排序，没有明确支持直接使用多值列
* Druid支持array列TopN，需要将数据打平
* impala支持，操作等同于单值列
* presto未明确是否支持Array列

### DISTINCT
* Clickhouse：select中包含array列时，不支持DISTINCT语法
* impala支持，操作等同于单值列
* presto未明确是否支持Array列

## 导入

* Clickhouse支持多种数据导入格式，CSV/TSV的Array导入格式规则：`[xxx,xxx,...]`
* Impala不支持直接导入复杂类型，可以用hive已经生成的ORC/Parquet数据
* Druid支持格式较多，可以自己在spec中定义listDelimiter（默认为ctrl+A）

> Doris在CSV、TSV上可以参考Clickhouse的导入格式

## 存储

存储上，这里调研的数据库存储方式大同小异，对于Array都是分为两列数据存储：offset列和数据列。相同的处理方式还有对string的存储

* Clickhouse，Presto-ORCfile：
	* offset列：存储ArraySize，读取时需要叠加ArraySize计算offset
	* 数据列：按照具体类型序列化

* Doris String：
	* offset列：存储String的offset，读取时需要读取前一个String的offset，计算size
	* 数据列：string做字典压缩

> Doris需要支持：
> 
> * Array类型数据存储（序列化，反序列化的encoding_page_builder支持嵌套类型）
> * bitmapindex，使用Array的元素建立
> * BloomFilter，meta使用元素建立

