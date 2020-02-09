Table of Contents                                                                                                                                                                                                                            =================                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             * [需求](#需求)                                                                                                                                                                                                                              * [参考](#参考)                                                                                                                                                                                                                                 * [Array Literal](#array-literal)                                                                                                                                                                                                            * [SELECT语法](#select语法)                                                                                                                                                                                                                     * [查询结果](#查询结果)                                                                                                                                                                                                                      * [逻辑运算符（or, and, not）](#逻辑运算符or-and-not)                                                                                                                                                                                        * [Join子句](#join子句)                                                                                                                                                                                                                      * [Group By](#group-by)                                                                                                                                                                                                                      * [ORDER BY](#order-by)                                                                                                                                                                                                                      * [DISTINCT](#distinct)                                                                                                                                                                                                                   * [数据导入](#数据导入)                                                                                                                                                                                                                      * [存储](#存储)                                                                                                                                                                                                                           * [设计](#设计)                                                                                                                                                                                                                                 * [DDL](#ddl)                                                                                                                                                                                                                                * [Array Literal](#array-literal-1)                                                                                                                                                                                                          * [SELECT](#select)                                                                                                                                                                                                                             * [运算符&amp;SELECT子句](#运算符select子句)                                                                                                                                                                                                 * [查询结果](#查询结果-1)                                                                                                                                                                                                                 * [数据导入](#数据导入-1)                                                                                                                                                                                                                    * [数据结构](#数据结构)                                                                                                                                                                                                                            * [Array Literal](#array-literal-2)                                                                                                                                                                                                       * [内存结构](#内存结构)                                                                                                                                                                                                                      * [Description](#description)                                                                                                                                                                                                                * [Expr](#expr)                                          



需求：

* 实现子类型为ScalarType的Array类型
* 可扩展（考虑后续支持复杂嵌套类型）
* 支持Array的字面量
* 支持指定数据格式的Array数据导入
* Array内置函数支持
	* array_contains
	* array_contains_any
	* empty
	* length
	* ......
* UDF功能支持Array
* Array需要支持空数组，以及NULL元素

暂时不支持：

* JOIN/GROUP BY/ORDER BY/DISTINCT子句暂时不支持Array列


# 参考
调研文档：
[https://github.com/Seaven/incubator-doris/wiki/Array](https://github.com/Seaven/incubator-doris/wiki/Array)

## Array Literal
在查询中，Clickhouse还支持使用`[xxx, xxx, ...]`方式创建Array字面量，而且不需要传递具体数据类型，可以自动检测，Presto支持使用语法`Array[xxx, xxx, ....]`，同样不需要传递数据类型，但是需要注意元素类型必须相同

```
// Clickhouse
SELECT array(1, 2) AS x, toTypeName(x)

+--------+--------------+
│ [1,2] │ Array(UInt8)   │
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

>  Doris需要支持Array Literal，可以先只支持其中一种即可。支持ARRAY(xx, xxx, xxx)方式创建Array Literal方式创建数组
>  注意：
>  
>  * 需要检查元素类型是否一致

## SELECT语法
### 查询结果
当前调研的数据库在select查询Array时，主要的展现形式有2种：
 
 * Clickhouse、Presto，druid：展示Array数据结构，包括数据，select时没有打平数据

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

 * Impala：不能展示Array数据结构，只能打平Array数据。Impala在select时需要指定ITEM或者POS，所以展示出来并没有相应的Array结构，而是将Array的数据打平成多行展示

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

> Doris优先支持Clickhouse，Presto类似的方式，直接展示数据结构，打平数据通过函数UNNEST支持
> 类似Impala的item、pos方式暂时不考虑支持

### 逻辑运算符（or, and, not）

* Clickhouse，Presto不能直接使用array列进行逻辑运算，都是通过使用Array相关的函数做逻辑判断
* Druid定义了一系列规则，支持直接在Array列上直接处理逻辑子句
* Impala需要在查询时指明是item或pos，也支持用item和pos计算，等同于单值列

> 相比较与单独定义逻辑子句规则，实现不同的算子扩展性会更好一点，所以这里Doris以第一种方式支持。

### Join子句
支持Join的方式：

* Clickhouse需要使用Array Join语法打平Array数据，也支持使用ArrayMap函数打平数据
* Presto中需要使用UNNEST函数打平Array数据
* Impala由于在查询时已经打平数据，支持直接join
* Druid没有明确表示支持join array

> 暂时不支持

### Group By

* Clickhouse不支持array列Group By
* Druid支持array列group by，先将数据打平再做聚合
* impala支持，操作等同于单值列
* presto未明确是否支持Array列
* * presto未明确是否支持Array列

> 暂时不支持

### ORDER BY

* Clickhouse支持使用表达式排序，没有明确支持直接使用多值列
* Druid支持array列TopN，需要将数据打平
* impala支持，操作等同于单值列
* presto未明确是否支持Array列

> 暂时不支持

### DISTINCT
* Clickhouse：select中包含array列时，不支持DISTINCT语法

> 暂时不支持
 
## 数据导入

* Clickhouse支持多种数据导入格式，CSV/TSV的Array导入格式规则：`[xxx,xxx,...]`
* Impala不支持直接导入复杂类型，可以用hive已经生成的ORC/Parquet数据
* Druid支持格式较多，可以自己在spec中定义listDelimiter（默认为ctrl+A）

> 对于CSV，TSV上可以参考Clickhouse的导入格式，支持规则为`[xxx${listDelimiter}xxx${listDelimiter}xxx]`， listDelimiter默认为`,`
> 对于ORCfile，Parquet已经自带支持嵌套类型

## 存储

存储上，这里调研的数据库存储方式大同小异，对于Array都是分为两列数据存储：offset列和数据列。相同的处理方式还有对string的存储

* Click，Presto-ORCfile：
	*offset列：存储ArraySize，读取时需要叠加ArraySize计算offset
	* 数据列：按照具体类型序列化

* Pres String：
	* offset列：存储String的offset，读取时需要读取前一个String的offset，计算size
	* 数据列：string做字典压缩

> 需要考虑对多层嵌套类型支持


# 设计
## DDL

在Create table时，需要使用Array&lt;Type&gt;表示数据类型，相关语法：
```
CREATE TABLE complex_types_top_level
(
  id BIGINT,
  a1 ARRAY<INT>,
  a2 ARRAY<STRING>，
  ......
)
```

## Array Literal

支持语法：
```
SELECT array(1, 2) AS x;
SELECT array("1", "2") AS x;
```

**需要检查元素类型是否一致**

## SELECT

### 运算符&SELECT子句
* JOIN/GROUP BY/ORDER BY/DISTINCT子句 **暂时不支持** Array列，需要在相关SQL子句处检查Array列
* **暂时不支持** Array列直接使用逻辑运算符 和 算术运算符，算子需要检查Array列

### 查询结果

支持展示Array数据结构：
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

## 数据导入

* 对于CSV，TSV，支持规则为`[xxx${listDelimiter}xxx${listDelimiter}xxx]`， listDelimiter默认为`,`
* 对于ORCfile，Parquet已经自带支持嵌套类型


## 数据结构

#### Array Literal

 FE 上ArrayLiteral
```
public class ArrayLiteral {
	private List<LiteralExpr> value;
}
```

thift上没有直接的ArrayLiteral结构，可以复用ExprNode的层级关系表示，最终需要在get_collection_val()时，将_collection_value数组转换为collection_val格式

```
class Literal : public Expr {
public:
	// ....
private:
    ExprValue _value;
    std::vector<Literal> _collection_value; //新增
};

Literal::Literal(const TExprNode& node) :
        Expr(node) {
    switch (_type.type) {
        case TYPE_BOOLEAN:
			// ......
        case TYPE_TINYINT:
			// ......
        case TYPE_ARRAY: {
            DCHECK_EQ(node.node_type, TExprNodeType::ARRAY_LITERAL;
            DCHECK(node.__isset.array_literal);

            for (int i = 0; i < this->children().size(); ++i) {
                _collection_value.push_back(Literal(this->children()[i]));
            }
            break;
        }
        default:
            break;
            // DCHECK(false) << "Invalid type: " << TypeToString(_type.type);
    }
}
```

### 内存结构
参考Impala，嵌套类型的数据可以用同一个数据结构表示。

* Tuple中数据结构：
```
Strut collection {
	// 数组⻓度
	size_t length; 
	// null bitmap
	uint8_t* null_bitmap_data;
	// 元素数据AnyVal数据
	void* data 
}
```

* 参考impala，嵌套类型的数据可以统一为一种数据结构，这里在Tuple转换为Val时不做具体类型的数据转换。在进行具体算子计算时，再根据子类型转换数据类型。为了方便数据处理（可能需要递归），这里增加一个iterator模板，用于方便转化嵌套类型数据。

```
// BE CollectionVal
struct CollectionVal : AnyVal {
    size_t len;

    uint8_t* null_bitmap;

    void* data;

    CollectionValIterator iterater(TypeDescriptor type) {
        return CollectionValIterator(type, this);
    }
};
```
```
class CollectionValIterator {
public:
    
    CollectionValIterator(TypeDescriptor type, CollectionVal* data) {
        type_size = any_val_size(type);
        data = data;
    }
    
    bool seek(int n) {
        offset = n;
    }

    bool next() {
        if (offset < data.len) {
            offset ++;
            return true;
        }
        
        return false;
    }

    // 返回子元素指针    
    void* data() {
        return data + type_size * offset;
    }
    
	// 按照特定类型读取数据
    template <typename T>
    void read(T* dst);

protected:
    size_t offset;
    size_t type_size;
    CollectionVal data;
};
```

### Description
Doris用于描述RowBatch的TupleDescription、SlotDescription中包括TypeDescription，TypeDescription已经支持了树形结构的嵌套类型（包括thfit中的TTypeNode），可以直接复用结构。

```
struct TypeDescriptor {
    PrimitiveType type;
	// ......
	// 深度优先的type list
    /// Empty for scalar types
    std::vector<TypeDescriptor> children;

    /// Only set if type == TYPE_STRUCT. The field name of each child.
    std::vector<std::string> field_names;
    
    // ......
}
```

```
// TTypeNode -> TypeDescription转换
TypeDescriptor::TypeDescriptor(const std::vector<TTypeNode>& types, int* idx) : 
        len(-1), precision(-1), scale(-1) {
    DCHECK_GE(*idx, 0);
    DCHECK_LT(*idx, types.size());
    const TTypeNode& node = types[*idx];
    switch (node.type) {
    case TTypeNodeType::SCALAR: {
		// ......
		break;
    case TTypeNodeType::ARRAY:
        DCHECK(!node.__isset.scalar_type);
        DCHECK_LT(*idx, types.size() - 1);
        type = TYPE_ARRAY;
        ++(*idx);
        children.push_back(TypeDescriptor(types, idx));
        break;
	// ......
} 
```

### Expr

由于不支持其他子句，主要涉及修改的Expr： SlotRef，Literal，ScalarFnCall（算子），result_writer

* SlotRef：直接读取tuple数据转为CollectionVal，不做特殊处理。

```
// SlotRef
CollectionVal SlotRef::get_collection_val(ExprContext *context, TupleRow * row) {
    DCHECK(_type.is_array_type());
    Tuple* t = row->get_tuple(_tuple_idx);
    if (t == NULL || t->is_null(_null_indicator_offset)) {
        return CollectionVal::null();
    }
    
    return CollectionVal(t->get_slot(_slot_offset));
}
```

* ScalarFnCall：当前算子的框架下参数的Type需要增加children list，用于支持树形的Type结构。具体算子待实现。
```
	// udf.h
    struct TypeDesc {
        Type type;

        std::vector<TypeDesc> children; // 新增字段
        
        /// Only valid if type == TYPE_DECIMAL
        int precision;
        int scale;

        /// Only valid if type == TYPE_FIXED_BUFFER || type == TYPE_VARCHAR
        int len;
    };

```

> FE执行规划时需要检查嵌套数据子类型和返回值类型是否一致。

* result_write：result_write需要重构add_one_row方法，将具体类型数据的添加抽象出来，以便于嵌套结构递归调用。

```
// result_write

Status ResultWriter::add_one_row(TupleRow* row) {
    _row_buffer->reset();
    int num_columns = _output_expr_ctxs.size();
    int buf_ret = 0;

    for (int i = 0; 0 == buf_ret && i < num_columns; ++i) {
        void* item = _output_expr_ctxs[i]->get_value(row);

        if (NULL == item) {
            buf_ret = _row_buffer->push_null();
            continue;
        }
        add_value(_output_expr_ctxs[i]->root()->type().type, item);
    }

    if (0 != buf_ret) {
        return Status::InternalError("pack mysql buffer failed.");
    }

    return Status::OK();
}


int ResultWriter::add_value(TypeDescriptor type, void* item) {
    int buf_ret = 0;

    if (NULL == item) {
        buf_ret = _row_buffer->push_null();
    }

    switch (type) {
        case TYPE_BOOLEAN:
        case TYPE_TINYINT:
            buf_ret = _row_buffer->push_tinyint(*static_cast<int8_t*>(item));
            break;
        
        // .......
        
        case TYPE_ARRAY: {
            _row_buffer->push_string("[", 1);
            
            CollectionValIter iter = ((CollectionVal) item).iterator();
            while (iter.next()) {
                add_value(type.children[0], iter.data());
                _row_buffer->push_string(",", 1);
            }

            _row_buffer->push_string("]", 1);
        }
	// .......
	}
}
```
